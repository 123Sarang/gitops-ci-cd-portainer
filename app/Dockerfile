FROM nginx:alpine

LABEL org.opencontainers.image.source="https://github.com/123Sarang/gitops-ci-cd-portainer"
LABEL org.opencontainers.image.description="Static portfolio demo for a Portainer and n8n GitOps CI/CD example"
LABEL org.opencontainers.image.licenses="MIT"

COPY app/site/ /usr/share/nginx/html/

EXPOSE 80
