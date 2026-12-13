<div align="center">

# 🔦 Auto Flashlight

### Smart ambient-light detection for Android, built with Flutter and native Kotlin

*Your phone notices when it's dark and offers you the flashlight, without false alarms.*

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

> **Note:** This repository is a project showcase and contains documentation only.
> The source code lives in a private repository. I'm happy to walk through it live
> or grant access on request. See [Contact](#-contact).

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Demo](#-demo)
- [Key Features](#-key-features)
- [How Detection Works](#-how-detection-works)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [App Screens and Navigation](#-app-screens-and-navigation)
- [Permissions](#-permissions)
- [Technical Challenges](#-technical-challenges)
- [Project Structure](#-project-structure)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [What I Learned](#-what-i-learned)
- [Contact](#-contact)

---

## 📖 Overview

**Auto Flashlight** is an Android app that runs quietly in the background and watches the
ambient light sensor. When the surroundings get dark, it sends a notification:

> *"It's dark here. Would you like to turn on the flashlight?"*  **[ Yes ]  [ No ]**

If the phone is locked, the screen wakes and shows the same prompt over the lock screen.
Tapping **Yes** turns on the flashlight without unlocking the device.

### The problem

A naive "light sensor below X, turn on torch" approach is unreliable. A phone in a pocket,
a hand covering the sensor, or a phone lying face-down all read as "dark" even though the
user doesn't need a flashlight. This project focuses on making the detection **accurate
enough to be useful instead of annoying**.

### The approach

The app combines **three sensors** (light, proximity, accelerometer) with smoothing,
debouncing, hysteresis and a cooldown to decide whether a prompt is really warranted.

---

## 🎬 Demo

> *Add your media here before publishing.*

| Onboarding | Home | Settings |
|:---:|:---:|:---:|
| ![Onboarding](docs/screenshots/onboarding.jpg) | ![Home](docs/screenshots/home.jpg) | ![Settings](docs/screenshots/settings.jpg) |

| Notification | Lock-screen prompt |
|:---:|:---:|
| ![Notification](docs/screenshots/notification.jpg) | ![Lock screen](docs/screenshots/lockscreen.jpg) |

🎥 **Demo video:** Not currently published.

---

## ✨ Key Features

- **Background monitoring** using a native foreground service that keeps sensors active
  even with the screen off
- **Actionable notification** with Yes / No buttons
- **Lock-screen support** that wakes the display and shows the prompt over the lock screen
- **Smart false-trigger prevention** for pocket, covered sensor and face-down cases
- **Live sensor dashboard** showing the current lux value, whether the sensor is covered,
  and whether the app would prompt right now
- **Guided onboarding** for all required permissions
- **Fully configurable**: darkness threshold with one-tap calibration, delay, cooldown,
  smart-check toggles and start-on-boot
- **Test tool** to send a sample notification and verify lock-screen behavior
- **Material 3 design** with light and dark themes

---

## 🧠 How Detection Works

The app asks the user only when **all** of the following conditions are true:

| # | Check | Purpose |
|:-:|---|---|
| 1 | Smoothed light level is below the threshold | Removes sensor noise using a moving average |
| 2 | Proximity sensor reads "far" | Rules out a pocket, bag, or a hand covering the sensor |
| 3 | Phone is not face-down | Rules out a phone lying screen-down on a table |
| 4 | Conditions hold for N seconds | Ignores shadows and quick hand movements (debounce) |
| 5 | Flashlight is not already on | Avoids pointless prompts |
| 6 | Environment was bright since the last prompt | Prevents repeated prompts in the same dark room (hysteresis) |
| 7 | Cooldown after "No" has expired | Respects the user's choice |

```mermaid
flowchart TD
    A[Light sensor reading] --> B[Smooth with moving average]
    B --> C{Below dark threshold?}
    C -- No --> Z[Do nothing]
    C -- Yes --> D{Proximity: covered?}
    D -- Yes --> Z
    D -- No --> E{Face-down?}
    E -- Yes --> Z
    E -- No --> F{Still dark after delay?}
    F -- No --> Z
    F -- Yes --> G{Armed and no cooldown?}
    G -- No --> Z
    G -- Yes --> H[Show Yes / No notification]
    H --> I{User response}
    I -- Yes --> J[Turn on flashlight]
    I -- No --> K[Start cooldown]
```

---

## 🏗 Architecture

Dart can't reliably run continuous sensor listeners in the background, and Android only
allows this through a **foreground service**. So the app is split into two layers:

- **Flutter layer:** UI, navigation, settings and permission flow
- **Native Kotlin layer:** the background service, sensors, flashlight control and notifications

```mermaid
flowchart LR
    subgraph Flutter["Flutter (Dart)"]
        UI[Screens and go_router]
        ST[AppState - ChangeNotifier]
        API[NativeApi wrapper]
        UI --> ST --> API
    end

    subgraph Native["Native Android (Kotlin)"]
        MA[MainActivity]
        SVC[Foreground Service]
        SENS[Light / Proximity / Accelerometer]
        TORCH[Camera2 Torch]
        NOTIF[Notifications and Receivers]
        PA[Lock-screen Prompt Activity]
        PREF[(SharedPreferences)]
    end

    API <-- MethodChannel --> MA
    API <-- EventChannel: live sensors --> MA
    MA --> PREF
    SVC --> PREF
    SENS --> SVC
    SVC --> NOTIF
    NOTIF --> TORCH
    NOTIF -.full-screen intent.-> PA
    PA --> TORCH
```

**Design decisions**

- **Settings are shared through SharedPreferences,** so the background service picks up
  changes made in the UI without needing to be restarted.
- **A shared broadcast stream** delivers live sensor data to the Home and Settings screens,
  because Flutter's EventChannel supports only one active listener at a time.
- **Notification action buttons use broadcast receivers,** so Yes / No work even when the
  app process isn't in the foreground.

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **UI** | Flutter, Dart, Material 3 |
| **Navigation** | `go_router` with redirect guards |
| **State management** | `ChangeNotifier` and `ListenableBuilder` |
| **Permissions** | `permission_handler`, native settings intents |
| **Native Android** | Kotlin, Foreground Service, `SensorManager`, Camera2 torch API, `NotificationManager`, `BroadcastReceiver`, `PowerManager` |
| **Flutter ↔ Native bridge** | `MethodChannel`, `EventChannel` |
| **Storage** | `SharedPreferences` |
| **Platform targets** | Android (minSdk 26), with handling for Android 13 and 14 changes |

---

## 🧭 App Screens and Navigation

| Route | Screen | Description |
|---|---|---|
| `/onboarding` | Onboarding | Introduction and permission cards. Shown on first launch, or if a required permission is revoked. |
| `/` | Home | Auto-mode switch, live sensor dashboard, manual flashlight button, setup warnings |
| `/settings` | Settings | Threshold, delay, cooldown, smart checks, start-on-boot, test tools, reset |
| `/settings/permissions` | Permissions | Status of every permission, with shortcuts to fix any that are missing |

A **redirect guard** keeps the user on onboarding until the required permission is granted.
Permissions are **re-checked automatically** when the app returns from system settings.

---

## 🔐 Permissions

| Permission | Required | Why it's needed |
|---|:-:|---|
| Notifications (`POST_NOTIFICATIONS`) | ✅ | Show the Yes / No prompt (Android 13+) |
| Foreground service (special use) | ✅ | Keep sensor monitoring alive in the background |
| Full-screen intent | Recommended | Wake the screen and show the prompt over the lock screen |
| Unrestricted battery | Recommended | Prevent aggressive OEM battery managers from stopping the service |
| Boot completed | Optional | Restart monitoring after a reboot |

The app does **not** use the camera, microphone, location or network, and collects no data.
Only the flashlight hardware is controlled.

---

## 🧩 Technical Challenges

### 1. Reliable background sensing
**Challenge:** Continuous sensor access in the background isn't possible from Dart alone, and
Android restricts it.
**Solution:** A native Kotlin foreground service with the correct service type for Android 14,
with a persistent low-priority notification.

### 2. Accuracy of detection
**Challenge:** A single light reading is noisy and can't tell a dark room from a covered phone.
**Solution:** A multi-sensor pipeline with moving-average smoothing, proximity and orientation
checks, a debounce window, hysteresis and a cooldown.

### 3. Prompting on the lock screen
**Challenge:** A normal notification doesn't wake the screen, and Android 14 added a separate
permission for full-screen intents.
**Solution:** A high-priority notification with a full-screen intent that opens a small activity
shown over the lock screen, plus a permission check and a shortcut to the relevant system settings.

### 4. Bridging Flutter and native code
**Challenge:** Two screens needed live sensor data, but the platform stream supports only one
listener.
**Solution:** A shared broadcast stream that starts the native listener on the first subscriber
and stops it when the last one leaves.

### 5. Permission lifecycle
**Challenge:** Users grant or revoke permissions in system settings, outside the app.
**Solution:** Lifecycle-aware refresh on app resume, plus a router guard that redirects back to
onboarding when a required permission is missing.

---

## 📁 Project Structure

*(High-level layout. The code itself is in a private repository.)*

```
lib/
├── main.dart                  App entry, theme, lifecycle handling
├── router.dart                Routes and redirect guard
├── state/                     App state (settings, device status, permissions)
├── services/                  Wrapper around platform channels
├── widgets/                   Reusable permission components
└── screens/                   Onboarding, Home, Settings, Permissions

android/app/src/main/kotlin/
├── MainActivity               Platform channels, device status, live sensor stream
├── DarkWatchService           Background service and detection logic
├── PromptActivity             Lock-screen prompt
└── Core                       Notifications, flashlight control, action receivers
```

---

## ⚠️ Limitations

- **Android only.** iOS doesn't allow this kind of background sensor monitoring.
- **Google Play policy:** full-screen intents are restricted for apps that aren't alarm or
  calling apps, so the app is best suited to personal or sideloaded distribution.
- **OEM battery managers** (Xiaomi, Oppo, Vivo, Samsung and others) can still stop background
  services. The app guides users to exempt it from battery optimization, but behavior varies
  by device.
- **Sensor quality varies.** Light sensor placement and sensitivity differ between phones, so
  the threshold may need calibration. The app includes a one-tap calibration for this.

---

## 🗺 Roadmap

- [ ] Auto turn-off when the environment becomes bright again
- [ ] Quiet hours / scheduling
- [ ] Quick Settings tile
- [ ] Unit tests for the detection logic
- [ ] Per-device sensor calibration profiles

---

## 📚 What I Learned

- Designing around real-world sensor noise instead of idealized values
- Working within Android's background execution, notification and lock-screen restrictions
- Structuring a Flutter app that depends on native platform code
- Building a clean permission onboarding experience and handling edge cases like revoked
  permissions
- Documenting technical decisions and trade-offs clearly

---

## About the developer

**Jaydeep Poojary** · Flutter Developer · Navi Mumbai, India

- Portfolio: https://jaydeep-portfolio-5yb.pages.dev/
- LinkedIn: https://www.linkedin.com/in/jaydeep-poojary-218186279
- GitHub: https://github.com/JaydeepPoojary
- Email: www.jaydeeppoojary2001@gmail.com

The source code for this project is maintained in a private repository. For a walkthrough or code discussion, please reach out through LinkedIn or email.

---

<div align="center">

⭐ If you found this project interesting, feel free to star the repository.

</div>

---

## License

All Rights Reserved.

See [LICENSE](LICENSE) for details.
