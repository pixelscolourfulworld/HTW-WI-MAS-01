# Grobkonzeption: Service-/REST-Tasks & RPA-Bots (OrthoMade GmbH)

## 1. Zielsetzung & Systemarchitektur

Zur durchgängigen Automatisierung der Kernprozesse der **OrthoMade GmbH** (**P1: Auftrag und Bestellung** sowie **P3/P4: Mitarbeitereinstellung**) wird die Workflow-Engine **Camunda Platform 7** mit zwei Automatisierungsansätzen kombiniert:

1. **Service-/REST-Tasks ($\ge 3$):** Direkte System-zu-System-Integrationen über standardisierte HTTP/REST-Schnittstellen (Camunda HTTP-Connector bzw. External Task Pattern) für Benachrichtigungen, Routen-/Lieferzeitberechnungen und Stammdatenabfragen.
2. **RPA-Bots ($\ge 3$):** UI-basierte Software-Roboter (**UiPath Studio**) zur automatisierten Übertragung lokaler Datenquellen (Excel-Tabellen, Bewerbungsdokumente) in die Weboberfläche der **Camunda Tasklist**.

---

## 2. Grobkonzeption der Service-/REST-Tasks ($\ge 3$)

### Übersicht der Service-/REST-Tasks

| ID | Prozess & BPMN-Aktivität | Typ & Methode | Externe Schnittstelle / Zielsystem | Zweck |
| :--- | :--- | :--- | :--- | :--- |
| **ST-1** | **P1:** Auftragsbestätigung & Versandinfo senden (`Task_Mail`) | Service Task (`POST`) | Slack Incoming Webhook / E-Mail-REST-API (z. B. Mailtrap/SendGrid) | Automatische Bestätigung nach Auftragsfreigabe |
| **ST-2** | **P1:** Routenplanung & Lieferzeit berechnen (`Task_Route`) | Service Task (`GET` / `POST`) | OpenRouteService API (OSRM / Routing-API) | Berechnung von Entfernung und Fahrzeit ab Werkstatt |
| **ST-3** | **P3/P4:** HR-Slack-Alarm bei vollständiger Bewerbung (`Task_HRAlert`) | Service Task (`POST`) | Slack Incoming Webhook (`#hr-recruiting`) | Sofortige Benachrichtigung der Personalabteilung |
| **ST-4** *(opt.)* | **P1:** Artikelpreis & Lieferstatus abrufen (`Task_ArtikelAPI`) | Service Task (`GET`) | Interne ERP-/Mock-REST-API (`json-server`) | Abruf aktueller Stückpreise für die Kalkulation |

---

### Detailkonzeption der Service-/REST-Tasks

#### ST-1: Auftragsbestätigung & Versandbenachrichtigung (P1)
* **Prozesskontext:** Prozess `p1_bestellung` (*Auftrag und Bestellung*), direkt nach `Task_Freigabe` (*Auftrag bestätigen und freigeben*).
* **Technische Umsetzung:** Camunda `ServiceTask` mit `camunda:connector` (`http-connector`).
* **Schnittstelle & Request:**
  * **Methode & URL:** `POST https://hooks.slack.com/services/...` (alternativ E-Mail-Gateway-Endpunkt)
  * **Header:** `Content-Type: application/json`
  * **Input (Payload aus Prozessvariablen):**
    ```json
    {
      "text": "Auftrag ${auftragNr} (Kunde: ${kundeId}, Produkt: ${produktTyp}, Menge: ${bestellmenge}) wurde freigegeben."
    }
    ```
* **Output & Variablen-Mapping:** Auslesen von `statusCode` (`200 OK`) in die Prozessvariable `mailStatus`.
* **Fehlerbehandlung:** Bei HTTP-Status $\ge 400$ oder Timeout greift ein angeheftetes **BPMN Error Boundary Event** (`ERR_BENACHRICHTIGUNG`), das den Vorgang zur manuellen Nachbearbeitung an den Vertrieb eskaliert.

#### ST-2: Routenplanung & Lieferzeitberechnung ab Werkstatt (P1)
* **Prozesskontext:** Prozess `p1_bestellung`, unmittelbar vor `Task_Liefern` (*Lieferung vorbereiten*) im Standardauftrags-Pfad.
* **Technische Umsetzung:** Camunda `ServiceTask` mit `camunda:connector` (`http-connector`).
* **Schnittstelle & Request:**
  * **Methode & URL:** `GET https://api.openrouteservice.org/v2/directions/driving-car?start=13.388860,52.517037&end=${zielKoordinaten}`
  * **Authentifizierung:** HTTP-Header `Authorization: <API-Key>`
  * **Input-Variablen:** `kundeId`, `zielKoordinaten` (Kundenstandort), fester Startpunkt *OrthoMade Werkstatt Berlin*.
* **Output & Variablen-Mapping (JavaScript/Spin-Parser im Output-Parameter):**
  * `distanzKm`: Strecke in Kilometern (`routes[0].summary.distance / 1000`)
  * `geschaetzteLieferzeitMin`: Fahrzeit in Minuten (`routes[0].summary.duration / 60`)
* **Fehlerbehandlung:** Bei nicht auflösbarer Adresse oder API-Ausfall setzt ein Default-Fallback `geschaetzteLieferzeitMin = -1` und informiert den Lager-/Versandmitarbeiter im Formular.

#### ST-3: HR-Slack-Alarm bei vollständiger Bewerbung (P3/P4)
* **Prozesskontext:** Bewerbungsprozess (*Mitarbeitereinstellung*), direkt im Anschluss an die automatisierte Vollständigkeitsprüfung durch Bot B3 (wenn `unterlagenVollstaendig == true`).
* **Technische Umsetzung:** Camunda `ServiceTask` (`http-connector`).
* **Schnittstelle & Request:**
  * **Methode & URL:** `POST https://hooks.slack.com/services/...` (Zielkanal `#hr-recruiting`)
  * **Header:** `Content-Type: application/json`
  * **Input (Payload):**
    ```json
    {
      "text": "Neue vollständige Bewerbung eingegangen (Status: vollständig). Bitte fachliche Sichtung und Interviewtermin planen."
    }
    ```
* **Output & Variablen-Mapping:** Speichern des HTTP-Status (`statusCode`) zur Revisionssicherheit in der Camunda-Historie.
* **Fehlerbehandlung:** Retry-Konfiguration in Camunda (`R3/PT1M` – 3 Wiederholungen im Abstand von 1 Minute bei temporären Netzwerkfehlern).

---

## 3. Grobkonzeption der RPA-Bots ($\ge 3$)

### Übersicht der RPA-Bots (UiPath Studio)

| Bot-ID & Projektname | Zugehöriger Prozess & Task | Datenquelle (Input) | Zielsystem & Ergebnis (Output) |
| :--- | :--- | :--- | :--- |
| **B1 (`B1_ProzessStart`)** | **P1:** Startformular `Bestellung geht ein` (`Start_Bestellung`) | `Data\Bestellungen.xlsx` (Blatt `Bestellungen`) | Startet je Zeile eine Instanz in Camunda & befüllt `kundeId`, `auftragNr`, `produktTyp`, `bestellmenge`, `lieferadresse` |
| **B2 (`B2_Lagerbestand`)** | **P1:** `Lagerbestand prüfen` (`Task_Lager`) | Camunda Task-Beschreibung + `Data\Lagerbestand.xlsx` | Prüft Bestand, setzt Checkbox `lagerVerfuegbar` & bucht Bestand in Excel ab |
| **B3 (`B3_Bewerbungspruefung`)** | **P3/P4:** `Unterlagen auf Vollständigkeit prüfen` | Lokaler Ordner `Data\Bewerbung_aktuell\` (PDFs) | Prüft Lebenslauf, Anschreiben & Zeugnis und setzt `unterlagenVollstaendig` |

---

### Detailkonzeption der RPA-Bots

#### Bot B1: Auftrags-Starter (`B1_ProzessStart`)
* **Fachliche Aufgabe:** Automatisiertes Einlesen von Sammelbestellungen aus Excel und Starten je einer Prozessinstanz von P1 pro Bestellung (Aufgabe 3B, 10 Testfälle).
* **Voraussetzungen:** Camunda Run läuft auf `http://localhost:8080`, `p1_bestellung.bpmn` und `sub_datenpruefung_3d.bpmn` sind deployt, Google Chrome mit UiPath-Erweiterung (im Inkognitomodus zugelassen).
* **Eingabedatei:** `Data\Bestellungen.xlsx`, Blatt `Bestellungen`, Spalten `kundeId`, `auftragNr`, `produktTyp`, `bestellmenge`, `lieferadresse`.
* **Ablauflogik:**
  1. Liest die Eingabedatei per `Read Range Workbook` in die `DataTable` `dtBestellungen`.
  2. Öffnet die Camunda Tasklist in Chrome (Inkognito) und meldet sich mit `in_User` / `in_Passwort` an, falls das Login-Formular sichtbar ist.
  3. Für jede Zeile (`For Each Row`):
     * Klick auf *Start process* und Auswahl von *P1 Auftrag und Bestellung*.
     * Ausfüllen der fünf Felder im Startformular und Klick auf *Start*.
     * Prüfung per `Check App State`, ob der Startdialog geschlossen ist. Erst dann wird die Instanz als gestartet protokolliert.
* **Ergebnis:** Pro Zeile eine laufende Instanz mit offener Aufgabe *„Bestellung entgegennehmen und erfassen“*, die von Mitarbeitenden geprüft und abgeschlossen wird.
* **Fehlerbehandlung:** `Try Catch` pro Bestellung: Screenshot (`Fehler_<auftragNr>.png`), Eintrag im Log, Schließen des Dialogs, weiter mit der nächsten Zeile.

#### Bot B2: Lagerbestands-Prüfer (`B2_Lagerbestand`)
* **Fachliche Aufgabe:** Automatisierte Prüfung der Artikelverfügbarkeit für Standardaufträge und Reservierung/Abbuchung im lokalen Lagerbestand.
* **Ablauflogik:**
  1. Liest `Data\Lagerbestand.xlsx` (Spalten `produktTyp`, `bestand`) in `dtLager`.
  2. Prüft in einer `While`-Schleife per `Check App State`, ob in der Camunda Tasklist noch Aufgaben vom Typ *„Lagerbestand prüfen“* vorliegen.
  3. Öffnet jede Aufgabe (*Claim*), wechselt auf den Tab *Description* und liest den Beschreibungstext (`Artikel: ${produktTyp} | Menge: ${bestellmenge} | Auftrag: ${auftragNr}`) per `Get Text` und regulären Ausdrücken (`Regex`) aus.
  4. Ermittelt per `Lookup Data Table` den aktuellen Lagerbestand und vergleicht `intVerfuegbar >= intMenge`.
  5. Wechselt auf den Tab *Form*: Bei ausreichendem Bestand wird die Checkbox `lagerVerfuegbar` aktiviert (*Check*) und die reservierte Menge in `dtLager` abgezogen; andernfalls bleibt die Checkbox deaktiviert (*Uncheck*). Abschließend Klick auf *Complete*.
  6. Schreibt nach Schleifenende die aktualisierte Tabelle per `Write Range Workbook` zurück in `Data\Lagerbestand.xlsx`.
* **Fehlerbehandlung:** `Try Catch` pro Prüfaufgabe mit automatischem Fehler-Screenshot (`Fehler_Lager_<auftragNr>.png`) und sauberem Schleifenabbruch bei UI-Timeout.

#### Bot B3: Bewerbungsunterlagen-Prüfer (`B3_Bewerbungspruefung`)
* **Fachliche Aufgabe:** Formale Vollständigkeitsprüfung neu eingegangener Bewerbungsunterlagen vor der fachlichen Sichtung durch HR.
* **Ablauflogik:**
  1. Ermittelt relativ zum Projektverzeichnis über `System.IO.Directory.GetFiles("Data\Bewerbung_aktuell")` alle abgelegten Dateien.
  2. Prüft per LINQ-Abfrage auf das Vorhandensein der drei Pflichtdokumente (**Lebenslauf**, **Anschreiben**, **Zeugnis**) und setzt `bVollst = True/False` sowie eine Liste fehlender Dokumente (`strFehlend`).
  3. Öffnet die Camunda Tasklist (inkl. Login-Prüfung per `Check App State`), öffnet die offene Aufgabe *„Unterlagen auf Vollständigkeit prüfen“* (*Claim*), setzt bzw. entfernt die Checkbox `unterlagenVollstaendig` entsprechend `bVollst` und schließt die Aufgabe über *Complete* ab.
* **Fehlerbehandlung:** Prüfung, ob der Ordner `Data\Bewerbung_aktuell` existiert, ausführliches Logging der gefundenen/fehlenden Dokumente sowie `Try Catch` mit Screenshot (`Fehler_B3.png`) im Fehlerfall.

---

## 4. Zusammenspiel im Gesamtprozess (End-to-End-Fluss)

1. **Bot B1** startet die Bestellungen aus Excel $\rightarrow$ Vertrieb prüft Vollständigkeit.
2. Bei Standardaufträgen übernimmt **Bot B2** die Lagerprüfung und Bestandsabbuchung.
3. Nach manueller Freigabe versendet **Service-Task ST-1** automatisch die Auftragsbestätigung, während **Service-Task ST-2** die Lieferzeit ab Werkstatt berechnet.
4. Parallel dazu prüft **Bot B3** im Bewerbungsprozess eingehende Bewerbungsunterlagen und löst bei Vollständigkeit über **Service-Task ST-3** einen Slack-Alarm für die Personalabteilung aus.