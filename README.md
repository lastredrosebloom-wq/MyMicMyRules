# MyMicMyRules

**Personal voice isolation for Windows microphones**

MyMicMyRules uses a short sample of your voice to reduce other speakers picked up by the same microphone. It processes audio locally through a Windows audio effect on a supported physical microphone.

[Releases](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases) · [Feedback](https://github.com/lastredrosebloom-wq/MyMicMyRules/issues)

## Downloads

[**Скачать Preview 10 для Windows x64**](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/download/v0.1.0-preview.10/MyMicMyRules-0.1.0-preview.10-win-x64.exe) · [Установка и диагностика](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.10)

Choose a default microphone in Windows, then run the downloaded EXE. Preview 10 checks the input automatically. Review the device and the test certificate warning before clicking **Установить**. If setup fails, click **Копировать отчёт** and review the report for personal information before sharing it.

Windows 11 x64 build 26100 or later is required. Setup configures one input. Four-channel input at 48 kHz with 10 ms packets is experimental. A compatible format does not guarantee that Windows will offer the effect. Installation and removal on a clean PC still need testing.

> [!WARNING]
> The installer is unsigned. Administrator rights are required for installation. Setup temporarily adds a test certificate to the machine's Root and TrustedPublisher stores, removes trust after driver installation and restarts Windows Audio. Interrupted setup may leave trust in place. Reopen the installer for recovery. Do not disable Windows security. Start installation before **22 March 2027, 20:29 UTC**.

### Set up your voice

The app opens automatically after installation. To reopen the wizard, choose **MyMicMyRules Preview** from Start.

1. Check your default microphone. Keep an existing profile or continue to the recording step.
2. Click **Начать запись** and speak for eight seconds in a quiet room. You can also import a WAV, MP3 or FLAC file.
3. Click **Параметры звука** and select your input. Note the original Audio enhancements setting, choose **MyMicMyRules**, then return to the wizard and click **Готово**. Test your microphone.

Keep the app running in the system tray. Without a running app and a voice profile, the selected effect may produce silence. To launch at sign-in, right-click the tray icon and choose **Start with Windows**.

### Uninstall or upgrade

Restore the original audio enhancement and exit the app from the tray. Before upgrading from Preview 5 or later, use **Settings → Apps → Installed apps → MyMicMyRules Preview → Uninstall**. Voice profiles are preserved.

For Preview 1–4, run your original installer to uninstall. If the previous setup rolled back successfully, no removal is needed.

GitHub's automatic source archives contain only the public documentation.

### Diagnostics

Preview 10 includes both tools. Right-click the tray icon and choose **Проверить микрофон…** or **Проверить ускорители…**. If no suitable NPU is available, the app compares CPU and GPU performance when preparing your voice profile. The saved report shows the timings, the selected device and AVX-512 and NPU checks. To report silence, record 15–30 seconds of speech, stop recording and choose **Сохранить диагностику…** before exiting. Review the text before sharing.

## What to test

Compare the same microphone with the filter off and on. Try speaking alone, speaking over another person and resuming after a pause. Listen for missing words, changes in your voice and other voices getting through.

Voice isolation can make mistakes. Do not rely on it to verify identity or keep nearby conversations private.

## Feedback

Please include the app version, Windows version, microphone type, audio format, calling app and what you heard. Issues are public. Keep personal recordings, voice profiles and private logs out of reports.

This repository hosts release information and feedback. The application source code is private.
