# Welcome to the Studio-Mikrofon- wiki!

> Feladat: Raspberry Pi 3 B+ mikroszámítógéppel egy működő rendszer elkészítése, kiegészítve szenzorokkal, érzékelőkkel. Legyen képes adatokat elmenteni, megosztani.

***
### Raspberry Pi 3 B+
Processzor: Broadcom BCM2837 négymagos A53 (ARM v8), 64 bites SoC processzorMemória: 1 GB LPDDR2 SDRAM Bluetooth: Cypress BLE chip 2,4 Ghz/5,0 GHz IEEE 802.11ACEthernet: Gigabit Ethernet USB 2.0 (300Mbps max) csatlakozáson keresztülUSB: 4 USB 2.0 portCsatlakozás: 40 tűs GPIO csatlakozóHDMI: 1 db teljes HDMIVideo: MIPI DSI kijelzőport, MIPI CSI kameraport ésamp; 4 pólusú sztereó kimenet és kompozit videó portMultimédia: H.264, MPEG-4 dekódolás (1080p30). H.264 kódolás (1080p30). OpenGL ES 1.1/2.0 grafikaTároló: microSD kártyahely az operációs rendszer betöltéséhez és az adattároláshozÁramellátás: USB csatlakozó, 5,1 V / 2,5 A DCPOE kompatibilis
![myimage-alt-tag](https://ae01.alicdn.com/kf/HTB1uPGvyH5YBuNjSspoq6zeNFXak/Raspberry-Pi-3-Model-B-plug-Built-in-Broadcom-1-4GHz-quad-core-64-bit-processor.jpg)
![myimage-alt-tag](https://images-na.ssl-images-amazon.com/images/I/71CqNlN85YL._SX466_.jpg)
![myimage-alt-tag](https://image.dhgate.com/0x0s/f2-albu-g9-M00-FA-01-rBVaVVwJJZuAYDxZAAJFXcsziZo166.jpg/10pcs-original-raspberry-pi-3-model-b-plug.jpg)

### Infravörös szenzor
Általános infra reflektív távolság szenzor modul, hagyományos felépítéssel.
Panelre szerelt dióda és érzékelő.
Általános célú távolság és közeledés érzékelése.
A panelen kész áramkör, műveleti erősítővel. Hosszabb érzékelés, könnyen állítható.
Tápbemenet 3.3V és 5V-os logikához is kiváló.

![myimage-alt-tag](https://www.elektrobot.hu/items/szenzor_reflektiv_infra_tavolsag_hagyomanyos_modul_1.jpg)
![myimage-alt-tag](https://wiki.eprolabs.com/images/thumb/e/e2/IR-Collision-Detection.png/400px-IR-Collision-Detection.png)
![myimage-alt-tag](https://www.rfwireless-world.com/images/Infrared-sensor.jpg)

### Hangkártya
Gyártó: König
Modell: CMP-SOUNDUSB12

Tulajdonságok:
Kompakt, átlátszó USB 3D Sound Controller 5.1 az optimális körhangzás érdekében notebookról vagy desktopról.
Plug & Play és 3,5 mmes jack audió csatlakozó. Csatolófelület: USB 2.0/1.1/1.0 kompatibilis.
Automatikus meghajtó telepítés, Plug & Play USB készülék.
Két közvetlen hangszóró csatlakozási lehetőség.
Támogatja a 3D és a virtuális 5.1 csatornás felvételeket.
Digitális class B erősítő.
LED állapot kijelző
3,5 mm jack audió csatlakozó aljzat.

![myimage-alt-tag](http://g02.a.alicdn.com/kf/HTB12O4INFXXXXaBXVXXq6xXFXXXF/229493889/HTB12O4INFXXXXaBXVXXq6xXFXXXF.jpg)
![myimage-alt-tag](https://bevachip.hu/img/o/685591-k4787.jpg)

### Headset 
Gyártó: Trust
Modell: Quasar Headset
![myimage-alt-tag](https://d7qztf2ityad6.cloudfront.net/21661/21661_pictures_product_eshot_1.png?f=RM1920,800)

### Jumper kábel
Ezen kábelek segitségével könnyedén alakíthatsz ki forrasztás nélküli kötéseket a Raspberry PI GPIO portjai és egyéb eszközök csatlakozói között. A kábel ANYA-ANYA kivitelű, mindkét végén szabványos 0.1" (2.54mm) fejekkel szerelt csatlakozó hüvely van. Így könnyedén lehet akár egymás mellé sorolva csatlakoztatni.

![myimage-alt-tag](https://www.rpibolt.hu/img/15922/RPI-862115/RPI-862115.jpg?time=1566229000)
***
### Működés röviden:
A mikrofonra szerelt szenzor érzékeli a beállított távolságon, ha valaki a mikrofon előtt van.  Ekkor bekapcsolja a mikrofont, elindítja a felvételt, aminek input-ja a mikrofon. A bakapcsolásról e-mail-t küld a megadott címre. Ha a felhasználó a beállított távolságon kívül van, a felvétel leáll. A működések idejéről, időtartamairól statisztikát készít. A bekapcsolt állapot ideje alatt a mátrix kijelzőn is a működést igazoló karakterek vannak. A felhasználó tájékoztatására a hangerő mérése is a programba került, így használat közben a kijelzőn láthatja, ha túl halk, vagy túl hangos a hangja.

### Működés részletesen:
A mikrofonra szerelt szenzor érzékeli a beállított távolságon, ha valaki a mikrofon előtt van. Erre a célra egy infravörös szenzort használunk. A távolságot centiméterben értve a szenzoron, egy csillag csavarhúzóval lehet mechanikusan beállítani. A minimum és a maximum a szenzor határai, ezeken kívül nem tudjuk használni. Mikrofonnak egy USB-s mikrofont kell használni, mivel a Raspberry 3.5 mm-es jack csatlakozója csak kimeneti (OUTPUT) csatlakozó (INTERFACE).
(obstacle sensor) (What is obstacle sensor? Obstacle detection is the process of using sensors, data structures, and algorithms to detect objects or terrain types that impede motion.) 
Ekkor az eszköz bekapcsolja a mikrofont, mert a szenzor jelet adott, miszerint valaki van a mikrofon előtt. A Raspberry elindítja a felvételt, aminek input-ja az USB-s mikrofon. A mikrofon bekapcsolásról egy e-mail-t küld a megadott címre, amiben egy megadott formátumban szerepelnek az adatok, időpontok. Ha a felhasználó a beállított távolságon kívül van, a felvétel leáll, mivel a szenzor IR LED-ből nem verődnek vissza jelek a PHOTO DIODE-ba. A működések idejéről, időtartamairól statisztikát készít, melyben látható, hogy mettől meddig, és mennyi ideig volt használatban a mikrofon. A bekapcsolt állapot ideje alatt a mátrix kijelzőn is a működést igazoló karakterek vannak. A felhasználó tájékoztatására a hangerő mérése is a programba került, így használat közben a kijelzőn láthatja, ha túl halk, vagy túl hangos a hangja.