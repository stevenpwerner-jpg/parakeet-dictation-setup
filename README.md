# Talk to your Mac instead of typing

Free, private, on-device dictation for macOS — powered by **NVIDIA Parakeet** and **OpenAI Whisper**, both running entirely on your own machine. No account, no subscription, no cloud. Nothing you say is ever uploaded anywhere.

Built for people whose accent, industry jargon, or client names keep getting mangled by ordinary dictation.

---

## Install it (2 minutes)

**1. Download the app**

→ **https://github.com/VocaHQ/vocamac/releases**

Grab the newest `VocaMac-x.x.x-arm64.dmg`, open it, drag **VocaMac** to your **Applications** folder.

It's signed and notarized by Apple, so macOS opens it without any security warnings.

*Terminal person? `brew tap vocahq/vocamac && brew install --cask vocamac`*

**2. Grant three permissions, then restart the app**

System Settings → Privacy & Security → turn VocaMac **on** for **Microphone**, **Accessibility**, and **Input Monitoring**.

> ### ⚠️ Then quit VocaMac completely and reopen it.
>
> The app checks permissions once, at launch. Grant them while it's running and it never notices — your dictation key will do nothing, forever, no matter what else you change. The restart takes five seconds and saves you an hour.

**3. Turn on Parakeet**

Settings → Model → under **Parakeet**, download **Parakeet v3 (Multilingual)** (~700 MB).

That's NVIDIA's engine running on your Mac's Neural Engine. It's the fast one, and it handles 25 European languages.

> **Apple Silicon required.** Check  → About This Mac → Chip. If it says Intel, Parakeet won't run — use Whisper instead (Settings → Model → **Large v3 Latest (Compact)**, 626 MB). Everything else on this page still applies.

**4. Set your key**

Settings → Hotkey → Record → press the key you want. Right Option or F5 are good picks. Set **Activation** to *Single press toggle* if you dictate in long stretches.

Now press it anywhere and talk.

---

## Then find the engine that hears *you* best

There is no single best speech engine. Which one handles your voice is a question only your voice can answer — and it takes six minutes to answer it properly instead of guessing.

**→ [Full setup + the 6-minute engine test](SETUP.md)**

That guide covers:

- **The Language picker** — why "Auto" can wreck an accented sentence, and when to force English
- **Custom Vocabulary** — the single highest-leverage setting here. Hand Whisper a list of your names, clients, and industry terms and watch the errors that annoy you most disappear. (Parakeet doesn't support this; Whisper does.)
- **A controlled A/B test** — one fixed paragraph, built from the sounds that shift most in accented English, read across four engine configurations so you can actually score them
- **What to do when it stops working** — including the log file that names the problem outright

---

## Why this exists

Most people never test their dictation setup. They try whatever's in front of them, it mishears them a few times, and they conclude dictation "doesn't work for people like me."

It works fine. It usually just needed the right engine and a vocabulary list.

---

## Credits

The app is [**VocaMac**](https://github.com/VocaHQ/vocamac) by the VocaHQ team — free and open source. This repo is just the setup guide and the test; all credit for the software goes to them.

Engines: [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) via [FluidAudio](https://github.com/FluidInference/FluidAudio) · [OpenAI Whisper](https://github.com/openai/whisper) via [WhisperKit](https://github.com/argmaxinc/WhisperKit).
