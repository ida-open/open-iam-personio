# Spezifikation — Open IAM Personio Adapter

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

---

**Bearbeitungsstand:** Draft; offene Produkt- und Vertragsdetails sind Freigabeblocker.

## 1. Algorithmen und Datenflüsse

API v1 ist ein vorläufiger Kandidat. Die v2 Persons/Employments API ist vor Freigabe als Alternative zu prüfen.
V1 liefert aktuelle Attributwerte, keine beliebige historische oder geplante Sicht. Falls die Austritts- oder
Mehrfachbeschäftigungssemantik nicht nachweisbar ist, darf v1 nicht freigegeben werden.

<!--
Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.
-->

### LH-FA-01.a — Einbindung und Vertragsprüfung

**Eingabe:** Quellenbindung, Mandantenkennung und SourceRequest. **Ausgabe:** SourceSnapshot.

1. Den Adapter über den öffentlichen IdentitySource-Port der unterstützten Open-IAM-Version registrieren.
2. Die Vertragsversion bei Build und Integration anhand der Kompatibilitätsmatrix prüfen.
3. Mapping, Freigaben und Lebenszyklusentscheidungen vollständig Open IAM überlassen.

**Komplexität:** O(1) für die Bindungsprüfung. **Fehlermodi:** inkompatibler Vertrag, ungültige Bindung.

### LH-FA-02.a — Auflösung der Betreiberbindung

**Eingabe:** tenantId, binding. **Ausgabe:** bindungsspezifischer HTTP-Zugriff.

1. Basisadresse und Geheimnisreferenz aus der Betreiberbindung auflösen.
2. Client-ID und Client-Secret über den öffentlichen Geheimniszugriff beziehen.
3. Über `POST /v1/auth` ein Zugriffstoken beziehen; für Leseaufrufe `Authorization: Bearer <token>` verwenden.
4. Fehlende Zugangsdaten vor dem ersten HTTP-Aufruf ablehnen; keine Zugangsdaten protokollieren.

**Komplexität:** O(1). **Fehlermodi:** fehlendes Geheimnis, ungültige Adresse, abgelehnte Authentifizierung.

### LH-FA-03.a — Vollständiger Abruf

**Eingabe:** gültige Bindung, angeforderte Spalten. **Ausgabe:** vollständig gelesener Personalbestand.

1. Die benötigten Employee-Felder einschließlich Kennung und notwendiger Prüffelder bestimmen.
   Den Attributkatalog vor dem Bestandsabruf prüfen; fehlende Leserechte nicht als leere Werte interpretieren.
2. `GET /v1/company/employees` mit `attributes[]`, `offset` und `limit` aufrufen; keine Delta-Filter setzen.
3. Keine Filter auf aktive Beschäftigte setzen. Seiten bis zur bestätigten Erschöpfung des Bestands lesen.
4. Offset gemäß bestätigtem Seitenlimit erhöhen; doppelte IDs, widersprüchliche Metadaten und Seitenfehler ablehnen.
5. Erst nach vollständiger Prüfung einen Snapshot bereitstellen. Leere Bestände nach dem Kernvertrag behandeln.

Das Ende anhand `metadata.current_page`, `total_pages` und `total_elements` prüfen; Gesamtanzahl abgleichen.
Offset-Pagination garantiert keine Isolation. Gleichzeitige Änderungen und serverseitige Sichtbarkeitsgrenzen sind
vor Freigabe anhand realer Tests zu bewerten; erkennbare Inkonsistenzen führen zum Abbruch.

**Komplexität:** O(n) Abruf, O(n) Speicher für n Datensätze. **Fehlermodi:** Seitenfehler, Duplikate, Limits.

### LH-FA-04.a — Quellenkennung

**Eingabe:** Employee-Datensatz. **Ausgabe:** Quellenkennung oder Defekt.

1. `id` als Kandidat für die technische Aktenkennung lesen und auf Nichtleere prüfen.
2. Keine Kennung aus Namen, E-Mail-Adressen oder laufenden Nummern erzeugen.
3. Stabilität bei Umbenennung und Wiedereintritt für die unterstützte Version nachweisen.
4. Die Kennung erst nach diesem Nachweis als stabile Personenkennung freigeben; andernfalls bleibt die Freigabe offen.

**Komplexität:** O(1) je Datensatz. **Fehlermodi:** fehlende oder widersprüchliche Kennung.

### LH-FA-05.a — Feldprojektion

**Eingabe:** SourceRequest.columns und Employee-Datensatz. **Ausgabe:** SourceRecord.fields.

1. Spalten gegen den Feldkatalog und `GET /v1/company/employees/attributes` prüfen; keine freien Abfragen zulassen.
2. Nur angeforderte Felder und technisch notwendige Prüffelder abrufen.
3. Werte gemäß Typ- und Normalisierungsregeln des öffentlichen Quellvertrags darstellen.
4. Optionale leere Werte von unbekannten oder nicht zugänglichen Spalten unterscheiden.
5. Technische Prüffelder nicht ungefragt in die Ausgabe übernehmen.

**Komplexität:** O(n × k) für k Spalten. **Fehlermodi:** unbekannte Spalte, ungültiger Wert, fehlende Berechtigung.

### LH-FA-06.a — Stichtag und Austritt

**Eingabe:** hire_date, termination_date, status, SourceRequest.runDate. **Ausgabe:** vertragsgemäße Datumswerte.

1. Datumswerte als Kalenderdaten prüfen und im Quellformat ausgeben.
2. Ausschließlich runDate als fachlichen Laufstichtag verwenden; keine lokale Uhr als Ersatz.
3. Zukünftige Ein- und Austritte nicht aus dem Bestand entfernen.
4. Aus einem Status allein kein Austrittsdatum ableiten; widersprüchliche Angaben als Defekt behandeln.
5. Die Bedeutung der Statuswerte und Datumsgrenzen je Produktversion nachweisen.

**Komplexität:** O(1) je Datensatz. **Fehlermodi:** ungültiges Datum, widersprüchlicher Status.

### LH-FA-07.a — Mehrere Akten

**Eingabe:** vollständig gelesene Personalakten. **Ausgabe:** eindeutige Datensätze oder Defekte.

1. Nur nachgewiesene fachliche Verknüpfungen des unterstützten Datenmodells verwenden.
2. Keine heuristische Zusammenführung anhand von Namen oder E-Mail durchführen.
3. Mehrdeutige Zuordnungen gemäß Quellvertrag behandeln; keine willkürliche Auswahl einer Akte.
4. Wiedereintritt, Arbeitgeberwechsel und parallele Beschäftigungen vor Freigabe anhand realer Datenmodelle prüfen.

**Komplexität:** O(n) bei indexierter Zuordnung. **Fehlermodi:** mehrdeutige Zuordnung, widersprüchliche Akten.

### LH-FA-08.a — Snapshot und Digest

**Eingabe:** vollständige geprüfte Datensätze. **Ausgabe:** SourceSnapshot.

1. Datensätze deterministisch anhand der geprüften Quellenkennung ordnen.
2. Positionen und Spalten gemäß öffentlichem Quellvertrag vergeben.
3. SHA-256 über eine deterministische, eindeutig abgegrenzte Darstellung der vertragsrelevanten Daten bilden.
4. Die konkrete Digest-Kodierung gegen den Kernvertrag und dessen Testkit prüfen; keine eigene inkompatible Semantik.
5. Snapshot erst nach erfolgreicher vollständiger Verarbeitung veröffentlichen.

**Komplexität:** O(n log n + n × k). **Fehlermodi:** unvollständiger Bestand, Ressourcenlimit, Kodierungsfehler.

### LH-FA-09.a — Fehlerklassifikation

**Eingabe:** HTTP-Ergebnis oder fachlicher Datensatz. **Ausgabe:** Vertragsfehler oder SourceRecord.

1. Transport-, Berechtigungs-, Format- und Limitfehler als Fehler des gesamten Abrufs behandeln.
2. Fachliche Defekte ausschließlich gemäß SourceRecord.defect kennzeichnen.
3. Bei defekten Datensätzen kein erfundenes Austrittsdatum liefern; die Kernregeln für Austrittsfelder beachten.
4. Keine erfolgreichen Teilbestände und keine stillschweigend verworfenen Datensätze liefern.

**Komplexität:** O(n). **Fehlermodi:** siehe §4.

### LH-FA-10.a — Lesender Zugriff

**Eingabe:** interne Abrufoperation. **Ausgabe:** freigegebener HTTP-Aufruf oder Ablehnung.

1. Nur freigegebene REST-Leseoperationen und die Tokenbeschaffung zulassen.
2. POST ausschließlich zur Tokenbeschaffung zulassen; keine POST-, PUT-, PATCH- oder DELETE-Aufrufe auf Personaldaten.
3. Serverseitige Leseberechtigungen zusätzlich zur clientseitigen Einschränkung nachweisen.

**Komplexität:** O(1). **Fehlermodi:** nicht freigegebene Operation.

---

## 2. Datenstrukturen und Schemas

<!--
Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).
-->

### SPEC-001 — Betreiberbindung

Logisches Schema; konkrete Binding-Typen und Geheimnisreferenzen folgen der unterstützten Open-IAM-Version.

| Feld          | Typ               | Bedeutung                                                 |
| ------------- | ----------------- | --------------------------------------------------------- |
| baseUrl       | HTTPS-URI         | Offizieller Personio-API-Endpunkt; abweichend nur im Test |
| credentialRef | Geheimnisreferenz | Client-ID und Client-Secret                               |

Keine Geheimniswerte in fachlicher Konfiguration. Bindungen und HTTP-Zustand dürfen nicht mandantenübergreifend
wiederverwendet werden. TLS-Zertifikats- und Hostnamenprüfung sind obligatorisch.

### SPEC-002 — Feldkatalog Employee

Kandidaten für die erste unterstützte Produktversion; Feldexistenz, Typen und Rechte sind vor Freigabe nachzuweisen.

| Quellspalte      | Personio-Attribut | Bedeutung               |
| ---------------- | ----------------- | ----------------------- |
| id               | id                | Technische Aktenkennung |
| first_name       | first_name        | Vorname                 |
| last_name        | last_name         | Nachname                |
| email            | email             | Dienstliche E-Mail      |
| hire_date        | hire_date         | Eintritt                |
| termination_date | termination_date  | Austritt                |
| status           | status            | Beschäftigungsstatus    |
| department       | department        | Organisationseinheit    |
| subcompany       | subcompany        | Arbeitgeber             |
| supervisor       | supervisor        | Vorgesetztenbezug       |

Beziehungsattribute werden nur nach bestätigter Struktur auf stabile Kennungen oder skalare Werte projiziert.
Custom Fields (`dynamic_*`) sind nur
nach dokumentierter Freigabe und Prüfung ihrer Typen und Berechtigungen unterstützt.

### SPEC-003 — Externer Quellvertrag

IdentitySource, SourceRequest, SourceSnapshot, SourceRecord und FieldKey werden aus Open IAM bezogen, nicht nachgebaut.
Die Spaltenreihenfolge folgt dem Request. fieldKeys ist eine reine Funktion ohne Netzwerkzugriff; die genaue
System- und Feldidentifikation wird gegen die Loop-Prevention-Regeln des unterstützten Kernvertrags festgelegt.

### SPEC-004 — REST-Antwort

Die Listenoperation liefert `success`, `data` und Paginierungsmetadaten. Employee-Objekte enthalten `attributes`
mit typisierten `value`-Einträgen. Fehlende Pflichtstrukturen, falsche Typen oder ungültiges JSON sind Formatfehler. Die
tatsächliche Antwortform wird im Live-Test
gegen die freigegebene Personio-API-Version verifiziert.

## 3. Defaults und Konstanten

<!--
Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.
-->

| ID       | Name               | Wert           | Begründung                                      |
| -------- | ------------------ | -------------- | ----------------------------------------------- |
| SPEC-005 | PAGE_SIZE          | 100 (Entwurf)  | Begrenzte Seiten; serverseitiges Limit prüfen   |
| SPEC-006 | CONNECT_TIMEOUT    | 10 s (Entwurf) | Endlicher Verbindungsaufbau                     |
| SPEC-007 | REQUEST_TIMEOUT    | 30 s (Entwurf) | Endliche Einzelanfrage                          |
| SPEC-008 | MAX_RETRIES        | 2 (Entwurf)    | Begrenzte Wiederholung transienter GET-Fehler   |
| SPEC-009 | MAX_RECORDS        | Offen          | Lastprofil vor Abnahme festlegen                |
| SPEC-010 | MAX_RESPONSE_BYTES | Offen          | Größenlimit vor Abnahme festlegen               |
| SPEC-011 | MAX_RUN_DURATION   | Offen          | Gesamtlaufzeit einschließlich Retries begrenzen |

Retries nur bei vorübergehenden Transportfehlern, HTTP 429 oder geeigneten 5xx-Antworten; keine Wiederholung bei
Authentifizierungs- oder Formatfehlern. Retry-After nur innerhalb des verbleibenden Zeitbudgets berücksichtigen.
Alle offenen Grenzwerte müssen vor Freigabe festgelegt und getestet werden.

## 4. Fehler-Codes und Logging-Felder

<!--
Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).
-->

| ID       | Code                  | Bedingung                                | Aktion                        |
| -------- | --------------------- | ---------------------------------------- | ----------------------------- |
| SPEC-012 | SOURCE_UNAVAILABLE    | Transport, HTTP-Zugriffsfehler           | Gesamtabruf abbrechen         |
| SPEC-013 | SOURCE_FORMAT_INVALID | Ungültige Antwort oder Bestandsstruktur  | Gesamtabruf abbrechen         |
| SPEC-014 | SOURCE_LIMIT_EXCEEDED | Größen- oder Bestandslimit überschritten | Gesamtabruf abbrechen         |
| SPEC-015 | SOURCE_COLUMN_MISSING | Angeforderte Spalte fehlt                | Gesamtabruf abbrechen         |
| SPEC-016 | SourceRecord.defect   | Fachlicher Defekt                        | Nach Kernvertrag kennzeichnen |

Die Codes sind aus dem öffentlichen Open-IAM-Vertrag zu übernehmen; die genaue Zuordnung einschließlich Timeout
und Berechtigungsfehler ist vor Freigabe gegen dessen normative Version zu prüfen.

### SPEC-017 — Logging

Zulässige Diagnosefelder: Adaptertyp, nicht personenbezogene Korrelationskennung, Fehlercode, HTTP-Status,
Laufzeit und aggregierte Anzahl gelesener Datensätze. Keine Header, Geheimnisse, Antwortkörper, Personalkennungen
oder personenbezogenen Feldwerte. Externe Fehlermeldungen vor Ausgabe bereinigen.

## 5. Metriken und Tracing-Felder

<!--
Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).
-->

| ID       | Span                 | Pflicht-Attribute                              | Quelle      |
| -------- | -------------------- | ---------------------------------------------- | ----------- |
| SPEC-018 | personio.source.open | adapter.type, outcome                          | Adapterlauf |
| SPEC-019 | personio.source.page | http.request.method, http.response.status_code | HTTP-Abruf  |

HTTP-Status nur bei vorhandener Antwort. Vorgeschlagene Span-Namen sind mit der Observability-Konvention des
Kernframeworks abzugleichen. Keine Personalwerte oder Geheimnisse in Attributen; keine personenbezogenen Labels.

## 6. Externe Verträge

| ID       | System   | Version      | Vertrag-Datei                                              |
| -------- | -------- | ------------ | ---------------------------------------------------------- |
| SPEC-020 | Open IAM | Offen        | Öffentlicher IdentitySource-Vertrag, SPEC-358 und SPEC-509 |
| SPEC-021 | Personio | v1 (Entwurf) | Employee-Listenoperation und Attributkatalog               |
| SPEC-022 | Personio | v1 (Entwurf) | Authentifizierung und Tokenvertrag                         |

Quellen:

- <https://github.com/ida-open/open-iam/blob/main/spec/specification.md>
- <https://developer.personio.de/v1.0/reference/get_company-employees>
- <https://developer.personio.de/v1.0/reference/get_company-employees-attributes>
- <https://developer.personio.de/v1.0/docs/getting-started-with-the-personio-api>
- <https://developer.personio.de/v1.0/docs/pagination-adoption-guide-for-v1-get-employees-endpoint>

Vor Freigabe sind unveränderliche Versionsreferenzen, Vertragsdateien und die Kompatibilitätsmatrix festzulegen.
Die hier genannten Links sind Recherchegrundlagen, keine bereits verifizierten Versionsverträge.

## 7. Festlegungen der Harness-Werkzeuge

<!--
Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).
-->

| ID       | Werkzeug          | Festlegung                                                                  |
| -------- | ----------------- | --------------------------------------------------------------------------- |
| SPEC-023 | Vertragsprüfung   | Öffentliche Port-Contract-Tests für jede unterstützte Kernversion           |
| SPEC-024 | Integrationstest  | Lokales HTTP-Testdouble und separater Live-Test mit synthetischen Daten     |
| SPEC-025 | Fehlerstimulation | Kontrollierte HTTP-Fehler, Limits und Abbrüche zusätzlich zum Live-Test     |
| SPEC-026 | Lizenzprüfung     | Keine proprietären Personio-Implementierungsbestandteile im Adapterartefakt |

Konkrete Make-Targets und Gate-Implementierungen werden erst nach Prüfung der vorhandenen Harness-Werkzeuge
festgelegt. Die Baseline-Gates werden nicht durch diese Festlegungen ersetzt.

Die reale Testmatrix umfasst Pagination, inaktive und ausgeschiedene Akten, Stichtage, Wiedereintritt,
Mehrdeutigkeit, getrennte Mandanten, Leserechte, TLS-Fehler, reproduzierbaren Digest und Ressourcenlimits.
Der Adapter bleibt ein getrenntes MIT-Artefakt; Live-Tests benötigen einen autorisierten SaaS-Testmandanten.
Die Betriebsdokumentation enthält die nachgewiesenen Versionen, Rechte, Felder, Grenzen und Fehlerdiagnosen.

## 8. Historie

<!--
Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).
-->

| Datum      | Änderung                                                                                 |
| ---------- | ---------------------------------------------------------------------------------------- |
| 2026-12-05 | Initialer technischer Entwurf zu Lastenheft 0.1.0; offene Produktverträge gekennzeichnet |

