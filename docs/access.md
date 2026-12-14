# Zugriff & URLs

## Lokal im Netzwerk

Zugriff erfolgt über das zentrale Dashboard **SmartHub**. Einzelne App-Ports sind für Endanwender in der Regel **nicht relevant**. Ausgenommen ist **evcc** mit Port **7070**.

Öffnen im Browser:

- `http://ehiveone.local/`
- `http://<IP-ADRESSE>/`

Je nach [Startansicht](software/smarthub.md#startansicht-wahlen) öffnest du deine Apps über die linke Seitenleiste oder in evcc über **Mehr → SmartHub**. Mit `http://ehiveone.local/?hub=1` erreichst du SmartHub direkt.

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

Bei getrennten Anmeldungen gilt für evcc weiterhin das evcc-Passwort. [So prüfst du die Zugänge und führst die Passwörter auf Wunsch zusammen.](software/smarthub.md#passwort-andern)

Empfehlung:

- Passwort nach Inbetriebnahme ändern.
- Lokal wird nur **HTTP** bereitgestellt (kein HTTPS).
- Remote-Zugriff nur gezielt aktivieren (siehe *Software -> Tunnel Manager*).

## Firewall und Netzwerkabgrenzung

**Für den Betrieb von eHive One ist immer eine geeignete, aktiv konfigurierte Firewall mit auf den Einsatz abgestimmten Schutzmaßnahmen zwingend erforderlich. Dies gilt auch bei Nutzung des Tunnel Managers. Ein Tunnel ersetzt weder eine Firewall noch die erforderlichen Schutzmaßnahmen.**

- Firewall-Regeln nach dem Prinzip „standardmäßig sperren, nur erforderliche Verbindungen freigeben“ einrichten und prüfen.
- Netzwerkzugriffe auf die benötigten Geräte, Dienste und Ports begrenzen; bei Bedarf getrennte Netzsegmente bzw. VLANs verwenden.
- Keine pauschalen Portfreigaben oder direkten Freigaben von App-Ports ins Internet einrichten.
- Individuelle, starke Passwörter und angemessene Zugriffsrechte verwenden; Links und QR-Codes vertraulich behandeln.
- Remote-Zugriffe nur bei Bedarf und zeitlich begrenzt aktivieren; temporäre Zugänge danach entfernen.
- Sicherheitsupdates einspielen und Firewall-Regeln, Freigaben und Zugänge regelmäßig prüfen.
- Das Schutzkonzept vor Inbetriebnahme mit dem Betreiber bzw. der zuständigen IT-/OT-Administration abstimmen und dokumentieren.

Für Schäden im Zusammenhang mit der Nutzung des Tunnels bzw. Remote-Zugriffs wird, soweit gesetzlich zulässig, keine Haftung übernommen. Die gesetzlichen Ausnahmen und die Haftung bei wesentlichen Vertragspflichten stehen unter [Garantie & Haftung](legal/warranty-liability.md#tunnel-und-remote-zugriff-haftung).
