# How 1cmd.ai is served

The site is this repository's `index.html`, served by nginx on the same EC2
host that runs the 1cmd hub. The files in this folder are copies of the live
configuration, kept here so it is versioned. They are not read from here:
nginx reads `/etc/nginx/`.

| Live file | Copy here | What it does |
|---|---|---|
| `/etc/nginx/nginx.conf` | `nginx.conf` | HTTPS for `1cmd.ai`, `www` and HTTP redirect to `https://1cmd.ai`, the page, `/hub.sh` and `/setup.sh` redirects to the installers on GitHub |
| `/etc/nginx/1cmd-hub.locations` | `1cmd-hub.locations` | Passes `/j/`, `/agent.py`, `/update.sh`, `/api/`, `/api/tunnel/` and `/dash` to the hub on 127.0.0.1:8787 |

Only `index.html` is ever served (`try_files /index.html =404`): the site root is
this git checkout, and nothing else in it (`.git`, this folder) is public.

## Publishing the page

Merge to `main`, then on the host:

```bash
cd ~/1cmd-frontend && git pull --ff-only origin main
```

No restart is needed.

## Changing the nginx configuration

Edit the live file, then check and reload, then copy it back here and commit:

```bash
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak-$(date +%Y%m%d)
sudo nginx -t && sudo systemctl reload nginx
```

## Certificates

Let's Encrypt via certbot's nginx plugin, one certificate each for `1cmd.ai`
and `www.1cmd.ai` under `/etc/letsencrypt/live/`. They renew on their own
(`certbot-renew.timer`); `sudo certbot renew --dry-run` checks that renewal
works. An ACM certificate also exists for the domain but cannot be used on a
plain EC2 instance.
