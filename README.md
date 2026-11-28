# Dracima Mahjong - Tile Sets

Version 0.1.3 · Daniel Brune und ChatGPT/Codex (KI-Unterstützung)

Drei importierbare Kartenstapel mit jeweils 144 Mahjong-Steinen: 108 Zahlensteine,
28 Ehrensteine und 8 Bonussteine. Die WebP-Grafiken sind KI-generiert.

Für Installation und Updates über Foundrys Modulverwaltung: [Manifest](https://github.com/666Arukard/dracima-mahjong/releases/latest/download/module.json).

Manuelle Installation:

1. ZIP entpacken und den enthaltenen Ordner `dracima-mahjong` in
   `Data/modules/` des Foundry-Benutzerdatenordners kopieren. Bei einem Hostingdienst
   mit ZIP-Upload dessen Upload-Funktion verwenden.
2. Foundry neu starten, die gewünschte Welt öffnen und **Dracima Mahjong - Tile Sets** aktivieren.
3. **Dracima-Mahjong · Drei Spielsteinsätze** öffnen und den gewünschten Satz
   in die Kartenverwaltung ziehen oder per Kontextmenü importieren.

Die Steine verwenden Foundrys native Kartenverwaltung. Das Modul enthält
keine Mahjong-Regeln, keine automatische Spielwand und keine TavernGames-Abhängigkeit.
Es verändert vorhandene Weltstapel nicht.

Foundry 14.371 ist die aktuelle Zielversion. Mindestversion ist 14; es gibt keine obere Versionsgrenze. Das Archiv und das native Kompendium wurden
technisch geprüft. Das Manifest führt Foundry 14.371 auf Grundlage der vom Nutzer bestätigten Tests als verifiziert.

## Metadaten

`data/catalog.json` enthält 42 Motivkennungen und 144 Instanzkennungen.
Die drei Varianten verwenden dieselben Kennungen. Jede Variante ordnet ihren
Motiven WebP-Pfade relativ zum Modulordner zu. Vier Exemplare teilen sich je
ein Motivbild; Bonusmotive kommen je einmal vor. Die Foundry-Karten haben
ergänzende Angaben im Namensraum `flags.dracima-mahjong`.
Bei aktiviertem Modul ist der Katalog über
`modules/dracima-mahjong/data/catalog.json` abrufbar.

## Herkunft und Weitergabe

Nichtkommerzielle Nutzung; Änderungen und Weitergabe mit Namensnennung Daniel Brune. Details: [Nutzungsbedingungen](LICENSE.md).

Foundry-Referenzen: https://foundryvtt.com/article/module-development/
und https://foundryvtt.com/api/v14/classes/foundry.documents.Cards.html

Aktuelle Testumgebung: Foundry 14.371 mit D&D 5e 6.1.2. Daniel Brune bestätigt die Funktion am 28. November 2026. Keine verpflichtende Systemabhängigkeit.
