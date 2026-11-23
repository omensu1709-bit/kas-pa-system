# Konzept: E-Mail-Überblick für die digitale Sekretärin

Stand: 23.11.2026 · Betrieb: Dachdeckerbetrieb · Postfach: web.de · System: sekretaerin.kaspasoltrad.org

---

## Teil A – Kurzfassung (für den Betriebsinhaber)

**Ergebnis in einem Satz:** Jede eingehende und gesendete Mail landet automatisch in einer eigenen Datenbank, wird einem **Vorgang** (Kunde + Baustelle + Anliegen) zugeordnet, bekommt einen **Status** (offen / wartet / erledigt) und eine **Frist**. So sieht man jeden Morgen auf einer Seite, was zu tun ist.

### Was die besten Systeme machen – und was wir davon übernehmen

| Vorbild | Was es gut macht | Was wir übernehmen |
|---|---|---|
| **HEY** (Basecamp) | Neue Absender landen erst in einer „Schleuse“ (Screener). Danach drei Fächer: Wichtig, Lesestoff, Belege. | Schleuse für unbekannte Absender. Fächer: *Anfragen & Kunden*, *Lieferanten & Belege*, *Werbung & Info*. |
| **Superhuman** | KI vergibt Etiketten nach Inhalt, Absender und Betreff. Aus Etiketten werden Reiter. Unwichtiges wird automatisch abgelegt. | KI-Etiketten mit Dachdecker-Kategorien (siehe unten). Werbung automatisch weg aus der Tagesansicht. |
| **Front** (Team-Postfach) | Jede Unterhaltung hat einen Status und einen Zuständigen. Eine Uhr läuft ab Kundenmail; ohne Antwort gibt es eine Warnung. | Status pro Vorgang. Antwort-Uhr: Neue Anfrage nach 1 Werktag unbeantwortet → Warnung. |
| **CRM-Systeme** | Alles hängt am Kunden, nicht an der einzelnen Mail. | Kundenakte: alle Mails, Anhänge, Termine, Angebote zu einer Person/Baustelle. |
| **Mail-Programme (Thunderbird u. a.)** | Mails werden zu Gesprächen gebündelt. | Gesprächsbündelung nach Standardverfahren. |

### Die Tagesansicht (das, was du täglich siehst)

1. **Heute wichtig:** Fristen heute/morgen, Mahnungen, Versicherungs- und Behördenpost.
2. **Neue Anfragen:** Wer will was, wo (Adresse), Telefonnummer, seit wann wartend.
3. **Wartet auf Antwort von anderen:** Du hast geschrieben, keiner hat geantwortet (z. B. Angebot raus, seit 7 Tagen still → nachhaken).
4. **Eingangsrechnungen:** Lieferant, Betrag, Fälligkeit.
5. **Schleuse:** Unbekannte Absender – einmal „ja/nein“ antippen, danach lernt das System.

### Dachdecker-Kategorien (Vorschlag, anpassbar)

Anfrage Neukunde · Rückfrage zu Angebot · Auftrag/Zusage · Termin/Baustellenkoordination · Reklamation/Schaden · Versicherung/Gutachter · Eingangsrechnung · Zahlung/Mahnung · Lieferant/Material/Lieferschein · Behörde/Kammer/Berufsgenossenschaft · Bewerbung/Personal · Werbung/Newsletter · Privat · Spam

### Wichtige Grundsätze

- **Nichts wird im web.de-Postfach gelöscht oder verschoben** (am Anfang). Unsere Datenbank ist eine Kopie plus eigene Notizen. Geht etwas schief, ist das Original unberührt.
- **Jede Mail wird unverändert gespeichert** (Original-Datei). Das ist auch für die Aufbewahrungspflicht wichtig (siehe Teil B, Abschnitt 9).
- **Die KI schlägt vor, der Mensch entscheidet** bei allem, was unsicher ist. Unsichere Zuordnungen landen in einer Prüfliste.

### Ehrliche Einschränkungen

- Den bestehenden Code der Sekretärin konnte ich **nicht** sehen: Er liegt nicht in diesem Repo, und die Seite sekretaerin.kaspasoltrad.org ist von meiner Arbeitsumgebung aus gesperrt. Das Konzept ist daher eigenständig; die Entwickler müssen es an den bestehenden Stand andocken.
- **Ob web.de „Sofort-Benachrichtigung“ (IMAP IDLE) anbietet, ist nicht belegt.** Ich habe keine offizielle Aussage gefunden. Das Konzept funktioniert in beiden Fällen (sonst Abruf alle 2 Minuten). Der Test dauert 1 Minute (Teil B, Abschnitt 3).
- Aufbewahrungsfristen: Ich habe Sekundärquellen geprüft, keine Rechtsberatung. Endgültig mit dem Steuerberater klären.

---

## Teil B – Technisches Konzept (für Entwickler)

### 1. Zielbild

```
web.de IMAP ──► Sync-Dienst ──► Roh-Archiv (.eml, unveränderlich, SHA-256)
                   │
                   ▼
             Postgres (Job-Queue) ──► Pipeline-Stufen:
                                       1 parse        (MIME, Text, Anhänge)
                                       2 thread       (JWZ-Threading)
                                       3 contact      (Absender → Kontakt/Firma)
                                       4 classify     (Regeln, dann LLM)
                                       5 extract      (LLM, JSON-Schema)
                                       6 case         (Vorgang zuordnen/anlegen)
                                       7 rules        (Status, Fristen, Antwort-Uhr)
                                       8 index        (Volltext + Vektor)
                                       9 notify       (Push/Tagesbrief)
                   │
                   ▼
             API ──► Dashboard sekretaerin.kaspasoltrad.org
```

Leitprinzipien:

1. **Quelle der Wahrheit für Mails = Roh-Archiv**, für Arbeitsstand (Status, Vorgang, Notizen) = Postgres. Alles Abgeleitete (Text, Klassifikation, Index) ist jederzeit aus dem Roh-Archiv neu berechenbar.
2. **Jede Stufe ist idempotent** (mehrfach ausführbar ohne Doppelungen) und einzeln neu startbar, z. B. „alle Mails mit neuem Prompt v3 neu klassifizieren“.
3. **Keine zusätzliche Infrastruktur, solange Postgres reicht.** Ein Handwerksbetrieb hat grob 20–200 Mails/Tag (Annahme, bitte prüfen). Dafür braucht es kein Kafka, kein Redis, kein Elasticsearch. Postgres mit `FOR UPDATE SKIP LOCKED` als Queue, Volltext (`german`) und `pgvector` reicht um Größenordnungen.
4. **Ereignisprotokoll:** Jede Änderung (Status, Zuordnung, KI-Ergebnis) wird als Ereignis gespeichert. Damit ist nachvollziehbar, wer/was wann entschieden hat.

### 2. Technik-Empfehlung

| Baustein | Empfehlung | Grund |
|---|---|---|
| Sprache | TypeScript (Node 22) – oder Python, falls die Sekretärin in Python läuft | Repo ist bereits TS-lastig; eine Sprache für Sync + API. |
| IMAP | **ImapFlow** (Node) bzw. **imapclient** (Python) | Beide können IDLE, CONDSTORE/QRESYNC, UID-basiertes Arbeiten. |
| MIME-Parsing | mailparser (Node) / `email` + `mail-parser` (Python) | Ausgereift. |
| Datenbank | **PostgreSQL 16+** mit `pgvector` | Eine DB für Daten, Queue, Volltext, Vektorsuche. |
| Queue | Tabelle `job` + `SKIP LOCKED` (oder pg-boss) | Keine Extra-Dienste. |
| Roh-Archiv | Dateisystem `/data/mail/raw/<sha256[0:2]>/<sha256>.eml` + tägliches Off-Site-Backup | Einfach, prüfbar, inhaltsadressiert (Dubletten unmöglich). |
| LLM | EU-gehosteter Anbieter mit AVV (Auftragsverarbeitungsvertrag), strukturierte Ausgabe per JSON-Schema | DSGVO; siehe Abschnitt 9. |
| Frontend | Bestehendes Dashboard erweitern | – |

### 3. Synchronisation mit web.de

**Voraussetzungen web.de (belegt):**
- IMAP ist bei web.de standardmäßig **aus** und muss in den E-Mail-Einstellungen unter „POP3/IMAP“ eingeschaltet werden.
- Server: `imap.web.de`, Port 993, SSL/TLS. Versand: `smtp.web.de`.
- Bei Zwei-Faktor-Anmeldung ein **App-Passwort** verwenden (Nutzerberichte: löst typische Abrufprobleme).

**Nicht belegt – zuerst testen:** IDLE, CONDSTORE, QRESYNC, SPECIAL-USE.

```bash
openssl s_client -quiet -connect imap.web.de:993
a LOGIN "adresse@web.de" "app-passwort"
b CAPABILITY
c LIST "" "*"
d LOGOUT
```

Je nach Antwort:

| Fähigkeit vorhanden | Verfahren |
|---|---|
| IDLE | Dauerverbindung auf INBOX, IDLE spätestens alle 29 Min erneuern (RFC-Empfehlung). Zusätzlich alle 10 Min Kontroll-Abgleich aller Ordner. |
| kein IDLE | Abruf alle 2 Min (INBOX), alle 15 Min (übrige Ordner). |
| QRESYNC/CONDSTORE (RFC 7162) | Nur Änderungen seit letzter `HIGHESTMODSEQ` holen, Löschungen über `VANISHED`. |
| fehlt | UID-Abgleich: `UID SEARCH UID <letzte_uid+1>:*` für Neues, periodisch `UID FETCH 1:* (FLAGS)` für Flags/Löschungen. |

**Zustand pro Ordner speichern:** `uidvalidity`, `uidnext`, `highestmodseq`, `last_sync_at`. Ändert sich `UIDVALIDITY`, sind alle UIDs des Ordners ungültig → Ordner komplett neu abgleichen. Dubletten verhindert der SHA-256 des Rohtexts plus `Message-ID`.

**Ordner:** INBOX **und Gesendet** müssen synchronisiert werden – ohne Gesendet gibt es keine „Wartet auf Antwort“-Logik. Spam-Ordner ebenfalls (falsch einsortierte Kundenanfragen finden). Ordnerrollen per SPECIAL-USE (`\Sent`, `\Junk`, `\Trash`), sonst über Namensliste aus `LIST`.

**Regeln:**
- Phase 1 **nur lesend** (`EXAMINE` statt `SELECT`, oder `BODY.PEEK`), damit der Gelesen-Status in web.de nicht verändert wird.
- Maximal 1–2 gleichzeitige Verbindungen; exponentielles Zurückfallen bei Fehlern; Alarm, wenn > 30 Min kein erfolgreicher Abgleich.
- Erstimport (Altbestand) als eigener Job, von neu nach alt, gedrosselt.

### 4. Datenmodell (Kern)

```sql
CREATE EXTENSION IF NOT EXISTS vector;

-- Postfach & Ordner
CREATE TABLE mailbox (
  id            bigserial PRIMARY KEY,
  address       text UNIQUE NOT NULL,
  imap_host     text NOT NULL DEFAULT 'imap.web.de'
);

CREATE TABLE folder (
  id             bigserial PRIMARY KEY,
  mailbox_id     bigint REFERENCES mailbox,
  name           text NOT NULL,
  role           text,              -- inbox | sent | junk | trash | archive | other
  uidvalidity    bigint,
  uidnext        bigint,
  highestmodseq  numeric,
  last_sync_at   timestamptz,
  UNIQUE (mailbox_id, name)
);

-- Eine Mail genau einmal (inhaltsadressiert)
CREATE TABLE message (
  id               bigserial PRIMARY KEY,
  raw_sha256       char(64) UNIQUE NOT NULL,
  raw_path         text NOT NULL,
  message_id_hdr   text,              -- normalisiert, ohne <>
  in_reply_to      text,
  references_hdr   text[],
  subject          text,
  subject_norm     text,              -- ohne AW:/WG:/Re:/Fwd:
  from_addr        text,
  from_name        text,
  to_addrs         text[],
  cc_addrs         text[],
  sent_at          timestamptz,       -- Date-Header
  received_at      timestamptz,       -- INTERNALDATE
  direction        text NOT NULL,     -- in | out
  body_text        text,              -- bereinigt
  body_new_text    text,              -- ohne zitierte Vorgänger & Signatur
  has_attachments  boolean DEFAULT false,
  thread_id        bigint,
  search_tsv       tsvector GENERATED ALWAYS AS (
                     setweight(to_tsvector('german', coalesce(subject,'')), 'A') ||
                     setweight(to_tsvector('german', coalesce(from_name,'') || ' ' || coalesce(from_addr,'')), 'B') ||
                     setweight(to_tsvector('german', coalesce(body_new_text,'')), 'C')
                   ) STORED,
  pipeline_state   jsonb NOT NULL DEFAULT '{}'   -- {"parse":"ok","classify":"v3"}
);
CREATE INDEX ON message USING gin (search_tsv);
CREATE INDEX ON message (message_id_hdr);
CREATE INDEX ON message (thread_id, sent_at);

-- Wo liegt die Mail auf dem Server (kann in mehreren Ordnern sein)
CREATE TABLE message_location (
  message_id   bigint REFERENCES message,
  folder_id    bigint REFERENCES folder,
  uidvalidity  bigint NOT NULL,
  uid          bigint NOT NULL,
  flags        text[],
  deleted_at   timestamptz,           -- auf Server verschwunden; Archiv bleibt
  PRIMARY KEY (folder_id, uidvalidity, uid)
);

CREATE TABLE attachment (
  id          bigserial PRIMARY KEY,
  message_id  bigint REFERENCES message,
  filename    text,
  mime_type   text,
  size_bytes  int,
  sha256      char(64),
  path        text,
  text_content text                   -- PDF-Text/OCR (Angebote, Rechnungen, Fotos-Metadaten)
);

-- Gespräch
CREATE TABLE thread (
  id               bigserial PRIMARY KEY,
  root_message_id  text,
  subject_norm     text,
  first_at         timestamptz,
  last_at          timestamptz,
  last_direction   text,             -- in | out  → Grundlage "wer ist dran"
  message_count    int
);

-- Kontakte & Firmen
CREATE TABLE organization (
  id        bigserial PRIMARY KEY,
  name      text,
  domain    text UNIQUE,              -- NULL bei Freemailern (web.de, gmx, t-online …)
  kind      text                       -- kunde | lieferant | versicherung | behoerde | hausverwaltung | sonstiges
);

CREATE TABLE contact (
  id               bigserial PRIMARY KEY,
  email            text UNIQUE NOT NULL,
  name             text,
  phone            text,
  organization_id  bigint REFERENCES organization,
  screening        text NOT NULL DEFAULT 'pending',  -- pending | approved | feed | belege | blocked
  default_category text
);

-- Vorgang = Arbeitseinheit (Kunde + Objekt + Anliegen)
CREATE TABLE vorgang (
  id              bigserial PRIMARY KEY,
  title           text NOT NULL,       -- "Müller, Lindenstr. 4 – Sturmschaden Ziegel"
  contact_id      bigint REFERENCES contact,
  objekt_adresse  text,                -- Baustellenadresse
  category        text,
  status          text NOT NULL DEFAULT 'neu',   -- neu | zu_erledigen | wartet_extern | wartet_termin | erledigt | archiviert
  prioritaet      smallint DEFAULT 2,  -- 1 hoch, 2 normal, 3 niedrig
  faellig_am      timestamptz,
  antwort_uhr_ab  timestamptz,         -- älteste unbeantwortete Kundenmail
  zustaendig      text,
  extern_ref      text,                -- Angebots-/Auftragsnr. aus Branchensoftware
  created_at      timestamptz DEFAULT now(),
  updated_at      timestamptz DEFAULT now()
);

CREATE TABLE vorgang_thread (
  vorgang_id  bigint REFERENCES vorgang,
  thread_id   bigint REFERENCES thread,
  source      text NOT NULL,           -- regel | ki | mensch
  confidence  real,
  PRIMARY KEY (vorgang_id, thread_id)
);

-- KI-Ergebnisse versioniert (nie überschreiben)
CREATE TABLE extraction (
  id              bigserial PRIMARY KEY,
  message_id      bigint REFERENCES message,
  model           text NOT NULL,
  prompt_version  text NOT NULL,
  result          jsonb NOT NULL,      -- validiert gegen JSON-Schema (Abschnitt 6)
  confidence      real,
  created_at      timestamptz DEFAULT now(),
  is_current      boolean DEFAULT true
);

CREATE TABLE aufgabe (
  id          bigserial PRIMARY KEY,
  vorgang_id  bigint REFERENCES vorgang,
  message_id  bigint REFERENCES message,
  text        text NOT NULL,
  faellig_am  timestamptz,
  erledigt_am timestamptz,
  source      text NOT NULL            -- ki | mensch
);

CREATE TABLE embedding (
  message_id  bigint PRIMARY KEY REFERENCES message,
  model       text NOT NULL,
  vec         vector(1024)             -- Dimension je nach Modell
);
CREATE INDEX ON embedding USING hnsw (vec vector_cosine_ops);

-- Ereignisprotokoll
CREATE TABLE event (
  id          bigserial PRIMARY KEY,
  at          timestamptz DEFAULT now(),
  actor       text NOT NULL,           -- system | ki:<model> | user:<name>
  entity      text NOT NULL,           -- message | vorgang | contact …
  entity_id   bigint NOT NULL,
  type        text NOT NULL,           -- status_changed | assigned | classified …
  data        jsonb
);

-- Queue
CREATE TABLE job (
  id          bigserial PRIMARY KEY,
  stage       text NOT NULL,
  message_id  bigint,
  run_after   timestamptz DEFAULT now(),
  attempts    int DEFAULT 0,
  last_error  text,
  done_at     timestamptz
);
CREATE INDEX ON job (stage, run_after) WHERE done_at IS NULL;
```

### 5. Gesprächsbündelung (Threading)

Standardverfahren nach Jamie Zawinski (JWZ), Grundlage auch von IMAP `THREAD=REFERENCES` und Thunderbird:

1. `Message-ID`, `In-Reply-To`, `References` normalisieren (ohne `<>`, klein, Leerzeichen raus).
2. Elternteil = letzter Eintrag in `References`, sonst `In-Reply-To`.
3. Fehlen beide (häufig bei Handy-Mails, Kontaktformularen): **Fallback** Betreff normalisiert (`AW:`, `WG:`, `Re:`, `Fwd:` entfernen) + gleicher Kontakt + Abstand < 30 Tage.
4. Threads werden **Vorgängen** zugeordnet, nicht umgekehrt. Ein Vorgang kann mehrere Threads haben (Kunde schreibt neu statt zu antworten; Gutachter schreibt separat).

### 6. Klassifikation und Extraktion

**Reihenfolge – billig vor teuer:**

1. **Harte Regeln** (keine KI): bekannte Lieferanten-Domains → *Lieferant*; `List-Unsubscribe`-Header → *Werbung/Info*; Absender `screening = blocked` → ignorieren; Kontaktformular der Webseite → *Anfrage Neukunde*.
2. **Schleuse (Screener):** Unbekannter Absender ohne Regel → Kategorie per KI vorschlagen, aber Kontakt bleibt `pending`, bis ein Mensch einmal bestätigt. Danach gilt die Entscheidung für alle künftigen Mails dieses Absenders (wie HEY).
3. **LLM: ein Aufruf pro Mail, strukturierte Ausgabe** (bewährtes Muster in Produktivsystemen: Triage ist Extraktion, nicht Textgenerierung). Vorher Text bereinigen: Zitate, Signaturen, Disclaimer, Tracking-Links entfernen.

**JSON-Schema der Extraktion (Vorschlag):**

```json
{
  "kategorie": "anfrage_neukunde | rueckfrage_angebot | auftrag | termin | reklamation_schaden | versicherung | eingangsrechnung | zahlung_mahnung | lieferant | behoerde | personal | werbung | privat | spam",
  "zusammenfassung": "max. 1 Satz",
  "anliegen": "string",
  "dringlichkeit": "hoch | normal | niedrig",
  "dringlichkeit_grund": "string | null",
  "antwort_erwartet": true,
  "objekt_adresse": "string | null",
  "kontakt": { "name": "string|null", "telefon": "string|null", "firma": "string|null" },
  "dach": { "art": "Steildach | Flachdach | Fassade | Dachrinne | Solar | null", "schaden": "string|null", "fotos_angehaengt": true },
  "fristen":   [{ "datum": "YYYY-MM-DD", "was": "string" }],
  "termine":   [{ "beginn": "ISO-8601", "ort": "string|null", "was": "string" }],
  "betraege":  [{ "betrag": 0.0, "waehrung": "EUR", "art": "rechnung | angebot | mahnung | gutschrift" }],
  "referenzen": { "rechnungsnr": "string|null", "angebotsnr": "string|null", "schadennr": "string|null", "auftragsnr": "string|null" },
  "aufgaben":  ["string"],
  "confidence": 0.0
}
```

- Ausgabe wird gegen das Schema validiert; bei Fehler 1 Wiederholung, sonst Prüfliste.
- `confidence < 0,7` oder Kategorie mit Geldbezug (Rechnung, Mahnung) → **Prüfliste** für Menschen.
- Daten aus Anhängen (PDF-Rechnungen, Angebote) über Textauszug/OCR mitgeben.
- Jede Extraktion mit `model` + `prompt_version` speichern; Korrekturen durch Menschen als Ereignis speichern → daraus entsteht ein **Testsatz** (z. B. 200 korrigierte Mails), gegen den jede neue Prompt-Version gemessen wird, bevor sie live geht.

### 7. Vorgänge, Status und Antwort-Uhr

**Zuordnung Mail → Vorgang** (in dieser Reihenfolge):
1. Thread gehört schon zu einem Vorgang → gleicher Vorgang.
2. Referenznummer (Angebots-, Schaden-, Rechnungsnr.) passt → dieser Vorgang.
3. Gleicher Kontakt + offener Vorgang + ähnliche Objektadresse → Vorschlag (Prüfliste, wenn unsicher).
4. Sonst neuer Vorgang (nur bei Kategorien, die Arbeit bedeuten; Werbung erzeugt keinen Vorgang).

**Statuslogik (automatisch, manuell überschreibbar):**

| Ereignis | Neuer Status |
|---|---|
| Neue Kundenmail, Antwort erwartet | `zu_erledigen`, Antwort-Uhr startet ab Eingangszeit |
| Wir senden eine Antwort (Ordner Gesendet) | `wartet_extern`, Antwort-Uhr stoppt |
| Termin bestätigt | `wartet_termin`, `faellig_am` = Termin |
| `wartet_extern` > 7 Tage ohne Rückmeldung | zurück auf `zu_erledigen` mit Aufgabe „nachhaken“ |
| Mensch klickt „erledigt“ | `erledigt` |
| Neue Mail in erledigtem Vorgang | wieder `zu_erledigen` |

**Antwort-Uhr** (Muster wie Front-„Time goals“): gemessen ab der ältesten unbeantworteten eingehenden Mail, nur in Geschäftszeiten (Mo–Fr 7–17 Uhr, Feiertage des Bundeslandes).
- Anfrage Neukunde: Warnung nach 4 Std, Alarm nach 1 Werktag.
- Reklamation/Schaden/Versicherung: Warnung nach 2 Std.
- Mahnung/Frist: sofort in „Heute wichtig“.
Schwellen sind Vorschläge – bitte nach eigenem Anspruch einstellen.

### 8. Suche

Hybridsuche in Postgres:
- **Volltext** (`tsvector`, Sprache `german`) für exakte Begriffe: Namen, Straßen, Rechnungsnummern.
- **Vektorsuche** (`pgvector`) für Bedeutung: „der Kunde mit dem undichten Flachdach in Neustadt“.
- Beide Ergebnislisten per **Reciprocal Rank Fusion** zusammenführen: `score = Σ 1/(60 + rang)`; `FULL OUTER JOIN`, damit Treffer aus nur einer Liste nicht verloren gehen.
- Filter (Zeitraum, Kategorie, Vorgang) **vor** der Zusammenführung in beiden Teilabfragen anwenden.
- Zusätzlich Suche in Anhang-Texten.

### 9. Recht, Datenschutz, Sicherheit

**Aufbewahrung (Sekundärquellen, keine Rechtsberatung – mit Steuerberater klären):**
- Handels- und Geschäftsbriefe (auch als E-Mail): **6 Jahre** (§ 257 HGB), ab Ende des Kalenderjahres.
- Buchungsbelege (z. B. Rechnungen): **8 Jahre** seit 01.01.2025 (Viertes Bürokratieentlastungsgesetz, laut IHK).
- Einzelne Quellen nennen für steuerrelevante Korrespondenz 10 Jahre.
- GoBD: aufbewahrungspflichtige Mails müssen über die ganze Frist verfügbar, lesbar und (wo ursprünglich maschinell auswertbar) auswertbar bleiben.
- **Empfehlung (einfachste sichere Regel):** Roh-Archiv **10 Jahre ab Jahresende** aufbewahren, nicht veränderbar (Dateien schreibgeschützt, Hash in DB, tägliche Prüfsummenkontrolle), danach Löschlauf mit Protokoll. Ein eigenes Archiv ersetzt nicht automatisch ein zertifiziertes revisionssicheres Archiv – das mit dem Steuerberater abstimmen.

**Datenschutz (DSGVO):**
- KI-Anbieter mit AVV und Verarbeitung in der EU; vertraglich kein Training auf unseren Daten.
- Nur den bereinigten Text an die KI senden, Anhänge nur wenn nötig.
- Zugang zum Dashboard nur mit Anmeldung + zweitem Faktor; HTTPS; Server-Firewall; DB nicht öffentlich erreichbar.
- Zugangsdaten (App-Passwort) **nicht** im Repo speichern. Hinweis: In diesem Repo liegen bereits `.env`-Dateien und eine Datei mit Zugangsdaten im Klartext eingecheckt – das sollte separat bereinigt werden (Schlüssel austauschen).
- Backups verschlüsselt, Off-Site, Wiederherstellung einmal im Quartal testen.

### 10. Dashboard-Ansichten

| Ansicht | Inhalt |
|---|---|
| **Heute** | Fristen ≤ 2 Tage, Antwort-Uhr-Warnungen, Mahnungen, Termine heute |
| **Anfragen** | neue Anfragen als Karten: Name, Ort, Anliegen, Telefon (anklickbar), wartet seit |
| **Wartet auf andere** | eigene Mails ohne Antwort, sortiert nach Tagen |
| **Vorgänge** | Tabelle/Kanban nach Status, filterbar nach Kategorie |
| **Kundenakte** | alle Vorgänge, Mails, Anhänge, Termine eines Kontakts/Objekts |
| **Belege** | Eingangsrechnungen mit Betrag, Fälligkeit, Status bezahlt/offen |
| **Schleuse** | unbekannte Absender: Ja / Lesestoff / Belege / Blockieren |
| **Prüfliste** | unsichere KI-Zuordnungen zum Bestätigen |
| **Systemzustand** | letzter Abgleich, Fehler, Queue-Länge, KI-Kosten pro Tag |

Plus **Tagesbrief** um 6:30 Uhr als Push/Mail: 5–10 Zeilen aus der Ansicht „Heute“.

### 11. Umsetzung in Phasen

| Phase | Inhalt | Ergebnis |
|---|---|---|
| **0 – Prüfen** | IMAP-Fähigkeiten von web.de testen (Abschnitt 3); bestehenden Sekretärin-Code und DB sichten | Klarheit über IDLE/QRESYNC und Andockpunkte |
| **1 – Fundament** | Sync (INBOX + Gesendet + Spam), Roh-Archiv, Parsing, Threading, Kontakte, Volltextsuche, Systemzustand | Vollständige, durchsuchbare Kopie aller Mails |
| **2 – Ordnung** | Regeln, Schleuse, KI-Klassifikation + Extraktion, Prüfliste, Vorgänge | Jede Mail hat Kategorie und Vorgang |
| **3 – Überblick** | Status-Automatik, Antwort-Uhr, „Wartet auf andere“, Tagesbrief, Belege-Ansicht, Vektorsuche | Tagesansicht ist arbeitsfähig |
| **4 – Rückkanal** (optional) | Etiketten/Ordner nach web.de zurückschreiben, Antwortentwürfe, Anbindung an Branchen-/Angebotssoftware | Weniger Doppelarbeit |

Abnahme je Phase mit echten Mails: z. B. Phase 1 erst fertig, wenn Anzahl Mails in DB = Anzahl auf dem Server (pro Ordner) und eine Testmail innerhalb von 2 Min (bzw. Sekunden mit IDLE) erscheint.

### 12. Messgrößen

- Abgleich-Verzögerung (Eingang web.de → in DB), Ziel < 2 Min.
- Anteil Mails ohne Vorgang/Kategorie, Ziel < 2 %.
- KI-Trefferquote gegen Testsatz, Ziel ≥ 95 % bei Kategorie.
- Durchschnittliche Antwortzeit auf Neukunden-Anfragen (Geschäftsstunden).
- Anzahl offener Vorgänge mit überschrittener Antwort-Uhr, Ziel 0.

### 13. Offene Annahmen (bitte bestätigen/korrigieren)

1. Mailmenge ca. 20–200 pro Tag; Altbestand ca. 5–10 Jahre.
2. Nur ein Postfach (web.de); später evtl. weitere Adressen.
3. Nutzer: Betriebsinhaber + evtl. Büro; keine großen Teams.
4. Die Sekretärin läuft auf dem gleichen Server (Hetzner, Ubuntu); Postgres darf dort laufen.
5. Es gibt eine Branchen-/Angebotssoftware, deren Nummern in Mails auftauchen (für Zuordnung nutzbar).

---

## Quellen (abgerufen 23.11.2026)

- web.de IMAP-Daten und Freischaltung: [getmailbird – web.de IMAP/SMTP](https://www.getmailbird.com/setup/de/access-web-de-via-imap-smtp), [teltarif – POP/IMAP-Daten](https://www.teltarif.de/internet/email-adresse.html?update=26465755), [web.de Blog – POP3/IMAP](https://web.de/blog/posts/erklaerung-pop3-imap/527/), [Apple Community – App-Passwort](https://communities.apple.com/de/thread/256354829)
- IDLE-Erneuerung 29 Min: [Infomaniak FAQ](https://www.infomaniak.com/de/support/faq/136/gerer-les-connexions-imap-automatisees-et-eviter-les-deconnexions)
- CONDSTORE/QRESYNC: [RFC 7162](https://datatracker.ietf.org/doc/html/rfc7162.html)
- Threading: [IMAP THREAD Draft](https://datatracker.ietf.org/doc/html/draft-ietf-imapext-thread), [Mozilla MailNews Threading](https://wiki.mozilla.org/MailNews:Message_Threading)
- HEY: [Screener](https://help.hey.com/article/722-the-screener), [Imbox](https://help.hey.com/article/759-imbox), [Feed](https://help.hey.com/article/761-the-feed), [Paper Trail](https://help.hey.com/article/787-paper-trail)
- Superhuman: [Organize with AI](https://help.superhuman.com/hc/en-us/articles/45274846287891-Organize-with-AI), [Sort Smarter](https://help.superhuman.com/hc/en-us/articles/45266296636947-Sort-Smarter), [TechCrunch 02/2025](https://techcrunch.com/2025/02/19/superhuman-introduces-ai-powered-categorization-to-reduce-spammy-emails-in-your-inbox)
- Front: [Time goal rules](https://help.front.com/en/articles/2107), [Ticket statuses](https://help.front.com/en/articles/1300288)
- LLM-Triage-Muster: [Astronomer Reference Architecture](https://astronomer.io/docs/learn/reference-architecture-email-triage), [Pydantic-AI Triage](https://dev.to/reactance0083/how-i-built-an-email-auto-triage-system-with-pydantic-ai-fastapi-and-linear-1njb), [Chipper Cash](https://www.chippercash.com/blog/how-we-automated-fraud-email-triage-at-chipper-cash)
- Hybridsuche: [ParadeDB – Hybrid Search](https://paradedb.com/blog/hybrid-search-in-postgresql-the-missing-manual), [Supabase Hybrid Search](https://supabase.com/docs/guides/ai/hybrid-search)
- Aufbewahrung: [IHK Karlsruhe](https://www.ihk.de/karlsruhe/fachthemen/steuerrecht/wissenswertes/aufbewahrung-geschaeftsunterlagen-2458728), [IHK Frankfurt](https://www.frankfurt-main.ihk.de/recht/uebersicht-alle-rechtsthemen/steuerrecht/abgabenordnung/aufbewahrung-von-geschaeftsunterlagen-5195530), [Lexware](https://www.lexware.de/wissen/buchhaltung-finanzen/e-mail-archivierung/), [IONOS](https://www.ionos.com/de-ch/digitalguide/e-mail/e-mail-technik/e-mail-archivierung-von-geschaeftsnachrichten/)
