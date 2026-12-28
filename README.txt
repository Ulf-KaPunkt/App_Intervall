INTERVALLTIMER – Version 2
========================

Bereitstellung:
Alle fünf Web-Dateien gemeinsam in einen eigenen Ordner auf der vorhandenen
GitHub-Pages-Website kopieren. Der Ordnername kann frei gewählt werden.
Die App verwendet ausschließlich relative Pfade und benötigt weder Server-
Backend noch externe Bibliotheken.

Start:
index.html öffnen bzw. nach Veröffentlichung den Ordner im Browser aufrufen.
Auf iPhone kann die App in Safari über Teilen > Zum Home-Bildschirm installiert werden.

Workouts:
- Workout-Name eingeben, Vorbereitung, Anzahl, Übungsdauer und Pause einstellen.
- Optional einzelne Übungen benennen und ihre Dauer festlegen.
- Workout speichern; anschließend über die Auswahlliste wieder aufrufen.
- + Neu erstellt weitere Profile. Duplizieren legt eine Kopie an.
- Zwischen Übungen gibt es die eingestellte Pause, nach der letzten nicht.
- In den letzten fünf Sekunden jeder Phase ertönt je Sekunde ein kurzer,
  dünnerer Signalton. Die kräftigen Töne beim Phasenwechsel bleiben erhalten.

Daten:
Die Workouts und Einstellungen liegen im lokalen Speicher des Browsers.
Sie werden nicht zwischen Geräten synchronisiert. Löschen der Browserdaten
kann die Profile löschen. Eine andere URL/Origin kann separate Daten haben.
Nach dem ersten Online-Aufruf kann die installierte Web-App offline laden.

Mobil:
Die App versucht den Bildschirm während des Workouts wach zu halten und
verwendet kurze Signaltöne. Die Wiedergabe im Stummmodus, die Lautstärke
und der Wachhaltezugriff hängen von iOS/Android, Browser und Geräteeinstellungen
ab. Ein gesperrtes Gerät kann Web-Apps anhalten; die Zeit wird beim erneuten
Öffnen anhand der real vergangenen Zeit abgeglichen.
