# AOD Plus — Always-On Display with music controls for Nothing Phone (Nothing OS)

**AOD Plus** is a custom Always-On Display for Android that shows a **music player with playback controls on the lock screen / AOD**: album art, track title, progress and ⏮ ⏯ ⏭ buttons. Made for **Nothing Phone** on **Nothing OS**, and works on other Android 12+ phones. No root needed.

The stock Nothing OS Always-On Display can't control music. AOD Plus replaces it with a black, battery-friendly screen that has the clock, weather, notifications, calendar and a full media player.

<p align="center">
  <img src="screenshots/aod-player.jpg" width="260" alt="AOD Plus on Nothing Phone (4a): dot matrix clock, weather, dot battery widget, disc music player with controls and the fingerprint circle">
  <img src="screenshots/layout-editor.jpg" width="260" alt="AOD Plus layout editor: drag and resize widgets">
  <img src="screenshots/settings.jpg" width="260" alt="AOD Plus settings: clock and player styles with previews">
</p>

## Features

- 🎵 **Music player on the AOD**: album art, title, artist, progress, previous / play-pause / next. Works with Spotify, YouTube Music, Apple Music, Deezer, SoundCloud, any app with a media notification
- ⏰ **6 clock styles**: classic, Nothing-style dot matrix, vertical dot matrix, analog dots, iOS 6 gloss, flip clock
- 🎨 **6 player styles**: card, minimal, dotted disc, pill, two iOS 6 skeuomorphic styles
- ✋ **Layout editor**: drag any widget anywhere on the screen and resize it (pinch or − / +)
- 👆 **Fingerprint unlock straight from the AOD**: a circle marks the under-display sensor, touch it to unlock
- 🌦 **Weather from your phone's weather app** (read from its notification, e.g. Google's weather card), otherwise Open-Meteo with no API key
- 🔋 Battery and a dot battery widget, 🔔 notification icons, 📅 upcoming calendar events
- 🔋 **Battery saving**: black OLED background; while no music plays the screen redraws only when the minute changes, at the lowest refresh rate; event-driven player updates, auto brightness with the light sensor, auto-off timers
- 🛡 Burn-in protection, pocket detection (proximity sensor)
- Show the AOD **only while music is playing** or **always** when the screen turns off
- Double-tap or swipe up to exit
- ⚫ **Settings that look like Nothing OS**: grey cards, the Ndot headline font, Nothing-style switches (or a classic look, one tap away)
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

**Can I unlock with my fingerprint from the AOD?** Yes. Touch the circle over the sensor: Android shows its fingerprint prompt and the phone unlocks. The circle's position is known for the Nothing Phone (4a) and for phones that publish their sensor position; you can turn the circle off in settings.

**Does it drain the battery?** More than the stock AOD: an app can't use the panel's low-power AOD mode, so AOD Plus keeps the screen on at minimum brightness. To keep it low, the screen is black, refreshes at the lowest rate and only redraws once a minute while no music plays.

**Which phones?** Built and tested on Nothing Phone (4a) with Nothing OS. Should work on any Android 12+ phone.

## Updates

The app checks [`update.json`](update.json) and offers new versions itself. All APKs are also in [`apk/`](apk) and in [Releases](../../releases).

---

*Keywords: Nothing Phone AOD music player, Nothing OS always on display media controls, player control on AOD, music controls on lock screen, Always-On Display Spotify controls, fingerprint unlock from AOD, Glyph-style dot matrix clock, AOD app Android, Nothing Phone 4a.*
