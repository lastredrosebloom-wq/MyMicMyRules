# MyMicMyRules

**Personal voice isolation for Windows microphones**

MyMicMyRules uses a short sample of your voice to reduce other speakers picked up by the same microphone. It processes audio locally through a Windows audio effect on a supported physical microphone.

[Releases](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases) · [Feedback](https://github.com/lastredrosebloom-wq/MyMicMyRules/issues)

## Downloads

[**Preview 1 — инструкция по установке и удалению на русском**](https://github.com/lastredrosebloom-wq/MyMicMyRules/releases/tag/v0.1.0-preview.1)

This test build requires Windows 11 x64 build 26300 or later, one Microsoft LifeCam HD-3000 and administrator rights. Start installation before **24 December 2026, 18:45 UTC**. Keep the installer for removal. A clean installation has not yet been verified.

> [!WARNING]
> The installer is unsigned. It temporarily adds a local driver test certificate to the machine's Root and TrustedPublisher stores, removes trust after driver installation and restarts Windows Audio. Interrupted setup may leave trust in place. Run the same installer again and choose REMOVE for recovery. Do not disable Windows security.

Read the release notes before downloading the EXE under **Assets**. GitHub’s automatic source archives contain only the public documentation.

## What to test

Compare the same microphone with the filter off and on. Try speaking alone, speaking over another person and resuming after a pause. Listen for missing words, changes in your voice and other voices getting through.

Voice isolation can make mistakes. Do not rely on it to verify identity or keep nearby conversations private.

## Feedback

Please include the app version, Windows version, microphone model, calling app and what you heard. Issues are public. Keep personal recordings, voice profiles and private logs out of reports.

This repository hosts release information and feedback. The application source code is private.
