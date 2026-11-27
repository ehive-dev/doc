# SmartHub (Dashboard)

Mit SmartHub öffnest du die Apps auf eHive One, prüfst ihren Status und erreichst die Einstellungen für Gerät, Netzwerk, USB-Speicher, Passwort, Updates und Backups.

Dokumentierter Softwarestand: **SmartHub 1.1.77** · Ansichten geprüft am 27.11.2026.

## Öffnen und Navigation

- Im Browser `http://ehiveone.local/` oder `http://<IP-ADRESSE>/` öffnen.
- Über den seitlichen Griff das Menü öffnen. Die App-Liste ist nach Integrationen, Monitoring, Billing und Tools gegliedert.
- Eine App auswählen, um sie im Hauptbereich zu öffnen. Die Statusanzeige neben der App zeigt ihre Erreichbarkeit.
- Oben im Menü befinden sich Systeminformationen, die Umschaltung zwischen Hell und Dunkel sowie die Einstellungen.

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

Darunter befinden sich **App-Freischaltungen** und **USB-Speicher**. Verfügbarkeit und nutzbare Apps hängen von Hardware und Freischaltungen ab.

![SmartHub Einstellungen – Gerätestatus, Darstellung, Freischaltungen und USB-Speicher](../assets/images/ui-smarthub-settings-overview.png)

### Netzwerk ändern

Im Bereich **Netzwerk** werden Verbindung, Hostname und IP-Modus konfiguriert. Für eine manuelle IPv4-Konfiguration sind IP-Adresse, Präfix, Gateway und DNS erforderlich. Ein vorhandener USB-WLAN-Adapter wird in der Verbindungsauswahl berücksichtigt; ohne Adapter zeigt SmartHub einen entsprechenden Hinweis.

LAN-Änderungen werden erst nach der angezeigten Bestätigung dauerhaft übernommen. Vor einer Änderung die neue Adresse und den Zugriffspfad prüfen.

![SmartHub Netzwerkbereich mit Verbindung und manueller IPv4-Konfiguration](../assets/images/ui-smarthub-settings-network.png)

### USB-App-Speicher

Im Bereich **USB-Speicher** wählst du einen erkannten Datenträger aus. **Als App-Speicher auswählen** ordnet ihn den unterstützten USB-Apps zu. **Stick initialisieren** ist ein eigener, löschender Vorgang.

!!! warning "Initialisieren löscht den ausgewählten Stick"
    Dabei werden alle Dateien auf dem ausgewählten Stick gelöscht, einschließlich vorhandener Backups und App-Daten. Vorher Datenträger und Sicherung prüfen. Das Auswählen eines Sticks als App-Speicher ist von seiner Initialisierung zu unterscheiden.

![SmartHub USB-Speicher mit getrennten Aktionen für Initialisierung und Auswahl](../assets/images/ui-smarthub-settings-usb.png)

### Systemzeit und NTP

Der Zeitbereich zeigt die lokale Zeit und Zeitzone. NTP-Modus und Zeitserver lassen sich dort prüfen und gezielt speichern. Die Systemvorgabe und der Gateway-Modus sind im Dialog erläutert.

![SmartHub Systemzeit, Zeitzone und NTP-Einstellungen](../assets/images/ui-smarthub-settings-time.png)

### Passwort ändern

Im Passwortbereich werden das aktuelle Passwort, das neue Passwort und dessen Wiederholung eingetragen. Erst **Passwort setzen** übernimmt die Änderung.

![SmartHub Passwortbereich mit drei getrennten Passwortfeldern](../assets/images/ui-smarthub-settings-password.png)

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
