# Optional cPanel Static-Site Deployment

The included workflow deploys only the static demo under `app/site/`. It does not run Docker on cPanel and does not change hosting settings. The host must provide SSH access, rsync (normally available with SSH), and a document-root directory writable by the cPanel account.

## Prepare cPanel access

1. Enable SSH access in the hosting control panel or ask the provider to enable it.
2. Create a dedicated SSH key pair for GitHub Actions. Add only its public key to the cPanel account's authorized keys and authorize it. Keep the private key for GitHub Secrets only.
3. Verify the server SSH host key fingerprint using provider documentation/support or another trusted channel. Add the verified host line (for example, `host.example.com ssh-ed25519 AAAA...`) as the `CPANEL_KNOWN_HOSTS` GitHub Environment secret. Do not trust an unverified `ssh-keyscan` result.
4. Confirm the target directory exists, is writable, and is suitable for the site, for example `~/public_html/portfolio-demo`. The workflow will not create the directory or delete remote files.

## GitHub configuration

Create a GitHub Environment named `cpanel-production`. Add these Environment secrets:

| Secret | Value |
| --- | --- |
| `CPANEL_HOST` | SSH hostname only (no scheme, port, or path). |
| `CPANEL_USER` | cPanel SSH username. |
| `CPANEL_SSH_PRIVATE_KEY` | Dedicated private SSH key, including key delimiters. |
| `CPANEL_KNOWN_HOSTS` | Independently verified SSH host-key line(s). |
| `CPANEL_TARGET_DIR` | Existing path under `~/public_html`, such as `~/public_html/portfolio-demo`. |

Use a deploy key limited to this account. Never place secrets in repository files or workflow inputs.

## Run

On GitHub, open **Actions → Deploy static demo to cPanel (manual) → Run workflow**, select `main`, and start it. The workflow uses strict SSH host-key checking and rsyncs without `--delete`. Verify the website in a browser after the action completes.

If the provider disables SSH/rsync or permits only Git deployment, this workflow will not work unchanged. Ask the provider for the supported deployment mechanism before adapting it.
