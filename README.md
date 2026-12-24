# TikTok Live Voice Assistant (Android APK)

**Version:** `1.6.7` (`TikTokVoice.apk` — Compat build)  
**Platform:** Android 8.0+ (API 26+)

An Android assistant for TikTok LIVE hosts, sellers, and creators that reads live viewer comments aloud in real time using natural Malay & English neural voices, speeds up automatically when chat gets busy, routes audio to Bluetooth speakers, filters bad words with a real 1000 Hz censor beep, expands chat shortforms from GitHub Gist, and lets you switch between **Live Product** and **Live Streaming** modes.

> **Download:** [**TikTokVoice.apk**](./TikTokVoice.apk) (45.4 MB)  
> **Website:** [Live Download & Guide Page](https://mirzaarsyad74-cmyk.github.io/TikTokLiveVoice-Releases/)

---

## What This App Can Do

1. **Real-Time TikTok LIVE Comment-to-Speech**
   - Connects via `@username`, TikTok LIVE share link, or Room ID (or share directly from TikTok).
   - Priority queue: **Buyers/Orders** → **Gifts/Follows/Shares** → **Comments**, with **Pause**, **Skip**, and **Clear** controls.

2. **Adaptive Fast Queue**
   - When comments rush in fast, speech automatically scales up (`1.12x` to `1.42x`) while keeping pitch natural, then slows back to `1.0x` when chat calms down.
   - True oldest-comment eviction (cap 15), 25-second stale-comment TTL, and 6-second duplicate-comment collapse.

3. **Live Product & Live Streaming Modes**
   - **Live Product:** Full TikTok Shop support — purchase detection, buyer chime, **Quick Thank You Buyer** card, **Buyers** filter chip, and customizable buyer message template.
   - **Live Streaming:** Cleanly hides and disables all buyer/purchase UI and logic while keeping comments, follows, shares, and gifts active.

4. **Online & 100% Offline Neural Voices**
   - **Online Neural (Edge TTS):** Malay (`ms-MY-YasminNeural`, `ms-MY-OsmanNeural`) and English (`en-SG-LunaNeural`, `en-SG-WayneNeural`, `en-US-AvaMultilingual`, `en-US-AndrewMultilingual`) with Female/Male options.
   - **Offline Sherpa-ONNX:** 24+ downloadable packs (Kokoro-82M, Supertonic 3, KittenTTS, Piper VITS) with language mismatch warnings and instant **Test Voice**.

5. **Bluetooth Speaker Routing & Separate Volume**
   - Auto-switch when a Bluetooth speaker connects, dedicated volume slider, and optional Alarm volume channel so you can mute TikTok while keeping the reader loud.

6. **Bad-Word Filter & Real 1000 Hz Beep**
   - Built-in Malay & English blocked word list. Choose **Replace with Beep** or **Skip Whole Comment**, plus link/emoji skipping and 3s spam cooldown.

7. **Auto-Sync Shortform Dictionary (GitHub Gist)**
   - Expands Malay & English shortforms (e.g., `abg` → `abang`, `brp` → `berapa`) from your GitHub Gist `kamus.txt` automatically on startup and live start.

---

## Quick Setup
1. Download and install [`TikTokVoice.apk`](./TikTokVoice.apk) (allow unknown apps if prompted).
2. On **Home**, pick **Live Product** or **Live Streaming** and paste your TikTok LIVE link or `@username`.
3. In **Settings**, choose your speaker/Bluetooth device, language (`English` or `Melayu`), and Online/Offline voice, then tap **Test Voice**.
4. Tap **Start Assistant** and go live.
