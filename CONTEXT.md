# UniFi-Migrations-Wizard

Werkzeug, um einzelne Sites eines self-hosted UniFi-Controllers mit vielen Sites auf jeweils ein eigenes UniFi Cloud Gateway umzuziehen, mit möglichst vollständiger Konfiguration und ohne Werksreset der Geräte.

## Language

### Systeme

**Quell-Controller**:
Der bestehende self-hosted UniFi Network Server, der alle Sites (30+) verwaltet. Der Wizard greift nie auf ihn zu.
_Avoid_: alter Controller, Prod-Controller, Original

**Ziel-Gateway**:
Das neue UniFi Cloud Gateway (z. B. UCG-Fiber), das genau eine Site übernimmt und dafür Gateway und Controller zugleich ist.
_Avoid_: UCG (als Oberbegriff), neuer Controller, Konsole

**Migrations-Controller**:
Eine abgeschottete UniFi-Network-Server-Instanz, die nur dazu dient, einen Site-Export in ein UCG-Backup umzuschreiben.
_Avoid_: temporärer Controller, zweiter Controller, Wegwerf-Controller

### Sites

**Site**:
Eine verwaltete Einheit im Quell-Controller, in der Regel ein Kundenstandort mit seinen Netzen, WLANs und Geräten.

**Site-Name**:
Der interne Schlüssel einer Site (z. B. `abc1`), unter dem sie in der Datenbank geführt wird.
_Avoid_: Site-ID

**Site-Bezeichnung**:
Der angezeigte Name einer Site (z. B. „Kunde Müller“).
_Avoid_: Site-Name (für den Anzeigenamen)

**Default-Site**:
Die Site mit dem Site-Namen `default`. Ein Ziel-Gateway übernimmt beim Einspielen nur diese Site.
_Avoid_: erste Site, Standard-Site

### Artefakte

**Site-Export**:
Die .unf-Datei, die der Quell-Controller über „Export Site“ für genau eine Site erzeugt.
_Avoid_: Site-Backup, Controller-Backup

**UCG-Backup**:
Das Einstellungs-Backup aus dem Migrations-Controller, in dem die gewünschte Site die Default-Site ist und das auf dem Ziel-Gateway eingespielt wird.
_Avoid_: Settings-Backup, Restore-Datei

**Nur-VLAN-Netz**:
Ein Netz, das in UniFi nur als VLAN definiert ist, weil bisher eine Fremd-Firewall es geroutet hat.
_Avoid_: VLAN-only, Third-Party-Netz

**Netz-Vorgaben**:
Eine Datei pro Site mit Gateway-IP und DHCP-Bereich für jedes Nur-VLAN-Netz, das auf dem Ziel-Gateway geroutet werden soll.
_Avoid_: Netzplan, Site-Konfiguration

**Namenstausch**:
Das Vertauschen der Site-Namen der gewünschten Site und der leeren Default-Site im Migrations-Controller.
_Avoid_: Umbenennen (das ändert nur die Site-Bezeichnung)

### Geräte-Umzug

**Inform-Umleitung**:
Ein DNS-Eintrag auf dem Ziel-Gateway, der den Hostnamen des Quell-Controllers auf das Ziel-Gateway auflöst, sodass die Geräte sich dort melden.
_Avoid_: DNS-Trick, DNS-Override

**Ausreißer**:
Ein Gerät, das die Inform-Umleitung nicht erreicht (z. B. wegen eines fest eingetragenen DNS-Servers) und einzeln umgezogen werden muss.
_Avoid_: Straggler, Nachzügler

**Vorab-Prüfung**:
Die Prüfung vor der Umstellung, die nur den Site-Export auswertet (Inform-URL, nötiger DNS-Eintrag, Geräte mit festem DNS, Nur-VLAN-Netze).
_Avoid_: Preflight

**Nach-Prüfung**:
Die Prüfung nach der Umstellung, die das Ziel-Gateway abfragt und zeigt, welche Geräte aus dem Site-Export angekommen sind und welche fehlen.
_Avoid_: Post-Check
