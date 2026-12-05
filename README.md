# Dropdon 0.8.1 (WoW Forever)

Dungeon- und Schlachtzugsbeute für World of Warcraft: Forever (Client "Camelot", Interface 16001): jede Instanz mit ihren Bossen
und dem, was sie droppen, gefiltert auf das, was du nutzen kannst.

## Installation
Ordner `Dropdon` in den AddOns-Ordner des Clients kopieren (`...\Interface\AddOns\`). Dropdon braucht kein anderes Addon.

## Funktionen
- **Großes Fenster:** Instanzen (Dungeons und Schlachtzüge mit Stufenbereich in den Questfarben, Suche), Bosse mit Flügeln,
  gemeinsame Drops und Questbelohnungen, Beute als Tabelle mit Gegenstandsstufe und benötigter Stufe, sortierbar.
- **Filter:** "Meine Klasse", "Nutzbar" (Rüstungs- und Waffenarten), Platz; der Chip "Ausgeblendet" zeigt, was die Filter verbergen.
- **Kleines Fenster:** die Bosse deiner Instanz mit den passenden Gegenständen als Symbolraster.
- **Wo du bist:** beim Betreten einer Instanz wird sie ausgewählt.
- **Tooltip:** Zeile "Instanz - Boss" an Gegenständen, die in einer Instanz droppen.
- Texte in Englisch, Deutsch, Französisch, Spanisch (Spanien und Lateinamerika), brasilianischem Portugiesisch, Russisch,
  Koreanisch und traditionellem Chinesisch; Boss- und Instanznamen in deiner Spielsprache, sobald du sie im Spiel gesehen hast.

## Befehle
- `/dd` (oder `/dropdon`) Fenster zeigen oder ausblenden (auch über den Knopf an der Minikarte)
- `/dd mini` kleines Fenster
- `/dd options` Optionen
- `/dd button` Knopf an der Minikarte an oder aus
- `/dd tooltip` Tooltipzeile an oder aus
- `/dd help` alle Befehle

## Daten
Beutedaten aus All The Things (MIT, https://github.com/ATTWoWAddon/AllTheThings), nur Gegenstände, die der Forever-Client kennt.
Die neuen Forever-Schlachtzüge (Barrow Deeps, Hyjal Summit) mit ihren Bossen und die Classic-Beute von Onyxia: Data from
ForeverDB.net (https://foreverdb.net), GPL v3 (Onyxias Classic-Beute dort aus CMaNGOS classic-db, GPL v3). Die Beute der neuen
Schlachtzüge kommt dazu, sobald sie bekannt ist; bis dahin steht dort "Beute noch nicht bekannt".

## Lizenz
Code MIT (LICENSE.txt, mit dem Hinweis von All The Things). Beutedaten (Data/Drops.lua) aus All The Things und Data from
ForeverDB.net (https://foreverdb.net), GPL v3; siehe THIRD_PARTY_LICENSES.txt und Data/Drops-LICENSE-GPLv3.txt.
