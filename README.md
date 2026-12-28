# Fin3000.com für Cursor

**Fin3000.com – die AI-First-Buchhaltungslösung aus Deutschland.**

**Buchhaltung selber machen lassen.**

Für Selbstständige und Unternehmen jeder Größe.

Verbinde Cursor per MCP mit Fin3000.com und gib deinem KI-Agenten einen Auftrag.

> Mach meine Buchhaltung für November. Zeig mir, welche Belege noch fehlen.

Dein KI-Agent ordnet Belege zu, gleicht Zahlungen ab und bucht nach DATEV
mit dem Kontenrahmen SKR03 oder SKR04. Er kann Rechnungen schreiben und
deine Umsatzsteuer-Voranmeldung für den ELSTER-Versand vorbereiten.
Du legst fest, was er tun darf. Die Meldung sendest du selbst in Fin3000.com ab.

Version 1.6.2 · [ZIP herunterladen](https://github.com/Fin3000/fin3000-cursor/releases/latest/download/fin3000-cursor.zip) · [Einrichtung](https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/) · [Berechtigungen](https://app.fin3000.com/features#mcp) · [Datenschutz](https://fin3000.com/datenschutz/)

## Einrichtung

Das Plugin enthält ein [Manifest](.cursor-plugin/plugin.json) und die [MCP-Konfiguration](mcp.json). Für die manuelle Einrichtung genügt die MCP-Konfiguration.

1. Sichere deine `~/.cursor/mcp.json`. Falls du diese Datei noch nicht hast, kannst du die mitgelieferte `mcp.json` dort ablegen.
2. Bei einer vorhandenen Datei übernimm ausschließlich den Eintrag `fin3000` unter `mcpServers`. Bestehende Einträge bleiben erhalten. Prüfe auch die Projekteinstellungen auf eine zweite Verbindung zur selben Adresse.
3. Öffne in Cursor die MCP-Einstellungen und wähle für Fin3000.com die Anmeldung. Verwende entweder die manuelle Konfiguration oder das Plugin.

Beim Update zuerst deine Datei sichern und nur den betroffenen Eintrag abgleichen. Zum Entfernen lösche den Eintrag oder deaktiviere das Plugin. Bei Problemen stelle die Sicherung wieder her.

## Erste Abfrage

Prüfe die Adresse `https://api.fin3000.com/mcp`. Melde dich als Kontoinhaber über den Browser an. Gib keinen API-Schlüssel im Chat ein. Die Rechte für KI-Assistenten gelten für alle verbundenen Clients. Für diese Frage genügt Lesezugriff.

> Welche Kundenrechnungen sind heute bei meiner Firma Musterbüro überfällig? Zeige Rechnungsnummer, offenen Betrag und Stichtag. Berücksichtige alle Seiten. Ändere nichts.

Ersetze Musterbüro durch deinen Firmennamen. Vergleiche die Antwort mit den offenen Posten derselben Firma zum selben Stichtag. Auch null Treffer sind ein gültiges Ergebnis. Bei einem Anmeldefehler prüfe den aktivierten KI-Zugang und die Anmeldung als Kontoinhaber. Bei einer abgewiesenen Rücksprungadresse melde Client und Version an den [Support](https://fin3000.com/kontakt/). Sende keine Zugangsdaten.

Trenne beim Entfernen auch die zugehörige OAuth-Verbindung. Eine Änderung der gemeinsamen Rechte wirkt sich auf andere Assistenten aus.
