# Security Policy

## Reporting a concern

Please do not publish secrets, private data, or sensitive exploit details in a public issue. Contact the repository owner privately through GitHub's security reporting feature if available. Otherwise, open a minimal issue without secret or exploit details and coordinate before publishing more.

## Deployment safety

This project is a learning template. The n8n endpoint must use Header Auth before activation. Portainer's generated stack webhook URL is a secret. Do not expose Portainer or Docker's socket publicly. Use verified SSH host keys and a dedicated cPanel deployment key.
