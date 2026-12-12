# Evently 

A Flutter event-management app: discover events, plan them, and share them with friends.
Built with **Flutter**, **Firebase** (Auth + Firestore) and **Provider**, with full **Arabic / English** support and **Light / Dark** themes.

---

## 🎬 Demo Video

> **Watch the demo here:** [▶️ Demo Video](https://drive.google.com/file/d/1ad7ZIZk8dHGOovMY3AP7-iw9IRCXd7Zq/view?usp=drivesdk)

The video shows: Onboarding → Login (+ Google) → Event Details → Edit Event.

---

## ✨ Features

- **Splash** and **Start** screens (choose language and theme)
- **Onboarding** (3 pages) with Skip / Back / Next / Get started
- **Authentication**
    - Email & password login and register
    - Show / hide password icon
    - **Login with Google**
    - Reset password
- **Events**
    - Home list with favorites
    - Add event
    - **Event Details** (edit and delete actions)
    - **Edit Event** (update category, title, description, date and time)
- **Localization:** English and Arabic (RTL supported)
- **Theming:** Light and Dark modes

---

## 📱 Screens implemented in this task

| Screen | Path |
|---|---|
| Onboarding | `lib/modules/onboarding/screens/onboarding_screen.dart` |
| Login (Google) | `lib/modules/auth/screens/login_screen.dart` |
| Event Details | `lib/modules/event/screens/event_details_screen.dart` |
| Edit Event | `lib/modules/event/screens/edit_event_screen.dart` |

---

## 🛠️ Tech Stack

- **Flutter** and **Dart**
- **Firebase Auth** and **Cloud Firestore**
- **google_sign_in**
- **provider** (state management)
- **flutter_screenutil** (responsive UI)
- **flutter_localizations / intl** (l10n)
- **Poppins** font

---

## 📂 Project Structure

```
lib/
├── core/            # theme, colors, shared services, provider
├── l10n/            # arb files + generated localizations
└── modules/
    ├── auth/        # login, register, reset password
    ├── event/       # add, details, edit events
    ├── layout/      # home, favorites, profile
    ├── onboarding/  # onboarding screens
    ├── splash/
    └── start/
```

---

## 🚀 Getting Started

1. **Clone** the repo

   ```bash
   git clone https://github.com/nadaabdelazim633/Evently-App.git
   cd Evently-App
   git checkout task
   ```

2. **Install** dependencies

   ```bash
   flutter pub get
   ```

3. **Generate** localization files

   ```bash
   flutter gen-l10n
   ```

4. **Run** the app

   ```bash
   flutter run
   ```

### 🔑 Google Sign-in setup

Google login needs your **debug SHA-1** to be added to the Firebase project:

```bash
keytool -list -v -keystore <path-to>/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Then add it in **Firebase Console → Project settings → Your apps → Android → Add fingerprint**, enable **Google** in **Authentication → Sign-in method**, and use the updated `google-services.json`.

---

## 👩‍💻 Author

**nadaabdelazim633**