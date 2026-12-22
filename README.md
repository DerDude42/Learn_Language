# Learn_Language

Spanisch-Lern-App als eine einzige HTML-Datei (`index.html`), läuft direkt im Browser bzw. über GitHub Pages:
https://derdude42.github.io/Learn_Language/

## Funktionen
- **Bücher:** kurze Kleinkinderbücher zum Lesen, Wörter antippen für Bedeutung und Aussprache, Vorlesen (Deutsch → Spanisch, Spanisch → Deutsch, nur eine Sprache), seitenweise oder als Komplettansicht am Stück. Eigene Texte auf Spanisch oder Deutsch hinzufügen; deutsche werden zum Lernen ins Spanische übersetzt, spanische auf Wunsch ins Deutsche.
- **Karteikarten:** Wiederholung nach Anki-Prinzip, Tipp mit erstem Buchstaben und Unterstrichen, beherrschte Wörter werden aussortiert.
- **Schreiben:** Wörter tippen, Sondertasten für á é í ó ú ñ ü ¿ ¡.
- **Sätze schreiben:** ganze Sätze aus den Büchern als Übersetzung (Deutsch → Spanisch) oder Diktat, mit Markierung falscher Wörter und eigenem Wiederholungsplan.
- **Konjugieren:** Präsens, regelmäßige und wichtige unregelmäßige Verben.
- **Aussprache:** 8 Laut-Themen (r/rr, Betonung, ñ, s/z/c, j/g, ll/y, b/v/d, Vokale) mit Regel, Hörtest mit Minimalpaaren und Nachsprechen; Mikrofon-Aufnahme mit Vergleich „Original + ich“, langsamer Wiedergabe und optionaler automatischer Prüfung mit Whisper (transformers.js, lokal im Browser; Wort- und Lautvergleich), auch auf Karten, im Leser und bei mündlichen Prüfungsaufgaben.
- **Prüfung (DELE-Format):** eigene Übungsaufgaben für A1, A2 und B1 im Format der DELE-Prüfungen (Lesen, Hören, Schreiben, Sprechen) mit Fortschrittsbalken je Niveau und Bestehens-Schätzung nach DELE-Regel (je Gruppe mind. 60 %). Keine Originalaufgaben des Instituto Cervantes.
- **Grammatik:** 10 Themen für Anfänger (Artikel, Mehrzahl, Adjektive, ser/estar, Präsens, Verneinung, Fragen, gustar, hay/está, Besitz) mit Erklärung, Beispielen zum Anhören und Übungen.
- **Wortliste:** Suche, Lernstand, Fortschritt sichern/übertragen.

Der Lernfortschritt wird nur im Browser gespeichert (localStorage). Sprachausgabe über die Stimme des Browsers/Geräts.

## Übersetzer
Eigene Texte (Spanisch → Deutsch und Deutsch → Spanisch) werden wahlweise übersetzt:
- **Auf dem Gerät:** [OPUS-MT](https://huggingface.co/Helsinki-NLP) der Universität Helsinki (Apache-2.0) über transformers.js (Apache-2.0). Modell und Bibliothek liegen im Repo unter `models/` und `lib/`. Im Menü (☰) wird der Übersetzer wie ein Sprachpaket einmalig geladen (ca. 115 MB je Richtung) und im Browser gespeichert, danach ohne Tageslimit. Für eine spätere App können beide Ordner direkt mitgepackt werden.
- **Online:** Schnittstelle von [MyMemory](https://mymemory.translated.net/doc/spec.php), ohne Schlüssel, mit Tageslimit. Der Text wird dabei an den Dienst geschickt.

DeepL lässt sich nicht direkt aus dem Browser aufrufen und bräuchte einen eigenen Zwischenserver.

## Sprachausgabe
Standard ist eine natürliche **Piper**-Stimme, die per [vits-web](https://github.com/diffusionstudio/vits-web) (MIT) und ONNX Runtime direkt im Browser läuft. Das Stimmmodell (ca. 20–110 MB je nach Stimme) wird einmalig von Hugging Face geladen und im Browser gespeichert (Origin Private File System), danach offline nutzbar. Ist sie nicht verfügbar, spricht die Browserstimme.

**Lizenzhinweis für eine spätere App-Veröffentlichung:** Die Phonemisierung basiert auf eSpeak NG (GPL-3.0), die Stimmmodelle haben je eigene Lizenzen (siehe jeweilige MODEL_CARD unter rhasspy/piper-voices). Vor einer Veröffentlichung prüfen.
