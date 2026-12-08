# Forschungsprotokoll: Ressourcenabbau mit der Plasmakanone

**Projekt:** NOVARA  
**Spiel:** Main Sequence  
**Versuchsgegenstand:** Wassereis-Asteroid  
**Status:** Grundablauf praktisch getestet

## 1. Ressourcenscan

Der Ressourcenscanner wird durch Gedrückthalten der Taste **V** geöffnet. Bisher stehen folgende Scanarten zur Auswahl:

- Wassereis
- Titanerz
- Nickelerz

Beim Scan wird eine grafische Druckwelle ausgesendet. Erkannte Asteroiden werden im HUD markiert. Je nach Fund werden Entfernung und vorhandener Rohstoffbestand angezeigt.

Beim ersten Wassereis-Scan wurden unter anderem folgende Vorkommen angezeigt:

| Anzeige | Entfernung | Angezeigter Bestand |
|---|---:|---:|
| Kleiner Asteroid im Nahbereich | nah | 80 Wassereis |
| Asteroid | 1,3 km | 3.440 Wassereis |
| Asteroid | 1,1 km | 3.408 Wassereis |
| Asteroid | 1,0 km | 3.296 Wassereis |

Weitere Vorkommen lagen in größerer Entfernung. Die Entfernungs- und Bestandswerte sind Momentaufnahmen des ersten Scans.

## 2. Abbau mit der Plasmakanone

Ein kurzer Druck auf die rechte Maustaste löst einen Schuss der Plasmakanone aus.

Am getesteten kleinen Wassereis-Asteroiden wurde Folgendes beobachtet:

- Jeder Treffer verringerte die Asteroiden-Gesundheit um **2 Punkte**.
- Nicht jeder Treffer löste einen Rohstoffbrocken.
- Im bisherigen Versuch wurde ungefähr bei jedem zweiten Schuss ein Brocken freigesetzt.
- Bei einem erfolgreichen Auslösen verringerte sich der angezeigte Wassereisbestand des Asteroiden um **8 Einheiten**.

### Beobachtete Schussfolge

| Schuss | Gesundheit danach | Wassereisbestand danach | Brocken ausgelöst |
|---:|---:|---:|---|
| 1 | 38/40 | 72 | Ja |
| 2 | 36/40 | 72 | Nein |
| 3 | 34/40 | 64 | Ja |

Die Werte zeigen den beobachteten Versuch. Ein festes Auslösemuster ist damit noch nicht bewiesen.

## 3. Einsammeln mit dem Traktorstrahl

Die freigesetzten Rohstoffbrocken schweben frei im Raum und müssen anschließend mit dem Traktorstrahl eingesammelt werden.

Bei den beiden vollständig eingesammelten Brocken dieses Tests wurden jeweils **8 Wassereis** gutgeschrieben.

Damit ist der bisher bestätigte Ablauf:

1. Ressource mit **V** scannen.
2. Asteroiden im HUD lokalisieren.
3. Mit der Plasmakanone auf den Asteroiden schießen.
4. Freigesetzten Rohstoffbrocken mit dem Traktorstrahl einsammeln.
5. Gutschrift im Inventar und Missionsfortschritt kontrollieren.

## 4. Vorläufige Erkenntnisse

| Mechanik | Beobachtung | Status |
|---|---|---|
| Ressourcenscan | Markiert Asteroiden und zeigt Entfernung sowie Bestand | Praktisch bestätigt |
| Plasmakanone | Verursacht 2 Schadenspunkte pro Treffer | Praktisch bestätigt |
| Freisetzung | Nicht jeder Treffer erzeugt einen Brocken | Praktisch bestätigt |
| Brockenmenge | Bisher jeweils 8 Wassereis pro Brocken | Zweimal bestätigt |
| Traktorstrahl | Sammelt freigesetzte Brocken ein | Praktisch bestätigt |
| Bergbaulaser | Noch nicht gefunden bzw. getestet | Offen |

**Hinweis:** Ob ein Bergbaulaser später erforscht werden muss oder welche weiteren Abbaumethoden existieren, ist bislang nur eine Vermutung und noch nicht getestet.
