# homelab-stack

A self-hosted infrastructure stack running multiple services on a real cloud
server (Hetzner, Nuremberg), accessible from anywhere in the world.

Built to develop real sysadmin skills including Docker, reverse proxying,
service management, and server hardening.

## Live Services

| Service | URL | Purpose |
|---|---|---|
| Portfolio | https://teodorstoyanov.dev | Personal portfolio site (static, nginx container) |
| Typetest | https://typetest.teodorstoyanov.dev | Minimal typing test (static, nginx container) |
| Tic-Tac-Toe | https://tictactoe.teodorstoyanov.dev | Tic-tac-toe against a minimax AI (Flask container) |
| Homepage | https://home.teodorstoyanov.dev | Dashboard / service homepage |
| Beszel | https://dash.teodorstoyanov.dev | CPU / RAM / disk / Docker container monitoring |
| It-toolkit | https://tools.teodorstoyanov.dev | Useful IT tools |
| Flappy Bird | https://flappy.cspp.ie | CS++ society recruitment game (lives on the society domain) |

The old `*.116.203.149.96.nip.io` addresses for Beszel, Homepage, It-toolkit,
Portfolio and Typetest still work alongside the new ones. `www.teodorstoyanov.dev`
redirects to the root domain.

## Known Issues

- Certbot runs in standalone mode, which needs port 80, and the Nginx container holds it, so automatic renewals will fail. Add pre/post renewal hooks that stop and start Nginx.
- The Beszel agent TOKEN is committed in beszel/docker-compose.yml. Rotate it and move it to an untracked .env file.
- The Nginx server blocks for tictactoe.teodorstoyanov.dev and flappy.cspp.ie live on the server but aren't in `nginx/conf.d/` here yet, so this repo doesn't fully match the box.

## Architecture

Internet reaches the box through the UFW firewall, which only allows ports 80, 443 and 22. Everything that passes through 80/443 hits Nginx, which reverse-proxies by subdomain to the right container: Beszel on port 8090, Homepage on port 3000, it-tools on 8091, Portfolio on 8092, Typetest on 8093 and Tic-Tac-Toe on 5000.

## Stack

- OS: Ubuntu 24.04 LTS (Hetzner Cloud, Nuremberg)
- Docker: all services run in isolated containers
- docker-compose: each service defined and managed separately
- Nginx: reverse proxy routing traffic by hostname (teodorstoyanov.dev subdomains, plus legacy nip.io)
- Certbot: Let's Encrypt certs, issued per-subdomain via standalone mode
- UFW: firewall, default deny incoming, explicit allow list
- Fail2ban: blocks IPs after repeated failed SSH attempts
- Makefile: shortcuts for managing services

## Services In Detail

### Beszel
System and Docker container monitoring: CPU, RAM, disk, network, per-container
stats. Hub and agent run on the same host (agent uses network_mode: host).
Bound to 0.0.0.0:8090 internally — not raw-exposed to the internet, since UFW
blocks external access; only Nginx's container-to-host proxy path reaches it.

### Homepage
Dashboard / service directory. Bound to 0.0.0.0:3000 internally, same exposure
model as Beszel. Config lives in homepage/config/ (gitignored, may contain
internal URLs/tokens).

### Portfolio
Static site (plain HTML/CSS/JS) from github.com/TeodorStS/portfolio, built into an
`nginx:alpine` image straight from the Git URL in `portfolio/docker-compose.yml`.
Published on the Docker bridge only (`172.17.0.1:8092`), so it is reachable from the
Nginx container but not from the internet. To redeploy after a change:

    cd portfolio && docker compose build --no-cache && docker compose up -d

### Typetest
Static typing test from github.com/TeodorStS/typetest, same pattern as Portfolio
(`172.17.0.1:8093`). Best scores are kept in the visitor's browser (localStorage).
To redeploy after a change:

    cd typetest && docker compose build --no-cache && docker compose up -d

`--no-cache` matters for both static sites: Docker caches builds from a Git URL,
so without it the rebuild can quietly serve the old version.

### Tic-Tac-Toe
Flask API plus a JavaScript frontend from github.com/TeodorStS/TIc-Tac-Toe. Unlike
the static sites it isn't defined in this repo: it runs from a clone of its own repo
on the server, using that repo's `docker-compose.yml` (published on `172.17.0.1:5000`).
To redeploy after a change, in that clone:

    git pull && docker compose up -d --build

### Flappy Bird (jumpflip)
The CS++ recruitment game from github.com/TeodorStS/jumpflip: Node, Express and
SQLite. It also runs from its own clone with its own `docker-compose.yml`; the
nip.io address proxies to `172.17.0.1:3005`. Scores live in the named volume
`cspp-flappy-data`, so rebuilds leave them alone (never `docker compose down -v`).
The `/dev` password is edited into `docker-compose.yml` on the server only, so
set it aside while pulling:

    docker compose exec flappy npm run backup
    git stash && git pull && git stash pop
    docker compose up -d --build

Full instructions are in the jumpflip repo's DEPLOYING.md.

### Finding a service's folder
If you're not sure where a container was started from:

    docker inspect <container> --format '{{ index .Config.Labels "com.docker.compose.project.working_dir" }}'

## Security Incident: Secrets Committed to Git History

Early in this repo's life, Vaultwarden's data directory (its encrypted SQLite
database and RSA private key) was accidentally committed to this **public**
repository, because `.gitignore` only excluded Gitea's and Pingvin's data
folders — Vaultwarden's was missed.

What was exposed: `vaultwarden/data/db.sqlite3` (encrypted vault contents) and
`vaultwarden/data/rsa_key.pem` (the instance's private key), across multiple
historical commits, in a public repo.

What was done about it:
1. Stopped tracking the files going forward (`git rm -r --cached vaultwarden/data`, added to `.gitignore`)
2. Rewrote git history entirely to remove the files from every past commit, using `git-filter-repo --path vaultwarden/data --invert-paths --force`
3. Force-pushed the rewritten history to GitHub, replacing the exposed history
4. Treated every credential stored in that vault as potentially compromised and rotated them, since a history rewrite cannot undo the fact the data was public for some period

Vaultwarden has since been removed from the server entirely: I wasn't using it, and a
password manager on a public IP is a high-value target for no benefit.

Lesson: `.gitignore` needs to be set up **before** the first commit of any
service with real credentials, not patched in after the fact. A safer pattern
going forward is a repo-wide rule excluding all `*/data/` directories by
default, rather than an allow-list of specific folders.

## Sensitive Data Handling

The following are gitignored and must never be committed:
- every `*/data/` directory (blanket rule)
- `beszel/data/`
- `homepage/config/`
- `.env` files

## Running Locally

Prerequisites: Docker and docker-compose.

Clone the repo, then bring up whichever service you need:

    git clone https://github.com/TeodorStS/homelab-stack.git
    cd homelab-stack
    cd beszel && docker compose up -d && cd ..
    cd homepage && docker compose up -d && cd ..

## Server Setup Notes

Pattern used to get a new subdomain live for any service in this stack:

1. Add an Nginx server block in nginx/conf.d/NAME.conf: an HTTP-to-HTTPS
   redirect, plus an SSL server block proxying to 172.17.0.1:PORT.
2. Get a cert. This requires briefly stopping Nginx, since certbot's
   standalone mode needs port 80 free to complete the challenge:

       docker stop nginx
       sudo certbot certonly --standalone -d NAME.116.203.149.96.nip.io
       docker start nginx

3. Reload Nginx to pick up the new config and cert:

       docker exec nginx nginx -t
       docker exec nginx nginx -s reload

Important gotcha learned the hard way: any service Nginx needs to reach must
bind to 0.0.0.0:PORT, not 127.0.0.1:PORT. Nginx runs in its own container, so
a port bound only to the host's loopback interface is unreachable from
another container — even via the Docker bridge gateway (172.17.0.1). This
cost real debugging time on the Beszel setup (it looked like a DNS or cert
problem, but curl from inside the Nginx container to the bridge IP timed out
silently). The fix is to bind to 0.0.0.0 and rely on UFW to block external
access to that port instead.

## Roadmap

### Completed
- Deployed on real cloud server (Hetzner)
- Nginx reverse proxy with subdomain routing (nip.io + Let's Encrypt)
- UFW firewall hardening
- Fail2ban brute force protection
- Cleaned up dead/unused services: Grafana, Prometheus, cAdvisor, Pingvin, Homer, Memos, Portainer, Uptime Kuma and Gitea all removed
- Beszel set up for system and Docker monitoring
- Portfolio and Typetest hosted as containers behind Nginx with Let's Encrypt certs
- Real domain (teodorstoyanov.dev) registered; Portfolio, Typetest, Homepage, Beszel, It-toolkit and Tic-Tac-Toe moved onto it
- Tic-Tac-Toe relaunched as a working Flask container; retired its old Fly.io deployment
- Homepage set up as the dashboard
- Purged accidentally-committed Vaultwarden data and keys from git history, and rotated affected credentials
- Removed Vaultwarden (unused) to reduce the attack surface

### Next Steps
- Add the tictactoe.teodorstoyanov.dev and flappy.cspp.ie Nginx configs to this repo
- Decide on a Gitea replacement or rework
- Decide on a Memos replacement
- Decide on an Uptime Kuma replacement
- Decide on a Portainer replacement
- Retire the old nip.io addresses
- Fix certificate auto-renewal (standalone mode vs the Nginx container on port 80)

## What I Learned

- How Docker containers and images work
- How docker-compose manages multi-service stacks
- What a reverse proxy is and why Nginx is used in production
- How port mapping and Docker networking works, specifically why a service bound to 127.0.0.1 is invisible to other containers even on the same host
- UFW firewall rules and fail2ban configuration
- How SSL certificates work with Let's Encrypt and nip.io
- Why database files and private keys should never be committed to git, and how to purge them from history with git-filter-repo when they are
- Diagnosing failing Docker healthchecks caused by a missing binary in the image, rather than assuming the app itself is broken
