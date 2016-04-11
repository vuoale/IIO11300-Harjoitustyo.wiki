## 1. Asennus
* Järjestelmävaatimukset: .NET Framework 4.5.2
* Vaatii jonkin tileset-kuvan ja sen speksit eli:
    * yhden tiilen leveys + korkeus pikseleinä, sekä
    * margin tiilien välillä pikseleinä
* Mukana tulee _tileset.png_ kuva, jonka speksit ovat 16x16 ja 1px margin
    * kuva voi olla missä tahansa hakemistossa, haetaan ohjelmassa sieltä OpenFileDialogilla
    * App.configiin voidaan myös määrittää polku, jos samaa kuvaa käytetään usein. Oletuksena polku on "d:\\tileset.png"

## 2. Tietoa ohjelmasta

Toteutetut toiminnalliset vaatimukset:

1. Uuden kentän luonti (map-olio)
  * kentän korkeuden ja leveyden määrittäminen (tiilien lkm pysty- ja vaakasuunnassa)
2. Tilesetin luonti (tileset-olio) **_yli vaatimusten_**
  * yhden tiilen leveyden ja korkeuden määrittäminen (pikseleinä)
  * käytettävän tileset-kuvan valitseminen hakemistosta
  * tilesetin marginin määrittäminen (pikseleinä)
  * tileset-kuvan palastelu yksittäisiksi tiiliksi (tile-oliot)
3. Tiilien lisääminen tilesetistä -> mappiin
4. Kentän tallentaminen txt-filuun
  * 