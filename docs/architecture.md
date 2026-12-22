# Architecture

## Delivery sequence

1. A push or pull request to `main` starts GitHub Actions.
2. The test job builds the sample static site image, runs it in an ephemeral container, fetches its HTTP page, and checks expected content.
3. A successful push to `main` publishes the same image to GHCR with a mutable `main` tag and immutable commit SHA tag. Pull requests never publish.
4. If `N8N_WEBHOOK_URL` and `N8N_WEBHOOK_TOKEN` are configured, GitHub Actions POSTs a small JSON deployment event using Bearer authentication. Without both secrets the image publish still succeeds; notification is skipped.
5. n8n authenticates the incoming request, validates the repository, branch, commit and image name, then POSTs to the Portainer GitOps stack webhook.
6. Portainer fetches the Git repository's Compose file and, with image re-pull + forced redeployment enabled, pulls the new `:main` image and reconciles the stack.
7. Independently, an operator may manually dispatch the cPanel workflow. It uses SSH with strict host-key checking and rsyncs only `app/site/` to an existing document-root directory.

## Data and trust boundaries

- GitHub-hosted Actions cannot access services bound to `localhost` on a personal workstation. n8n needs a stable, reachable HTTPS endpoint for deployment callbacks.
- The Portainer GitOps webhook is a bearer-like secret embedded in its URL. Keep it only in the n8n node configuration, restrict access to the n8n instance and backups, and rotate it if exposed.
- The GHCR image should be public for anonymous pulls by Portainer; do not make a public demo image contain credentials or private content.
- A cPanel deploy key should be restricted to the deployment account and should not be reused for interactive logins. The workflow pins `known_hosts`; do not populate it from an unverified scan.
- The local tools Compose file mounts the Docker socket into Portainer. Access to Portainer is effectively administrative access to the local Docker host, so the web UI is loopback-only.

## Resource profile

The local tools Compose file caps Portainer at 0.75 CPU / 512 MiB and n8n at 1 CPU / 1 GiB. The sample service caps at 0.5 CPU / 128 MiB. This totals up to 2.25 CPU cores and 1.625 GiB of container memory ceiling; allow additional memory/disk for Docker Desktop/WSL, image layers and the host OS. No database or heavyweight build runtime is included.
