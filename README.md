<div align="center">

<img src="docs/logo.svg" width="110" alt="WHEN logo">

# when.

### ⏰ Time made simple 🌍

A clean, cute clock app with alarms, world time, home screen widgets and a floating clock.

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Desktop](https://img.shields.io/badge/Desktop-Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Web](https://img.shields.io/badge/UI-HTML%20%2B%20CSS%20%2B%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-e5484d?style=for-the-badge)

**Made with ❤️ by [Akhil Rashed](https://github.com/akhil-rashed)**

</div>

---

## ✨ Features

| | Feature | What you get |
|:-:|---|---|
| 🕒 | **Home clock** | Big bold time, date, seconds, sun info, 12h / 24h |
| ⏰ | **Alarms** | Starts at the current time, repeat days, labels, multiple alarms in a row |
| 😴 | **Snooze** | 5, 10 or 15 minutes, with a full-screen ring page |
| 🌍 | **World time** | City list and map view |
| 🧰 | **City tools** | Search, time difference, meeting and countdown |
| 🧩 | **10 widgets** | From a minimal stack to a departure board |
| 🫧 | **Floating widget** | Stays on top of other apps; drag to move, long press to close |
| 🎨 | **Make it yours** | Themes, backgrounds, accent colours, text size, corners, animations |
| 🖤 | **Two app icons** | Black or white |
| 💧 | **Liquid glass nav** | Content blurs softly behind the buttons |

## 🧩 Widgets

<div align="center">

| | | | | |
|:-:|:-:|:-:|:-:|:-:|
| <img src="android/app/src/main/res/drawable-nodpi/p0.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p1.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p2.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p3.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p4.png" width="150"> |
| <img src="android/app/src/main/res/drawable-nodpi/p5.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p6.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p7.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p8.png" width="150"> | <img src="android/app/src/main/res/drawable-nodpi/p9.png" width="150"> |

Home screen, Neon stack, Analog, Calendar, Orange poster,<br>
Dhaka + London, World board, Blue pill, Sentence, Tower

<sub>Preview images; fonts look a little different on the phone.</sub>

</div>

## 📁 Project structure

```
📦 when
 ┣ 🌐 web/        the app UI (index.html)
 ┣ 🤖 android/    native app: alarms, widgets, floating clock
 ┣ 💻 desktop/    Electron app: tray, desktop widgets, notifications
 ┣ 🖼️ docs/       README assets
 ┗ 📜 LICENSE
```

## 🚀 Build it

### 🤖 Android

You need JDK 17, the Android SDK (API 34), Gradle and internet (the font downloads on first build).

```bash
mkdir -p android/app/src/main/assets
cp web/index.html android/app/src/main/assets/
cd android
gradle assembleRelease
```

APK: `android/app/build/outputs/apk/release/`

### 💻 Desktop (Windows)

```bash
cp web/index.html desktop/
cd desktop
npm install
npx electron-builder --win
```

## 🔐 Permissions (Android)

| Permission | Why |
|---|---|
| 🔔 Notifications | Show ringing alarms |
| ⏱️ Exact alarms | Ring on time |
| 📱 Full screen intent | Show the alarm page on the lock screen |
| 🫧 Display over other apps | Floating widget |
| 🔋 Ignore battery optimisation | Keep alarms reliable |
| 🌐 Internet | Load the world map and online assets |

## 🙌 Credits

- 👨‍💻 **Developer:** Akhil Rashed ([@akhil-rashed](https://github.com/akhil-rashed))
- 🔤 **Font:** [Space Grotesk](https://github.com/floriankarsten/space-grotesk) (SIL Open Font License)
- 🗺️ **Map data:** [Datamaps](https://github.com/markmarkoh/datamaps)

## 📜 License

Released under the [MIT License](LICENSE). If you use or share this code, keep the copyright notice.
A visible **“Developed by Akhil Rashed (@akhil-rashed)”** credit is warmly appreciated 💛

<div align="center">

⭐ **Like it? Give it a star!** ⭐

</div>
