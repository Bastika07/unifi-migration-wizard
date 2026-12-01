# Der Wizard greift nie auf den Quell-Controller zu

Der Quell-Controller verwaltet über 30 produktive Sites. Der Wizard bekommt nur den Site-Export (per Hand über „Export Site“ heruntergeladen) und die Network-Version als Parameter und spricht den Quell-Controller weder lesend noch schreibend an. Ein Fehler im Wizard kann so keine andere Site beschädigen. Die Site im Quell-Controller wird erst nach erfolgreichem Umzug von Hand archiviert.
