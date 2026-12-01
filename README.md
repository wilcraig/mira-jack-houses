# House Plan Gallery

A static, self-contained site: `index.html` plus the `img/` folder. No build step, no server code. Open `index.html` locally or host the folder anywhere that serves static files.

## Option A: GitHub Pages (free)

1. Create a new repository on github.com (this one is `wilcraig/mira-jack-houses`). On a free personal account, Pages needs the repository to be **public**.
2. Upload everything in this folder (`index.html`, `img/`, `.nojekyll`, this README) to the repository root, either with "Add file > Upload files" or with git:
   ```
   git init && git add . && git commit -m "House plan gallery"
   git branch -M main
   git remote add origin https://github.com/wilcraig/mira-jack-houses.git
   git push -u origin main
   ```
3. In the repository go to **Settings > Pages**, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://wilcraig.github.io/mira-jack-houses/`.

## Option B: Netlify Drop (free, no git, can stay unlisted)

1. Go to https://app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page. You get a URL like `https://random-name.netlify.app` right away.
3. Rename the site under Site configuration if you want a nicer URL. Netlify's paid tier adds password protection; the free tier is public but unlisted.

## Option C: Cloudflare Pages (free)

Workers & Pages > Create > Pages > "Upload assets", then drag this folder in.

## Notes

- The page includes `<meta name="robots" content="noindex">` so search engines skip it. Anyone with the link can still open it.
- The renderings and floor plans are the plan sellers' copyrighted images, used here for the family's private comparison. Keep the link among family rather than promoting it publicly. Each plan links to its official page.
- Filter choices are remembered per browser (localStorage); clearing site data resets them.
