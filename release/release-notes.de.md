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
