# Tunnel Manager (Remote-Zugriff)

Mit dem Tunnel Manager richtest du einen geschützten Remote-Zugriff auf die Weboberflächen des eHive One ein. Er erzeugt eine gerätebezogene Adresse, schützt den Zugriff per Passwort und stellt QR-Codes sowie temporäre Zugänge bereit.

Dokumentierter Softwarestand: **Tunnel Manager 0.9.29** · Ansichten geprüft am 27.11.2026.

- Veröffentlicht **nur Web-UIs**.
- Der Zugriff erfolgt über eine **seriennummernbasierte Subdomain** plus persönlichen **Hash**.
- SSH-Zugriffe sind nur für Servicefälle vorgesehen und müssen gezielt aktiviert und wieder deaktiviert werden.

## Zugriff & Login

- Öffne den Tunnel Manager über **SmartHub**.
- Standard-Zugang (Geräteauslieferung):
  - Benutzer: `admin`
  - Passwort: wird bei der Integration geändert bzw. durch das Gerätepasswort ersetzt.

## Typischer Ablauf

### 1. Remote-Zugriff aktivieren

1. Tunnel Manager öffnen.
2. Assistent/Setup starten.
3. Der Manager erzeugt eine Remote-Adresse nach dem Schema:
   - `<SERIAL>-<HASH>.<domain>`
4. Ein QR-Code kann angezeigt werden; abhängig vom Handy öffnet er die passende App oder Weboberfläche.

Das Dashboard zeigt Tunnelstatus, Domain- bzw. Hash-Feld, QR-Code und Statusmeldung. Hier wird geprüft, ob der Remote-Zugriff aktiv ist und welche Adresse bzw. welcher QR-Code für den Zugriff verwendet wird.

![Tunnel Manager Dashboard mit Tunnelstatus und QR-Code](../assets/images/ui-tunnelmanager-dashboard.png)

Zugangs-Hash und QR-Code sind in der Abbildung ausgeblendet.

### 2. Hash neu erzeugen

Wenn eine URL weitergegeben wurde oder du den Zugriff rotieren willst:

1. **Neuen Hash erzeugen** auswählen.
2. Es wird eine neue Remote-Adresse generiert.
3. Den alten Link nicht weiterverwenden.

### 3. Passwort ändern

Der Tunnel Manager kann das Basic-Auth-Passwort des veröffentlichten Webzugriffs ändern. Die Änderung wird in der lokalen Konfiguration gespeichert und in die Caddy-Konfiguration übernommen.

Der Einstellungsdialog dient zur Vergabe des Passworts für den veröffentlichten Webzugriff. Nach dem Speichern ist dieses Passwort für den Zugriff über den Tunnel maßgeblich; Standard- oder Übergangspasswörter sollten nicht im produktiven Betrieb bleiben.

Der aktuelle Einstellungsdialog enthält zusätzlich die **Tunnelregistrierung**. **Dieses Gerät neu registrieren** erstellt neue Tunnel-Zugangsdaten; Hash und öffentliche Adresse bleiben laut Dialog unverändert. Aktive Service- oder SSH-Zugänge müssen vorher beendet werden.

![Tunnel Manager Passwortdialog für den Remote-Zugriff](../assets/images/ui-tunnelmanager-password.png)

### 4. Temporärer Zugang für Support/Installateur

Für Supportfälle kann ein temporärer Zugang eingerichtet werden:

- Aktivieren -> Link/QR weitergeben
- Nach Abschluss: temporären Zugang **deaktivieren/entfernen**

Der Dialog für den temporären Service-Zugang nimmt E-Mail-Adresse und Laufzeit auf. Er ist für Supportfälle gedacht, in denen ein zeitlich begrenzter Zugriff benötigt wird; die Laufzeit sollte so kurz wie möglich gewählt und nach Abschluss entfernt werden.

![Tunnel Manager Dialog für temporären Service-Zugang](../assets/images/ui-tunnelmanager-service-access.png)

## Sicherheit: Firewall zwingend erforderlich

**Für den Betrieb von eHive One ist immer eine geeignete, aktiv konfigurierte Firewall mit auf den Einsatz abgestimmten Schutzmaßnahmen zwingend erforderlich. Dies gilt auch bei Nutzung des Tunnel Managers. Ein Tunnel ersetzt weder eine Firewall noch die erforderlichen Schutzmaßnahmen.**

- Firewall-Regeln nach dem Prinzip „standardmäßig sperren, nur erforderliche Verbindungen freigeben“ einrichten und prüfen.
- Netzwerkzugriffe auf die benötigten Geräte, Dienste und Ports begrenzen; bei Bedarf getrennte Netzsegmente bzw. VLANs verwenden.
- Keine pauschalen Portfreigaben oder direkten Freigaben von App-Ports ins Internet einrichten.
- Individuelle, starke Passwörter und angemessene Zugriffsrechte verwenden; Links und QR-Codes vertraulich behandeln.
- Remote-Zugriffe nur bei Bedarf und zeitlich begrenzt aktivieren; temporäre Zugänge danach entfernen.
- Sicherheitsupdates einspielen und Firewall-Regeln, Freigaben und Zugänge regelmäßig prüfen.
- Das Schutzkonzept vor Inbetriebnahme mit dem Betreiber bzw. der zuständigen IT-/OT-Administration abstimmen und dokumentieren.

### Haftung für Tunnel und Remote-Zugriff

Für Schäden im Zusammenhang mit der Nutzung des Tunnels bzw. Remote-Zugriffs wird, soweit gesetzlich zulässig, keine Haftung übernommen. Dies umfasst insbesondere Schäden durch unberechtigte Zugriffe, weitergegebene Zugangsdaten oder Links, Fehlkonfigurationen sowie fehlende oder unzureichende Firewall- und Schutzmaßnahmen. Der Betreiber ist für die Freigaben, den Zugriffsschutz und die sichere Nutzung des Tunnels verantwortlich.

Unberührt bleiben die Haftung für Vorsatz und grobe Fahrlässigkeit, für Schäden aus der Verletzung von Leben, Körper oder Gesundheit sowie die zwingende Haftung nach Produkthaftungsrecht. Bei leicht fahrlässiger Verletzung wesentlicher Vertragspflichten bleibt die Haftung auf den vertragstypischen, vorhersehbaren Schaden begrenzt. Gesetzliche Gewährleistungsrechte bleiben unberührt.

Die vollständigen Hinweise stehen unter [Garantie & Haftung](../legal/warranty-liability.md).

## Prüfung nach Updates

- Tunnel Manager über SmartHub öffnen.
- Tunnelstatus prüfen.
- QR-Code bzw. Remote-Adresse anzeigen lassen.
- Passwortdialog öffnen, ohne produktive Zugangsdaten unnötig zu ändern.
- Temporären Zugang testweise nur in einer kontrollierten Support-Situation anlegen.

## Troubleshooting

- **Tunnel bleibt inaktiv:** Netzwerk, DNS und ausgehende Verbindung prüfen.
- **Remote-Link funktioniert nicht:** Hash neu erzeugen und aktuellen Link verwenden.
- **Login schlägt fehl:** Tunnel-Passwort neu setzen und alte gespeicherte Browserdaten verwerfen.
- **Temporärer Zugang bleibt aktiv:** Zugang nach Abschluss im Tunnel Manager entfernen.
