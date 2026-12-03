Du arbeitest auf dem Server unserer digitalen Sekretärin (sekretaerin.kaspasoltrad.org) für meinen Dachdeckerbetrieb. Sie ist an mein web.de-Postfach angebunden. Ich bin Dachdecker, kein Programmierer: Berichte mir in einfachem Deutsch, kurze Sätze, Ergebnis zuerst, Fachwörter übersetzt.

## Ziel
Wir bauen eine Datenbank, die sich mit jeder ein- und ausgehenden Mail selbst aktualisiert und maximalen Überblick gibt: Jede Mail gehört zu einem Vorgang (Kunde + Baustelle + Anliegen), hat Kategorie, Status (offen / wartet / erledigt) und Frist. Das vollständige Konzept steht hier – lies es zuerst ganz:
https://raw.githubusercontent.com/omensu1709-bit/kas-pa-system/claude/email-management-roofing-business-gfpubv/docs/email-uebersicht-konzept.md

Das Konzept wurde OHNE Einblick in den bestehenden Code geschrieben. Wo es nicht zum Bestand passt, gilt: Bestehendes sinnvoll weiterverwenden, Abweichungen begründen.

## Auftrag für diese Runde: nur Phase 0 und Phase 1

### Phase 0 – Bestandsaufnahme (erst berichten, dann bauen)
1. Bestehenden Code der Sekretärin finden und verstehen: Sprache, Dienste (systemd/Docker/pm2), wie Mails heute abgerufen werden, welche Datenbank es gibt, welches KI-Modell genutzt wird, wo Zugangsdaten liegen.
2. IMAP-Fähigkeiten von web.de prüfen (CAPABILITY nach Login, ohne etwas zu verändern): IDLE, CONDSTORE, QRESYNC, SPECIAL-USE, Ordnerliste (LIST).
3. Mailmenge ermitteln: Anzahl Mails pro Ordner, ältestes Datum, grob Mails pro Tag.
4. Mir einen kurzen Bericht geben: Was gibt es, was fehlt, wie dockst du an, welche Abweichungen vom Konzept schlägst du vor. **Dann auf mein OK warten.**

### Phase 1 – Fundament (nach meinem OK)
- Sync-Dienst für INBOX, Gesendet und Spam: IDLE falls vorhanden (alle 29 Min erneuern, plus Kontroll-Abgleich alle 10 Min), sonst Abruf alle 2 Min. Pro Ordner UIDVALIDITY, UIDNEXT, HIGHESTMODSEQ speichern; bei geänderter UIDVALIDITY Ordner neu abgleichen.
- Roh-Archiv: jede Mail unverändert als .eml, Dateiname = SHA-256, Hash in der DB. Keine Dubletten.
- PostgreSQL (mit pgvector vorbereitet) nach dem Datenmodell im Konzept, Abschnitt 4: mailbox, folder, message, message_location, attachment, thread, contact, organization, event, job. Vorgang/Extraktion nur als Tabellen anlegen, noch nicht befüllen.
- Pipeline-Stufen als Jobs (Postgres-Queue mit FOR UPDATE SKIP LOCKED): parse → thread (JWZ: References/In-Reply-To, Fallback normalisierter Betreff + gleicher Kontakt + < 30 Tage) → contact → index (Volltext `german`). Jede Stufe idempotent und einzeln neu startbar.
- Erstimport des Altbestands als eigener, gedrosselter Job (neu → alt).
- Einfache Ansichten im bestehenden Dashboard: Suche über alle Mails, Gesprächsansicht, Systemzustand (letzter Abgleich, Fehler, Queue-Länge).
- Alarm, wenn > 30 Min kein erfolgreicher Abgleich.

## Feste Regeln
- **Nur lesend auf web.de:** EXAMINE bzw. BODY.PEEK, nichts löschen, verschieben, als gelesen markieren oder senden.
- Höchstens 2 gleichzeitige IMAP-Verbindungen, bei Fehlern exponentiell warten.
- Keine zusätzliche Infrastruktur außer Postgres (kein Kafka, Redis, Elasticsearch), außer du begründest es mir vorher.
- Zugangsdaten nur in Umgebungsvariablen/Secret-Datei außerhalb von Git. Nichts Geheimes committen.
- Vor allem Unumkehrbaren (Daten löschen, laufende Dienste ersetzen, Migrationen auf bestehenden Tabellen, Server-Konfiguration ändern) fragst du mich. Mach vorher ein Backup der bestehenden Datenbank.
- Die bestehende Sekretärin muss weiterlaufen. Neue Teile laufen daneben, bis ich sie abnehme.
- Tests für Threading, Dubletten-Erkennung und UIDVALIDITY-Wechsel schreiben.
- Ehrlich berichten: Was geprüft ist, was vermutet. Fehlgeschlagene Tests mit Ausgabe nennen.

## Abnahme Phase 1 (bitte selbst prüfen und Ergebnis zeigen)
1. Anzahl Mails in der DB = Anzahl auf dem Server, pro Ordner (Tabelle).
2. Eine Testmail an mein Postfach erscheint innerhalb von 2 Min (mit IDLE: Sekunden) in der DB und in der Suche.
3. Eine Antwort auf eine Mail landet im selben Gespräch.
4. Neustart des Dienstes erzeugt keine Dubletten.
5. In web.de hat sich nichts verändert (Gelesen-Status, Ordner).

Danach stopp und Bericht an mich. Phase 2 (KI-Kategorien, Schleuse, Vorgänge) kommt in einer eigenen Runde.
