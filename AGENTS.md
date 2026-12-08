# Arbeitsanweisung für Antigravity (und andere Coding-Agenten)

Dieses Repo enthält mebis-Kurse (mebis = Moodle in der BayernCloud Schule).
Rollen: **Claude** schreibt Konzept und Inhalte (`konzept/`), **ChatGPT** liefert Bilder (`bilder/chatgpt/`), **du (Antigravity)** baust daraus importierbare Dateien in `build/`.

## Quelle der Wahrheit

- `konzept/kurs-konzept.md` – Kursaufbau, Texte, Aufgaben, Fragenpool, Glossar, Bewertung
- `konzept/bild-prompts-chatgpt.md` – Dateinamen der Bilder
- `bilder/infografiken/` und `bilder/chatgpt/` – Bilder

Inhalte **nicht** frei erfinden oder fachlich verändern. Wenn im Konzept etwas fehlt oder widersprüchlich ist: in `build/OFFENE-FRAGEN.md` notieren statt raten.

## Was du bauen sollst (`build/`)

1. **`fragen-3.8.xml`** – Moodle-XML mit allen Fragen aus Abschnitt 5 des Konzepts
   - Kategorien als `<question type="category">` mit `$course$/top/3.8/0-Schutzziele` usw.
   - Fragetypen: `multichoice` (single true/false je nach Frage), `truefalse`, `matching`, `numerical`, `calculated` (mit `<dataset_definitions>` und mindestens 10 Datensätzen).
   - Dezimalzahlen im XML mit Punkt, im Fragetext mit Komma.
   - Jede Frage mit `<generalfeedback>` (Erklärung aus dem Konzept), Antworten bei multichoice mischen.
   - Mit `xmllint --noout` validieren.
2. **`glossar-3.8.xml`** – Moodle-Glossar-Exportformat (`<GLOSSARY><INFO><ENTRIES>…`) mit den Einträgen aus Abschnitt 6.
3. **`seiten/`** – je Textseite eine HTML-Datei (nur Body-Inhalt, kein `<html>`/`<head>`), einfache Struktur: `<h3>`, `<p>`, `<ul>`, `<table class="table">`. Bilder als Platzhalter `<!-- BILD: dateiname.png -->` markieren, weil Bilder in mebis über den Editor hochgeladen werden.
   - `00-auftrag-bergblick.html`, `01-raid.html`, `02-backup.html`, `03-netzwerk.html`, `04-verfuegbarkeit.html`, `05-merksatz.html`
4. **`beratungsprotokoll-vorlage.pptx`** – DIN A4 hochkant, Schrift Calibri 14, eine Folie pro Teil (siehe Konzept Abschnitt 7), mit Linien/Feldern zum Ausfüllen. Z. B. mit `python-pptx` erzeugen.
5. **`ANLEITUNG-IMPORT.md`** – Schritt-für-Schritt für die Lehrkraft:
   Kurs anlegen → Abschnitte benennen → Fragen importieren (Fragensammlung → Import → Moodle-XML) → Glossar anlegen und importieren → Textseiten anlegen und HTML einfügen (Editor: Quellcode-Ansicht) → Bilder einfügen → Tests anlegen und Fragen aus Kategorien hinzufügen (Abschlusstest: 10 Zufallsfragen) → Aufgabe mit Vorlage → Einstellungen aus Konzept Abschnitt 8.

### Optional, Stufe 2
Eine vollständige Kurssicherung (`.mbz`) nur nach Rückfrage bauen – Format ist komplex und muss zur mebis-Moodle-Version passen.

## Regeln

- Dateinamen: nur Kleinbuchstaben, Ziffern, `-`, keine Umlaute/Leerzeichen.
- Keine echten Personen- oder Schülerdaten ins Repo.
- Commit-Nachrichten auf Deutsch, kurz.
