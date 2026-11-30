# TV Monitor changelog

Every version, newest first. Downloads are on the [Releases page](https://github.com/FirstMistborn/tv-monitor-releases/releases).

## 1.20 · 30 November 2026

**What your TV can decode, and a phone-page fix.**

**New**
- **Video decoders.** Settings → Graph & units → Connection details (or System panel → Choose items → Video decoders) shows the best hardware decoder for H.264, HEVC, VP9 and AV1: the highest resolution, frame rate and bitrate the TV says it can play. Handy for picking a codec and bitrate limit in Moonlight or another game-streaming app. These are the maker's figures; a TV can still drop frames below them.

**Fixed**
- **Paired phones no longer get locked out.** Before, ten wrong requests a minute from any device on your Wi-Fi locked the phone page for everyone, including phones that were paired properly. Wrong keys are now just turned away; the limit stays on the 6-digit pairing code.

Tested on a Fire TV Stick 4K Max (Fire OS 8) and a TCL Google TV (Android 14); also installed on a Google TV Streamer. If something looks off on your device, please tell me the model.

[Download 1.20](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.20)

## 1.19 · 30 November 2026

**Updates itself from now on, and a clearer overlay.**

**New**
- **In-app updates.** TV Monitor checks the Releases page for a new version once a day when it opens and tells you when one is out. Install it from Settings → Startup → Update; Android asks you to confirm. You can switch the daily check off there too (Check for updates). This is the last version you need to download by hand.
- **Rooted TVs:** Settings → Overlay → Permissions → **Allow on this TV** now uses root when the TV has it, so you don't need ADB debugging or the Settings app. Handy when Settings is blocked to stop Amazon updates. Your root manager asks first; choose Grant. Thanks to the rooted Fire TV user on Reddit who asked for this.

**Changed**
- **More honest 4K / HD verdict.** Video downloads in bursts, so the overlay now judges by the best second of the last ten. Red only shows when the speed stays slow, not for a brief dip. The verdict comes first, and the speeds shown are 10-second averages. The phone page follows the same rule.
- Upload speed is off on the overlay to start with (turn it on under Show in overlay), and the 4K colour now starts at 25 Mb/s.
- If an update doesn't install, the app says why in plain words.

**Tidier**
- On a TV, the main screen leads with your last test.
- Only the button you're on is filled, so it's easier to see where you are.
- Tablets rearrange the screen when you turn them.
- The colour theme moved to Settings → Look & colours.

Tested on a Fire TV Stick 4K Max (Fire OS 8), a Google TV Streamer, a TCL Google TV (Android 14) and a Samsung Galaxy Tab A8. The root option hasn't been tested on a rooted device yet; if you have one, please tell me how it goes. If something looks off on your device, please tell me the model.

[Download 1.19](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.19)

## 1.18 · 27 November 2026

**A cleaner look, and an overlay that holds still.**

**Fixed**
- **Overlay no longer wobbles on TVs.** The speed box kept changing width as the numbers changed. It now stays one size, including when it shows "No internet" or "Back online". Thanks to the Shield user who sent a video.
- **Router ping behind a VPN or firewall app.** The router's address and lag are now read from the real Wi-Fi or cable connection, so the test works with a VPN on.
- **Phones and tablets keep their status bar.** The app sits below it instead of scrolling underneath.
- **Settings buttons no longer get squeezed** on an upright tablet; long rows scroll sideways.

**New**
- **Colour theme:** Dark, Light or Black, under Settings → Graph & units.
- **Results card:** the latest test (download, upload, router and internet ping, jitter) in one place with short verdict badges.
- **App icon** in the header.

**Tidier**
- Less boxed-in layout: live speeds and results sit on the background, with a calmer grey palette and softer download/upload colours.
- The graph has round-number speed labels and a time axis.
- Live speed says "Idle" instead of a big 0 kb/s.
- Messages at the bottom of the screen clear themselves after 10 seconds.
- The overlay hides while the app's own main screen is open, since the same numbers are already on it.
- Shorter help text throughout.

Tested on a Fire TV Stick 4K Max, a Google TV Streamer and a TCL Google TV. The phone and tablet layout was checked on a Samsung Galaxy Tab A8 during the beta, before the last overlay fixes. If something looks off on your device, please tell me the model.

[Download 1.18](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.18)

## 1.17 · 26 November 2026

**Now works on Android phones and tablets.** Same app, same download: it checks what it's running on and lays itself out to suit.

**TVs and Fire Sticks:** nothing changes. Same layout, same remote controls.

**New on phones and tablets**
- **Phones:** an upright, single-column layout made for touch. Tablets keep the wide layout.
- **Easier permissions:** the app opens Android's own settings screens for "Usage access" and "Display over other apps". No PC or ADB needed.
- A new **Phone & tablet** settings section:
  - **Speed in status bar:** live download speed next to the clock.
  - **Data by app counts:** Wi-Fi only, or Wi-Fi and mobile data.
  - **Screen rotation:** upright, sideways or auto-rotate.
  - **Keep screen on** while the app is open.
  - **Drag the overlay:** move the speed box with your finger.

Tested on a Samsung Galaxy Tab A8 (Android 14), a Fire TV Stick 4K Max and a TCL Google TV. The phone layout was tested at phone size on the tablet, and mobile data counting hasn't been tried on a real SIM yet, so if something looks off on your phone, please tell me the model.

[Download 1.17](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.17)

## 1.16 · 26 November 2026

Bug fix release.

- **Fixed:** the app crashed on older Fire TV devices (Fire OS 7 / Android 9, e.g. Fire TV Stick 4K 1st gen, Lite, 3rd gen) when switching to the Full view, and then crashed every time it was opened.
- Heat readout shows "n/a" on Android 9, where the TV doesn't report it.
- If one part of the Full view can't load on a device, it now shows a message instead of closing the app.

**If the app still won't open after updating:** Settings → Applications → Manage Installed Applications → TV Monitor → **Clear data**, then open it again.

[Download 1.16](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.16)

## 1.15 (test) · 25 November 2026

Test version.

- View on phone: live speed, graph and tests from your phone's browser
- Allow on this TV: overlay and data-by-app permissions without a PC on Google TV / Android TV
- Security tidy-up: the phone pairing key is left out of Android backups

[Download 1.15](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.15)

## 1.14 (test) · 25 November 2026

Test version. Adds View on phone, and Allow on this TV (overlay permissions without a PC on Google TV / Android TV). See the README for install steps.

[Download 1.14](https://github.com/FirstMistborn/tv-monitor-releases/releases/tag/v1.14)
