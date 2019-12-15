# Macrobug

## Automatische Morsetaste
### Design von Burkhard John DK5JG SK (†2010) .

Der Macrobug ist seit Jahren bei Mitgliedern von R-01 täglich im Einsatz.
Desshalb wurden nochmal die Betriebsanleitung und einige technische
Unterlagen dazu ins Wiki gestellt.

[Manual](Technik/Macrobug/macrobug.pdf "Download Macrobug Manual")

<img src="Technik/Macrobug/macrobug_schaltung_1.jpg" alt="Schaltplan 1"    >
<img src="Technik/Macrobug/macrobug_schaltung_2.jpg" alt="Schaltplan 2"    >
<img src="Technik/Macrobug/macrobug_placement.jpg"   alt="Bestückungsplan" >
<img src="Technik/Macrobug/macrobug_top.jpg"         alt="Layout oben"     >
<img src="Technik/Macrobug/macrobug_bottom.jpg"      alt="Layout unten"    >

## Macrobug Firmware Flashen
Die Firmware besteht aus den beiden Dateien
[macrobug_trainer.hex](Technik/Macrobug/macrobug_trainer.hex) und
[macrobug_trainer.eep](Technik/Macrobug/macrobug_trainer.eep).
Man kann die Firmeware z.B. mit dem Programm `avrdude` und einem `USBasp`-Programmer
installieren.
Dazu führt man folgende drei Schritte der Reihe nach durch:

1. `avrdude -p 8515 -c usbasp -e -U flash:w:macrobug_trainer.hex` (Chip löschen und Flash programmieren)
2. `avrdude -p 8515 -c usbasp -U eeprom:w:macrobug_trainer.eep` (EEPROM  beschreiben)
3. `avrdude -p 8515 -c usbasp -U lock:w:0xFD:m` (Lock-Bits setzen)