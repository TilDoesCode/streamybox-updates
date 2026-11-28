# New in Streamybox 1.7.3

Picture and playback
- Films and series at 23.976, 29.97 or 59.94 frames per second now play at the exactly matching refresh rate (for example 23.976 Hz instead of 60 Hz). Camera pans and fast motion no longer judder. The TV briefly switches modes when a video starts and ends.
- New info menu in the player: the "Frame pacing" section shows the display mode, the requested frame rate, whether playback is even, dropped frames and the offset between sound and picture. If you like, a small statistics overlay stays visible while you watch.
- 4K HDR and Dolby Vision videos from Streamarr play at their full frame rate, also with subtitles. The player's output badge shows what the TV actually receives.
- No screensaver or standby starts while a video is playing.
- The player's controls hide by themselves again a few seconds into playback.
- Switching apps no longer flashes a colour or drops frames; after closing an app, focus returns to its tile.
- Experimental: 4K at 100 or 120 Hz for the interface over HDMI 2.1 (Settings › Picture › Resolution). Videos still play at their own frame rate.

Sound
- No more audio dropouts with Dolby Digital and Dolby Digital Plus over HDMI. A larger audio buffer absorbs short load peaks; lip sync is compensated.

Remote and HDMI-CEC
- The TV and AV receiver turn on and off together with the box over HDMI-CEC; Settings › Devices lets you choose this per device.
- While another HDMI device is shown, the remote passes its buttons to that device. The CEC devices are also listed in the Control Center.
- The Menu button opens the Control Center. With a mouse or air mouse: pointing moves focus, click confirms, right click opens the menu or goes back, the wheel scrolls.
- Bluetooth remotes: pairing, connection status and button test on one page; simple pairing confirmations for the device you just selected are answered directly.

System
- Scheduled restarts (Settings › System) are quiet: the TV and receiver stay off and only come on with the next power-on.
- Streamarr 0.22.1 is included or arrives as an update. The Streamarr watchdog no longer steps in while the app is in front or playing.
- This update arrives as a system update through Settings › System › Software update. The box restarts into recovery once; apps, profiles and settings are kept.
- If the screen stays black for more than 10 minutes after the restart for the system update, unplug the power for 10 seconds and plug it back in – the installation then continues.
