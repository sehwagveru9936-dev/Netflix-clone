# Fix Vercel deployment (Failed to resolve src/main.jsx)

This error means **the `src` folder is missing** from your GitHub repo when Vercel clones it.

## Fix: Push the full project to GitHub

Run these commands **in your project folder** (where `package.json` and `src` are):

```bash
# 1. See what’s tracked
git status

# 2. Add the whole project (including src) if needed
git add .
git status

# 3. Commit and push
git commit -m "Add full project including src folder"
git push origin main
```

## Check that `src` is on GitHub

1. Open: `https://github.com/sehwagveru9936-dev/Netflix-clone`
2. Confirm you see:
   - `src` folder
   - `src/main.jsx`
   - `src/App.jsx`
   - and the rest of the app files

If `src` is missing, run the commands above from your **local Netflix project folder** (the one that contains `src`), then redeploy on Vercel.

## If you use a different root folder

If your repo has the app inside a subfolder (e.g. `netflix-app/` with `index.html` and `src` inside it):

1. In Vercel: Project **Settings** → **General** → **Root Directory**
2. Set it to that folder (e.g. `netflix-app`)
3. Save and redeploy
