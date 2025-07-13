# 📱 How to Run and Share Your Expo App on iPhone (Without Staying Connected to Windows)

This guide walks you through how to deploy your **Expo React Native app** so you can run it on your iPhone independently of your Windows machine — perfect for demos or sharing with others.

---

## ✅ Option 1: Publish to Expo (Recommended)

This is the fastest and easiest way to run your app on your iPhone, using the Expo Go app.

### 🔧 What You’ll Need

- A free [Expo account](https://expo.dev/signup)
- Your Expo app set up locally
- Your iPhone with the **Expo Go** app installed from the App Store

### 🛠️ Steps

1. **Install Expo CLI** (if you haven't already):

   ```bash
   npm install -g expo-cli
   ```

2. **Log in to Expo** (if you aren’t already):

   ```bash
   expo login
   ```

3. **Publish your app to Expo's servers**:

   ```bash
   npx expo publish
   ```

4. After publishing, Expo will provide a link like this:

   ```
   https://expo.dev/@yourusername/yourappname
   ```

5. **On your iPhone**:
   - Install and open the **Expo Go** app
   - Tap “Scan QR Code” and scan the QR shown in your terminal, **or**
   - Open the published link directly in Safari

6. ✅ Your app is now installed and cached on your iPhone — it runs even after your Windows machine is shut down.

---

## 🔒 Optional: Make it Private

You can control visibility from your Expo dashboard:

- Go to [https://expo.dev](https://expo.dev)
- Log in and select your project
- Adjust permissions (public, private, or invite-only)

---

## 🧪 Option 2: Build a Standalone App (Advanced)

Only needed if you want to install the app *without* using Expo Go — for example, to use **TestFlight** or submit to the App Store.

### Requirements

- Apple Developer Program ($99/year)
- [EAS Build](https://docs.expo.dev/build/introduction/)

### Steps

1. Configure EAS:

   ```bash
   npx eas build:configure
   ```

2. Build your iOS app:

   ```bash
   npx eas build -p ios
   ```

3. After building:
   - Download the `.ipa` file
   - Install via **TestFlight**, **Xcode**, or services like **Diawi**

---

## ✅ Summary

| Goal                             | Recommended Method          |
|----------------------------------|-----------------------------|
| Quick demo on iPhone            | `expo publish` + Expo Go    |
| Sharing publicly or internally  | `expo publish` + link/QR    |
| Standalone app install (no Expo Go) | `eas build -p ios` (Advanced) |

---

For most sharing and demos, **`expo publish` + Expo Go** is fast, free, and doesn’t require the Apple Developer Program.