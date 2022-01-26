# Bevezetés

A projekt ötletét a vendéglátás egy speciális ága adta, ahol ritkán fordul elő a gépesítés. A projekt ennek az egész nagy szegmensnek csak egy kis szeletét mutatja be, amelyet a kiválasztott eszközökkel meg lehetett valósítani.

# Részletes leírás

A projekt során a különböző beviteli perifériák különböző hasznosítása kerül bemutatásra. A projekt során a felhasználó felé történő visszajelzés ugyan olyan fontos volt, mint a különböző komponensek összehangolt működése. A kijelzőn megjelenő írások érthetősége ugyan olyan fontos, mint a mérleg és a motorok összehangolt működése.

A különböző eszközök, mint például a mérleg olyan gyári megoldásokkal rendelkezik, amely alapján a súlymérést grammra pontosan tudjuk a projektben kezelni. **Itt fontos kikötés, hogy a projektben a folyadékok mennyisége és a súlya egymáshoz van kötve, mégpedig 1ml = 1 gramm átváltási aránnyal**. Természetesen a későbbiekben ez akár módosítható is.

A használat előtt, közben és után is a felhasználó folyamatos visszajelzést kap a képernyőn keresztül, így mindig tudatában lehet annak, hogy mi történik a géppel.

# Folyamatábra
![Flowchart](https://raw.githubusercontent.com/somlaiadam/otherstuff/main/Flowchart.png)

# Áramköri rajz
![Áramkör](https://raw.githubusercontent.com/somlaiadam/otherstuff/main/Schematic_MEMR_2022-01-25.png)

# Használt eszközök

* Arduino Nano (New Bootloader)
* 16x2 LCD + I2C
* Forgókódoló (Rotary Encoder)
* Súlymérő cella + HX711 konverter
* SM-ULN2003 meghajtó
* L298N-MOD meghajtó
* Breadboard
* 12V tápegység
* 5V tápegység

# Használt könyvtárak

* Wire.h
* HX711.h
* LiquidCrystal.h


# Szoftveres megoldások

## Mérleg
A mérleg egy 5kg-ig terhelhető súlymérő cellából, és egy ADC-ből (Analóg-Digitális-Átalakító) áll. Ezen típusú mérlegeknél egy fontos érték a kalibrációs faktor, ami mérlegenként eltér. Ezen faktor hibás megadása esetén a mérleg nem tud valós értékeket visszaadni. A kalibrációs faktor megtalálása különböző kódokkal, és próbálgatásokkal található meg.
`float calibration_factor = 429;`
A faktor után a használat közben fontos szempont a **TARA**-funkció is, amellyel a mérleg a rátett súlyokat beleveszi a 0-s értékbe, így például a takaróelemek súlya nem zavar be a mérleg működésébe.
`scale.begin(5, 6);
 scale.set_scale();
 scale.tare();  //TARA`

## Forgókódoló
A forgókódoló egy olyan beviteli eszköz, amely egyszerre alkalmas forgatásos adatbevitelre valamint nyomógombot is képes helyettesíteni. A kódoló esetén a fogatást a kimeneten jelentkező feszültségváltozásként lehet érzékelni, és így lehet a képernyők között lapozni, valamint a bevitt mennyiségeket változtatni.

_Képernyők váltása:_
`if (changestate == 0) {
      if (up) {
        screen++;
        if (screen > 3) {
          screen = 3;
        }
      }
      else {
        screen = screen - 1;
        if (screen < 0) {
          screen = 0;
        }
      }
    }`

# Kész projekt

![Final statement](https://raw.githubusercontent.com/somlaiadam/otherstuff/main/photo_2022-01-26_00-37-44.jpg)

# Felmerült problémák:

A projekt során a legnagyobb felmerülő probléma a perlasztikus pumpák szállítás közbeni elkeveredése, amelyet így 3D nyomtatott modellekkel és különböző motorokkal próbáltunk helyettesíteni.
2 motor-konstrukciót is megvalósítottunk, az egyik egy hagyományos 5-24V-os motor, a másik egy 5V-os léptetőmotor. Mindkét esetben beépítésre került egy-egy meghajtó a motorokhoz, mivel az Arduino 5V-os tápja nem volt képes a motorokat kellő teljesítménnyel meghajtani.
