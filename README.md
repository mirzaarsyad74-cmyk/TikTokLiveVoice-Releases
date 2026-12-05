# TikTok Live Voice Assistant (Android APK)

**Version:** `1.6.7` (`TikTokVoiceCompat.apk`)  
**Platform:** Android 8.0+ (API 26+)

An Android assistant for TikTok LIVE hosts and sellers that reads live viewer comments aloud in real time using natural Malay & English neural voices, routes audio to Bluetooth speakers, filters bad words with a real censor beep, expands chat shortforms automatically from GitHub Gist, and thanks buyers, gifters, followers, and sharers.

> **Download:** [**TikTokVoiceCompat.apk**](./TikTokVoiceCompat.apk) (~45.4 MB)  
> **GitHub Page:** [Live Download & Guide Page](https://mirzaarsyad74-cmyk.github.io/TikTokLiveVoice-Releases/)

---

## What Functions Does This APK Have?

1. **Real-Time TikTok LIVE Comment-to-Speech**
   - Connects directly to any active TikTok LIVE stream via `@username`, TikTok LIVE share link, or Room ID.
   - Reads incoming comments aloud with priority queueing (**Buyers/Orders** → **Gifts/Follows/Shares** → **Comments**).
   - Live **Pause**, **Skip**, and **Clear** voice queue controls plus live viewer, comment, and buyer counters.

2. **Online & 100% Offline Neural Voice Engines**
   - **Online Neural (Edge TTS):** Malay (`ms-MY-YasminNeural`, `ms-MY-OsmanNeural`) and English (`en-SG-LunaNeural`, `en-SG-WayneNeural`, `en-US-AvaMultilingual`, `en-US-AndrewMultilingual`) with Female/Male selection.
   - **Offline Sherpa-ONNX (Works Offline After Download):** 24+ downloadable voice packs including **Supertonic 3** (MY/ID & EN), **Piper VITS** (MY/ID News Female, US/UK Female & Male), **KittenTTS**, and **Kokoro**, with Female/Male filter chips, a 2-column grid picker, and instant **Test Voice**.

3. **Bluetooth & Speaker Routing**
   - Route TTS audio directly to your phone speaker or paired Bluetooth speaker/earbuds.
   - Includes **Auto-switch to Bluetooth**, **Refresh Devices**, and a dedicated **Volume** slider.

4. **Auto-Syncing Shortform Dictionary (GitHub Gist)**
   - Automatically expands Malay & English chat abbreviations (e.g., `abg` → `abang`, `brp` → `berapa`) before speaking.
   - Syncs automatically from your configured GitHub Gist `kamus.txt` URL on app launch and every time you tap **Start Assistant**, with a manual **Sync from Gist Now** button in the **Filter** tab. Keeps your saved local dictionary when offline.

5. **Bad-Word Filter & Real 1000 Hz Censor Beep**
   - Built-in + custom Malay & English blocked word list.
   - Choose **Replace with Beep** (plays a real 1000 Hz censor beep tone over the censored word) or **Skip Whole Comment**.
   - Optional filters for links, emoji-only comments, 3-second spam cooldown, and reading viewer usernames.

6. **Real-Time Buyer, Gift, Follow & Share Thank-You**
   - Automatically thanks buyers, gifters, followers, and sharers using customizable Malay or English templates and an optional buyer chime.
   - Includes a **Quick Thank-You Buyer** trigger on the **Home** tab for manual order shoutouts.

---

## How to Use

### Step 1: Install the APK
1. Download [`TikTokVoiceCompat.apk`](./TikTokVoiceCompat.apk) on your Android phone.
2. Open the downloaded file and allow **Install unknown apps** if Android prompts you.
3. Open **TikTok Live Voice** and grant audio/notification permissions if requested.

### Step 2: Choose Your Voice & Speaker (**Settings** Tab)
1. Select **Language** (`English` or `Melayu`).
2. Choose **Voice Engine**:
   - **Online Neural** (requires internet, lightweight, instant).
   - **Offline Sherpa-ONNX** (tap a voice card in the grid to download it once, filter by **All / Female / Male**, then tap **Test Voice**).
3. Select your **Audio Output Device** (Phone Speaker or connected Bluetooth speaker) and set the **Volume**.

### Step 3: Set Up Filters & Shortform Auto-Sync (**Filter** Tab)
1. *(Optional)* Enter or keep your GitHub Gist raw URL (`kamus.txt`) — it auto-syncs whenever you open the app or start LIVE, or tap **Sync from Gist Now**.
2. Choose **Replace with Beep** or **Skip Whole Comment**, and test your filter with the built-in bleep tester.

### Step 4: Go LIVE (**Home** Tab)
1. Paste your TikTok LIVE link or enter your `@username` (or share your LIVE directly from the TikTok app to **TikTok Live Voice**).
2. Tap **Start Assistant**.
3. Once connected, viewer comments, gifts, follows, shares, and buyer thank-yous will be spoken aloud automatically. Use **Pause**, **Skip**, or **Clear** anytime from the **Home** tab.
