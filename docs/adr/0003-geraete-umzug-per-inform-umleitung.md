# Geräte-Umzug per Inform-Umleitung statt Werksreset oder SSH

Weil das UCG-Backup die Geräteschlüssel enthält, kann das Ziel-Gateway die Geräte ohne Neu-Adoption übernehmen. Wir leiten deshalb den Hostnamen des Quell-Controllers per DNS-Eintrag auf dem Ziel-Gateway auf dieses selbst um. Die Geräte melden sich im normalen Inform-Takt dort, und das Ziel-Gateway setzt beim Provisionieren seine eigene Inform-URL. Nur Ausreißer, die den DNS des Ziel-Gateways nicht nutzen, werden einzeln per SSH (`set-inform`) umgezogen.

## Considered Options

- **Werksreset und Neu-Adoption**: Konfiguration der Geräte geht verloren, ein Zurück zum Quell-Controller ist kaum möglich.
- **`set-inform` per SSH für alle Geräte**: erlaubt Wellen und Test-AP, braucht aber Netzzugang zu jedem Gerät.
- **„Migrate devices“ im Export-Dialog des Quell-Controllers**: widerspricht ADR-0002.

## Consequences

Alle Geräte wechseln gleichzeitig, ohne Test-AP. Nach dem Provisionieren zeigen sie fest auf das Ziel-Gateway; ein Rollback geht nur per SSH. Ist die Inform-URL eine IP-Adresse statt eines Hostnamens, ersetzt eine Destination-NAT-Regel auf dem Ziel-Gateway den DNS-Eintrag.
