# Simple Website — Docker + Jenkins + Nginx + EC2

Static portfolio site served by Nginx in a Docker container, deployed to AWS EC2 through a Jenkins pipeline, and exposed on a free DuckDNS subdomain with Let's Encrypt SSL.

## Architecture

```
Developer machine  ──git push──▶  GitHub  ──webhook──▶  Jenkins (on EC2)
                                                              │
                                                              ▼
                                                  docker build & run
                                                              │
                                                              ▼
                                          host nginx (443/SSL) ──▶ container :80
                                                              │
                                                              ▼
                                                  https://<sub>.duckdns.org
```

## Local Test

```bash
docker build -t simple-website .
docker run -d --name simple-website -p 8080:80 simple-website
# open http://localhost:8080
```

## Files

- `index.html`, `styles.css` — the site
- `Dockerfile` — nginx:alpine base, copies site + config
- `nginx-site.conf` — container nginx config
- `Jenkinsfile` — checkout → build → deploy → smoke test
