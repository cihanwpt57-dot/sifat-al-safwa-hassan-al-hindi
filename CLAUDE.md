# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen (Fusha) Erläuterung von *Ṣifat al-Ṣafwa* von
Ibn al-Jawzi durch فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi) (330 Vorträge, rund 135 Stunden Audio (vollständig)): Lebensbilder der
Gefährten, Nachfolger und frommen Männer und Frauen. Der Nutzer fragt meist auf Deutsch.
Vom selben Sprecher: `shamail-hassan-al-hindi` (Shama'il al-Tirmidhi).

## Wo was steht

- `vortraege/<playlist-nr>-….md` – ein Vortrag pro Datei; der Titel (meist der Name der Person,
  z. B. „المقداد بن عمرو“, „عائشة بنت أبي بكر الصديق“) steht in der ersten Zeile und in `INHALT.md`.
- Die Folgennummer im Videotitel weicht von der Playlist-Position ab; maßgeblich ist die Playlist-Position.
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Für eine Person zuerst in `INHALT.md` bzw. `vortraege.json` nach dem Namen suchen. Wird sie in
  einem anderen Lebensbild erwähnt, im Text suchen (ohne Vokalzeichen, Namensteile einzeln probieren).
- Whisper schreibt Hamza und Ta marbuta nicht immer einheitlich (أ/ا, ة/ه) – Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen; Namen zusätzlich in Umschrift.
- Nenne zu jeder Aussage den Vortrag (Nummer und Titel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler, besonders bei
  Namen. Erkennbare Fehler stillschweigend richtig deuten, bei Unklarheit darauf hinweisen.
  Nichts erfinden, was nicht im Transkript steht.
