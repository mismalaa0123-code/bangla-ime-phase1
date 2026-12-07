# Phase 1 — Native IME foundation

Java Android `InputMethodService` starter with three-mode state switching, active language label, suggestion-bar UI, Bengali/English key rows, number/symbol toggle, emoji panel, backspace, enter, and an Android speech-recognition activity hook.

## Build and test
1. Open this folder in Android Studio, install Android SDK 35 and JDK 17, and sync Gradle.
2. Build > Build APK(s); install `app/build/outputs/apk/debug/app-debug.apk`.
3. On the phone: open app > Enable keyboard > select Bangla IME. Open a text field and test language globe, space label, suggestions, delete, emoji, Enter, and microphone.
4. Voice recognition uses the device's Android speech-recognition provider. Availability, Bengali language support, and network requirements depend on the installed provider.

## Known Phase 1 boundaries
Suggestions are UI samples, not dictionary-backed and do not yet track typed prefixes. Banglish mode switching/layout exists, but Bengali-to-Roman conversion is Phase 2 work. No “zero-error” guarantee is technically possible; transliteration spelling varies by convention. This is a foundation, not a production-ready Play Store keyboard. Review privacy and security before distributing an IME.

## GitHub commands
```bash
git init
git add .
git commit -m "Phase 1: native IME foundation"
git branch -M main
git remote add origin https://github.com/YOUR-NAME/YOUR-REPO.git
git push -u origin main
```
Replace the remote URL with your own repository URL.
