# Inbetriebnahme

## Voraussetzung: Firewall und Schutzmaßnahmen

Für den Betrieb von eHive One ist immer eine geeignete, aktiv konfigurierte Firewall mit abgestimmten Schutzmaßnahmen zwingend erforderlich. Dies gilt auch bei Nutzung des Tunnel Managers. Vor Inbetriebnahme müssen die Regeln und Freigaben mit dem Betreiber bzw. der zuständigen IT-/OT-Administration abgestimmt und geprüft werden. Der Tunnel ersetzt keine Firewall. Verbindliche Maßnahmen und Haftungshinweise: [Garantie & Haftung](legal/warranty-liability.md#verbindliche-firewall-und-schutzmanahmen).


!!! info "Videoanleitung für Endnutzer"
    [eHive One mit SmartHub und evcc einrichten – Teil 1 (YouTube, 6:10 Min.)](https://www.youtube.com/watch?v=zfNJP1pp494)

    Wir zeigen die erste Inbetriebnahme vom QR-Code bis zur Sicherung und Abnahme. Die Messwerte der Beispielanlage sind simuliert. Arbeiten im Zählerschrank übernimmt eine Elektrofachkraft.

    **Direkt zum passenden Schritt**

    - [01:09 – QR-Code scannen und Endnutzer auswählen](https://www.youtube.com/watch?v=zfNJP1pp494&t=69s)
    - [02:21 – evcc zum ersten Mal starten](https://www.youtube.com/watch?v=zfNJP1pp494&t=141s)
    - [02:43 – Hausbatterie, PV-Anlage und Netzzähler hinzufügen](https://www.youtube.com/watch?v=zfNJP1pp494&t=163s)
    - [03:13 – Wallbox einrichten](https://www.youtube.com/watch?v=zfNJP1pp494&t=193s)
    - [05:22 – Einstellungen lokal und auf dem USB-Stick sichern](https://www.youtube.com/watch?v=zfNJP1pp494&t=322s)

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
   - Passwort: (wurde bei der Integration geändert)

> Hinweis: `NetMode` setzt die Zugangspasswörter zurück und startet das Gerät neu. Der Ablauf dauert ca. 1 Minute.

## Erste Schritte nach Login

1. **Passwort ändern** (`SmartHub -> Einstellungen`).
2. Optional: Hostname anpassen.
3. Optional: Netzwerk (DHCP/Statisch) konfigurieren.
4. Bei Bedarf: Remote-Zugriff über Tunnel Manager einrichten (für Installateure/Service). Für den Zugang wird das Admin-Passwort benötigt.

## Alternative: Vorbereitung per USB-Stick

Ab SmartHub `1.1.65` können Installateure wiederkehrende Einstellungen bereits in der Werkstatt vorbereiten und anschließend am Gerät übernehmen lassen. Dazu wird ein Stick mit dem Label `EHIVE` oder `EHIVE_BACKUP` verwendet. SmartHub legt auf einem leeren Stick automatisch die vollständige Konfigurationsvorlage, eine Statusdatei sowie Ordner für Branding, Logs und Backups an.

Anleitung: [USB-Konfiguration für die Werkstatt](software/usb-konfiguration.md).
