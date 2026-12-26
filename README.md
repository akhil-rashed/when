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
| <img src="docs/p0.png" width="150"> | <img src="docs/p1.png" width="150"> | <img src="docs/p2.png" width="150"> | <img src="docs/p3.png" width="150"> | <img src="docs/p4.png" width="150"> |
| <img src="docs/p5.png" width="150"> | <img src="docs/p6.png" width="150"> | <img src="docs/p7.png" width="150"> | <img src="docs/p8.png" width="150"> | <img src="docs/p9.png" width="150"> |

Home screen, Neon stack, Analog, Calendar, Orange poster,<br>
Dhaka + London, World board, Blue pill, Sentence, Tower

<sub>Preview images; fonts look a little different on the phone.</sub>

</div>

## 📦 What is inside the zip

```
📦 when.zip
 ┣ 🌐 web/        the app UI (index.html)
 ┣ 🤖 android/    native app: alarms, widgets, floating clock
 ┣ 💻 desktop/    Electron app: tray, desktop widgets, notifications
 ┗ 🖼️ docs/       logo
```

## 🚀 Build the APK

No need to unzip anything. GitHub does it for you.

1. 🔑 Add the repository secrets `KEY_PASS` and `KEY_BASE64`.
2. ⬆️ Upload the project zip (keep only one zip in the repo).
3. ⚙️ Open **Actions → Build APK** and wait for the green tick.
4. 📲 Download **WHEN-apk** and install it.

### 💻 Desktop (Windows)

Unzip the project, then run:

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
