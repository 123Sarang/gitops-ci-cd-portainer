# GitOps CI/CD with Portainer and n8n

A small, resource-conscious portfolio project demonstrating a GitHub Actions pipeline for a sample static site: build and smoke-test a Docker image, publish it to GHCR, notify n8n, and have n8n trigger a Portainer GitOps stack update. A separate **manual-only** workflow copies the same static site to cPanel over SSH/rsync.

> **What is and is not included:** This repository contains the automation, a demo app, and setup guides. It does not create hosting, configure your cPanel account, or deploy a live service until you supply your own authorized infrastructure and GitHub Environment secrets. No passwords, keys, or webhook URLs belong in Git.

## Flow

```mermaid
flowchart LR
    Dev[Push to main] --> CI[GitHub Actions: build and HTTP smoke test]
    CI --> Registry[GHCR: publish main and commit tags]
    Registry --> Notify[Authenticated n8n webhook]
    Notify --> Portainer[Portainer GitOps webhook]
    Portainer --> Stack[Pull Compose from Git and redeploy app]
    Manual[Manual workflow dispatch] --> SSH[Known-host-verified SSH + rsync]
    SSH --> CPanel[cPanel document root]
```

## Components and free-tier notes

- **GitHub + GitHub Actions:** source control, build, smoke test, and publish. GitHub's standard hosted runners are free for public repositories under its current plan rules. GHCR package visibility defaults to private when first published; set this demo image package to **Public** in package settings before Portainer pulls it without credentials.
- **Portainer:** the GitOps webhook is a Business Edition feature. The local tools Compose file uses the Business Edition image; activate Portainer's free license for up to three nodes if eligible for personal/non-commercial Home & Student use. Check current eligibility and license terms. Community Edition alone may not provide the webhook used in this n8n flow.
- **n8n:** self-hosted Community Edition is available without the paid hosted n8n Cloud plan. It needs an always-on host and a securely reachable webhook endpoint for GitHub Actions.
- **cPanel:** deployment uses SSH and rsync and is optional/manual. Your provider must enable SSH access and the target directory must already exist and be writable by that account.

Free software does not mean always-on hosting is free. This workflow can build and publish in GitHub's runner, but Portainer and n8n need to run somewhere. An 8 GB RAM / 30–40 GB free disk PC is enough for the **small sample stack and limited local learning**, subject to Docker Desktop overhead; it is not a free, continuously available server. The Compose limits total about 1.625 GiB for n8n, Portainer, and the sample site combined. Docker Desktop/WSL and the operating system also need memory and disk.

## Repository layout

For a complete step-by-step run-through from starting the local tools to testing Portainer/n8n and the optional cPanel path, see [TUTORIAL.md](TUTORIAL.md).

```text
.
├── .github/workflows/
│   ├── container-ci.yml
│   └── cpanel-deploy.yml
├── app/
│   ├── Dockerfile
│   └── site/index.html
├── docs/
│   ├── architecture.md
│   ├── cpanel.md
│   ├── cv-summary.md
│   ├── operations.md
│   └── security.md
├── infra/tools.compose.yaml
├── n8n/github-to-portainer.json
├── TUTORIAL.md
├── compose.yaml
└── README.md
```

## Local learning environment

Requirements: Docker Desktop with Docker Compose v2, PowerShell, and enough free memory/disk. The included tools stack binds its web UIs to loopback only.

1. Copy `.env.example` to `.env` and replace `N8N_ENCRYPTION_KEY` with a unique random value of at least 32 characters. Keep `.env` private.
2. Start the tools with `docker compose --file infra/tools.compose.yaml up -d`.
3. Open Portainer at `https://localhost:9443` and n8n at `http://localhost:5678`; create the initial admin accounts.
4. Review [the architecture](docs/architecture.md), [operations](docs/operations.md), and [security guide](docs/security.md) before enabling any webhook.

The local n8n port is not reachable by GitHub-hosted runners. To test the webhook end-to-end, provide a stable HTTPS endpoint for n8n using a secured tunnel or hosted server; publish **only n8n**, never Portainer or the Docker socket. Configure n8n's external webhook URL to match that endpoint. Do not use a public unauthenticated tunnel.

## GitHub setup

1. Push this repository to a **public** GitHub repository, or review the Actions billing limits for your plan.
2. Enable Actions and allow the workflow to publish packages (`Settings → Actions → General → Workflow permissions`; the workflow requests only `packages: write` for its publish job).
3. Push to `main`. The CI job builds the sample and checks its HTTP response. On `main`, the publish job pushes `ghcr.io/123sarang/gitops-ci-cd-portainer:main` and a commit-SHA tag.
4. In GitHub **Packages**, open the newly published container package and set visibility to **Public**. Confirm the README image name matches your repository owner if you fork it.
5. For n8n automation, add repository secrets `N8N_WEBHOOK_URL` (the production webhook URL, not the test URL) and `N8N_WEBHOOK_TOKEN` (a long random value). The workflow skips notification without failing CI when either secret is absent.

## Portainer + n8n setup

Follow the exact sequence in [operations.md](docs/operations.md). In summary: create a Portainer stack from this repository's `main` branch with Compose path `compose.yaml`; enable GitOps updates using a webhook; enable image re-pull and forced redeployment so a newly published `:main` image is fetched even when the Compose commit did not change; then import the n8n workflow, configure authentication and the Portainer webhook URL, test it, and only then activate it.

The n8n export intentionally contains **no real credential**. Do not activate it until a Header Auth credential is attached to its Webhook node and the placeholder Portainer URL is replaced. Treat the Portainer webhook URL like a password; never commit it or include it in a workflow export.

## Optional cPanel deployment

The GitHub Actions workflow `Deploy static demo to cPanel (manual)` runs only after a manual dispatch from `main`. Configure its secrets under the `cpanel-production` GitHub Environment and see [the cPanel guide](docs/cpanel.md). It deploys `app/site/` to an existing `~/public_html/...` directory, uses a pinned known-hosts entry, and does not delete remote files. Do not configure this workflow until SSH is enabled and you have verified the host key independently with your provider.

## Validation

- GitHub Actions builds the image and smoke-tests the HTTP page on every PR/push to `main`; the `main` branch also publishes the image.
- `docker compose config --quiet` validates the deployment Compose file.
- `docker compose --file infra/tools.compose.yaml config --quiet` validates the local tools configuration (requires `N8N_ENCRYPTION_KEY` in `.env`).
- [CV summary](docs/cv-summary.md) includes honest resume wording and measurements to collect. Do not claim a live deployment or measured time savings until you have performed and documented those tests.

## License

The project files are MIT-licensed. Portainer, n8n, Docker, GitHub, cPanel, and any host provider are separate products with their own terms and licenses.
