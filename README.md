# Rola's Burda

Turn any photo into a cross-stitch pattern using real **DMC** thread colours.

- Take or pick a photo, crop it, then choose the size, number of colours and fabric count
- Each stitch is matched to the closest DMC thread (all 489 DMC stranded-cotton colours)
- Symbol chart you can zoom, with grid lines every 10 stitches and centre markers
- Tick off stitches as you go; progress is saved on the phone
- Thread list with skein estimates, plus a shopping list you can share
- Printable PDF pattern (cover page, thread key, numbered chart pages)
- In-app QR code and printable QR card for sharing the app

The app is a single file, `www/index.html`. GitHub builds it into an Android APK. Nothing needs to be installed on your computer.

---

## One-time setup (about 10 minutes, all in the browser)

### 1. Create the repository
1. Go to **github.com** and sign in as `gnotesamsung7-hue`.
2. Click **+** (top right), then **New repository**.
3. Name: `rolas-burda`. Visibility: **Public**. Click **Create repository**.

### 2. Upload the files
1. In the new repo, click **uploading an existing file** (or **Add file → Upload files**).
2. Unzip `rolas-burda.zip`, open the `rolas-burda` folder, and drag these into the browser:
   `www`, `android-res`, `package.json`, `capacitor.config.json`, `README.md`, `.gitignore`
3. Click **Commit changes**.

### 3. Add the build workflow
Windows often hides folders whose names start with a dot, so create this file by hand:
1. Click **Add file → Create new file**.
2. In the name box, type exactly: `.github/workflows/main.yml`
3. Open `.github/workflows/main.yml` from the zip in Notepad, copy everything, and paste it into the big box.
4. Click **Commit changes**.

### 4. Add the signing key (4 secrets)
Open `RolasBurda-signing-secrets.txt`. It came separately and does **not** go in the repo.
1. In the repo, open **Settings → Secrets and variables → Actions**.
2. Click **New repository secret** four times, and copy each **Name** and **Value** from the text file:
   `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `ANDROID_KEYSTORE_BASE64`
3. **Back up** `RolasBurda-signing-secrets.txt` and `rolasburda-release.jks` to your OneDrive or Google Drive. If you lose them, future updates won't install over the app already on phones.

### 5. Build
1. Open the **Actions** tab. If the first run failed because the secrets weren't added yet, click it, then click **Re-run all jobs**. You can also click **Build Rola's Burda APK → Run workflow**.
2. Wait about 5–8 minutes for the green tick.
3. The APK appears under **Releases** (right side of the repo page) as `RolasBurda.apk`.

### 6. Install on the phone
Scan the QR code, or open this link on the phone:
`https://github.com/gnotesamsung7-hue/rolas-burda/releases/latest/download/RolasBurda.apk`
Android will ask once to allow installing from this source (Chrome / Files). Allow it, then tap **Install**.

---

## Making an update
1. Edit `www/index.html` on GitHub (pencil icon) or upload a new copy.
2. Change the version near the top of the script, e.g. `const APP_VERSION = '1.0.1';`
3. Commit. GitHub builds and publishes the new APK, and the QR code always points to the latest one.

## Credits
Thread colour data: craft-color-codes by MakeBead (https://makebead.com), CC BY 4.0.
DMC is a trademark of DMC. This app is not made by DMC.
