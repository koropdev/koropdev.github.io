# Korop Development — website

Static website for **Korop Development** studio. Hosts a landing page about the
studio and a Privacy Policy required by Google Play for the **Push up Scroll
down** Android app.

## Files

- `index.html` — landing page (About / Apps / Contact)
- `privacy.html` — Privacy Policy (English, GDPR-aware)
- `style.css` — shared styles, mobile-first, dark mode aware
- `README.md` — this file

No build step. No frameworks. Open `index.html` in a browser to preview locally.

---

## Deploy to GitHub Pages (free, ~10 minutes)

The end goal: a public URL like `https://koropdev.github.io/` that you can paste
into Google Search Console and Google Play Console.

### 1. Create a GitHub account (skip if you already have one)

Go to <https://github.com/signup> and register. Use the same email as in the
Privacy Policy if possible: `korop.development@gmail.com`. Pick a username — I
suggest `koropdev` (clean, matches the studio).

### 2. Install Git on your machine (skip if already installed)

Windows: download from <https://git-scm.com/download/win> and run the installer
with defaults.

Verify it works — open PowerShell and run:

```powershell
git --version
```

### 3. Create the repository for the site

There are two equivalent ways. The **easiest** uses a special "user site" repo
that GitHub serves at `https://<username>.github.io/` automatically.

1. On GitHub, click **New repository**.
2. **Repository name:** `<your-username>.github.io` — exactly that, replacing
   `<your-username>` with the username you chose (e.g. `koropdev.github.io`).
3. Visibility: **Public** (Pages requires this on free accounts).
4. Do **not** initialize with a README — we already have files locally.
5. Click **Create repository**.

### 4. Push the website files

In PowerShell, navigate to this folder and push:

```powershell
cd C:\Users\karae\AndroidStudioProjects\MyApplication2\website
git init
git add .
git commit -m "Initial site: landing + privacy policy"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```

When Git asks for credentials the first time, log in via the browser window it
opens (GitHub no longer accepts plain passwords — it uses OAuth or a personal
access token).

### 5. Wait ~1 minute, then verify

Open `https://<your-username>.github.io/` in a browser. The landing page should
appear.

Privacy Policy URL will be:

```
https://<your-username>.github.io/privacy.html
```

This is the URL you'll paste into Google Play Console under **App content
&rarr; Privacy Policy**.

### 6. (Optional) Custom domain

If you later buy a domain like `koropdevelopment.com`, in the repo go to
**Settings &rarr; Pages &rarr; Custom domain**, paste it, and add a `CNAME`
file with that hostname. Configure DNS with your registrar (4 A records to
GitHub's IPs plus optional CNAME for `www`). Once that's working you can use
the "Domain" verification option in Google Search Console.

---

## Verification in Google Search Console

You don't strictly need Search Console for Google Play — it's only needed if
you want SEO data about the site. If you do want it:

1. Go to <https://search.google.com/search-console>.
2. Choose **URL prefix** (not Domain — Domain requires DNS, which GitHub Pages
   `*.github.io` doesn't expose).
3. Enter `https://<your-username>.github.io/`.
4. Choose the **HTML file** verification method — download the verification
   file Google gives you.
5. Drop it in this `website/` folder, commit, push.
6. Click **Verify**.

---

## Updating the site later

```powershell
cd C:\Users\karae\AndroidStudioProjects\MyApplication2\website
# edit files...
git add .
git commit -m "Describe what changed"
git push
```

Changes go live within ~1 minute.

---

## Checklist for the Google Play listing

- [ ] Site is reachable at a public HTTPS URL.
- [ ] Privacy Policy page loads without errors at `…/privacy.html`.
- [ ] Privacy Policy URL pasted into **Play Console &rarr; App content &rarr;
      Privacy Policy**.
- [ ] **Data safety** form in Play Console matches what the Privacy Policy
      declares (AdMob, Firebase Analytics, Crashlytics, Play Billing).
- [ ] Developer contact email in Play Console matches the one on the site
      (`korop.development@gmail.com`).
