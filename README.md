# Fin3000 für Cursor

Welche Kundenrechnungen sind überfällig? Zu welchen Abbuchungen fehlt noch ein Beleg? Verbinde deinen KI-Assistenten über OAuth mit Fin3000 und prüfe die offenen Posten deiner Firma.

Version 1.6.2 · [ZIP herunterladen](https://github.com/Fin3000/fin3000-cursor/releases/latest/download/fin3000-cursor.zip) · [Einrichtung](https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/) · [Berechtigungen](https://app.fin3000.com/features#mcp) · [Datenschutz](https://fin3000.com/datenschutz/)

## Einrichtung

Das Plugin enthält ein [Manifest](.cursor-plugin/plugin.json) und die [MCP-Konfiguration](mcp.json). Für die manuelle Einrichtung genügt die MCP-Konfiguration.

1. Sichere deine `~/.cursor/mcp.json`. Falls du diese Datei noch nicht hast, kannst du die mitgelieferte `mcp.json` dort ablegen.
2. Bei einer vorhandenen Datei übernimm ausschließlich den Eintrag `fin3000` unter `mcpServers`. Bestehende Einträge bleiben erhalten. Prüfe auch die Projekteinstellungen auf eine zweite Verbindung zur selben Adresse.
3. Öffne in Cursor die MCP-Einstellungen und wähle für Fin3000 die Anmeldung. Verwende entweder die manuelle Konfiguration oder das Plugin.

Beim Update zuerst deine Datei sichern und nur den betroffenen Eintrag abgleichen. Zum Entfernen lösche den Eintrag oder deaktiviere das Plugin. Bei Problemen stelle die Sicherung wieder her.

## Erste Abfrage

Prüfe die Adresse `https://api.fin3000.com/mcp`. Melde dich als Kontoinhaber über den Browser an. Gib keinen API-Schlüssel im Chat ein. Die Rechte für KI-Assistenten gelten für alle verbundenen Clients. Für diese Frage genügt Lesezugriff.

> Welche Kundenrechnungen sind heute bei meiner Firma Musterbüro überfällig? Zeige Rechnungsnummer, offenen Betrag und Stichtag. Berücksichtige alle Seiten. Ändere nichts.

Ersetze Musterbüro durch deinen Firmennamen. Vergleiche die Antwort mit den offenen Posten derselben Firma zum selben Stichtag. Auch null Treffer sind ein gültiges Ergebnis. Bei einem Anmeldefehler prüfe den aktivierten KI-Zugang und die Anmeldung als Kontoinhaber. Bei einer abgewiesenen Rücksprungadresse melde Client und Version an den [Support](https://fin3000.com/kontakt/). Sende keine Zugangsdaten.

Trenne beim Entfernen auch die zugehörige OAuth-Verbindung. Eine Änderung der gemeinsamen Rechte wirkt sich auf andere Assistenten aus.

## English

Connect Cursor to [Fin3000](https://fin3000.com/ki-assistent/) for German invoicing and bookkeeping. Sign in through OAuth as the account owner. Permissions are shared across connected AI assistants. Ask for a read-only review of overdue invoices for a specific company. Keep credentials out of configuration files and chat.
