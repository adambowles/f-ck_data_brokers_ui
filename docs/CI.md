# CI/CD with GitHub Actions

The workflow lives in `.github/workflows/docker-publish.yml`.

## Triggers

- Pushes to `main`
- Tags matching `v*`
- Pull requests
- Manual runs from the **Actions** tab

Enable GitHub Actions in the fork before merging. If the merge has already happened, select **Actions → Tests and publish Docker image → Run workflow**, choose `main` and run it to publish `latest`. Pull requests and manual runs on other refs only build and test.

## Jobs

### `tests`

On each run, the job installs dependencies, runs preflight checks and runs the test suite.

```bash
python -m pip install -r requirements.txt
python scripts/preflight.py
python -m unittest -v
```

The tests cover the upstream CLI, Flask API, security, persistence, backups, scheduling and Swiss nLPD support. CI also checks that the `LICENSE` file is present.

### `docker`

After the tests pass, the Docker job runs the following steps.

- Log in to `ghcr.io` with `GITHUB_TOKEN` for publishing runs.
- Generate metadata for `latest`, semantic versions, commit SHAs, branches and pull requests.
- Build and publish `linux/amd64` and `linux/arm64` images on pushes to `main`, version tags and manual runs on `main`.
- Build `linux/amd64` without publishing on pull requests.
- Use the GitHub Actions cache (`type=gha`).
- Generate provenance and a software bill of materials (SBOM).
- Sign published images with keyless cosign signing (`id-token: write`).

The workflow signs the image digest after publishing. The registry stores the signature alongside the image.

The workflow lowercases `GITHUB_REPOSITORY` and uses the resulting GHCR path for both Docker tags and cosign. In this fork the path is

```text
ghcr.io/adambowles/f-ck_data_brokers_ui
```

## Use the published image

```bash
docker login ghcr.io
docker compose pull
docker compose up -d
docker compose logs -f fdb-ui
```

Public packages can be pulled anonymously. For private packages, run `docker login ghcr.io`. To change visibility in GHCR, open **Package settings** and select **Change visibility**.

## Verify the signature

```bash
cosign verify ghcr.io/adambowles/f-ck_data_brokers_ui:latest \
  --certificate-identity-regexp '^https://github\.com/adambowles/f-ck_data_brokers_ui/\.github/workflows/docker-publish\.yml@refs/(heads/main|tags/v.*)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Check the output for the workflow identity and GitHub OIDC issuer.
If you don’t have cosign installed, run it in Docker.

```bash
docker run --rm ghcr.io/sigstore/cosign/cosign:latest verify \
  ghcr.io/adambowles/f-ck_data_brokers_ui:latest \
  --certificate-identity-regexp '^https://github\.com/adambowles/f-ck_data_brokers_ui/\.github/workflows/docker-publish\.yml@refs/(heads/main|tags/v.*)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Dependencies

`.github/dependabot.yml` configures weekly grouped pull requests for pip, GitHub Actions and the Docker base image. Updates go through CI and the repository’s branch protection rules.

## Secrets

CI uses no SMTP secrets. Supply `FDB_SMTP_PASS` only at runtime on the host or in Docker. The UI stores its access token in `/app/data/ui_token` and prints it in the container logs.

## Local build

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

This builds `fdb-ui:local` from the current checkout.
