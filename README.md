# شرح صفة الصفوة – Shaykh Hassan al-Hindi – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح صفة الصفوة (في التراجم)](https://www.youtube.com/playlist?list=PLr7X7rIaev6J1o-RBv0Pfuu4siGZTHrhJ)
von فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi): Erläuterung von *Ṣifat al-Ṣafwa* von Ibn al-Jawzi –
Lebensbilder der Gefährten, Nachfolger und frommen Männer und Frauen, Person für Person, auf Arabisch (Fusha).

- **330 Vorträge, rund 135 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), November/Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge (meist der Name der behandelten Person), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 20 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Die Dateinummer ist die Playlist-Position (1–330). Die Folgennummer im Videotitel
weicht ab etwa der Mitte davon ab (die Reihe zählt bis 344; einige Folgen sind nicht in der Playlist).
Rund 30 Titel sind englisch (z. B. „Chapter on the Virtues of the Awliya“), die Vorträge selbst sind arabisch.

## Entstehung

- Audio: yt-dlp 2026.11.23, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
  Die Zeitmarke ist der Start des ersten Segments.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.
- Zeitraum: November/Dezember 2026

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Namen, Orte und
  Überliefererketten sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
