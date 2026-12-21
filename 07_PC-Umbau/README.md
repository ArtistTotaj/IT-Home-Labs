# 07 – PC-Umbau mit AIO-Kühlung und Windows-Neuinstallation

**Datum:** 20.12.2026
**Dauer:** ca. 3 Stunden
**Auftrag:** Die Komponenten des alten PCs eines Kollegen in ein neues Gehäuse umbauen, die Kühlung verbessern und Windows neu installieren.

## Ziel

Ich wollte den bestehenden PC meines Kollegen in ein anderes Gehäuse umziehen und dabei die Kühlung verbessern: AIO-Wasserkühlung statt Luftkühler und mehr Gehäuselüfter für besseren Airflow. Zum Schluss sollte Windows sauber auf der internen SSD neu installiert werden.

## Hardware

| Komponente | Details |
|---|---|
| Mainboard | ASUS ROG Strix |
| CPU | AMD Ryzen 5  |
| RAM | HyperX 2x 8 GB DDR4 |
| Grafikkarte | MSI GeForce RTX 3060 |
| SSD | 500 GB | 500 GB |
| Netzteil | Corsair 750 W  |
| CPU-Kühlung | Arctic AIO |
| Gehäuselüfter | Corsair, mehrere zusätzliche für besseren Airflow |
| Lüfter-/RGB-Steuerung | Corsair RGB-Hub (iCUE) |
| Gehäuse | Gebrauchtes Gehäuse vom Schrottplatz |

## Ablauf

### 1. Ausbau und Reinigung
Ich habe alle Komponenten aus dem alten PC ausgebaut und mit Druckluft gereinigt (Staub auf Platinen, Lüftern und im Gehäuse).

### 2. SSD prüfen
Die SSD habe ich vor dem Einbau extern angeschlossen, bereinigt und mit **CrystalDiskInfo** auf Zustand und Lebensdauer geprüft. Damit wollte ich sicherstellen, dass ich keine verschlissene SSD in einen PC einbaue, den mein Kollege danach produktiv nutzt.

### 3. Einbau
CPU in den Sockel gesetzt, RAM-Module und SSD eingebaut.

### 4. AIO-Montage
- Alte Wärmeleitpaste mit **Isopropanol** entfernt.
- Neue Wärmeleitpaste aufgetragen.
- Pumpe auf der CPU festgeschraubt.

### 5. Verkabelung

| Kabel | Anschluss |
|---|---|
| AIO-Pumpe | `AIO_PUMP`-Header am Mainboard |
| AIO-RGB | RGB-Header am Mainboard |
| Corsair-Hub, Strom | SATA-Strom vom Netzteil |
| Corsair-Hub, Daten | Anschluss am Mainboard |
| CPU-Strom | Netzteil (`PCIe / CPU`-Buchse) über CPU/EPS-Kabel zum Mainboard |
| Grafikkarte | Netzteil (`PCIe / CPU`-Buchse) über PCIe-Kabel (2x 8-Pin) |

Die Kabel habe ich auf der Rückseite des Gehäuses verlegt. Das war der aufwendigste Teil des Projekts.

### 6. Gehäuselüfter
Zusätzliche Corsair-Lüfter am Corsair-Hub eingebaut, damit der Airflow im Gehäuse besser wird. Die Steuerung läuft über **iCUE**.

### 7. Windows-Installation
1. Installationsmedium vorbereitet und im UEFI die Boot-Reihenfolge angepasst.
2. Vom Medium gebootet, Windows installiert und die **interne SSD** als Ziel gewählt.
3. Die interne SSD war vorher geleert.

## Probleme und Lösungen

**Der PC landete in der automatischen Reparatur.**
Ich hatte zuerst nur das Media Creation Tool auf die externe SSD heruntergeladen. Das Tool ist ein Programm, das unter einem laufenden Windows läuft, und macht ein Laufwerk nicht bootfähig. Der PC fand deshalb kein startbares Windows. Lösung: Mit dem Tool ein richtiges Installationsmedium erstellen, davon booten und auf die interne SSD installieren.

**Verkabelung war mühsam.**
Gehäuse vom Schrottplatz, viele Kabel von Netzteil, Hub, AIO und Lüftern auf engem Raum. Die Zuordnung der Stecker zu den Headern habe ich Schritt für Schritt geprüft, statt zu raten. Besonders wichtig: CPU/EPS- und PCIe-Kabel sehen ähnlich aus und gehören nicht vertauscht.

## Ergebnis

- PC startet und läuft stabil.
- Temperatur im Leerlauf: ca. **45 °C**.
- Corsair-Hub und Lüfter werden in iCUE erkannt und gesteuert.
- Windows ist auf der internen SSD installiert.

## Was ich gelernt habe

- Das **Media Creation Tool** auf ein Laufwerk zu kopieren ist nicht dasselbe wie ein bootfähiges Installationsmedium zu erstellen.
- Die Pumpe einer AIO gehört auf `AIO_PUMP` oder `CPU_FAN`, nicht auf einen normalen Gehäuselüfter-Header.
- Bei modularen Netzteilen nur Kabel des passenden Herstellers und Typs verwenden. CPU/EPS und PCIe passen in dieselbe Buchse, sind aber unterschiedlich belegt.
- Den SSD-Zustand vor dem Einbau mit CrystalDiskInfo zu prüfen, dauert wenige Minuten und spart späteren Ärger.
- Kabelmanagement kostet in einem unbekannten Gehäuse viel Zeit. Das nächste Mal plane ich dafür mehr ein.
