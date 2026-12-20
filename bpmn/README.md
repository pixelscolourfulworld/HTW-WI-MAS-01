# OrthoMade GmbH – Workflow-Projekt (Camunda 7)

Diese Anleitung beschreibt, wie man die Dateien einrichtet, startet und testet. 

---

## 1. Voraussetzungen

| Was | Version |
|---|---|
| Camunda Run | 7.23.0 |
| Java | openjdk 21.0.13.1 |
| Camunda Modeler | 7.20 |
| UiPath Studio | Studio 2027.0.208 |
| Browser | Chrome (für die Bots) |
| Betriebssystem der Anleitung | Windows, PowerShell |

Die Versionen müssen im ganzen Team gleich sein.

---

## 2. Zugangsdaten (API-Keys) besorgen

Die REST-Skripte lesen ihre Schlüssel aus **Umgebungsvariablen**. **Keine Schlüssel in Dateien, ins Repository oder in einen Chat schreiben.**

| Variable | Wofür | Woher |
|---|---|---|
| `GOOGLE_MAPS_API_KEY` | P1: Lieferroute (Routes API muss aktiviert sein) | Google Cloud Console |
| `SLACK_WEBHOOK_URL` | P1: Slack-Meldung bei Auftragsfreigabe | Slack-App, Incoming Webhook |
| `TRELLO_KEY` | P3: Trello-Karte je Servicefall | Trello Power-Up (Client-/API-Key) |
| `TRELLO_TOKEN` | P3 | Trello, per Autorisierungs-Link |
| `TRELLO_LIST_ID` | P3: Liste, in der die Karten landen | Trello-API (siehe unten) |

**Jedes Teammitglied legt am besten eigene Keys an** (alle sind kostenlos) und benutzt dieselbe `TRELLO_LIST_ID` und denselben Slack-Kanal. Alternativ werden die Werte über einen privaten Kanal geteilt (z. B. Passwortmanager), niemals im Repository.

### 2.1 Google Maps
1. Google Cloud Console öffnen, Projekt anlegen oder wählen.
2. **Routes API** aktivieren.
3. Unter „Anmeldedaten" einen API-Key erstellen und auf die Routes API einschränken.

### 2.2 Slack (Incoming Webhook)
Es wird nur die **Webhook-URL** gebraucht, **kein** Bot-Token (`xoxb-…`) und kein App-Token (`xapp-…`).
1. Kostenlosen Slack-Workspace anlegen, darin einen Kanal, z. B. `#auftraege`.
2. https://api.slack.com/apps → **Create New App** → **From scratch** (Name z. B. „Camunda Bot").
3. Links **Incoming Webhooks** öffnen und auf **On** stellen.
4. Unten **Add New Webhook to Workspace**, Kanal wählen, **Allow**.
5. Die angezeigte URL `https://hooks.slack.com/services/…` kopieren. Das ist `SLACK_WEBHOOK_URL`.

Hinweis: Beim Anlegen per Manifest verlangt Slack einen `bot_user` im Manifest. Mit „From scratch" gibt es dieses Problem nicht.

Test (PowerShell):
```powershell
Invoke-RestMethod -Method Post -Uri $env:SLACK_WEBHOOK_URL -ContentType "application/json" -Body '{"text":"Test aus PowerShell"}'
```
Antwort `ok` und Nachricht im Kanal = fertig. (Mit `curl.exe` gibt es in PowerShell Quoting-Probleme, deshalb `Invoke-RestMethod` nehmen.)

### 2.3 Trello
1. Einen eigenen **Arbeitsbereich** anlegen (ohne Arbeitsbereich zeigt die Power-Up-Seite „kein Mitglied eines Arbeitsbereichs"). Darin ein **privates** Board mit einer Liste, z. B. „Servicefälle".
2. https://trello.com/power-ups/admin → **Neues Power-Up erstellen**. Für URL-Felder (Iframe-Connector, Callback) genügen Platzhalter wie `https://example.com` bzw. `https://localhost`.
3. Im Power-Up unter **API-Schlüssel** den Key generieren. Das ist `TRELLO_KEY`.
4. Token erzeugen, im Browser öffnen (`DEIN_KEY` ersetzen) und **Erlauben** klicken:
   ```
   https://trello.com/1/authorize?expiration=never&scope=read,write&response_type=token&name=CamundaTest&key=DEIN_KEY
   ```
   Der angezeigte Token ist `TRELLO_TOKEN`.
5. Board-ID holen (im Browser öffnen):
   ```
   https://api.trello.com/1/members/me/boards?key=DEIN_KEY&token=DEIN_TOKEN&fields=name
   ```
6. Listen-ID holen (`BOARD_ID` aus Schritt 5, ohne Anführungszeichen):
   ```
   https://api.trello.com/1/boards/BOARD_ID/lists?key=DEIN_KEY&token=DEIN_TOKEN&fields=name
   ```
   Die `id` der Ziel-Liste ist `TRELLO_LIST_ID`.

Test (legt eine Karte an):
```powershell
curl.exe -X POST "https://api.trello.com/1/cards?idList=$env:TRELLO_LIST_ID&name=Test&key=$env:TRELLO_KEY&token=$env:TRELLO_TOKEN"
```
Kommt JSON mit `shortUrl` zurück und die Karte erscheint auf dem Board, passt alles.

### 2.4 Google Maps testen
```powershell
$h = @{ "X-Goog-Api-Key" = $env:GOOGLE_MAPS_API_KEY; "X-Goog-FieldMask" = "routes.distanceMeters,routes.duration,routes.localizedValues" }
$b = '{"origin":{"address":"Berlin, Deutschland"},"destination":{"address":"Alexanderplatz 1, 10178 Berlin"},"travelMode":"DRIVE","languageCode":"de-DE","units":"METRIC"}'
Invoke-RestMethod -Method Post -Uri "https://routes.googleapis.com/directions/v2:computeRoutes" -Headers $h -ContentType "application/json" -Body $b | ConvertTo-Json -Depth 6
```
JSON mit `distanceMeters` = Key und Routes API funktionieren. Fehler 403 = Routes API nicht aktiviert oder Key auf eine andere API eingeschränkt.

---

## 3. Camunda Run starten

**Wichtig:** Die Variablen müssen in **demselben PowerShell-Fenster** gesetzt sein, aus dem Camunda gestartet wird. Nicht per Doppelklick auf `start.bat` starten und Variablen nicht nachträglich setzen, sonst sieht Camunda sie nicht.

```powershell
cd "C:\Pfad\zu\camunda-bpm-run-7.23.0"
$env:GOOGLE_MAPS_API_KEY = "..."
$env:SLACK_WEBHOOK_URL   = "https://hooks.slack.com/services/..."
$env:TRELLO_KEY          = "..."
$env:TRELLO_TOKEN        = "..."
$env:TRELLO_LIST_ID      = "..."
echo $env:SLACK_WEBHOOK_URL      # Kontrolle: die URL muss erscheinen
.\start.bat                      # macOS/Linux: ./start.sh
```

Läuft noch ein altes Camunda, vorher beenden:
```powershell
Get-Process java -ErrorAction SilentlyContinue
Stop-Process -Name java
```

---

## 4. Prozesse deployen

- Im Camunda Modeler auf das Raketen-Symbol („Deploy"), Endpoint `http://localhost:8080/engine-rest`.

Danach im Cockpit prüfen, dass alle Prozesse und Subprozesse sichtbar sind. Nach **jeder** Änderung an einer BPMN-Datei neu deployen und danach eine **neue** Instanz starten. Laufende und alte Instanzen behalten die alte Version.

---

## 5. Worker für External Tasks starten

Camunda führt External Tasks nicht selbst aus, ein **Worker** muss sie abholen. Für Tests genügt ein Worker, der jeden Task sofort als erledigt meldet. In einem **zweiten PowerShell-Fenster** (Fenster offen lassen):

```powershell
$base = "http://localhost:8080/engine-rest"
$req = @{ workerId="test"; maxTasks=10; topics=@("mail","liefern","kontaktieren","informieren" | % { @{topicName=$_; lockDuration=60000} }) } | ConvertTo-Json -Depth 5
while ($true) {
  $tasks = Invoke-RestMethod -Method Post -Uri "$base/external-task/fetchAndLock" -ContentType "application/json" -Body $req
  foreach ($t in $tasks) {
    Invoke-RestMethod -Method Post -Uri "$base/external-task/$($t.id)/complete" -ContentType "application/json" -Body '{"workerId":"test"}'
    Write-Host "erledigt: $($t.topicName)"
  }
  Start-Sleep 2
}
```

Solange nichts erscheint, wartet der Worker. Sobald ein Task ankommt, steht `erledigt: mail` o. Ä. im Fenster. Beenden mit Strg+C.

Prüfen, ob ein Task wartet (im Cockpit: Instanz → Reiter **External Tasks**, Spalte **Topic** darf nicht leer sein) oder per Terminal:
```powershell
Invoke-RestMethod "http://localhost:8080/engine-rest/external-task?topicName=mail" | Select id, topicName, workerId, processInstanceId
```

---

## 6. Prozesse starten und testen

Man kann jeden Prozess auf zwei Arten starten und die Daten entweder **in Formularfeldern ausfüllen** oder **im Terminal eingeben**.

### Variante A: Felder ausfüllen (Tasklist)
1. Tasklist öffnen, oben **Start process**, den Prozess wählen und das Startformular ausfüllen (Kunden-ID, Auftragsnummer, Produkt, Menge, Lieferadresse).
2. Aufgaben in der Tasklist öffnen, Felder ausfüllen bzw. anhaken und **Complete** klicken.
3. Aufgaben ohne Formular haben nur eine generische Ansicht: einfach **Complete** klicken.

Boolean-Felder: **nicht angehakt = nein/false**, angehakt = ja/true.

### Variante B: Im Terminal eingeben (Start per Nachricht)

Zuerst `$base` setzen (falls noch nicht geschehen):
```powershell
$base = "http://localhost:8080/engine-rest"
```

**P1 starten:**
```powershell
$body = @{ messageName = "Bestellung"; processVariables = @{
  kundeId = @{value="K-1001"; type="String"}
  auftragNr = @{value="A-2026-001"; type="String"}
  produktTyp = @{value="Unterschenkelprothese"; type="String"}
  bestellmenge = @{value=2; type="Long"}
  lieferadresse = @{value="Alexanderplatz 1, 10178 Berlin"; type="String"} } } | ConvertTo-Json -Depth 5
Invoke-RestMethod -Method Post -Uri "$base/message" -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

**P3 starten:**
```powershell
$body = @{ messageName = "Kundenanfrage"; processVariables = @{
  kundeId = @{value="K-1001"; type="String"}
  auftragNr = @{value="A-2026-003"; type="String"}
  anliegen = @{value="Prothese drückt am Schaft"; type="String"} } } | ConvertTo-Json -Depth 5
Invoke-RestMethod -Method Post -Uri "$base/message" -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

Die Umwandlung in UTF-8-Bytes ist nötig, sonst lehnt Camunda Umlaute ab (`Invalid UTF-8 start byte 0xfc`). Alternativ Umlaute weglassen.

Nach dem Start in der Tasklist die jeweils **neueste** Aufgabe bearbeiten (die Liste enthält oft alte Aufgaben früherer Tests).

### 7.1 Testablauf P1 (Standardpfad)
1. Bestellung entgegennehmen und erfassen: Complete.
2. Vollständigkeit prüfen: **nur „Angaben vollständig" anhaken**, „Maßanfertigung" leer lassen. Complete.
3. Lagerbestand prüfen: „Ausreichend Bestand" anhaken. Complete.
4. Bestand reservieren: Complete.
5. Auftrag bestätigen und freigeben: Complete.

Danach läuft automatisch: Slack-Meldung → Mail (Worker, `erledigt: mail`) → Lieferroute (Google Maps) → Weiterleiten (Worker, `erledigt: liefern`) → Ende.

Weitere Pfade testen: Angaben unvollständig (Nachforderung), Maßanfertigung = ja (Subprozess `sub_datenpruefung_3d.bpmn` muss deployt sein), Lager nicht verfügbar.

### 7.2 Testablauf P3
1. Anliegen erfassen: Complete.
2. Art der Anfrage bestimmen: `allgemein` eintragen (**klein geschrieben**, sonst greift die Bedingung nicht; weitere Werte: `technisch`, `reklamation`). Complete.
3. Frage direkt beantworten: Complete.
4. Ergebnis kontrollieren: **„Problem gelöst" anhaken**. Complete.
5. Worker erledigt „Kunden über Ergebnis informieren" (`erledigt: informieren`).
6. Servicefall dokumentieren: Complete.

Danach läuft das Trello-Skript. Zweiten Pfad testen: bei „Ergebnis kontrollieren" **nichts anhaken**. Der Prozess läuft über „Fall erneut prüfen" zurück zur Art-Bestimmung.

### 7.3 Ergebnis prüfen

| Anbindung | Woran man es sieht |
|---|---|
| Slack | Nachricht im Slack-Kanal; Variable `slackStatusCode` = 200 |
| Google Maps | Variablen `routeStatusCode` = 200, `routeDistanzKm`, `routeDauerMin`, `routeText` |
| Trello | Neue Karte „Servicefall <Auftragsnummer> (<Art>)" auf dem Board; `trelloStatusCode` = 200, `trelloKarteUrl` |

Variablen einer **laufenden** Instanz: Cockpit → Prozess → Instanz → Reiter **Variables**. Beendete Instanzen sind im Cockpit nicht mehr unter Runtime sichtbar. Wenn ihr die Werte einer Instanz sehen wollt, lasst sie vor dem letzten Task stehen (z. B. Worker für `liefern` kurz weglassen), dann sind die Route-Variablen im Cockpit sichtbar. Für Trello und Slack ist das Ergebnis ohnehin direkt im jeweiligen Dienst zu sehen.

Bedeutung der Statuscodes:

| Code | Bedeutung |
|---|---|
| 200 | Aufruf erfolgreich |
| -2 | Übersprungen: Variable fehlt (Camunda nicht aus dem Fenster mit den `$env:`-Werten gestartet) oder keine Lieferadresse. Der Prozess läuft trotzdem weiter. |
| -1 | Aufruf fehlgeschlagen; Grund in `slackFehler`, `routeFehler` bzw. `trelloFehler` |
| 400/403/404 | Der Dienst hat abgelehnt; Antworttext steht in der Fehlervariable |

Slack ist optional: Ohne `SLACK_WEBHOOK_URL` läuft der Prozess mit `slackStatusCode = -2` durch. Für die Abgabe sollte Slack mit einem echten Webhook getestet sein.

---

## 8. RPA-Bots

(muss noch hinzugefügt werden)

---

## 9. Teamarbeit

- Repository: (https://github.com/pixelscolourfulworld/HTW-WI-MAS-01/)
- Vor jedem Sprintwechsel und vor jeder Abgabe: Stand aus dem Repository ziehen, in einer frischen Camunda-Run-Umgebung deployen und einmal komplett durchspielen (inklusive Worker).
- Verantwortlich für die Integrationstests: Tom Höfer
- Konventionen: TODO: Benennungsregeln für Prozesse, Formulare, Skripte, Bots
- Geheimnisse (Keys, Token, Webhook-URL) gehören nie ins Repository. Nach der Abgabe Token und Webhook widerrufen bzw. neu erzeugen.
