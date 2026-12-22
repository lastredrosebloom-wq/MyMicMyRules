# MyMicMyRules

**Personal voice isolation for Windows microphones**

MyMicMyRules uses a short sample of your voice to reduce other speakers picked up by the same microphone. It processes audio locally through a Windows audio effect on a supported physical microphone.

[Releases](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases) · [Feedback](https://github.com/lastredrosebloom-wq/MyMicMyRules/issues)

## Downloads

[**Preview 4 — проверка микрофона, установка и удаление на русском**](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.4)

Preview 4 adds experimental support for **four-channel inputs at 48 kHz with 10 ms packets**. It filters one active channel and sends the same isolated voice to all four channels. This path has been tested with synthetic audio and the real model. Physical four-channel hardware still needs testing.

Select your preferred microphone as the default Windows input before setup. No particular microphone brand is required. Use the installer’s `--check` option to check the input format without installing a driver. A format match does not guarantee that your audio driver will support the effect. The installer configures one input. Compatibility with other physical microphones and a clean install remain unverified.

Windows 11 x64 build 26100 or later is required. The test certificate is valid for 90 days from signing. Start installation before **22 March 2027, 19:53 UTC**. Keep the installer for removal. If you already installed [Preview 1](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.1), [Preview 2](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.2) or [Preview 3](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.3), use its original installer to remove it first.

> [!WARNING]
> The installer is unsigned. Installation requires administrator rights. It temporarily adds a local driver test certificate to the machine's Root and TrustedPublisher stores, removes trust after driver installation and restarts Windows Audio. Interrupted setup may leave trust in place. Run the same installer again and choose REMOVE for recovery. Do not disable Windows security.

Read the release notes before downloading the EXE under **Assets**. GitHub’s automatic source archives contain only the public documentation.

## What to test

Compare the same microphone with the filter off and on. Try speaking alone, speaking over another person and resuming after a pause. Listen for missing words, changes in your voice and other voices getting through.

Voice isolation can make mistakes. Do not rely on it to verify identity or keep nearby conversations private.

## Feedback

Please include the app version, Windows version, microphone type, audio format, calling app and what you heard. Issues are public. Keep personal recordings, voice profiles and private logs out of reports.

This repository hosts release information and feedback. The application source code is private.
