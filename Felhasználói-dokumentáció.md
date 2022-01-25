# Bevezető

A projekt egy egyszerű, súlyméréssel és motorral ellátott koktélgépet mutat be. A koktélgép jelenlegi funkciói akár külön-külön is hasznosíthatóak, vagy igény esetén tovább is fejleszthetőek.

# Komponensek & szoftverek

* Arduino Nano
* 16x2 LCD + I2C
* Forgókódoló (Rotary Encoder)
* Súlymérő cella + HX711 konverter
* SM-ULN2003 meghajtó
* L298N-MOD meghajtó
* Breadboard
* 12V tápegység
* 5V tápegység

## Felhasznált fejlesztőkörnyezet:
* Arduino IDE
* Visual Studio Code

## Felhasznált könyvtárak:
* Wire.h
* HX711.h ([link](https://github.com/bogde/HX711))
* LiquidCrystal.h ([link](https://www.arduino.cc/en/Reference/LiquidCrystal))&([link](https://github.com/blackhack/LCD_I2C))

## Eszköz szoftverének nyelve:
* C/C++

# Beüzemelés és használat
Az eszköz működésbe hozásához szükséges a breadboardon a komponensek megfelelően összekössék az áramköri rajz alapján.

![Áramköri rajz](https://raw.githubusercontent.com/somlaiadam/otherstuff/main/Schematic_MEMR_2022-01-25.png)

Az összekötést követően a **main.ino** fájlt és a hozzá tartozó könyvtárakat szükséges az eszközre felmásolni, mely így már működőképes.
Az eszköz a tápellátás(ok)hoz csatlakoztatva elindul, és elkezdődik a boot. Az eszközt minden elindulásnál érdemes pohár nélkül áram alá helyezni, így a mérleg a legpontosabb módon tud működni. 

![Flowchart](https://raw.githubusercontent.com/somlaiadam/otherstuff/main/Flowchart.png)

# Egyéb megjegyzések

A projekt jelen állapotában a globális ellátási láncokban keletkező fennakadások miatt nem teljes, a perlasztikus pumpa beszerzése a jelenlegi környezetben költséges és hosszú várakozási idővel beszerezhető.
A projekt mivolta miatt a perlasztikus pumpák költségei többszörösek lettek volna a teljes projekt költségeinek.