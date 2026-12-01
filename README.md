# Intelligent Smart Helmet — Mobile Companion App

This repository contains an **Expo / React Native companion-app prototype** for an IoT smart-helmet project. The app is designed to connect to a helmet device over Bluetooth Low Energy (BLE), display its reported safety state, and prepare an emergency SMS with the phone's current location.

> **Scope:** This repository contains the mobile app code. It does not contain the ESP32 firmware or circuit design. The helmet hardware must expose the BLE service and characteristic configured in the app.

## App Features

- Scan for BLE peripherals whose device name contains `SmartHelmet`.
- Connect to the helmet and monitor a BLE characteristic.
- Display the received status when it is `safe`, `alcohol`, or `accident`.
- Trigger an emergency SMS flow manually.
- Trigger the accident alert flow when the monitored BLE status changes to `accident`.
- Request location permission and include a Google Maps location link in the SMS message when location access is available.
- Provide local Safe / Alcohol / Accident simulator controls for UI-flow testing.

## Technology Stack

- React Native
- Expo SDK 54
- TypeScript
- Expo Router
- `react-native-ble-plx` for Bluetooth Low Energy
- `expo-location` for location access
- `expo-sms` for the SMS composer

## BLE Integration Contract

The current app uses the following values in `app/(tabs)/index.tsx`:

- Device name filter: `SmartHelmet`
- Service UUID: `4fafc201-1fb5-459e-8fcc-c5c9c331914b`
- Characteristic UUID: `beb5483e-36e1-4688-b7f5-ea07361b26a8`
- Expected characteristic payload: UTF-8 text encoded as Base64, with a value of `safe`, `alcohol`, or `accident`

The helmet firmware must use a matching BLE service, characteristic and message format for a real connection.

## Configure Before Testing

The emergency contact in the home screen is currently a placeholder:

```ts
const EMERGENCY_CONTACT = '+1234567890';
```

Replace it with an intended test contact before testing the SMS flow. Do not use the placeholder number for real emergency notifications.

## Run Locally

### Prerequisites

- Node.js and npm
- Android device or emulator for BLE testing
- A development build configured for the required native BLE package

### 1. Clone the repository

```bash
git clone https://github.com/chanakya9182/smart-helmet-app.git
cd smart-helmet-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start Expo

```bash
npx expo start
```

Use a development build for native Bluetooth functionality. BLE behavior should be tested on a compatible physical device with the helmet hardware powered on and advertising.

## Important Limitations

- The BLE UUIDs and message format must match the firmware on the helmet.
- The app's simulator buttons change the app's displayed state; they do not simulate physical sensor readings.
- The current emergency contact is a placeholder and must be configured.
- Location and SMS operations require device permissions and OS support.
- The Explore tab still contains Expo starter-template content.

## Author

**Chanakya Srinivas**

- GitHub: [@chanakya9182](https://github.com/chanakya9182)
- LinkedIn: [chanakya9182](https://www.linkedin.com/in/chanakya9182)
