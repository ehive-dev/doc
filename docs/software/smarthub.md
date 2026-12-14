# SmartHub (Dashboard)

Mit SmartHub öffnest du die Apps auf eHive One, prüfst ihren Status und erreichst die Einstellungen für Gerät, Netzwerk, USB-Speicher, Passwort, Updates und Backups.

Diese Anleitung beschreibt die Startansicht, Zugänge und USB-Auswahl ab **SmartHub 1.1.96**. Einzelne Abbildungen zeigen frühere Versionen.

## Öffnen und Navigation

Öffne `http://ehiveone.local/` oder `http://<IP-ADRESSE>/` im Browser. Über die eHive-Startseite erreichst du beide Ansichten. Beim direkten Aufruf von evcc über Port 7070 fehlt die SmartHub-Navigation.

- **SmartHub** zeigt links einen Griff. Öffne damit die Seitenleiste und wähle eine App. Oben findest du die Systeminformationen, den Wechsel zwischen Hell und Dunkel und die Einstellungen.
- **evcc Hub** startet mit evcc. Öffne **Mehr → SmartHub** für die App-Kacheln und den App Store. Über **Mehr → Updater** erreichst du die Updates.

**Der Griff links fehlt?** Öffne in evcc **Mehr → Konfiguration → System → eHive-Einstellungen**. Auf dem Smartphone findest du **Mehr** über die drei Punkte unten rechts. Unter [Startansicht wählen](#startansicht-wahlen) erfährst du, wie du die Seitenleiste zurückholst. Alternativ öffnest du `http://ehiveone.local/?hub=1` und wählst **Einstellungen**. Dieser Direktzugriff ändert deine gespeicherte Ansicht nicht.

![SmartHub 1.1.77 mit App-Menü und geöffneter Anwendung](../assets/images/ui-smarthub-main.png)

## Login für Einstellungen

Die Einstellungen sind separat geschützt. Beim Öffnen wird das Gerätepasswort abgefragt.

- Benutzer: `admin`
- Passwort: das bei der Integration festgelegte Gerätepasswort.

Beim ersten Start kann SmartHub das Festlegen eines neuen Admin-Passworts verlangen. Das Login-Fenster dient nur zur Anmeldung; Netzwerk- und Systemänderungen werden erst in den Einstellungen vorgenommen.

![SmartHub Anmeldung für die geschützten Einstellungen](../assets/images/ui-smarthub-settings-login.png)

## App Store und App-Aktionen

Der App Store zeigt verfügbare Apps und ihren Installationsstatus. Das Drei-Punkte-Menü bietet je nach App und Zustand Installation, Neustart, Update-Prüfung bzw. Aktualisierung oder Deinstallation. Die installierte Version wird im Menü angezeigt.

Gesperrte Apps benötigen eine passende Freischaltung. Bei Node-RED und ioBroker gehören auf unterstützter Hardware außerdem ein eingerichteter USB-App-Speicher und die jeweilige App-Freischaltung zu den Voraussetzungen.

Installationen und Aktualisierungen laufen als Auftrag auf dem eHive weiter. Ein Neuladen der Seite beendet den Auftrag nicht. Bei geschützten Aktionen kann SmartHub erneut nach dem Gerätepasswort fragen.

![SmartHub App Store mit Installationsstatus und ioManager-Aktionsmenü](../assets/images/ui-smarthub-appstore-actions.png)

## Systeminformationen

Das Info-Symbol oben im App-Menü öffnet die Systeminformationen. Sie zeigen SmartHub-Version, Seriennummer, Speicher- und USB-Status sowie CPU-, Temperatur- und RAM-Werte mit Verlauf. Für Supportanfragen die angezeigte Version und den betroffenen Zeitpunkt notieren.

![SmartHub 1.1.77 – Systeminformationen mit aktuellen Messwerten und Verlauf](../assets/images/ui-smarthub-system-info.png)

## Einstellungen

### Geräte- und Netzwerkstatus, Darstellung

Der Statusbereich zeigt Hostname, mDNS-Adresse, IPv4, Gateway, DNS und Verbindung. Im Bereich **Darstellung** wählst du Hell oder Dunkel. Diese Auswahl gilt für SmartHub und die eHive-Apps in diesem Browser.

### Startansicht wählen

1. Öffne die **eHive-Einstellungen**. In SmartHub findest du sie oben in der linken Seitenleiste. Im evcc Hub gehst du über **Mehr → Konfiguration → System → eHive-Einstellungen**.
2. Gehe zu **Darstellung → Startansicht** unter den Feldern **Hell** und **Dunkel**.
3. Wähle **SmartHub** oder **evcc Hub** und klicke auf **Ansicht wechseln**. Die Startseite lädt neu. Ist die gewählte Ansicht schon aktiv, bleibt die Schaltfläche grau.

![Darstellung mit den Optionen evcc Hub und SmartHub. SmartHub mit linker Seitenleiste ist ausgewählt.](../assets/images/smarthub-196-startansicht.png)

| Deine Auswahl | So öffnest du deine Apps |
| --- | --- |
| **SmartHub** | Der Griff am linken Bildschirmrand öffnet die Seitenleiste. Wähle dort die gewünschte App. |
| **evcc Hub** | Der linke Griff entfällt. Unter **Mehr → SmartHub → Meine Apps** öffnest du die App über ihre Kachel. |

![App-Kacheln im evcc Hub nach Auswahl von Mehr und SmartHub](../assets/images/smarthub-196-kacheln.png)

**Bei einer Neuinstallation** ist SmartHub mit linker Seitenleiste voreingestellt. **Bei einem Update** bleibt eine ausdrücklich gespeicherte Auswahl erhalten. Falls du die Kacheln in 1.1.95 oder 1.1.95-rc.1 automatisch erhalten und keine Auswahl gespeichert hast, erscheint mit 1.1.96 wieder die Seitenleiste.

Die Auswahl gilt für diesen Browser und die verwendete Geräteadresse. So kannst du am PC die Seitenleiste und auf dem Smartphone die Kacheln nutzen. Beim Wechsel der Ansicht bleiben Apps, Daten und [Passwörter](#passwort-andern) unverändert.

### Netzwerk ändern

Im Bereich **Netzwerk** werden Verbindung, Hostname und IP-Modus konfiguriert. Für eine manuelle IPv4-Konfiguration sind IP-Adresse, Präfix, Gateway und DNS erforderlich. Ein vorhandener USB-WLAN-Adapter wird in der Verbindungsauswahl berücksichtigt; ohne Adapter zeigt SmartHub einen entsprechenden Hinweis.

LAN-Änderungen werden erst nach der angezeigten Bestätigung dauerhaft übernommen. Vor einer Änderung die neue Adresse und den Zugriffspfad prüfen.

![SmartHub Netzwerkbereich mit Verbindung und manueller IPv4-Konfiguration](../assets/images/ui-smarthub-settings-network.png)

### USB-App-Speicher

Öffne **USB-Speicher → Liste aktualisieren**, nachdem du einen Stick angeschlossen oder entfernt hast.

- **Ein geeigneter Speicher** wird bei der Installation von Node-RED oder ioBroker automatisch zugeordnet, sofern noch keine Zuordnung besteht. Die Schaltfläche **Als App-Speicher auswählen** entfällt.
- **Mehrere geeignete Speicher** stehen zur Auswahl? Wenn die Apps freigeschaltet sind, wähle den gewünschten Stick in der Liste und klicke auf **Als App-Speicher auswählen**. Gibt es mehrere geeignete Partitionen auf demselben Stick, heißt die Schaltfläche **Partition als App-Speicher auswählen**.
- **Ein bereits zugeordneter Stick** wird beim Anschließen eines anderen Sticks nicht automatisch ersetzt.

![USB-Speicher mit einem geeigneten Stick. Die manuelle Auswahl des App-Speichers entfällt.](../assets/images/smarthub-196-usb-stick.png)

!!! warning "Stick initialisieren löscht alle Daten"
    Zum Auswählen musst du den Stick nicht initialisieren. Wenn du **Stick initialisieren** bestätigst, werden alle Dateien auf diesem Stick einschließlich Backups und App-Daten gelöscht.

### Systemzeit und NTP

Der Zeitbereich zeigt die lokale Zeit und Zeitzone. NTP-Modus und Zeitserver lassen sich dort prüfen und gezielt speichern. Die Systemvorgabe und der Gateway-Modus sind im Dialog erläutert.

![SmartHub Systemzeit, Zeitzone und NTP-Einstellungen](../assets/images/ui-smarthub-settings-time.png)

### Passwort ändern

Unter **eHive-Einstellungen → Zugänge** siehst du, ob eHive und evcc getrennte Anmeldungen oder ein gemeinsames Gerätepasswort verwenden.

| Situation | Welches Passwort gilt? |
| --- | --- |
| Getrennte Anmeldungen | Verwende für SmartHub dein eHive-Passwort und für evcc dein bisheriges evcc-Passwort. Ein Update oder ein Wechsel der Startansicht führt die Passwörter nicht zusammen. |
| Ersteinrichtung | Wenn evcc erreichbar ist und noch kein eigenes Passwort hat, übernimmt es das neu gewählte eHive-Passwort. Ein vorhandenes evcc-Passwort bleibt erhalten. |
| Gemeinsames Gerätepasswort | Für SmartHub und evcc gilt dasselbe Passwort. Eine Änderung des gemeinsamen Gerätepassworts gilt für beide. |

#### Gerätepasswörter zusammenführen

Wenn du die getrennten Anmeldungen behalten möchtest, kannst du diesen Schritt überspringen.

1. Öffne **Zugänge → Gerätepasswörter zusammenführen**.
2. Gib dein aktuelles **eHive-Passwort** und dein **bisheriges evcc-Passwort** ein. Lass das zweite Feld nur leer, wenn für evcc noch kein Passwort gesetzt wurde.
3. Bestätige mit **eHive-Passwort für evcc übernehmen**.

Nach erfolgreicher Übernahme gilt dein **bisheriges eHive-Passwort für beide**. Es ersetzt das bisherige evcc-Passwort. Andere SmartHub-Sitzungen werden beendet.

![Zugänge bei getrennten Anmeldungen mit der Möglichkeit, das eHive-Passwort für evcc zu übernehmen](../assets/images/smarthub-196-zugaenge.png)

Zum Ändern gibst du das aktuelle Passwort und zweimal das neue Passwort ein. Prüfe vor **Passwort setzen**, ob über dem Formular **Nur das eHive-Passwort ändern** oder **Gemeinsames Gerätepasswort ändern** steht.

### Inbetriebnahme und System

Der Bereich **Inbetriebnahme** zeigt die hinterlegten Anlagendaten und bietet das archivierte IBN-Protokoll an. Über **Inbetriebnahme erneut starten** lässt sich der Assistent bei späteren Änderungen erneut ausführen. Vorhandene Einstellungen werden als Entwurf übernommen; Prüfungen, Abnahme und Backups müssen erneut bestätigt werden.

Im separaten Bereich **System** wird der Geräteneustart ausgelöst. Während des Neustarts ist eHive One vorübergehend nicht erreichbar.

![SmartHub Systembereich mit Neustart-Schaltfläche](../assets/images/ui-smarthub-settings-system.png)

### Updates und Wiederherstellung

Über das Update-Symbol in den Einstellungen erreichst du die Update-/Rettungsoberfläche:

- `http://ehiveone.local/update/`
- `http://<IP-ADRESSE>/update/`
- `http://<IP-ADRESSE>:3003/` als direkter Rettungszugriff

Details: [Updates](../maintenance/updates.md) und [Backup und Wiederherstellung](../maintenance/backup-restore.md).

### USB-Konfiguration

Installateure können Netzwerk, Zeitserver, USB-WLAN, Admin-Passwort, automatische Backups und evcc White Label in der Werkstatt auf einem vorbereiteten USB-Stick hinterlegen. SmartHub übernimmt nur ausdrücklich mit `apply=true` freigegebene Bereiche und schreibt den aktiven Zustand nach der Verarbeitung in `status.conf` zurück.

Der Ablauf einschließlich LED-Signalen, Logging und Dateistruktur steht unter [USB-Konfiguration für die Werkstatt](usb-konfiguration.md).

## Prüfung nach Updates

- SmartHub öffnen und Version in den Systeminformationen prüfen.
- App-Liste und Statusanzeigen kontrollieren.
- App Store und Drei-Punkte-Menü einer App öffnen.
- Nach Anmeldung Gerätestatus, Netzwerk, USB-Speicher, Passwortbereich und Systemaktionen prüfen.
- Update-/Rettungsoberfläche über `/update/` öffnen.

## Troubleshooting

- **SmartHub nicht erreichbar:** IP-Adresse, mDNS und NetMode prüfen.
- **App nicht erreichbar:** Installationsstatus im App Store und die jeweilige App-Dokumentation prüfen.
- **App gesperrt:** Hardwarevoraussetzungen, Freischaltung und gegebenenfalls USB-App-Speicher prüfen.
- **Einstellungen öffnen nicht:** Gerätepasswort prüfen und Browser neu laden.
- **Update-Aktion fehlt:** installierten Softwarestand und angebotene Aktionen im App-Menü prüfen.
