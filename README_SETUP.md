# Level Troll 3D — Android App & PWA Setup (Made with Kamlesh Gamers)

Is folder mein aapka poora **Level Troll 3D** game, **PWA files** (`manifest.json`, `sw.js`, icons), aur **Capacitor Android config** ready hai.

## Folder Structure
- `www/index.html` — Main 3D game ("Made with Kamlesh Gamers" splash ke saath)
- `www/manifest.json` — Fullscreen landscape PWA manifest
- `www/sw.js` — Offline caching service worker
- `www/icons/icon-192.png` & `icon-512.png` — App icons
- `capacitor.config.json` — Android app ID (`com.kamleshgamers.leveltroll3d`) aur config
- `package.json` — Capacitor dependencies aur commands

---

## Option 1: Proper Android `.apk` / `.aab` (Capacitor + Android Studio)

**Requirements:** PC par Node.js (v18+) aur Android Studio installed hona chahiye.

1. Zip extract karke terminal/CMD isi folder mein kholo.
2. Packages install karo:
   ```bash
   npm install
   ```
3. Android project generate karo:
   ```bash
   npm run android:add
   ```
4. Files sync karke Android Studio mein kholo:
   ```bash
   npm run android:sync
   npm run android:open
   ```
5. Android Studio mein:
   - Testing ke liye APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   - Play Store ke liye AAB: **Build → Generate Signed Bundle / APK → Android App Bundle**

> **Tip:** `android/app/src/main/AndroidManifest.xml` mein `<activity>` tag ke andar `android:screenOrientation="sensorLandscape"` add kar dena taaki app phone par hamesha landscape mode mein chale.

---

## Option 2: Bina Coding / Bina Android Studio (PWABuilder)

1. `www/` folder ke andar ki files (`index.html`, `manifest.json`, `sw.js`, `icons/`) kisi bhi free HTTPS host (GitHub Pages, Netlify, ya Vercel) par upload karo.
2. **https://www.pwabuilder.com** par jaake apna hosted URL paste karo.
3. **Package For Stores → Android** select karke direct signed **`.apk` / `.aab`** download kar lo!
