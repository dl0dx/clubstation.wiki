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
[macrobug.hex](Technik/Macrobug/macrobug.hex) und
[macrobug.eep](Technik/Macrobug/macrobug.eep).
Man kann die Firmeware z.B. mit dem Programm `avrdude` und einem `USBasp`-Programmer
installieren.
Dazu führt man folgende drei Schritte der Reihe nach durch:

1. `avrdude -p 8515 -c usbasp -e -U flash:w:macrobug_trainer.hex` (Chip löschen und Flash programmieren)
2. `avrdude -p 8515 -c usbasp -U eeprom:w:macrobug_trainer.eep` (EEPROM  beschreiben)
3. `avrdude -p 8515 -c usbasp -U lock:w:0xFD:m` (Lock-Bits setzen)

## Ein paar Bemerkungen zum Zusammenbau der Taste:
Der Macrobug war vor vielen Jahren als Bausatz erhältlich.
Der Bausatz enthielt einen Zettel mit folgenden nützlichen Hinweisen: 

Die Vorder- und Rückseite sind mit einer Alufolie für die Beschriftung beklebt. 
Diese Folie ist zwar für den täglichen Gebrauch stabil genug, aber sie nimmt 
Kratzer übel, die beim Zusammenbau entstehen, wenn man mit der Zange abrutscht. 
Hier bitte etwas Vorsicht walten lassen. 

Die Schalter, die senkrecht eingebaut werden, sind an ihrem oberen Lötpunkt und 
in der Mitte angeschlossen. Die Verdrahtung des waagerecht liegenden Schalters für 
die rechts-links Umschaltung hängt von der Verdrahtung der Buchse für den Geber ab. 
Im Prinzip ist der Anschluss egal, weil sich die richtige Zuordnung von Punkt und 
Strichkontakt ueber die Verdrahtung der Buchse vornehmen lässt. 

Bei der Buchse für den externen Tasteingang müssen der Spitzenkontakt und der 
Masseanschluss der Buchse beschaltet werden.

Der Lautsprecher und die Batteriehalter sind schon auf dem oberen Deckel festgeklebt.
Die Batteriehalter neigen dazu, schlechten Kontakt zwischen der Kontaktfeder und 
der Lötöse aussen zu geben, bitte genau prüfen. Ein Widerstandsdraht der durch die 
Windungen der Feder gesteckt wird und dann aussen verlötet wird, hilft in hartnäckigen
Fllen. Die Batterie klemmt ihn dann in der Feder fest und der Kontakt ist gesichert. 
Vor dem Einsetzen der Batterie die Lötstelle auskühlen lassen.

Bei der 3-poligen Stiftleiste auf der Platine für den Lautsprecher sind die beiden 
äusseren Kontakte belegt, um Verwechslungen mit dem Batterieanschluss zu vermeiden.
Die Kontakfedern werden einfach an die Leitungen zum Lautsprecher und zur Battrie
angelötet und in die Leergehäuse gesteckt. Bei der Batterie auf die Polung achten.

Die 12-polige Stiftleiste bitte in vier Teile zerlegen für die vier Jumper.

Zur Herstellung des Kabels für die Verbindung von Taste und TRX  bitte den weissen 
Cynch-Stecker abschneiden und den 6,3mm-Klinkenstecker anlöten. Der Klinkenstecker 
ist fur die Sendertastung, der rote Cynch-Stecker für die PTT-Steuerung.
