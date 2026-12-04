# 🚀 How to Put This Live on Your GitHub Profile

GitHub automatically displays the `README.md` of a special repository named identically to your GitHub username (`natiBirhauz/natiBirhauz`) right at the top of `https://github.com/natiBirhauz`.

## 3-Step Setup

### 1. Create your special profile repo on GitHub
1. Go to [github.com/new](https://github.com/new)
2. Set **Repository name** to **`natiBirhauz`** (GitHub will show a little ✨ *"You found a secret!"* banner)
3. Keep it **Public** and leave *"Initialize with README"* unchecked
4. Click **Create repository**

### 2. Push the `github-profile` folder to it
Open a terminal in `c:\Users\nati4\Desktop\projects\PORTFOLIO\github-profile` and run:

```powershell
git init
git add .
git commit -m "Launch custom animated developer portfolio GitHub profile"
git branch -M main
git remote add origin https://github.com/natiBirhauz/natiBirhauz-.git
git push -u origin main
```

Refresh **https://github.com/natiBirhauz** — your animated hero banner, custom low-poly portrait, animated coding terminal, colorful portfolio sections, project cards, and live stats will all light up immediately!

### 3. (Optional) Turn on the Emerald Contribution Snake 🐍
1. Go to your `natiBirhauz/natiBirhauz` repo → **Settings → Actions → General → Workflow permissions** → select **Read and write permissions** and click **Save**.
2. Go to the **Actions** tab → click **Generate Contribution Snake** → **Run workflow**.
3. Once it finishes (creates the `output` branch), open `README.md` and uncomment the `<picture>` block near the bottom of Section 04!
