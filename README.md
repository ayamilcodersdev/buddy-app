# Niva App Prototype

![Stack](https://img.shields.io/badge/Stack-Python%20%2F%20Kivy-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Android%20prototype-0f3cb0?style=flat-square)

[Walkthrough](#step-by-step-walkthrough) · [Project map](#project-map) · [Scope](#scope-and-limitations)

---

An experimental Python/Kivy interface with platform-specific code for Android speech recognition. Niva is the new display name for this prototype. It is separate from the live Buddy services. The Android application ID, local settings directory, and existing “Hello Buddy” wake phrase are unchanged.

## Files

- `main.py`: application and Kivy UI code.
- `buildozer.spec`: Android packaging configuration.

Desktop and Android capabilities differ. Android speech features depend on the device and permissions. A release-ready build has not been verified for this documentation pass.


## Step-by-step walkthrough

1. Open `main.py` and `buildozer.spec` to review the UI, packaging settings and platform-specific features.
2. Use a disposable local environment for initial testing and inspect the dependency declarations in the build configuration.
3. Review microphone and speech-recognition permissions before testing on Android.
4. Test the visual UI first, then device-specific speech behavior separately. Note the device and OS version when reporting an issue.

## Project map

| Path | Role |
| --- | --- |
| `main.py` | Kivy application and platform-specific integrations |
| `buildozer.spec` | Android packaging configuration |
| `.github/` | Repository automation configuration |

## Scope and limitations

This repository uses Android speech recognition and text-to-speech APIs. It does not document or implement a feature called “safe interoperability.”

> [!NOTE]
> No packaged app or speech compatibility was verified in this documentation update.
