# FileWave

FileWave is an Android file-sharing app that lets you select one or more files and serve them over a local Wi-Fi network. The app starts a lightweight HTTP server on the device, displays its address as a QR code, and provides a browser-based download page for connected devices.

## Features

- Select multiple files through the Android document picker
- Share files from a phone over the local Wi-Fi network
- Start and stop an HTTP server from the app
- Access downloads through a generated local URL or QR code
- Download files with a responsive, file-aware web interface
- View file names and sizes in the browser
- Support ranged downloads for media files
- Automatic light and dark app themes

## Requirements

- Android 11 or newer (API level 30+)
- Android Studio with Android Gradle Plugin 8.12.2
- JDK 11
- A Wi-Fi connection shared by the Android device and the downloading device

## Build and run

1. Clone the repository:

   ```bash
   git clone https://github.com/Soham1313/FileWave-Release-master.git
   cd FileWave-Release-master
   ```

2. Open the project in Android Studio.
3. Sync the Gradle project and allow Android Studio to install any missing SDK components.
4. Run the `app` configuration on a physical Android device or emulator.

You can also build a debug APK from the terminal:

```bash
./gradlew assembleDebug
```

The generated APK is available at `app/build/outputs/apk/debug/app-debug.apk`.

## Usage

1. Connect the Android device to a Wi-Fi network.
2. Open FileWave and tap **Select Files**.
3. Choose one or more files.
4. Tap **Start**.
5. Open the displayed URL on another device or scan the generated QR code.
6. Tap a file on the browser download page to download it.
7. Tap **Stop** to shut down the server.

## How it works

- `MainActivity` handles file selection, network detection, server controls, and QR code display.
- `MyWebServer` uses NanoHTTPD to serve a local file-download page and selected files.
- `QRCodeGenerator` creates a QR code containing the server URL.
- Android's Storage Access Framework keeps file selection independent of direct storage permissions.

## Dependencies

- AndroidX AppCompat
- AndroidX Activity
- AndroidX ConstraintLayout
- Material Components
- NanoHTTPD
- ZXing Core
- ZXing Android Embedded

## Security and network notice

FileWave is intended for temporary sharing on trusted local networks. The built-in server does not currently provide user authentication or encryption. Only start the server while sharing files and stop it when the transfer is complete.
