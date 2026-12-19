
# Projekt 06: Tablet-Einrichtung für Läden und Marktstand

Einrichtung von drei Android-Tablets als feste Betriebsgeräte für eine Bäckerei mit zwei Läden und einem Marktstand. Konten, Apps, Kalenderfreigabe, Geräteschutz und Erkennungs-Hintergrund. Die Einrichtung habe ich zusammen mit dem Inhaber durchgeführt und dokumentiert.

**Status:** ✅ Abgeschlossen (WLAN vor Ort und Kassen-Login folgen)
**Zeitraum:** Dezember 2026
**Themen:** Android, Google-Konten, Kalenderfreigabe, App-Verwaltung, Geräteortung, Corporate Design

---

## 1. Ziel

Jeder Standort bekommt ein eigenes Tablet. Das Verkaufsteam sieht darauf Termine und Hinweise, später kommen Checklisten, Zeiterfassung und Kartenzahlung dazu. Jedes Gerät soll beim Einschalten sofort erkennbar sein, damit niemand das falsche Tablet mitnimmt.

## 2. Ausgangslage

- 3 neue Tablets, noch nicht eingerichtet
- 2 Läden mit eigenem WLAN, 1 Marktstand ohne WLAN
- Termine laufen bisher über den Google-Kalender des Inhabers
- Kartenzahlung über SumUp, Konten werden auf eine neue Firma umgestellt
- Logo und Schriften der Firma liegen als Logopaket vor

## 3. Geräte und Konten

| Komponente | Details |
|---|---|
| Tablets | 3× Samsung Galaxy Tab A11+ (SM-X230), nur WLAN, Schacht nur für microSD (keine SIM) |
| Konten | 1 eigenes Google-Konto pro Standort, kein persönliches Konto |
| Wiederherstellung | Firmen-Mailadresse als Wiederherstellungskontakt bei allen drei Konten |
| Internet | Läden: Laden-WLAN · Markt: Hotspot vom Handy |
| Kalender | Ein gemeinsamer Kalender «Laden & Markt», für alle Tablets nur lesbar |

## 4. Vorgehen

### 4.1 Grundeinrichtung

1. Tablet einschalten, Sprache Deutsch (Schweiz), mit WLAN verbinden
2. Mit dem Google-Konto des Standorts anmelden
3. Samsung-Konto übersprungen (ein Konto weniger zu verwalten)
4. Standort- und Backup-Abfragen vorerst übersprungen

### 4.2 Apps aufräumen

Behalten habe ich nur, was im Betrieb gebraucht wird. Der Rest ist deaktiviert oder deinstalliert.

| App | Zweck |
|---|---|
| Gmail | Kalendereinladungen, Dateien empfangen |
| Google Kalender | Termine und Hinweise (aus dem Play Store installiert) |
| Google Drive | Dokumente und Checklisten |
| Chrome | Browser |
| Fotos, Samsung Kamera | Fotos für Bestellungen und Dokumentation |
| Play Store | Updates |
| SumUp Business: POS und Kasse | Kartenzahlung, Anmeldung erst mit den neuen Firmenkonten |

### 4.3 Kalender freigeben

Der Kalender gehört dem Konto des Inhabers. Geteilt wird nur der Kalender «Laden & Markt», nie der Hauptkalender mit privaten Terminen.

**Am Computer (Konto des Kalender-Besitzers):**

1. calendar.google.com → Einstellungen → Kalender «Laden & Markt»
2. «Personen und Gruppen hinzufügen» → Google-Konto des Tablets eintragen
3. Berechtigung «Termindetails ansehen» → «Senden»

**Auf dem Tablet:**

1. In Gmail die Einladung öffnen → «Diesen Kalender hinzufügen»
2. In der Kalender-App Menü ≡ öffnen, Häkchen beim Kalender setzen
3. Falls er fehlt: App neu starten oder im Konto «Synchronisieren» einschalten

### 4.4 Geräteschutz

«Mein Gerät finden» ist auf allen drei Tablets eingeschaltet (Einstellungen → Google → Alle Dienste). Ein verlorenes Gerät lässt sich so orten, sperren oder löschen.

### 4.5 Erkennungs-Hintergrund

Für jedes Tablet habe ich einen Hintergrund im Corporate Design erstellt: Logo, Standortname gross, darunter «Nur für den Betrieb · Bei Problemen: Inhaber». Grösse 1920 × 1200 Pixel, Schrift aus dem Logopaket.

<img src="images/01_hintergrund_startbildschirm.jpg" width="320" alt="Hintergrund Startbildschirm"> <img src="images/02_hintergrund_sperrbildschirm.jpg" width="320" alt="Hintergrund Sperrbildschirm">

*Links: Startbildschirm mit grossem Logo. Rechts: Sperrbildschirm, Logo unten, oben Platz für Uhr und Widgets.*

Das erste Bild lag auf dem Sperrbildschirm unter der Uhr und den Widgets. Deshalb gibt es eine zweite Version nur für den Sperrbildschirm. Android nimmt nur ein Bild und dreht es selbst, darum die Querversion.

Verteilt habe ich die Bilder per Mail an das Konto des jeweiligen Tablets: Bild speichern → Einstellungen → Hintergrund.

<img src="images/03_tablet_mit_hintergrund.jpg" width="500" alt="Tablet Uster mit neuem Sperrbildschirm">

*Tablet mit dem ersten Hintergrund auf dem Sperrbildschirm.*

## 5. Test und Verifikation

- Kalender: «Laden & Markt» erscheint auf allen drei Tablets, nur lesbar
- Hintergrund: Standortname auf Start- und Sperrbildschirm lesbar, auch nach Drehen
- Geräteortung: «Mein Gerät finden» auf allen drei Tablets aktiv
- Apps: SumUp auf allen drei Tablets installiert

## 6. Einordnung

| Entscheid | Grund |
|---|---|
| Eigenes Konto pro Standort | Nichts hängt an einer Person, Konten lassen sich sauber übergeben |
| Kalender nur lesbar | Das Team sieht alles, kann aber nichts löschen oder verschieben |
| Wiederherstellung über Firmen-Mail | Ein gesperrtes Konto holt die Firma zurück, nicht eine Privatperson |
## 7. Ergebnis

Drei Tablets sind als Betriebsgeräte eingerichtet, sofort am Hintergrund erkennbar und mit dem gemeinsamen Kalender verbunden. Noch offen sind das WLAN vor Ort, die SumUp-Anmeldung mit den neuen Firmenkonten und eine App für die Zeiterfassung.

## 8. Gelerntes

- Pro Gerät ein eigenes Konto spart später viel Aufwand bei Personalwechseln
- Kalender immer gezielt teilen, nie den Hauptkalender
- Ein Hintergrund für den Sperrbildschirm braucht oben freien Platz für Uhr und Widgets
- Google-Kalender-Besitz lässt sich bei normalen Gmail-Konten nicht übertragen, nur Mitverwalter eintragen
