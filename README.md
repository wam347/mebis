# mebis-Kurse

Kurse für die mebis Lernplattform (Moodle, BayernCloud Schule).

## Arbeitsteilung

| Wer | Macht was | Ordner |
|---|---|---|
| Claude | Konzept, Inhalte, Fragen, Bild-Prompts | `konzept/` |
| ChatGPT | Bilder nach den Prompts | `bilder/chatgpt/` |
| Antigravity | Import-Dateien bauen (Moodle-XML, HTML, Vorlage, Anleitung) | `build/` |

Antigravity liest `AGENTS.md`.

## Kurse

- **LF3 – 3.8 Grundlagen der Daten- und Netzwerksicherheit** (FISI, 180 min) – `konzept/kurs-konzept.md`

## Ablauf

1. Bilder aus `konzept/bild-prompts-chatgpt.md` in ChatGPT erzeugen → `bilder/chatgpt/`
2. Antigravity: „Lies AGENTS.md und baue alle Dateien für den Kurs 3.8 in build/."
3. In mebis nach `build/ANLEITUNG-IMPORT.md` importieren.
