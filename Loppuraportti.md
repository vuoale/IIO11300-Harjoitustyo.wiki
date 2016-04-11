## 1. Asennus
* Järjestelmävaatimukset: .NET Framework 4.5.2
* Vaatii jonkin tileset-kuvan ja sen speksit eli:
    * yhden tiilen leveys + korkeus pikseleinä, sekä
    * margin tiilien välillä pikseleinä
* Mukana tulee _tileset.png_ kuva, jonka speksit ovat 16x16 ja 1px margin
    * kuva voi olla missä tahansa hakemistossa, haetaan ohjelmassa sieltä OpenFileDialogilla
    * App.configiin voidaan myös määrittää polku, jos samaa kuvaa käytetään usein. Oletuksena polku on "d:\\tileset.png"
