# Umweg über einen Migrations-Controller mit Namenstausch

Ein Ziel-Gateway übernimmt beim Einspielen eines Backups nur die Default-Site; ein Site-Export aus dem Quell-Controller kommt dort deshalb leer an, ohne Fehlermeldung. Wir importieren den Site-Export in einen abgeschotteten Migrations-Controller mit exakt gleicher Network-Version, tauschen dort die Site-Namen (samt `attr_hidden_id` und `attr_no_delete`), sodass die gewünschte Site zur Default-Site wird, und erzeugen daraus das UCG-Backup. So bleibt der offizielle Restore-Weg erhalten und es kommt fast die gesamte Konfiguration mit.

## Considered Options

- **Konfiguration per API auf dem Ziel-Gateway nachbauen** (erster Prototyp): verliert alles, was nicht ausdrücklich nachgebaut wird (AP-Einstellungen, Client-Namen, feste IPs), und erfordert einen Werksreset aller Geräte.
- **Site-Export direkt auf dem Ziel-Gateway einspielen**: führt zu einer leeren Default-Site.
- **Die .unf-Datei selbst entschlüsseln und umschreiben**: ohne Controller möglich, aber das Format von Site-Exporten ist nicht belegt und das Neuverschlüsseln ungetestet.

## Consequences

Der Migrations-Controller enthält Geräteschlüssel, SSH-Zugangsdaten und WLAN-Passwörter. Er bleibt vom Netz der Sites getrennt, und seine Datenbank wird nach jedem Lauf gelöscht. Firewall-Regeln der alten Engine können beim Einspielen verloren gehen und werden vorher als Liste exportiert.
