# AOD Plus — Always-On Display with music controls for Nothing Phone (Nothing OS)

**AOD Plus** is a custom Always-On Display for Android that shows a **music player with playback controls on the lock screen / AOD**: album art, track title, progress and ⏮ ⏯ ⏭ buttons. Made for **Nothing Phone** on **Nothing OS**, and works on other Android 12+ phones. No root needed.

The stock Nothing OS Always-On Display can't control music. AOD Plus replaces it with a black, battery-friendly screen that has the clock, weather, notifications, calendar and a full media player.

<p align="center"><img src="screenshots/dot-matrix-disc-player.jpg" width="300" alt="AOD Plus on Nothing Phone: dot matrix clock, weather, dot battery widget and disc music player with controls"></p>

## Features

- 🎵 **Music player on the AOD**: album art, title, artist, progress, previous / play-pause / next. Works with Spotify, YouTube Music, Apple Music, Deezer, SoundCloud, any app with a media notification
- ⏰ **6 clock styles**: classic, Nothing-style dot matrix, vertical dot matrix, analog dots, iOS 6 gloss, flip clock
- 🎨 **6 player styles**: card, minimal, dotted disc, pill, two iOS 6 skeuomorphic styles
- ✋ **Layout editor**: drag any widget anywhere on the screen
- 🌦 Weather (Open-Meteo, no API key), 🔋 battery and a dot battery widget, 🔔 notification icons, 📅 upcoming calendar events
- 🔋 **Battery saving**: black OLED background, lower refresh rate, event-driven player updates, auto brightness with the light sensor, auto-off timers
- 🛡 Burn-in protection, pocket detection (proximity sensor)
- Show the AOD **only while music is playing** or **always** when the screen turns off
- Double-tap or swipe up to unlock
- Automatic updates inside the app
- English and Ukrainian (follows the phone language)

## Install

1. Download the latest APK from [Releases](../../releases/latest).
2. Open it on your phone and allow installing from this source.
3. Open AOD Plus and grant the permissions in the **Permissions** section:
   - **Notification access**: to read what's playing and control the player
   - **Display over other apps**: to show the AOD when the screen turns off
   - **Unrestricted battery**: so Nothing OS doesn't stop the app
   - Location and calendar are optional (weather, events)
4. **Turn off the stock Always-On Display** (Settings → Display → Always-on display), otherwise both will fight for the screen.

> If “Notification access” is greyed out: App info → ⋮ → **Allow restricted settings**.

## FAQ

**Does it need root?** No.

**Does it work with the stock AOD turned off?** Yes, that's the recommended setup. AOD Plus starts when the screen turns off and doesn't depend on the system AOD.

**Why does the system AOD appear after the music stops?** In the “only while music is playing” mode AOD Plus hands the screen back to the system after the pause timeout. Turn off the stock AOD, or switch the mode to “always”.

**Which phones?** Built and tested on Nothing Phone with Nothing OS. Should work on any Android 12+ phone.

## Updates

The app checks [`update.json`](update.json) and offers new versions itself. All APKs are also in [`apk/`](apk) and in [Releases](../../releases).

---

*Keywords: Nothing Phone AOD music player, Nothing OS always on display media controls, music controls on lock screen, Always-On Display Spotify controls, Glyph-style dot matrix clock, AOD app Android.*
