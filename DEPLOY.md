# Deploy to GitHub Pages (5 minutes)

## Step 1: Create a GitHub repo

1. Go to [github.com/new](https://github.com/new)
2. Name it `shared-expenses` (or whatever you like)
3. Choose **Public** (so GitHub Pages works) or **Private** (still works with Pages if you're on a paid plan; free accounts need Public for Pages)
4. Click **Create repository**

## Step 2: Upload the files

### Option A: Via GitHub web interface (easiest)

1. On your new repo page, click **Add file → Upload files**
2. Drag and drop these three files into the box:
   - `expense-tracker.html`
   - `sw.js`
   - `manifest.json`
3. Scroll down and click **Commit changes**

### Option B: Via Git (if you know it)

```bash
git clone https://github.com/YOUR-USERNAME/shared-expenses.git
cd shared-expenses
# Copy the three files into this folder
git add .
git commit -m "Initial commit: expense tracker app"
git push origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** (top right)
3. Scroll to **Pages** (left sidebar)
4. Under "Source", select **Deploy from a branch**
5. Branch: choose `main` (or `master` if that's your default)
6. Folder: choose `/ (root)`
7. Click **Save**

GitHub will give you a URL like: `https://your-username.github.io/shared-expenses`

(Takes ~1 minute to deploy. Refresh if it's not live yet.)

## Step 4: Install on your phones

### iOS (Safari)
1. Open the URL in Safari on your iPhone
2. Tap the **Share** button (square with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add** in the top right
5. The app appears on your home screen and works like a native app

### Android (Chrome)
1. Open the URL in Chrome on your Android phone
2. Tap the **menu** (three dots, top right)
3. Tap **Install app** (or "Add to Home Screen")
4. Confirm the installation
5. The app appears on your home screen

## Step 5: Both of you do the same

Send Greg the URL. He follows the same steps to install on his phone.

---

## That's it!

Your app is now live and installable. Both of you can start logging expenses right away. Data is stored locally on each phone, so you're the only ones who see it.

### Next time you update the code:
Just upload the new files to the repo (replacing the old ones) and GitHub will auto-deploy. The app updates when you refresh or reinstall.

---

## Troubleshooting

**"Page not found"**
- Wait 1-2 minutes for GitHub Pages to deploy
- Check that you enabled Pages (Settings → Pages)
- Try opening the URL in a private/incognito window to clear cache

**"App won't install on phone"**
- Make sure you're using HTTPS (GitHub Pages gives you this automatically)
- On iOS, the URL must be HTTPS (Safari won't offer "Add to Home Screen" over HTTP)
- Try opening in a fresh private window first

**Data not showing up**
- Make sure you're using the same app on the same phone (data is stored per-browser)
- If you clear Safari/Chrome data, you lose the history

**Want to update the app?**
- Edit the HTML file, upload it to your repo, and push
- The change goes live in ~1 minute
- Refresh the app on your phone to see the update
