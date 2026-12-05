# GlobalEaz Sellers website

Static one-page site: `index.html` + `img/` folder. No build step.

## Publish on GitHub Pages
1. Create a free GitHub account and a new **public** repository (e.g. `globaleaz-website`).
2. Click **Add file > Upload files**, drag in `index.html`, `README.md` and the whole `img` folder, then **Commit changes**.
3. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After 1-2 minutes the site is live at `https://YOUR-USERNAME.github.io/globaleaz-website/`.

## Connect a custom domain (e.g. globaleazsellers.com)
1. In **Settings > Pages > Custom domain**, type your domain (e.g. `www.globaleazsellers.com`) and **Save**.
2. At your domain provider's DNS settings add:
   - 4 **A** records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - 1 **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
   - Remove any old A / parking records for `@` and `www`.
3. Wait for DNS (minutes to 24h). When the domain check turns green, tick **Enforce HTTPS**.

## Editing later
Edit `index.html` on GitHub (pencil icon) and commit; the site updates in about a minute.
