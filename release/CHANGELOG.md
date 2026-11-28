# Streamybox 1.7.3 (10039)

## Deutsch

# Neu in Streamybox 1.7.3

Bild und Wiedergabe
- Filme und Serien mit 23,976, 29,97 oder 59,94 Bildern pro Sekunde laufen jetzt mit genau passender Bildwiederholrate (zum Beispiel 23,976 Hz statt 60 Hz). Kameraschwenks und schnelle Bewegungen ruckeln nicht mehr. Beim Start und Ende eines Videos schaltet der Fernseher dafür kurz um.
- Neues Info-Menü im Player: Der Abschnitt „Bildwiedergabe“ zeigt Bildschirmmodus, angefragte Bildrate, ob die Wiedergabe gleichmäßig läuft, verlorene Bilder und den Versatz zwischen Ton und Bild. Auf Wunsch bleibt eine kleine Statistik während der Wiedergabe eingeblendet.
- 4K-HDR- und Dolby-Vision-Videos aus Streamarr laufen mit voller Bildrate, auch mit Untertiteln. Die Ausgabe-Anzeige im Player zeigt, was der Fernseher tatsächlich bekommt.
- Während ein Video läuft, starten weder Bildschirmschoner noch Standby.
- Die Bedienleiste im Player blendet sich während der Wiedergabe nach ein paar Sekunden wieder von selbst aus.
- App-Wechsel laufen ohne Farbblitz und ohne verlorene Bilder; nach dem Schließen einer App steht der Fokus wieder auf ihrer Kachel.
- Experimentell: 4K mit 100 oder 120 Hz für die Oberfläche über HDMI 2.1 (Einstellungen › Bild › Auflösung). Videos laufen weiterhin mit ihrer eigenen Bildrate.

Ton
- Keine Tonaussetzer mehr bei Dolby Digital und Dolby Digital Plus über HDMI. Ein größerer Tonpuffer fängt kurze Lastspitzen ab; die Lippensynchronität wird dabei ausgeglichen.

Fernbedienung und HDMI-CEC
- Fernseher und AV-Receiver gehen über HDMI-CEC gemeinsam mit der Box an und aus; unter Einstellungen › Geräte lässt sich das pro Gerät einstellen.
- Wird gerade ein anderes HDMI-Gerät gezeigt, gibt die Fernbedienung ihre Tasten an dieses Gerät weiter. Die CEC-Geräte stehen auch im Kontrollzentrum.
- Die Menü-Taste öffnet das Kontrollzentrum. Mit Maus oder Luftmaus: Zeigen setzt den Fokus, Klick bestätigt, Rechtsklick öffnet das Menü oder geht zurück, das Mausrad scrollt.
- Bluetooth-Fernbedienungen: Kopplung, Verbindungsstatus und Tastentest auf einer Seite; einfache Kopplungsbestätigungen für das gerade gewählte Gerät werden direkt beantwortet.

System
- Geplante Neustarts (Einstellungen › System) laufen leise: Fernseher und Receiver bleiben aus und gehen erst beim nächsten Einschalten mit an.
- Streamarr 0.22.1 ist enthalten bzw. kommt als Update. Der Streamarr-Wächter greift nicht mehr ein, solange die App im Vordergrund ist oder abspielt.
- Dieses Update kommt als Systemupdate über Einstellungen › System › Softwareupdate. Die Box startet einmal in die Wiederherstellung; Apps, Profile und Einstellungen bleiben erhalten.
- Bleibt der Bildschirm nach dem Neustart für das Systemupdate länger als 10 Minuten schwarz, ziehe den Netzstecker für 10 Sekunden und stecke ihn wieder ein – die Installation läuft dann weiter.

## English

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
