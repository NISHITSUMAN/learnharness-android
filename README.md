<p align="center">
  <img src="android/app/src/main/res/drawable-nodpi/app_icon.png" alt="LearnHarness app icon" width="112">
</p>

<h1 align="center">LearnHarness for Android</h1>

<p align="center">An unofficial, standalone Android adaptation of <a href="https://github.com/amosblomqvist/learnharness">LearnHarness</a>, created by <a href="https://github.com/amosblomqvist">Amos Blomqvist</a>.</p>

The Android app packages LearnHarness's existing learning engine and interface in a native Android host. After installation, it runs on the phone without a computer or a remote LearnHarness server. Model features require internet access and a provider connection configured in Settings.

## Compatibility

- Android 13 or newer
- ARM64 (`arm64-v8a`) phones
- Verified on a POCO M6 5G (`Xiaomi 23128PC33I`, Android 15 / HyperOS 2.0) on `main`, and previously exercised on a Xiaomi 2411DRN47I running Android 16 on an earlier build. Other devices have not been verified.

## What works

- Adaptive lessons, practice, chat history and the learning graph
- Provider sign-in, including a ChatGPT subscription connection
- Local file import and export through Android's document picker
- Interactive demo checks in a separate, restricted WebView
- Layouts adapted for narrow screens, with Android keyboard and Back navigation support

This adaptation adds no API-key billing or paid service. Your chosen provider may have its own account, subscription or usage terms. Records and provider connections are kept in the app's private storage; uninstalling the app erases them.

## Build and install

- **GitHub Releases:** Check the [Releases](https://github.com/vyas-devgna/learnharness-android/releases) page for any published `arm64-v8a` APK (`LearnHarness.apk`), allow installation from unknown sources in your phone's settings if prompted, and install it directly.
- **CI Artifact Download:** Open a completed **CI** workflow run on the **Actions** tab, download the **`learnharness-apk`** artifact zip, extract **`app-debug.apk`**, and install it directly on your phone.
- **Build via GitHub Actions:** Fork this repository, enable workflows in the **Actions** tab, and run the **CI** workflow to build your own **`learnharness-apk`** artifact without a Linux PC.
- **Build from Source:** See [Android build and installation](docs/android.md) for Linux prerequisites, source setup, install steps, and known limits.

> **Note:** Direct-install builds are signed with debug keys, not a Play Store certificate. CI runs generate ephemeral debug keys—because Android requires updates to match the installed signing key, switching to a build from a different CI run requires exporting an encrypted backup from **Settings → Backup**, uninstalling the existing app (which erases local records and provider connections), and installing the new **`LearnHarness.apk`**.

## Upstream and credits

LearnHarness's learning engine, web interface and Android app icon come from the upstream project by **Amos Blomqvist**. This repository contains an independent Android adaptation maintained by **Vyas Devgna**. It is not an official release and is not endorsed by the upstream developer. See [CREDITS.md](CREDITS.md) and the [upstream repository](https://github.com/amosblomqvist/learnharness).

Showcase thread: [LearnHarness for Android on the upstream repository](https://github.com/amosblomqvist/learnharness/discussions/472).

## License

The source is distributed under the [GNU Affero General Public License v3.0](LICENSE), following the upstream project.
