# Operations Guide

## Start/stop the local tools

Copy `.env.example` to `.env` and set a unique `N8N_ENCRYPTION_KEY` before starting. Keep `.env` out of Git.

```powershell
docker compose --file infra/tools.compose.yaml config --quiet
docker compose --file infra/tools.compose.yaml up -d
docker compose --file infra/tools.compose.yaml ps
docker compose --file infra/tools.compose.yaml logs --follow n8n
```

Open Portainer at `https://localhost:9443` and n8n at `http://localhost:5678`. The browser may warn about Portainer's initial self-signed certificate. Create individual admin accounts and do not expose either UI publicly.

Stop the tools while retaining their data with:

```powershell
docker compose --file infra/tools.compose.yaml down
```

Do **not** add `--volumes` unless intentionally deleting the persisted Portainer and n8n databases/credentials.

## Configure the Portainer GitOps stack

1. Apply for/activate a Portainer Business Home & Student license if eligible; Portainer lists the GitOps stack webhook as a Business feature. It is intended for personal, non-commercial use; confirm current licensing terms.
2. Publish the sample image on GitHub Actions once. In GitHub Packages, set `ghcr.io/123sarang/gitops-ci-cd-portainer` visibility to Public so Docker can pull it without registry credentials.
3. In Portainer, add a stack from Git Repository: repository `https://github.com/123Sarang/gitops-ci-cd-portainer`, reference `main`, Compose path `compose.yaml`.
4. Enable GitOps updates and select the Webhook mechanism. Enable **Re-pull image** and **Force redeployment**. Save the stack and copy its generated webhook URL securely; do not place it in GitHub or this repository.
5. Confirm the deployed `portfolio-site` is healthy and reachable at `http://<docker-host>:8080`. Restrict this port to the intended network.

## Configure the n8n flow

1. Import `n8n/github-to-portainer.json` into n8n. The imported workflow is inactive by design.
2. Create an n8n **Header Auth** credential. Set header name `Authorization` and header value `Bearer <the-long-random-token>`; use the exact same token in GitHub secret `N8N_WEBHOOK_TOKEN` (GitHub sends the `Bearer ` prefix).
3. Open **GitHub deploy event**, enable Header Auth in the Webhook node, and attach that credential. The export contains no credential binding or real token.
4. Open **Trigger Portainer GitOps update** and replace the placeholder URL with the generated Portainer stack webhook URL. For this repository's local tools Compose stack, n8n and Portainer share a Docker network: use the Portainer webhook's path/token with the internal base URL `http://portainer:9000` (for example `http://portainer:9000/api/stacks/webhooks/<secret>`), not the browser-facing `localhost` URL. If n8n and Portainer run on different hosts, use a reachable HTTPS URL with valid TLS. Keep the token private; do not export/share a workflow containing it.
5. Configure a publicly reachable, HTTPS `N8N_WEBHOOK_URL` pointing to the production webhook URL shown by the n8n node. A local `localhost` URL cannot be reached by GitHub-hosted Actions. If using a tunnel, protect it with HTTPS and n8n Header Auth; publish only the n8n port, never Portainer or Docker's socket.
6. Set both GitHub repository secrets: `N8N_WEBHOOK_URL` and `N8N_WEBHOOK_TOKEN`. Trigger a push to `main`, inspect the n8n execution and Portainer stack update, and only then leave the workflow active.

The n8n Code node accepts only the configured repository, `refs/heads/main`, a 40-character lowercase commit SHA, and the expected GHCR image prefix. If you fork or rename the repository, update those values in the Code node and `compose.yaml` consistently.

## cPanel deployment (optional)

See [cpanel.md](cpanel.md). Deployments are manually dispatched and only accept the `main` branch. Use a cPanel account with SSH access and a pre-created, writable document-root directory.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| GHCR pull denied | Ensure package is Public; confirm image namespace/tag in `compose.yaml`. |
| n8n notification skipped | Configure both GitHub secrets and ensure the URL is externally reachable over HTTPS. |
| n8n returns 401 | Ensure Header Auth credential matches `Authorization: Bearer <token>` exactly. |
| n8n rejects the event | Ensure repository/ref/SHA/image prefix match the current project owner and `main`. |
| Portainer did not update | Verify GitOps webhook enabled, image re-pull + force redeployment enabled, stack is healthy, and n8n HTTP Request node URL is correct. The webhook response can return before redeployment finishes. |
| cPanel SSH host-key failure | Compare `CPANEL_KNOWN_HOSTS` to the host key supplied/verified by the hosting provider; do not disable strict checking. |
| Local stack fails on 8 GB RAM | Stop unused apps, keep Docker Desktop memory allocation reasonable, inspect `docker stats`, and avoid enabling unrelated workloads. |
