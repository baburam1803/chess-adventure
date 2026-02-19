# Chess Adventure – Get Your APK (Free, No Install Needed)

This uses **GitHub Actions** to build the APK automatically in the cloud.
You don't need Android Studio or any developer tools on your computer.

---

## Step-by-Step: Get the APK in 5 minutes

### Step 1 — Create a free GitHub account
Go to https://github.com and sign up (it's free).

---

### Step 2 — Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Name it: `chess-adventure`
3. Set it to **Public**
4. Click **Create repository**

---

### Step 3 — Upload the project files
On the new repository page:
1. Click **uploading an existing file** (or drag and drop)
2. Upload ALL files and folders from this `chess-android` folder:
   - `.github/` folder (with workflows inside)
   - `www/` folder (with index.html inside)
   - `package.json`
   - `capacitor.config.json`
3. Scroll down, click **Commit changes**

> **Important:** Make sure the `.github/workflows/build-apk.yml` file is uploaded — this is what triggers the build.

---

### Step 4 — Wait for the APK to build (~3-4 minutes)
1. Click the **Actions** tab in your repository
2. You'll see a job called **"Build Chess Adventure APK"** running (yellow spinner)
3. Wait for it to turn **green ✅** (takes about 3-4 minutes)

---

### Step 5 — Download your APK
1. Click on the completed **"Build Chess Adventure APK"** run
2. Scroll to the bottom to the **Artifacts** section
3. Click **ChessAdventure-debug** to download the ZIP
4. Unzip it — inside is `app-debug.apk`

---

### Step 6 — Install on Android phone
1. Send `app-debug.apk` to your phone (WhatsApp, email, Google Drive — any way)
2. Open the file on your phone
3. If it asks for permission → go to **Settings → Install unknown apps** → Allow
4. Tap **Install**
5. Open **Chess Adventure** from your home screen! 🎮

---

## Build again after any update

Just upload the updated `www/index.html` to GitHub → Actions rebuilds automatically → download new APK.

---

## App features
- 8 levels, 47 exercises
- Rook, Bishop, Knight, Pawn, King, Queen
- Progress saved on device
- Works 100% offline
- Text-to-speech instructions
- Sound effects & confetti celebrations
