# Fix Vercel deployment

## You must push the **entire** project to GitHub

Vercel clones your repo and runs `npm run build`. If any folder or file is missing, the build fails.

### 1. Use the correct folder

Open a terminal in the folder that contains **all** of these:

- `index.html`
- `package.json`
- `vite.config.js`
- **`src`** folder (with `main.jsx`, `App.jsx`, etc.)
- **`public`** folder (if you have one)

That folder is your **project root**. All commands below must run from there.

### 2. Add everything and push

```bash
git add .
git status
```

In `git status` you should see **`src/`** and files like **`src/main.jsx`**, **`src/App.jsx`**.  
If you don’t see `src`, you are in the wrong folder.

Then:

```bash
git commit -m "Add full project for Vercel"
git push origin main
```

### 3. Check on GitHub

Open: **https://github.com/sehwagveru9936-dev/Netflix-clone**

At the **root** of the repo you must see:

- `index.html`
- `package.json`
- **`src`** (folder)
- `vite.config.js`
- etc.

Click into **`src`** and confirm **`main.jsx`** and **`App.jsx`** are there.

### 4. Redeploy on Vercel

After pushing, Vercel will redeploy automatically, or trigger a new deployment from the Vercel dashboard.

---

## If the app is in a subfolder

If your repo looks like:

```
Netflix-clone/
  some-folder/
    index.html
    src/
    package.json
```

then in Vercel: **Settings** → **General** → **Root Directory** → set to `some-folder` → Save and redeploy.
