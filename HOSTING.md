# Hosting the wine gift project for free

Two parts, and only the first is needed for a reviewer:

1. **The demo page** (`site/`): screenshots, how it works, test results, and downloadable workflow files. Free on GitHub Pages, always online, no server.
2. **Optional: your local n8n with a public link**, so someone can open the real editor. Free with a tunnel, but it works only while your computer, Docker and the tunnel are running.

## 1. Demo page on GitHub Pages

`site/` holds everything the page needs: `index.html` plus the two workflow files. Your email, phone number and Telegram chat id are replaced with placeholders there. Upload only the `site/` files, not the whole project: the workflow files in `workflows/` contain your real contact details.

1. Sign in at https://github.com (create a free account if you don't have one).
2. Click **+** (top right) > **New repository**. Name it, for example, `wine-gifts-demo`. Choose **Public** (Pages on a free account works only for public repositories). Click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in the three files from `site/`: `index.html`, `wine_gifts_main.json`, `wine_gifts_error_alerts.json`. Click **Commit changes**.
4. Open **Settings** > **Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**. Click **Save**.
5. After a minute or two the page is at `https://<your-username>.github.io/wine-gifts-demo/`. The same Settings > Pages screen shows the link when it's live.

Free-plan limits that matter here: the published site can be up to 1 GB (this one is under 4 MB), with a soft limit of 100 GB of traffic a month.

## 2. Optional: a public link to your local n8n

Anyone with the link reaches your n8n login page, so set a strong password before you share it.

**Before you start:** install Docker Desktop and `cloudflared` (Cloudflare's free tunnel program) on your computer.

1. In the project folder: copy `.env.example` to `.env` and set `N8N_ENCRYPTION_KEY` to a long random string.
2. Start the tunnel in a terminal and leave it open:
   ```bash
   cloudflared tunnel --url http://localhost:5678
   ```
   It prints an address like `https://something-random.trycloudflare.com`. No Cloudflare account is needed.
3. Put that address in `.env` so the approval-form link in emails uses it:
   ```
   WEBHOOK_URL=https://something-random.trycloudflare.com/
   ```
4. Start n8n and the mock store:
   ```bash
   docker compose up -d
   ```
5. Open the tunnel address. Create the owner account with a strong, unique password (16+ characters, not reused anywhere). This account exists only on your computer.
6. Import the workflows and add credentials as in the README ("Run it").
7. To let a reviewer in, invite them from **Settings > Users** as a member, not an owner. Remove or don't add real messaging tokens you don't want them to use.
8. When you're done: stop the tunnel with **Ctrl+C**, then run `docker compose down`.

Limits of the free quick tunnel: the address changes every time you start it (so repeat step 3 and restart n8n), there's no uptime guarantee, and Cloudflare describes it as for testing and development.

**Alternative with a fixed address:** ngrok's free plan gives one permanent `*.ngrok-free.app` address (free account, no card), but browsers see an ngrok warning page before your site, and it allows 1 GB of traffic and 20,000 requests a month. Run `ngrok http 5678`, put the address in `WEBHOOK_URL`, and restart n8n.
