# Brigade Airsoft Games — Scenario Hub

The site is served at **airsoft.munkys.dev**. With no current game, the main page opens the archive.

## Structure
```
/                      -> archive redirect              -> index.html
/archive/              -> archive index (list of games)  -> archive/index.html
/archive/<game>/       -> an archived game               -> archive/<game>/index.html
```

Archived games:
- **Penetrating Enemy Lines** (Korea border, 19.12.2026) — `archive/penetrating-enemy-lines/`; its 12 mission pages remain at their original root URLs, linked from the game page.
- **Getting High on Your Own Supply** (Colombia 1984) — `archive/getting-high-on-your-own-supply/`

## Features
- **Static HTML/CSS/JS** — no build step or dependencies.
- **HE/EN/RU language selector** — switches content and RTL/LTR direction.
- **Faction theme** — North Korea red vs. USA blue over a dark tactical base (CSS custom properties, easy to re-skin).
- **Print-friendly** — dedicated `@media print` styles for paper briefs.
- **Archive hub** — a card-based archive of past games.

## Add the next game later
1. Replace the root redirect with the new game's `index.html` and assets, including a link to `archive/`.
2. After that game, move its page and assets into `archive/<game-slug>/` and add a card in `archive/index.html`.
3. Preserve existing mission URLs when archiving and link all mission pages from the archived game page.
4. Restore the root archive redirect if there is no new current game, then commit, push, and deploy (below).

## Local preview
Open `index.html` in a browser. For correct relative `/archive/` links, serve the folder:
```powershell
python -m http.server 8080
# then visit http://localhost:8080/
```

## Deploy to airsoft.munkys.dev (Lightsail + Nginx)
```bash
# one-time: clone into the web root
sudo rm -rf /var/www/airsoft && sudo git clone https://github.com/BarakHoo/airsoft-scenario-korea.git /var/www/airsoft

# on each update
cd /var/www/airsoft && sudo git pull
```
Use the provided `nginx/airsoft.conf` as `/etc/nginx/sites-available/airsoft`, then:
```bash
sudo ln -sf /etc/nginx/sites-available/airsoft /etc/nginx/sites-enabled/airsoft
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d airsoft.munkys.dev   # HTTPS
```

> You can also host on **GitHub Pages** (Settings → Pages → `main` / root):
> https://barakhoo.github.io/airsoft-scenario-korea/
