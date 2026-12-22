# MyMicMyRules

**Personal voice isolation for Windows microphones**

MyMicMyRules uses a short sample of your voice to reduce other speakers picked up by the same microphone. It processes audio locally through a Windows audio effect on a supported physical microphone.

[Releases](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases) · [Feedback](https://github.com/lastredrosebloom-wq/MyMicMyRules/issues)

## Downloads

[**Preview 5 — графическая установка, удаление и диагностика на русском**](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.5)

Choose a default microphone in Windows, then open the EXE from **Assets**. Preview 5 checks the input automatically. Review the device and the test certificate warning before clicking **Установить**. If setup fails, click **Копировать отчёт** and review the report for personal information before sharing it.

Windows 11 x64 build 26100 or later is required. Setup configures one input. Four-channel input at 48 kHz with 10 ms packets is experimental. A compatible format does not guarantee that Windows will offer the effect. Installation and removal on a clean PC still need testing.

> [!WARNING]
> The installer is unsigned. Administrator rights are required for installation. Setup temporarily adds a test certificate to the machine's Root and TrustedPublisher stores, removes trust after driver installation and restarts Windows Audio. Interrupted setup may leave trust in place. Reopen the installer for recovery. Do not disable Windows security. Start installation before **22 March 2027, 19:53 UTC**.

### Uninstall

Restore the original audio enhancement and exit the app from the tray. For Preview 5, use **Settings → Apps → Installed apps → MyMicMyRules Preview 5 → Uninstall**. Voice profiles are preserved.

For Preview 1–4, use the matching installer from [Releases](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases) to remove the previous version before installing Preview 5. If the previous setup rolled back successfully, no removal is needed.

GitHub's automatic source archives contain only the public documentation.

## What to test

Compare the same microphone with the filter off and on. Try speaking alone, speaking over another person and resuming after a pause. Listen for missing words, changes in your voice and other voices getting through.

Voice isolation can make mistakes. Do not rely on it to verify identity or keep nearby conversations private.

## Feedback

Please include the app version, Windows version, microphone type, audio format, calling app and what you heard. Issues are public. Keep personal recordings, voice profiles and private logs out of reports.

This repository hosts release information and feedback. The application source code is private.
