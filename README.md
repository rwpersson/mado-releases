# Mado Browser — Downloads

**Mado** (窓) is a world-space XR web browser for **Meta Quest 3 / 3S** — spatial multi-window
browsing with a built-in Japanese & Chinese IME, plus a bundled Japanese **pitch-accent + text-to-speech
reading tool** (select Japanese text → *Look up* → pitch graph, word labels, and spoken audio, all
on-device). Built on the open-source [OpenWebView](https://github.com/rwpersson/OpenWebView-Unity) engine.

This repository hosts the **downloadable build** (the app's source is private). Get the latest APK from
the **[Releases page »](../../releases/latest)**

## Install on a Quest 3 / 3S (sideload)

Mado isn't on the Meta Store yet, so it's installed as a sideloaded APK.

**With [SideQuest](https://sidequestvr.com) (easiest):**
1. Enable **Developer Mode** on your Quest (Meta Horizon phone app → your headset → Developer Mode) and
   install SideQuest on your PC.
2. Download `MadoBrowser.apk` from the [latest release](../../releases/latest).
3. Connect the headset over USB, then in SideQuest use **Install APK from folder** and pick the APK.
4. Launch Mado from your library under **Apps → Unknown Sources**.

**With adb:**
```
adb install -r MadoBrowser.apk
```

**Requirements:** Meta Quest 3 or 3S (Horizon OS).

## Credits

- **Speech synthesis:** [VOICEVOX](https://voicevox.hiroshiba.jp) — voice **VOICEVOX:玄野武宏(CV:ガロ)**.
  Each VOICEVOX character has its own 利用規約.
- **Pitch-accent rules** adapted from [Dōgen's Japanese Phonetics course](https://www.patreon.com/cw/dogen),
  shared with his kind permission.
- **Web engine:** [OpenWebView](https://github.com/rwpersson/OpenWebView-Unity) (MIT).

© Reid Persson.
