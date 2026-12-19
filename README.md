# Armor Building Formula tracker

A free phone app for training Dan John's **Armor Building Formula (ABF)** with **one kettlebell**. It works offline, has no ads or account, and keeps your training log on your own phone.

**Open the app:** <https://vinny7054.github.io/armor-abf/>

## What it does

- **Today's workout:** always shows the next session in the program, with a warm-up reminder.
- **On-the-minute clock** for the Armor Building Complex. It beeps at the top of each minute, counts down the last 3 seconds, tells you which hand to start with, and counts your sets. It also has rest-minute, pause and end controls.
- **Press ladder counter:** tap each rung (2, 3, 5, 10) for each arm as you finish it, with a rest timer.
- **Prep-week checklist** for learning the movements.
- **Training log** with notes for every session.
- **Weight progression:** tracks the two end-of-cycle targets and moves you up 1 kg when you hit both.
- **Backups:** save a backup file to your phone, share it to Google Drive or email, and restore it later.
- **Guide tab** with the full plan and instructions inside the app.
- **Adjustable text size**, plus light and dark themes that follow your phone's setting.

## Install it on your phone

The app is a web app you install from your browser. Once installed, it gets its own icon, opens full-screen and works without internet.

### Android (Chrome)

1. Open <https://vinny7054.github.io/armor-abf/> in **Chrome**.
2. Tap **⋮** (top right), then **Install app**. On some phones it says **Add to Home screen → Install**.
3. Open it from the red kettlebell icon on your home screen or in your app drawer.

Firefox can add a shortcut, but it shows the Firefox logo and opens inside Firefox. Use Chrome to get the real app icon.

### Android app (APK, optional)

There's also a real Android app built from the same `index.html`. It keeps the screen on for the whole session more reliably than Chrome does.

1. Download `armor-abf.apk` to your phone (for example from Google Drive or a USB cable).
2. Tap it. Android asks whether to allow installs from this source (Chrome, Files or Drive): tap **Settings**, turn on **Allow from this source**, go back and tap **Install**. Google Play Protect may warn that the app is from an unknown developer; tap **More details → Install anyway**.
3. Turn **Allow from this source** off again afterwards if you like.

In the Android app, **Save backup file** puts the `.json` file in your phone's **Documents** folder, and **Share backup** opens Android's share menu (Drive, Gmail and so on).

**Your log doesn't move by itself.** The Chrome app and the Android app keep separate logs. To move it: in the Chrome app, **Log → Save backup file**; then in the Android app, **Log → Restore from file** and pick that file.

### iPhone / iPad (Safari)

1. Open <https://vinny7054.github.io/armor-abf/> in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.

### Updates

New versions download automatically. When an update has been published, close the app completely while you're online and reopen it. You may need to do this twice.

## Your data and backups

- Your log is saved **only on your phone**, inside the browser that installed the app. Nothing is uploaded anywhere.
- It doesn't sync between phones or browsers. Uninstalling the app or clearing the browser's site data erases it.
- To back up: **Log → Save backup file** saves a `.json` file to your Downloads folder. **Share backup** sends it to Google Drive, email or another app. The Today screen reminds you when it's been a week.
- To restore, or to move to a new phone: **Log → Restore from file**.

## The program in brief

Three non-consecutive days a week, about 20–35 minutes, with easy walks on the other days.

| Phase | What you do |
| --- | --- |
| Prep weeks 1–2 | Learn the movements: deadlift, goblet squat, clean, half-kneeling press, suitcase carry |
| Weeks 1–2 | A little of both workouts each session, resting as needed |
| Weeks 3–8 | Alternate the two workouts. The complex builds from 16 to 30 sets on the minute; pressing builds from 3 × (2-3-5) to 5 × (2-3-5-10) per arm |
| End of cycle | Two targets: 30 complex sets in 30 minutes, and 100 presses per arm in one session |

**Armor Building Complex, one-bell version (one set):** clean and press with the starting hand, swing-switch to the other hand, clean and press, then 2 front squats with the bell racked on that side, and set it down. The starting hand alternates every minute, so two sets make one balanced round.

**Press ladder:** 2 presses left, 2 right, 3 left, 3 right, 5 left, 5 right (later adding 10 left, 10 right).

**Moving up:** hit both targets and go up 1 kg, do an easy week, then restart at Week 3. Missed one? Repeat Weeks 5–8 at the same weight. Most fixed kettlebells jump 2–4 kg, so 1 kg steps need an adjustable kettlebell.

## Run your own copy

The whole app is plain HTML and JavaScript with no build step.

- **Download:** click the green **Code** button above, then **Download ZIP**. To try it locally, serve the folder with any static web server, for example `python3 -m http.server`, and open `http://localhost:8000`. Opening `index.html` directly works too, but install and offline mode need a web server.
- **Host your own:** fork this repository, then go to **Settings → Pages**, choose **Deploy from a branch**, **main**, **/ (root)**, and click **Save**. Your copy will be at `https://YOUR-USERNAME.github.io/armor-abf/`.

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: program, timer, log and guide |
| `manifest.webmanifest` | App name, icon and colours for installing |
| `sw.js` | Offline support |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `package.json`, `capacitor.config.json` | Android app build setup (Capacitor) |
| `android/` | The Android app project. Not used by the website |

## Build the Android app

The web app needs no build. The Android app is a [Capacitor](https://capacitorjs.com) wrapper around the same `index.html`, so after changing `index.html`, rebuild the APK.

You need Node 24+, Java 21 and the Android SDK. On a Mac with Homebrew:

```bash
brew install node openjdk@21
brew install --cask android-commandlinetools
sdkmanager --sdk_root="$HOME/Library/Android/sdk" "platform-tools" "platforms;android-37.0" "build-tools;37.0.0"
```

Then, in this folder:

```bash
npm install
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME="$HOME/Library/Android/sdk"
npm run apk
```

The APK is at `android/app/build/outputs/apk/debug/app-debug.apk`. `npm run apk` copies the web files into `www/`, syncs them into `android/` and builds. It's a debug build, fine for your own phone. Putting it on the Play Store needs a Google Play developer account (a one-time $25 fee) and a signed release bundle (`.aab`) instead.


## Notes

- The Armor Building Formula was created by Dan John. This is an unofficial personal tracker and isn't affiliated with or endorsed by him. His book has the full program and reasoning.
- This is not medical advice. Check with a doctor before starting a new exercise program, and stop any movement that causes sharp or joint pain.
