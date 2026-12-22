# CV / Portfolio Summary

## Project description

**GitOps CI/CD with Portainer and n8n** is a GitHub Actions-driven delivery template for a small containerized static site. It tests and publishes an image to GHCR, sends an authenticated deployment event to n8n, and triggers a Portainer GitOps stack update. An independent manual-only workflow demonstrates an SSH/rsync release to cPanel.

## Resume bullet (use after you complete the deployment)

> Built a GitOps CI/CD demo with GitHub Actions, GHCR, n8n and Portainer: automated container build/HTTP smoke tests, authenticated post-publish deployment events, and stack reconciliation; added a manually approved SSH/rsync workflow for cPanel with strict host-key verification.

## What the repository currently demonstrates

- GitHub Actions container build and smoke test on pull requests and `main` pushes.
- GHCR image publication restricted to successful `main` pushes, with commit-SHA and rolling tags.
- Optional n8n notification guarded by secrets; n8n validates repository, branch, image namespace and commit format.
- Portainer GitOps Compose stack definition with image re-pull, force redeployment, health checks and resource limits documented for setup.
- Manual-only cPanel static file workflow using dedicated SSH secrets, verified known-hosts, and no remote `--delete`.
- Local Compose configuration for Portainer/n8n with loopback-only UIs and bounded container resources.

## Measure before making performance claims

Record the host OS/resources, workflow run duration, image size, smoke-test result, deployment duration, health-check outcome, memory usage, and cPanel transfer size. State whether Portainer/n8n were locally tested or deployed on remote infrastructure. Do not claim time saved, production readiness, uptime, or successful deployments until measured.
