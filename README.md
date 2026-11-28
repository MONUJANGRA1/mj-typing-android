# MJ TYPING - Android Mobile App

Android WebView application for **MJ TYPING** (https://skilltyping.free.nf).

### Features:
- 📱 **Full Screen Immersive Mode:** No browser navigation bars.
- ⌨️ **OTG / Physical Keyboard Support:** Full support for USB/Bluetooth keyboards with auto soft-keyboard suppression.
- 💡 **Keep Screen On:** Screen stays awake during typing tests.
- 🔄 **Pull-to-Refresh:** Swipe down to reload.
- 📡 **Offline Detection:** Clean error screen when internet is disconnected with a Retry button.
- 🍪 **Session & Cookie Support:** Keeps student logged in.

---

### How to Build APK with GitHub Actions:

1. Create a new repository on GitHub named `mj-typing-android`.
2. Push this folder to your repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit for MJ TYPING Android App"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/mj-typing-android.git
   git push -u origin main
   ```
3. Go to the **Actions** tab on your GitHub repository.
4. The workflow **"Build MJ TYPING Android APK"** will run automatically.
5. In ~2 minutes, click on the completed run and download your **`MJ-TYPING-v1.0-debug.apk`**!
