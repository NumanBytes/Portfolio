# Deploying the portfolio on its own EC2 server

The portfolio is a static site, so production is one small container: **Caddy** serving the
built HTML/CSS/JS and handling HTTPS (free Let's Encrypt certificates, renewed
automatically). It runs on its own EC2 instance, separate from Shortlist.

```
visitor ──HTTPS──► numan-portfolio.duckdns.org ──► Elastic IP ──► EC2 (security group: 22, 80, 443)
                                                                   └─ Docker: portfolio container (Caddy + site)
```

## 1. Launch the server (AWS console)

Region **Asia Pacific (Mumbai) `ap-south-1`** (top-right). **EC2 → Instances → Launch instances**:

| Field | Value |
|---|---|
| Name | `portfolio` |
| AMI | **Ubuntu Server 24.04 LTS**, architecture **64-bit (Arm)** |
| Instance type | **t4g.micro** (2 vCPU, 1 GB) |
| Key pair | `laptop` (the key Shortlist already uses) |
| Network settings → Edit | **Create security group** `portfolio-web` with the rules below |
| Storage | **20 GiB gp3** |

| Type | Port | Source |
|---|---|---|
| SSH | 22 | **My IP** |
| HTTP | 80 | Anywhere (0.0.0.0/0) |
| HTTPS | 443 | Anywhere (0.0.0.0/0) |
| Custom UDP | 443 | Anywhere (0.0.0.0/0), for HTTP/3 (optional) |

**Fixed address:** **EC2 → Elastic IPs → Allocate Elastic IP address → Allocate**, then
**Actions → Associate Elastic IP address** → instance `portfolio`. That address is
**YOUR_SERVER_IP**. (An Elastic IP left unattached is billed, so release it if you delete
the server.)

## 2. Point the domain at it

On <https://www.duckdns.org>, set `numan-portfolio`'s IP to **YOUR_SERVER_IP** → **update ip**.
Check from your laptop: `nslookup numan-portfolio.duckdns.org` must print that IP.

## 3. Prepare the server

```bash
ssh ubuntu@YOUR_SERVER_IP

sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"

# 2 GB of swap: building the site needs more memory than 1 GB.
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

exit   # log out and back in so the docker group applies
```

## 4. Deploy

```bash
ssh ubuntu@YOUR_SERVER_IP

git clone https://github.com/NumanBytes/Portfolio.git ~/portfolio
cd ~/portfolio/deploy
cp .env.example .env            # PORTFOLIO_ADDRESS=numan-portfolio.duckdns.org
docker compose --env-file .env up -d --build
```

The first build takes a few minutes. Caddy then fetches the certificate within a minute.
Check:

```bash
docker ps --format '{{.Names}}\t{{.Status}}'          # portfolio-portfolio-1  Up …
curl -sI https://numan-portfolio.duckdns.org | head -1  # HTTP/2 200
```

## Updating the site

Push to `master`, then on the server:

```bash
~/portfolio/deploy/deploy.sh
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ssh` hangs | Your home IP changed: edit the security group's SSH rule → **My IP** |
| `permission denied` running `docker` | Log out and back in after step 3 |
| Certificate error / site unreachable | DuckDNS points elsewhere (`nslookup`), or ports 80/443 aren't open in the security group. `docker compose logs` in `~/portfolio/deploy` shows why Let's Encrypt refused |
| Build killed / out of memory | Swap is off: `swapon --show`; redo the swap lines in step 3 |

## Custom domain later

Point the domain's `A` record at YOUR_SERVER_IP, change `PORTFOLIO_ADDRESS` in
`~/portfolio/deploy/.env`, and run `deploy.sh`. The site rebuilds so its canonical URL and
share image use the new name.
