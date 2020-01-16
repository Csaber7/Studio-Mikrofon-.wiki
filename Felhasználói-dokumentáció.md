# Welcome to the Studio-Mikrofon- wiki!

> Feladat: Raspberry Pi 3 B+ mikroszámítógéppel egy működő rendszer elkészítése, kiegészítve szenzorokkal, érzékelőkkel. Legyen képes adatokat elmenteni, megosztani.

***
### Működés röviden:
A mikrofonra szerelt szenzor érzékeli a beállított távolságon, ha valaki a mikrofon előtt van.  Ekkor bekapcsolja a mikrofont, elindítja a felvételt, aminek input-ja a mikrofon. A bakapcsolásról e-mail-t küld a megadott címre. Ha a felhasználó a beállított távolságon kívül van, a felvétel leáll. A működések idejéről, időtartamairól statisztikát készít. A bekapcsolt állapot ideje alatt a mátrix kijelzőn is a működést igazoló karakterek vannak. A felhasználó tájékoztatására a hangerő mérése is a programba került, így használat közben a kijelzőn láthatja, ha túl halk, vagy túl hangos a hangja.

### Működés részletesen:
A mikrofonra szerelt szenzor érzékeli a beállított távolságon, ha valaki a mikrofon előtt van. Erre a célra egy infravörös szenzort használunk. A távolságot centiméterben értve a szenzoron, egy csillag csavarhúzóval lehet mechanikusan beállítani. A minimum és a maximum a szenzor határai, ezeken kívül nem tudjuk használni. Mikrofonnak egy USB-s mikrofont kell használni, mivel a Raspberry 3.5 mm-es jack csatlakozója csak kimeneti (OUTPUT) csatlakozó (INTERFACE).
(obstacle sensor) (What is obstacle sensor? Obstacle detection is the process of using sensors, data structures, and algorithms to detect objects or terrain types that impede motion.) 
Ekkor az eszköz bekapcsolja a mikrofont, mert a szenzor jelet adott, miszerint valaki van a mikrofon előtt. A Raspberry elindítja a felvételt, aminek input-ja az USB-s mikrofon. A mikrofon bekapcsolásról egy e-mail-t küld a megadott címre, amiben egy megadott formátumban szerepelnek az adatok, időpontok. Ha a felhasználó a beállított távolságon kívül van, a felvétel leáll, mivel a szenzor IR LED-ből nem verődnek vissza jelek a PHOTO DIODE-ba. A működések idejéről, időtartamairól statisztikát készít, melyben látható, hogy mettől meddig, és mennyi ideig volt használatban a mikrofon. A bekapcsolt állapot ideje alatt a mátrix kijelzőn is a működést igazoló karakterek vannak. A felhasználó tájékoztatására a hangerő mérése is a programba került, így használat közben a kijelzőn láthatja, ha túl halk, vagy túl hangos a hangja.
