# Änderungen

Alle nennenswerten Änderungen an der Kaffeekasse. Versionen unter 1.0 sind Beta.

## [0.1.3] – 2026-12-11

### Neu
- **Kaputt / Bruch ausbuchen** (Sortiment/Lager → ☰): kaputte Ware aus Kühlschrank oder Lager ausbuchen, z. B. geplatzte Dosen – mit Grund (Geplatzt, Beschädigt, Abgelaufen, Sonstiges) und optionaler Notiz. Steht im Lagerbuch als „Bruch“, getrennt vom Inventur-Schwund; eigene Werte in Kennzahlen („Schwund & Bruch“) und Monatsabschluss.

### Behoben
- **Handys mit Navigationsleiste** (z. B. Samsung, Android 15): Warenkorb-Knopf, „Bezahlen“, Hinweise und Dialoge lagen unter der Leiste. Die App hält jetzt Abstand zu den Systemleisten oben und unten.

## [0.1.2] – 2026-11-04

### Behoben
- Hangar- und Dashboard-Design: ☰-Menüs, Hinweise und Tabellenköpfe waren durchsichtig und auf dem Handy schlecht lesbar.

## [0.1.1] – 2026-11-04

### Neu
- **Kassenbuch als Buch**: liniertes Papier, Handschrift, Übertrag je Seite, Seitensummen, Prüfstempel; seiten- und monatsweise blättern, auf dem Handy eine Seite. Umschalten zwischen „Buch“ und „Liste“.
- **Ins Lager zurücklegen** (Kühlschrank → Lager), z. B. um im Kühlschrank Platz zu schaffen.
- **Vier-Augen-Prinzip**: Shopverantwortliche nehmen Geld aus der Kasse (Ausgabe) und buchen Fehlbeträge bei der Kassenprüfung nur mit Freigabe einer zweiten Person (Personalnummer + PIN). Einmal-PINs zählen nicht, Fehlversuche wie bei der Anmeldung. Wer freigegeben hat, steht im Kassenbuch und im Protokoll.

### Geändert
- Hangar-Design: Listen in der Verwaltung deckender, Warnband dort zurückgenommen.
- Schriften Caveat und EB Garamond für das Kassenbuch lokal mitgeliefert.

## [0.1.0] – 2026-11-04

Erste Beta auf GitHub.

- Einkauf per Strichliste, Guthaben, Kasse und Kassenprüfung, Lager und Inventur für mehrere Shops.
- Rollen Mitglied, Shopverantwortliche, Administrator.
- Designs Standard, Hangar und Dashboard (unter Einstellungen wählbar).
- „Wie letztes Mal“, Hinweis bei niedrigem Guthaben, Bestellvorschlag, Monats-/Jahresabschluss zum Drucken, Konten stilllegen, Datenschutzhinweis.
- Zweiter Container für automatische Datenbank-Sicherungen mit Einspielen.
- Produktfotos werden auf dem Server geprüft und neu erzeugt.
- Lizenz: MIT.

[0.1.3]: https://github.com/TWIX99b/kaffeekasse/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/TWIX99b/kaffeekasse/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/TWIX99b/kaffeekasse/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/TWIX99b/kaffeekasse/releases/tag/v0.1.0
