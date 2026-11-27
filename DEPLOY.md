# Deploy to GitHub Pages

1. Create a free account at https://github.com and click **New repository**.
   Name it `portfolio` (or `yourusername.github.io` for a shorter URL). Set it to **Public**.
2. Click **uploading an existing file**. Drag in `index.html`, `style.css`, `script.js` and the whole `assets` folder. Click **Commit changes**.
   (Or with Git:)
   ```
   git init
   git add .
   git commit -m "My portfolio"
   git branch -M main
   git remote add origin https://github.com/USERNAME/portfolio.git
   git push -u origin main
   ```
3. Go to **Settings → Pages**. Under *Source*, pick **Deploy from a branch → main → / (root)** and click **Save**.
4. Wait 1–2 minutes. Your site goes live at `https://USERNAME.github.io/portfolio/`.

To add LinkedIn later, open `index.html`, find the LinkedIn link, put your URL in `href="#"` and remove `class="disabled"`.
