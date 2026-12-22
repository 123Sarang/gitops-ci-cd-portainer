# Security Notes

- Keep workflow permissions minimal. The GHCR publish job alone receives `packages: write`; all jobs need only `contents: read`.
- GitHub Actions sends the n8n event only after the image build and publish succeed. Use repository secrets and a long random token; never print it or place it in workflow code.
- Attach Header Auth to the n8n Webhook node before activation. The checked-in workflow is inactive and has no real credential configured. Validate the repo/ref/image in the Code node; update the allowlist if the repo is renamed.
- Keep the Portainer GitOps webhook URL private. Do not commit it, put it in a GitHub Actions command, or commit an activated n8n workflow export containing it. Restrict access to n8n and protect its database/backups.
- GitHub-hosted Actions needs an HTTPS-reachable n8n webhook. If using a tunnel, protect the endpoint and expose only n8n. Never expose Portainer's UI, Docker socket, or an unauthenticated Docker API to the public internet.
- Local tools are bound to `127.0.0.1`. Portainer has access to the host Docker socket and therefore has host-level container control; treat its UI as administrative.
- Publish only the intended demo image as public. Do not package credentials or private source in the Docker build context.
- cPanel deployment is manual, main-branch-only, environment-secret-based, and uses strict host-key checking. The deployment key should be dedicated and the host fingerprint independently verified.
- The local `N8N_SECURE_COOKIE=false` setting is only for the loopback HTTP learning setup. Never expose that configuration directly; configure HTTPS, correct proxy headers and secure cookies before using an externally reachable n8n instance.
- Rotate tokens/keys immediately if a secret is committed, logged, or shared. Removing a secret from the latest commit does not erase it from history.
