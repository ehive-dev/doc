# Zugriff & URLs

## Lokal im Netzwerk

Zugriff erfolgt über das zentrale Dashboard **SmartHub**. Einzelne App-Ports sind für Endanwender in der Regel **nicht relevant**. Ausgenommen ist **evcc** mit Port **7070**.

Öffnen im Browser:

- `http://ehiveone.local/`
- `http://<IP-ADRESSE>/`

Wenn `ehiveone.local` nicht funktioniert:

- IP in Router-/DHCP-Liste ermitteln
- bei Fehlkonfiguration `NetMode` nutzen (siehe *Software -> NetMode (Netzwerk-Taster)*)

## evcc mit ioManager

evcc und ioManager laufen auf dem eHive immer auf demselben System. Der ioManager-Kontakt wird deshalb in evcc lokal eingebunden. Die API-URL für die HEMS-Konfiguration lautet:

`http://localhost:3000/api/gpio`

DI1 wird weiterhin mit `jq: .value` abgefragt. Für DI2 wird bei derselben URL `jq: .di2` verwendet. Alternativ liefert `http://localhost:3000/api/gpio?input=di2` den DI2-Zustand über `.value`.

Das vollständige Beispiel steht unter [ioManager → evcc HEMS](software/iomanager.md#evcc-hems).

Von einem anderen Gerät erfolgt der Zugriff über SmartHub: `http://<IP-ADRESSE>/apps/ioManager/api/gpio`. Details zur [DI1-/DI2-Schnittstelle](software/iomanager.md#di1-und-di2-abfragen).

## RS485

Der lokale Gerätezugriff für die RS485-Schnittstelle ist:

`/dev/ttyS2`

Die Schnittstelle ist als halbduplex RS485 mit Auto-Direction ausgeführt. Details zu Klemmenbelegung und Verdrahtung stehen unter [Anschlüsse & Bedienelemente -> RS485](hardware/connectors.md#rs485).

## Standard-Zugang

- Benutzer: `admin`
- Passwort: wird bei der Integration geändert bzw. durch das Gerätepasswort ersetzt.

Empfehlung:

- Passwort nach Inbetriebnahme ändern.
- Lokal wird nur **HTTP** bereitgestellt (kein HTTPS).
- Remote-Zugriff nur gezielt aktivieren (siehe *Software -> Tunnel Manager*).

## Firewall und Netzwerkabgrenzung

Bei Einsatz in kritischer Infrastruktur, produktiven Unternehmensnetzen, Energieanlagen oder Gebäudeautomation muss eHive One immer durch eine geeignete Firewall bzw. Netzwerksegmentierung vom übrigen Netz getrennt werden.

- Vor Inbetriebnahme mit der zuständigen IT-/OT-Administration bzw. dem Betreiber abstimmen.
- Nur die tatsächlich benötigten Verbindungen freigeben.
- App-Ports nicht pauschal in fremde Netze weiterleiten.
- Remote-Zugriff nur über den vorgesehenen Tunnel Manager und nur bei Bedarf aktivieren.
- Firewall-Regeln, VLANs, Routing und Freigaben dokumentieren.

Für Schäden durch unsachgemäße Netzwerkintegration, fehlende Firewall oder fehlende Abstimmung mit der zuständigen Administration wird - soweit gesetzlich zulässig - keine Gewährleistung oder Haftung übernommen. Bei Fragen zur sicheren Einbindung unterstützen wir gerne.
