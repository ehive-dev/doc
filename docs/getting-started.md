# Inbetriebnahme

## Voraussetzung: Firewall und Schutzmaßnahmen

Für den Betrieb von eHive One ist immer eine geeignete, aktiv konfigurierte Firewall mit abgestimmten Schutzmaßnahmen zwingend erforderlich. Dies gilt auch bei Nutzung des Tunnel Managers. Vor Inbetriebnahme müssen die Regeln und Freigaben mit dem Betreiber bzw. der zuständigen IT-/OT-Administration abgestimmt und geprüft werden. Der Tunnel ersetzt keine Firewall. Verbindliche Maßnahmen und Haftungshinweise: [Garantie & Haftung](legal/warranty-liability.md#verbindliche-firewall-und-schutzmanahmen).

Unsere [Video-Tutorials zur Inbetriebnahme](https://www.ehiv3.de/videos.html) findest du auf der eHive-Website.

## Montage

- Montage auf **Hutschiene**.
- Betrieb nur in **trockener Innenumgebung**.
- **Nicht offen** montieren – vorgesehen für **Schaltschrank / Abdeckung** (Schutzart IP20).
- Für ausreichende Luftzirkulation im Schaltschrank sorgen; oberhalb und unterhalb des Geräts mindestens 40 mm freien Luftweg vorsehen.

## Versorgung

Es gibt zwei Versorgungswege:

1. **12–30 V DC** über Schraub-/Push-In-Klemme
2. **PoE:** über Ethernet (wenn PoE vorhanden)

Netzteil-Empfehlung:
- **mindestens 15 W**

## Netzwerk

- Standardmäßig bezieht das Gerät seine IP-Adresse per **DHCP**.
- Hostname ab Werk: **`ehiveone`**
- mDNS-Name: **`ehiveone.local`**

## Erster Zugriff

1. PC/Notebook im selben Netzwerk.
2. Browser öffnen:
   - `http://ehiveone.local/`
   - oder `http://<IP-ADRESSE>/`
3. Wenn `ehiveone.local` nicht funktioniert:
   - IP in Router-/DHCP-Liste nachsehen
   - bei Fehlkonfiguration `NetMode` verwenden (siehe *Software → NetMode (Netzwerk-Taster)*)
4. Login:
   - Benutzer: `admin`
   - Verwende das bei der Einrichtung festgelegte eHive-Passwort. Bei der Ersteinrichtung fordert dich SmartHub gegebenenfalls auf, ein neues Passwort festzulegen. [Welches Passwort gilt für evcc?](software/smarthub.md#passwort-andern)

> Hinweis: `NetMode` setzt die Zugangspasswörter zurück und startet das Gerät neu. Der Ablauf dauert ca. 1 Minute.

## Erste Schritte nach Login

1. Öffne die **eHive-Einstellungen** in der linken Seitenleiste. Unter **Darstellung → Startansicht** kannst du [zwischen SmartHub und evcc Hub wählen](software/smarthub.md#startansicht-wahlen). Unter **Zugänge** kannst du dein Passwort ändern.
2. Optional: Hostname anpassen.
3. Optional: Netzwerk (DHCP/Statisch) konfigurieren.
4. Bei Bedarf: Remote-Zugriff über Tunnel Manager einrichten (für Installateure/Service). Für den Zugang wird das Admin-Passwort benötigt.

## Alternative: Vorbereitung per USB-Stick

Ab SmartHub `1.1.65` können Installateure wiederkehrende Einstellungen bereits in der Werkstatt vorbereiten und anschließend am Gerät übernehmen lassen. Dazu wird ein Stick mit dem Label `EHIVE` oder `EHIVE_BACKUP` verwendet. SmartHub legt auf einem leeren Stick automatisch die vollständige Konfigurationsvorlage, eine Statusdatei sowie Ordner für Branding, Logs und Backups an.

Anleitung: [USB-Konfiguration für die Werkstatt](software/usb-konfiguration.md).
