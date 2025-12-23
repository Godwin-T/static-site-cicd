# Public Web Server Deployment

Production-ready static landing page served by NGINX over HTTP and deployed from GitHub Actions to a cloud VM. The repository includes the site content and automation to ship updates safely to a live endpoint.

## Overview
- Stack: HTML/CSS static site, NGINX on a Linux VM, GitHub Actions for CI/CD, SSH-based delivery via Appleboy action.
- Flow: Commit to main -> GitHub Actions packages the site -> SSH deploy to the VM -> NGINX serves traffic on port 80.
- Target: Public-facing landing page that introduces the DevOps capabilities behind the service.

## Preview
![Landing page preview](assets/home.png)

## Demo
[Watch the deployment run and live page](assets/demo.mp4)

## Repository Layout
- `index.html` — Static landing page content.
- `.github/workflows/deploy.yml` — CI/CD pipeline (expects SSH deploy to the VM).
- `assets/` — Optional folder to hold screenshots of the deployed site for documentation.

## Prerequisites
- Cloud VM with NGINX installed and reachable on port 80.
- SSH access for a deploy user with permissions to write the site directory and reload NGINX.
- DNS or public IP mapped to the VM.
- GitHub Secrets configured: `GCP_HOST`, `GCP_USERNAME`, `GCP_SSH_KEY`, plus any environment-specific values (e.g., `DEPLOY_PATH`, `SERVICE_NAME`).

## Setup
1) Clone the repository and update `index.html` with the desired content/branding.
2) Configure NGINX to serve the site directory. Example server block:
```
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```
3) Ensure firewall rules allow HTTP (port 80).

## CI/CD Pipeline
- Trigger: Push to `main`.
- Steps: Validate -> package static files -> deploy over SSH using Appleboy -> reload NGINX. The current workflow installs NGINX if needed, uploads `index.html` to `/var/www/html`, and reloads the default site (`server_name _;`), so it serves on the server IP by default with no domain binding or TLS.
- Secrets: `GCP_HOST`, `GCP_USERNAME`, `GCP_SSH_KEY`, plus optional `DEPLOY_PATH` for the remote path.

## Deployments
- Automated: Push to `main`, monitor the GitHub Actions run, and verify the site via browser or `curl -I http://<host>`.
- Domain/TLS: Add an NGINX server block for your domain and obtain certificates (e.g., Certbot) if HTTPS is required; the current workflow leaves that out.
- Docs: Include deployed-site screenshots in `assets/` (e.g., `assets/home.png`) and reference them in this README for visual verification.
- Manual (fallback): `scp index.html <user>@<host>:/var/www/html/` then `sudo nginx -t && sudo systemctl reload nginx`.

## Operations
- Reload NGINX after changes: `sudo nginx -t && sudo systemctl reload nginx`.
- Logs: `sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log`.
- Rollback: Revert to the previous commit and redeploy; or restore the prior artifact on the VM.

## Troubleshooting
- SSH/auth failures: Verify `GCP_SSH_KEY`, user, and firewall rules.
- NGINX errors: Run `nginx -t` and check error logs.
- Port blocked: Confirm security groups/firewall permit inbound 80.

## Maintainer
- Experienced DevOps engineer responsible for CI/CD, NGINX hardening, and cloud operations.
