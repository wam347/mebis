# Kurskonzept: LF3 – 3.8 Grundlagen der Daten- und Netzwerksicherheit

| | |
|---|---|
| **Zielgruppe** | Fachinformatiker/innen für Systemintegration (FISI), Lernfeld 3 |
| **Plattform** | mebis Lernplattform (Moodle, BayernCloud Schule) |
| **Umfang** | 180 Minuten (4 × 45 min) |
| **Grundlage** | 5 Infografiken in `bilder/infografiken/` |
| **Methode** | Handlungsszenario: Die Klasse berät einen Kunden und füllt Schritt für Schritt ein Beratungsprotokoll aus |

---

## 1. Handlungsszenario (roter Faden)

**Kunde:** Bergblick Logistik GmbH, Memmingen (fiktiv) – Speditionsbetrieb mit 25 Mitarbeitenden.
**Ihr seid:** Auszubildende eines IT-Systemhauses und sollt den Kunden beraten.

**Ist-Zustand beim Kunden:**

1. Ein Dateiserver mit **einer** 4-TB-Festplatte, kein RAID. Letzte Woche ist die Platte ausgefallen → **2 Tage (48 h) Stillstand**.
2. Backup: Ein Mitarbeiter kopiert **freitags von Hand** alle Daten auf eine USB-Festplatte. Die liegt **direkt neben dem Server**. Eine Rücksicherung wurde nie getestet.
3. Der **Sendungsverfolgungs-Server** (Webserver für Kunden) steht **im internen LAN** und ist per Portweiterleitung aus dem Internet erreichbar.
4. Alle Geräte – Büro-PCs, Lager-Scanner und das **Gäste-WLAN** – hängen im **selben Netz**. Es gibt keinen Proxy, nur die Firewall des Internetrouters.
5. Die Geschäftsführerin fordert für die Sendungsverfolgung **mindestens 99,9 % Verfügbarkeit**.

**Ergebnis am Ende:** Jede Gruppe (2–3 Personen) gibt ein **Beratungsprotokoll** mit vier Empfehlungen ab (RAID, Backup, Netzwerk, Verfügbarkeit).

---

## 2. Lernziele

Die Schülerinnen und Schüler …

- ordnen Sicherheitsvorfälle den Schutzzielen **Vertraulichkeit, Integrität, Verfügbarkeit** zu.
- unterscheiden **RAID 0, 1, 5, 6, 10**, berechnen die nutzbare Kapazität und empfehlen ein passendes RAID-Level.
- begründen, warum **RAID kein Backup ersetzt**.
- unterscheiden **Voll-, inkrementelle und differenzielle Sicherung** und bestimmen die nötigen Sicherungen für eine Wiederherstellung.
- prüfen eine Backup-Lösung anhand der **3-2-1-Regel** und erstellen einen **Sicherungsplan**.
- beschreiben **Proxy, Firewall, DMZ und SDN** und planen eine sichere Netzstruktur.
- berechnen **Verfügbarkeit, Uptime und Downtime** und die **Ausfallwahrscheinlichkeit** redundanter Bauteile.

---

## 3. Zeitplan (180 min)

| Zeit | Abschnitt | Aktivitäten in mebis | Sozialform |
|---|---|---|---|
| 0–15 | **0 Einstieg & Schutzziele** | Textseite Szenario, Übersichtsgrafik, Test „Schutzziele" (5 Fragen), Glossar | Plenum, EA |
| 15–55 | **1 RAID-Systeme** | Textseite + Infografik, Übungstest RAID (8 Fragen), Protokoll Teil A | EA, PA |
| 55–95 | **2 Backupstrategien** | Textseite + Infografik, Übungstest Backup (7 Fragen), Protokoll Teil B | PA |
| 95–130 | **3 Netzwerksicherheit** | Textseite + Infografik, Übungstest Netzwerk (6 Fragen), Netzplan-Skizze, Protokoll Teil C | PA |
| 130–165 | **4 Verfügbarkeit** | Textseite + Infografik, Rechentest (6 Fragen, Zufallswerte), Protokoll Teil D | EA, PA |
| 165–180 | **5 Abschluss** | Abgabe Beratungsprotokoll, Abschlusstest (10 Fragen zufällig aus dem Pool), Feedback | EA |

**Pause:** nach Abschnitt 2 (ca. Minute 90) einplanen, Zeiten ggf. schieben.

---

## 4. Abschnitte im Detail

### Abschnitt 0 – Einstieg & Schutzziele (15 min)

**Aktivitäten:**
1. **Textseite „Euer Auftrag: Bergblick Logistik"** – Szenario (siehe 1.) mit Bild `chatgpt/szenario-firma.png` und `chatgpt/szenario-serverraum.png`.
2. **Bild/Datei:** `infografiken/00-uebersicht-daten-netzwerksicherheit.png` (Überblick).
3. **Test „Schutzziele"** – ohne Bewertung, beliebig viele Versuche, sofortiges Feedback.
4. **Glossar „Fachbegriffe Daten- und Netzwerksicherheit"** (Einträge siehe Abschnitt 6).
5. **Aufgabe „Beratungsprotokoll"** (Abgabe erst in Abschnitt 5, hier schon sichtbar) mit Vorlage zum Download.

**Unterrichtsimpuls (Plenum):** „Was ist bei Bergblick schiefgelaufen? Welche Probleme seht ihr?" → Probleme an der Tafel sammeln und den vier Themen zuordnen.

### Abschnitt 1 – RAID-Systeme (40 min)

**Aktivitäten:**
1. **Textseite „RAID-Systeme"** mit Infografik `infografiken/01-raid-systeme.png` und kurzem Arbeitsauftrag.
2. **Übungstest „RAID"** (Fragen siehe 5.2).
3. **Protokoll Teil A** (in der Vorlage).

**Arbeitsauftrag Protokoll Teil A:**
> Bergblick kauft einen neuen Dateiserver mit **4 Festplatten à 4 TB**.
> a) Berechnet die nutzbare Kapazität für RAID 0, RAID 5, RAID 6 und RAID 10.
> b) Empfehlt ein RAID-Level und begründet eure Wahl (Ausfallsicherheit, Kapazität, Leistung).
> c) Erklärt der Geschäftsführerin in zwei Sätzen, warum sie trotz RAID ein Backup braucht.

**Erwartungshorizont:**
- a) RAID 0: 16 TB · RAID 5: 12 TB · RAID 6: 8 TB · RAID 10: 8 TB
- b) RAID 5 (guter Kompromiss, 1 Platte darf ausfallen) **oder** RAID 6 / RAID 10 (2 Platten dürfen ausfallen, bei RAID 10 nur je eine pro Spiegelpaar). Optional eine Hot-Spare-Platte. **RAID 0 ist falsch** (keine Redundanz).
- c) RAID schützt nur vor dem Ausfall einzelner Festplatten. Gegen versehentliches Löschen, Schadsoftware (z. B. Ransomware), Diebstahl oder Brand hilft es nicht – gelöschte oder verschlüsselte Daten sind sofort auf allen Platten betroffen.

### Abschnitt 2 – Backupstrategien (40 min)

**Aktivitäten:**
1. **Textseite „Backupstrategien"** mit Infografik `infografiken/02-backupstrategien.png` und Bild `chatgpt/backup-usb-neben-server.png`.
2. **Übungstest „Backup"** (Fragen siehe 5.3).
3. **Protokoll Teil B.**

**Arbeitsauftrag Protokoll Teil B:**
> a) Prüft die aktuelle Backup-Lösung von Bergblick anhand der 3-2-1-Regel. Welche Punkte sind erfüllt, welche nicht?
> b) Erstellt einen Sicherungsplan für eine Woche (Mo–So): Welche Sicherungsart läuft wann, auf welchem Medium, wo wird es gelagert?
> c) Nennt zwei organisatorische Maßnahmen, die das Backup zuverlässiger machen.

**Erwartungshorizont:**
- a) 3 Kopien: **nein** (nur 2: Original + USB). 2 Medien: **eingeschränkt** (beides Festplatten, aber getrennte Geräte). 1 Kopie extern: **nein** (USB liegt neben dem Server → Brand, Diebstahl).
- b) z. B. Vollsicherung Freitag abends, inkrementell oder differenziell Mo–Do; Kopie auf NAS im Haus **und** auf Band/Cloud außer Haus; Wochen- und Monatssicherungen (Generationenprinzip).
- c) automatisieren statt von Hand; **Rücksicherung regelmäßig testen**; Verantwortliche/Vertretung festlegen; Protokolle prüfen; Datenträger verschlüsseln.

### Abschnitt 3 – Netzwerksicherheit (35 min)

**Aktivitäten:**
1. **Textseite „Netzwerksicherheit herstellen"** mit Infografik `infografiken/03-netzwerksicherheit.png` und Bild `chatgpt/netz-ist-zustand.png`.
2. **Übungstest „Netzwerk"** (Fragen siehe 5.4).
3. **Protokoll Teil C** inkl. Netzplan-Skizze (Papier/Foto, draw.io oder Packet Tracer).

**Arbeitsauftrag Protokoll Teil C:**
> a) Zeichnet einen verbesserten Netzplan für Bergblick (Internet, Firewall(s), DMZ, LAN, Gäste-WLAN, Proxy).
> b) Wo steht der Sendungsverfolgungs-Server künftig? Begründet.
> c) Formuliert zwei Firewall-Regeln für den Zugriff aus dem Internet (Quelle, Ziel, Port, Aktion).
> d) Wie wird das Gäste-WLAN vom Firmennetz getrennt?

**Erwartungshorizont:**
- a) Internet → externe Firewall → DMZ (Webserver) → interne Firewall → Proxy → Switch → LAN; Gäste-WLAN in eigenem Netz bzw. VLAN.
- b) In der **DMZ**: Er ist öffentlich erreichbar. Wird er angegriffen, bleibt das interne LAN durch die zweite Firewall geschützt.
- c) z. B. `Internet → Webserver DMZ, TCP 443 (HTTPS), erlauben` und `Internet → LAN, alle Ports, verweigern` (Standardregel: alles verbieten, was nicht erlaubt ist).
- d) Eigenes VLAN / eigenes Subnetz, Firewall-Regel „Gäste → LAN verweigern, Gäste → Internet erlauben"; bei SDN zentral über den Controller.

### Abschnitt 4 – Verfügbarkeit und Ausfallzeiten (35 min)

**Aktivitäten:**
1. **Textseite „Verfügbarkeit berechnen"** mit Infografik `infografiken/04-verfuegbarkeit.png` und den Formeln (siehe unten).
2. **Rechentest „Verfügbarkeit"** – Fragetyp *Berechnet* mit Zufallswerten, 3 Versuche (Fragen siehe 5.5).
3. **Protokoll Teil D.**

**Formeln (für die Textseite):**
- t_gesamt = t_up + t_down (1 Jahr = 8 760 h = 525 600 min)
- A = t_up / t_gesamt = 1 − t_down / t_gesamt
- t_down = t_gesamt · (1 − A)
- Parallele, unabhängige Bauteile: p_ges = p₁ · p₂

**Arbeitsauftrag Protokoll Teil D:**
> a) Berechnet die Verfügbarkeit des Dateiservers im letzten Jahr (48 h Ausfall). Wurde das Ziel von 99,9 % erreicht?
> b) Wie viele Stunden Ausfall pro Jahr sind bei 99,9 % höchstens erlaubt?
> c) Ein Netzteil fällt mit p = 0,01 aus. Wie hoch ist die Ausfallwahrscheinlichkeit mit zwei redundanten Netzteilen?
> d) Nennt drei weitere Maßnahmen, mit denen Bergblick die Verfügbarkeit erhöhen kann.

**Erwartungshorizont:**
- a) A = 1 − 48 / 8 760 ≈ 0,99452 = **99,45 %** → Ziel **nicht** erreicht.
- b) 8 760 h · 0,001 = **8,76 h** pro Jahr.
- c) 0,01 · 0,01 = **0,0001** (0,01 %) – 100-mal geringer.
- d) z. B. USV, Monitoring, Wartungsvertrag mit kurzer Reaktionszeit, Hot Spare, Cluster/Lastverteilung, regelmäßige Updates, Klimatisierung.

### Abschnitt 5 – Abschluss (15 min)

**Aktivitäten:**
1. **Abgabe „Beratungsprotokoll"** (Aufgabe, Dateiabgabe PDF/DOCX/PPTX, Gruppenabgabe, Bewertung 0–20 Punkte, Bewertungsraster siehe 7).
2. **Abschlusstest** – 10 Zufallsfragen aus allen Fragenkategorien, 15 min, 1 Versuch, bewertet.
3. **Feedback** (Abstimmung oder Feedback-Aktivität): „Wie sicher fühlst du dich bei RAID / Backup / Netzwerk / Verfügbarkeit?" (Skala 1–4)
4. **Textseite „Merksatz":** *Sichere IT braucht Technik, Regeln und verantwortungsbewusstes Verhalten.* + Bild `chatgpt/abschluss-merksatz.png`

---

## 5. Fragenpool (für Moodle-XML-Import)

Kategorien: `3.8/0-Schutzziele`, `3.8/1-RAID`, `3.8/2-Backup`, `3.8/3-Netzwerk`, `3.8/4-Verfuegbarkeit`.
Korrekte Antwort ist jeweils mit ✔ markiert. Jede Frage bekommt ein kurzes allgemeines Feedback (die Erklärung in Klammern).

### 5.1 Schutzziele (Kategorie 0)

1. **Zuordnung (matching):** Ordne den Vorfall dem verletzten Schutzziel zu.
   - Die Festplatte des Dateiservers fällt aus, niemand kann arbeiten. → Verfügbarkeit
   - Ein Praktikant liest die Gehaltsliste aller Mitarbeitenden. → Vertraulichkeit
   - Schadsoftware verändert unbemerkt Beträge in Rechnungen. → Integrität
   - Ein Unbefugter fängt unverschlüsselte E-Mails mit Kundendaten ab. → Vertraulichkeit
2. **Multiple Choice (eine Antwort):** Welches Schutzziel bedeutet „Daten sind korrekt und unverändert"?
   Vertraulichkeit · Integrität ✔ · Verfügbarkeit · Authentizität
3. **Multiple Choice (eine Antwort):** Bei Bergblick stand der Dateiserver 2 Tage still. Welches Schutzziel war verletzt?
   Verfügbarkeit ✔ · Vertraulichkeit · Integrität
4. **Wahr/Falsch:** Der Mensch ist oft das größte Risiko für die IT-Sicherheit. → Wahr ✔ (Fehlbedienung, schwache Passwörter, Unachtsamkeit)
5. **Multiple Choice (mehrere Antworten):** Welche Maßnahmen gehören zur Zugangskontrolle?
   Login mit Passwort ✔ · Chipkarte für die Tür ✔ · Multi-Faktor-Authentifizierung ✔ · RAID 5 · Inkrementelle Sicherung

### 5.2 RAID (Kategorie 1)

1. **MC:** Welches RAID-Level bietet **keine** Redundanz? RAID 0 ✔ · RAID 1 · RAID 5 · RAID 10
2. **MC:** Wie viele Platten braucht RAID 5 mindestens? 2 · 3 ✔ · 4 · 5
3. **MC:** Wie viele Platten braucht RAID 6 mindestens? 3 · 4 ✔ · 5 · 6
4. **Numerisch:** 4 Platten à 4 TB im RAID 5. Wie viel TB sind nutzbar? → **12** (Toleranz 0)
5. **Numerisch:** 6 Platten à 2 TB im RAID 6. Wie viel TB sind nutzbar? → **8** (Toleranz 0)
6. **Zuordnung:** RAID-Level → Merkmal
   - RAID 0 → Striping, hohe Leistung, keine Redundanz
   - RAID 1 → Spiegelung, 50 % nutzbare Kapazität
   - RAID 5 → Verteilte Parität, 1 Platte darf ausfallen
   - RAID 6 → Doppelte Parität, 2 Platten dürfen ausfallen
   - RAID 10 → Erst Spiegelung, dann Striping
7. **MC:** Was ist eine Hot-Spare-Platte?
   Eine Ersatzplatte, die bei einem Ausfall automatisch in den RAID-Verbund eingebunden wird ✔ · Eine Platte, die nur die Parität speichert · Eine besonders schnelle SSD für den Cache · Eine externe Backup-Platte
8. **Wahr/Falsch:** Ein RAID 1 schützt vor versehentlich gelöschten Dateien. → Falsch ✔ (Die Löschung wird sofort auf beide Platten gespiegelt.)

### 5.3 Backup (Kategorie 2)

1. **MC:** Welche Sicherungsart sichert nur die Daten, die seit der **letzten Sicherung** (egal welcher Art) geändert wurden?
   Vollsicherung · Inkrementelle Sicherung ✔ · Differenzielle Sicherung
2. **MC:** Welche Sicherungsart sichert alle Änderungen seit der **letzten Vollsicherung**?
   Vollsicherung · Inkrementelle Sicherung · Differenzielle Sicherung ✔
3. **Numerisch:** Sonntag Vollsicherung, Mo–Sa jeweils abends **inkrementelle** Sicherung. Donnerstag früh fällt der Server aus. Wie viele Sicherungen brauchst du für die Wiederherstellung? → **4** (Voll So + inkr. Mo, Di, Mi)
4. **Numerisch:** Gleiche Situation, aber Mo–Sa **differenzielle** Sicherung. Wie viele Sicherungen brauchst du? → **2** (Voll So + diff. Mi)
5. **Zuordnung:** 3-2-1-Regel
   - 3 → Mindestens drei Kopien der Daten
   - 2 → Auf zwei unterschiedlichen Medien
   - 1 → Eine Kopie außerhalb des Standorts
6. **MC (mehrere Antworten):** Welche Nachteile hat die aktuelle Backup-Lösung von Bergblick?
   USB-Platte liegt neben dem Server ✔ · Backup wird von Hand gemacht ✔ · Rücksicherung wurde nie getestet ✔ · Es wird eine Vollsicherung gemacht
7. **Wahr/Falsch:** Ein Backup ist erst dann zuverlässig, wenn die Wiederherstellung regelmäßig getestet wird. → Wahr ✔

### 5.4 Netzwerk (Kategorie 3)

1. **Zuordnung:** Komponente → Aufgabe
   - Proxy → Stellvertreter: leitet Anfragen der Clients ins Internet weiter, kann filtern und zwischenspeichern
   - Firewall → Prüft den Datenverkehr nach Regeln und blockiert unerwünschte Pakete
   - DMZ → Separates Netz für öffentlich erreichbare Server
   - SDN → Netzwerkgeräte werden zentral über Software gesteuert
2. **MC:** Wo sollte ein öffentlich erreichbarer Webserver stehen? Im internen LAN · In der DMZ ✔ · Im Gäste-WLAN · Direkt am Internet ohne Firewall
3. **MC:** Welche Firewall-Regel ist für den Webshop in der DMZ sinnvoll?
   Internet → Webserver, TCP 443, erlauben ✔ · Internet → LAN, alle Ports, erlauben · Webserver → LAN, alle Ports, erlauben · Internet → Webserver, alle Ports, erlauben
4. **MC (mehrere Antworten):** Welche Vorteile bietet ein Proxy?
   Sperrlisten für Webseiten ✔ · Caching häufig genutzter Inhalte ✔ · Interne IP-Adressen bleiben nach außen verborgen ✔ · Ersetzt das Backup · Erhöht die Festplattenkapazität
5. **MC:** Was ist die Aufgabe des SDN-Controllers?
   Er steuert zentral die Switches und Router (Control Layer) ✔ · Er speichert die Paritätsdaten · Er verschlüsselt das WLAN · Er ist der Proxy für das Gästenetz
6. **Wahr/Falsch:** Mit zwei Firewalls und einer DMZ bleibt das interne LAN besser geschützt, wenn ein Server in der DMZ angegriffen wird. → Wahr ✔

### 5.5 Verfügbarkeit (Kategorie 4) – Fragetyp „Berechnet" mit Zufallswerten

1. **Berechnet:** Ein System hat eine Verfügbarkeit von {A} %. Wie viele Stunden darf es pro Jahr (8 760 h) höchstens ausfallen?
   Formel: `8760 * (1 - {A}/100)` · {A} ∈ {99; 99,5; 99,9; 99,95} · Toleranz ±0,1 · 2 Nachkommastellen
2. **Berechnet:** Ein Dienst war im letzten Jahr {t} Stunden nicht verfügbar. Berechne die Verfügbarkeit in Prozent (2 Nachkommastellen).
   Formel: `(1 - {t}/8760) * 100` · {t} ∈ 2 … 60 (ganzzahlig) · Toleranz ±0,01
3. **Berechnet:** Ein Bauteil fällt mit p = {p} aus. Es werden zwei gleiche Bauteile parallel betrieben. Wie hoch ist die Ausfallwahrscheinlichkeit in Prozent?
   Formel: `{p} * {p} * 100` · {p} ∈ {0,1; 0,05; 0,02; 0,01} · relative Toleranz 1 %
4. **Numerisch:** Bergblick hatte 48 h Ausfall. Verfügbarkeit in % (2 Nachkommastellen)? → **99,45** (Toleranz ±0,01)
5. **MC:** Wie viel Ausfallzeit pro Jahr entspricht 99,99 % Verfügbarkeit? ca. 8,7 h · ca. 52 min ✔ · ca. 5 min · ca. 31 s
6. **Zuordnung:** Maßnahme → Wirkung
   - USV → überbrückt Stromausfälle
   - Monitoring → erkennt Probleme frühzeitig
   - Lastverteilung → verteilt Dienste auf mehrere Systeme
   - Regelmäßige Updates → schließt Sicherheitslücken

---

## 6. Glossar-Einträge

| Begriff | Definition |
|---|---|
| Vertraulichkeit | Nur berechtigte Personen dürfen auf Daten zugreifen. |
| Integrität | Daten bleiben korrekt und unverändert. |
| Verfügbarkeit | Daten und Dienste sind nutzbar, wenn sie gebraucht werden. |
| RAID | Redundant Array of Independent Disks: mehrere Festplatten bilden ein logisches Laufwerk für mehr Ausfallsicherheit und/oder Leistung. |
| Striping | Daten werden blockweise auf mehrere Platten verteilt (RAID 0). |
| Mirroring | Daten werden auf eine zweite Platte gespiegelt (RAID 1). |
| Parität | Prüfinformation, aus der fehlende Daten einer ausgefallenen Platte berechnet werden können. |
| Hot Spare | Ersatzplatte, die bei einem Ausfall automatisch in den RAID-Verbund eingebunden wird. |
| JBOD | Just a Bunch of Disks: einfache Zusammenfassung von Platten ohne Redundanz. |
| Vollsicherung | Alle Daten werden gesichert. |
| Inkrementelle Sicherung | Sichert nur Änderungen seit der letzten Sicherung (voll oder inkrementell). |
| Differenzielle Sicherung | Sichert alle Änderungen seit der letzten Vollsicherung. |
| 3-2-1-Regel | 3 Kopien, 2 verschiedene Medien, 1 Kopie außer Haus. |
| Generationenprinzip | Rotation von Tages-, Wochen- und Monatssicherungen (Großvater-Vater-Sohn). |
| Proxy | Stellvertreter, der Anfragen der Clients ins Internet weiterleitet, filtert und zwischenspeichert. |
| Firewall | Prüft Datenverkehr nach Regeln (IP, Port, Protokoll) und blockiert unerwünschte Pakete. |
| DMZ | Demilitarisierte Zone: separates Netz zwischen Internet und LAN für öffentlich erreichbare Server. |
| SDN | Software Defined Network: Switches und Router werden zentral über einen Controller gesteuert. |
| Uptime | Zeit, in der ein System korrekt funktioniert. |
| Downtime | Zeit, in der ein System nicht verfügbar ist. |
| USV | Unterbrechungsfreie Stromversorgung: überbrückt Stromausfälle. |
| Schutzbedarfsanalyse | Bewertet, welche Daten und Systeme besonders schützenswert sind und welche Maßnahmen nötig sind. |

---

## 7. Beratungsprotokoll – Vorlage und Bewertung

**Vorlage:** `build/beratungsprotokoll-vorlage.pptx` (DIN A4 hochkant, Calibri 14), eine Seite pro Teil:
Kopf (Gruppe, Datum) · Teil A RAID · Teil B Backup · Teil C Netzwerk (Platz für Netzplan) · Teil D Verfügbarkeit · Fazit für die Kundin (3 Sätze).

**Bewertungsraster (20 Punkte):**

| Teil | Punkte | Kriterien |
|---|---|---|
| A RAID | 5 | Kapazitäten richtig (2), sinnvolles Level mit Begründung (2), „RAID ≠ Backup" erklärt (1) |
| B Backup | 5 | 3-2-1-Prüfung korrekt (2), Sicherungsplan vollständig und schlüssig (2), Maßnahmen (1) |
| C Netzwerk | 5 | Netzplan mit DMZ und getrenntem Gästenetz (2), Webserver-Standort begründet (1), Firewall-Regeln (1), Gästenetz-Trennung (1) |
| D Verfügbarkeit | 5 | Rechnung a) (2), b) (1), c) (1), Maßnahmen (1) |

---

## 8. Kurs-Einstellungen

- Kursformat: **Themenformat**, ein Abschnitt pro Thema (0–5), Abschnitt 0 = „Einstieg & Schutzziele".
- Abschlussverfolgung aktivieren: Textseiten „ansehen", Übungstests „Bewertung erhalten", Abgabe „abgeben".
- Übungstests: unbewertet (Bewertung 0 oder Kategorie „Übung"), unbegrenzte Versuche, Feedback „Sofortige Rückmeldung".
- Abschlusstest: 1 Versuch, 15 min, Feedback erst nach Testende.
- Gruppenmodus für die Abgabe: getrennte Gruppen.
