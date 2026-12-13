# CrashGuard

CrashGuard is an Expo and React Native mobile app that detects possible vehicle
crashes from accelerometer data, gives the user time to cancel an emergency
alert, and connects victims with nearby responders.

## About

CrashGuard supports two roles:

- **Users** can run background crash monitoring, trigger a manual SOS, view
  their alert history, and keep an emergency family contact on their profile.
- **Responders** can receive active crash alerts, review location and crash
  details, accept incidents, calculate arrival ETA, and navigate to the victim.

When a sustained high-impact reading is detected, the app starts a 30-second
countdown. The user can confirm that help is needed or cancel the alert if no
crash occurred.

## Features

- Accelerometer-based impact detection with minor, moderate, and severe
  severity levels
- Foreground and background monitoring
- Manual SOS trigger
- 30-second alert confirmation countdown
- Consciousness check after a detected crash
- Crash location capture and emergency SMS alerts
- Crash scene audio recording
- 10-second crash replay visualization
- Active responder alert feed with ETA and navigation
- Heatmap and crash history screens
- Firebase authentication and cloud data storage
- Dark and light themes

## Tech Stack

- React Native 0.81
- Expo SDK 54
- React Navigation
- Firebase Authentication
- Cloud Firestore
- Expo Location
- Expo Sensors
- Expo Notifications
- Expo Audio and AV
- React Native Maps
- AsyncStorage

## Project Structure

```text
CrashGuard/
├── App.js                 # Navigation and authentication entry point
├── assets/                # App icons and splash assets
├── components/            # Shared replay chart and audio player components
├── config/                # Firebase configuration
├── context/               # App theme context
├── screens/               # Login, profile, user, responder, and alert screens
└── services/              # Detection, alert, notification, location, and ETA services
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- Expo CLI
- A Firebase project
- Android Studio or an Expo-compatible Android/iOS device

### Installation

1. Clone the repository:

```bash
git clone https://github.com/sayleekurale/CrashGuard.git
cd CrashGuard
```

1. Install dependencies:

```bash
npm install
```

1. Create or open `config/firebaseConfig.js` and replace the example Firebase
   web configuration with the settings for your Firebase project.

1. Enable these Firebase services:

- Authentication
- Cloud Firestore

1. Add your Android Firebase configuration file as `google-services.json` at the
   project root if you build for Android.

1. Configure a Google Maps API key for the Android app if needed.

### Run the App

```bash
npm start
```

Use an Expo development build or a compatible device/emulator to run the app:

```bash
npm run android
npm run ios
npm run web
```

Background location, accelerometer monitoring, notifications, and audio
features may require a physical device and an Expo development build rather
than Expo Go.

## Permissions

CrashGuard requests permissions for:

- Location, including background location
- Notifications
- Microphone and audio recording
- Accelerometer and device sensors
- Camera
- Vibration

These permissions are needed to monitor crashes, capture crash scene
information, and deliver alerts to responders.

## Firebase Collections

The app uses Firestore collections including:

- `users` - user profiles, roles, emergency contacts, and responder availability
- `alerts` - crash alerts, location, severity, status, and responder assignments

Review and configure appropriate Firestore authentication and security rules
before production use.

## Safety Notice

CrashGuard is a prototype and should not replace emergency services. In a real
emergency, contact the appropriate emergency number for your location.

## Contributors

- [Saylee Kurale](https://github.com/sayleekurale)

## License

License information is not currently specified for this project.
