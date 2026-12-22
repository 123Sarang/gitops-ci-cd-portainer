# Step-by-Step Tutorial: GitHub Actions → n8n → Portainer

This tutorial connects the already-published demo image to an eligible Portainer Business GitOps stack. It does **not** make a server appear for free: Portainer and n8n must run on an always-on host for remote automation. Do not expose Portainer or Docker's socket to the internet. Follow [security notes](docs/security.md) before configuring any callback.

## Part A — Understand what is ready

1. Open the public [repository](https://github.com/123Sarang/gitops-ci-cd-portainer) and its **Actions** tab.
2. The `Container CI and publish` workflow builds the sample app, runs an HTTP smoke test, publishes `main` and commit tags to GHCR, and optionally notifies n8n.
3. The sample image is public at `ghcr.io/123sarang/gitops-ci-cd-portainer`.
4. Without GitHub secrets `N8N_WEBHOOK_URL` and `N8N_WEBHOOK_TOKEN`, CI skips the deployment notification. That is expected; no live Portainer/n8n connection is preconfigured.
5. The cPanel deployment is a separate manual workflow and requires the provider's SSH access plus GitHub Environment secrets.

## Part B — Start the local learning tools (optional)

Requirements: Docker Desktop with Compose v2 and enough remaining RAM/disk. With 8 GB total RAM, this stack's containers are capped around 1.5 GiB combined, but Windows, WSL and Docker Desktop need additional memory. Avoid running other memory-heavy applications simultaneously.

1. From the repository root, create a local-only environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Edit `.env` and replace `N8N_ENCRYPTION_KEY` with a unique random value of at least 32 characters. Do not commit `.env`.
3. Validate and start the tools:

   ```powershell
   docker compose --file infra/tools.compose.yaml config --quiet
   docker compose --file infra/tools.compose.yaml up -d
   docker compose --file infra/tools.compose.yaml ps
   ```

4. Open Portainer at `https://localhost:9443` and n8n at `http://localhost:5678`. Complete first-run setup and activate Portainer Business only if eligible for its personal, non-commercial free license. Confirm current terms.
5. Local loopback-only n8n is **not reachable from GitHub-hosted Actions**. The sample stack alone therefore does not complete remote GitHub-to-n8n callbacks. The end-to-end remote flow needs a secured HTTPS endpoint for n8n, such as a properly protected tunnel or a host. Never expose Portainer, the Docker socket, or an unauthenticated tunnel.

## Part C — Deploy the demo from Git in Portainer

1. Confirm GitHub Actions has published the package. Open GitHub **Packages** for this repo and check the package is **Public** so Portainer can pull without registry credentials.
2. In Portainer, choose **Stacks → Add stack → Git repository**.
3. Enter repository `https://github.com/123Sarang/gitops-ci-cd-portainer`, reference `main`, and Compose path `compose.yaml`.
4. Enable GitOps updates and select the webhook update mechanism. Enable **Re-pull image** and **Force redeployment** so the mutable `:main` image is fetched even when Compose itself did not change.
5. Deploy the stack. Verify `portfolio-site` is healthy and test `http://<docker-host>:8080` only from the intended network. Do not open the port to public traffic without a suitable access design.
6. Copy the generated Portainer stack webhook URL into a private password manager temporarily. It is a bearer-like secret: never put it in this repository, GitHub logs, or a shared workflow export.

## Part D — Connect n8n

1. In n8n, import `n8n/github-to-portainer.json`. It is intentionally inactive and contains placeholders, not actual credentials.
2. Create an n8n **Header Auth** credential with header name `Authorization` and header value `Bearer <your-long-random-token>`.
3. Open the **GitHub deploy event** Webhook node, enable Header Auth, and select that credential. The GitHub workflow sends the Bearer token in the `Authorization` header.
4. In **Trigger Portainer GitOps update**, replace the placeholder with your Portainer webhook URL. If both tools use the provided Compose network, use the internal host `http://portainer:9000` plus the generated webhook path/token. If hosted elsewhere, use a reachable HTTPS URL with valid TLS.
5. In n8n, copy the **Production URL** for the webhook node. Do not use the Test URL in GitHub Actions.
6. On GitHub, open **Settings → Secrets and variables → Actions → New repository secret**. Add:
   - `N8N_WEBHOOK_URL`: the reachable n8n Production URL.
   - `N8N_WEBHOOK_TOKEN`: the same random token used by n8n Header Auth.
7. Test n8n authentication and the Portainer callback in a safe test execution. Check the n8n execution and Portainer stack status. Activate the workflow only after the test succeeds.
8. Push a small reviewed change to `main`. Verify CI first publishes the image; if n8n secrets and endpoint are configured, the notification step calls n8n, which validates repo, branch, commit and image prefix before asking Portainer to redeploy.

Do not test the GitHub callback until n8n has valid HTTPS reachability and Header Auth enabled. The n8n Code node allowlist is fixed to `123Sarang/gitops-ci-cd-portainer` and `main`; update it deliberately if you fork or rename the project.

## Part E — Optional manual cPanel deployment

Only use this if your hosting provider enables SSH and rsync.

1. Independently verify the cPanel SSH host-key fingerprint with the provider.
2. Create a dedicated deploy key; add the public key to the cPanel account and keep the private key only as a GitHub secret.
3. In repository settings, create GitHub Environment `cpanel-production` and add `CPANEL_HOST`, `CPANEL_USER`, `CPANEL_SSH_PRIVATE_KEY`, `CPANEL_KNOWN_HOSTS`, and `CPANEL_TARGET_DIR` as described in [docs/cpanel.md](docs/cpanel.md).
4. Confirm the target directory already exists under `~/public_html` and is writable.
5. In **Actions → Deploy static demo to cPanel (manual)**, run the workflow against `main` and verify the site. It uses strict host-key checking and does not delete remote files.

## Part F — Stop local services

```powershell
docker compose --file infra/tools.compose.yaml down
```

This retains Portainer/n8n data volumes. `down --volumes` deletes their persistent state; avoid it unless you intend to reset them.

## Success checklist

- [ ] CI build and sample HTTP smoke test pass.
- [ ] GHCR package is public and the sample stack is healthy in Portainer.
- [ ] n8n Production webhook is reachable over HTTPS and requires Header Auth.
- [ ] Portainer webhook URL is stored only in n8n's protected credentials/configuration.
- [ ] GitHub secrets are configured without exposing their values.
- [ ] Test callback produces a successful n8n execution and Portainer redeployment.
- [ ] cPanel deploy (if used) is manual and verifies the provider's SSH host key.

The GitHub repository and hosted CI are ready; live Portainer/n8n/cPanel deployments are not claimed until you complete these environment-dependent steps.
