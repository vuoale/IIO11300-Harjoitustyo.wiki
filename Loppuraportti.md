## 1. Asennus
* Järjestelmävaatimukset: .NET Framework 4.5.2
* ClickOnce asennus

## 2. Tietoa ohjelmasta

**Toteutetut toiminnalliset vaatimukset:**

1. Uuden kentän luonti (_map-olio_)
  * kentän korkeuden ja leveyden määrittäminen (tiilien lkm pysty- ja vaakasuunnassa)
2. Tilesetin luonti (_tileset-olio_) **_yli vaatimusten*_**
  * yhden tiilen leveyden ja korkeuden määrittäminen (pikseleinä)
  * käytettävän tileset-kuvan valitseminen hakemistosta
  * tilesetin marginin määrittäminen (pikseleinä)
  * tileset-kuvan palastelu yksittäisiksi tiiliksi (_tile-oliot_)
3. Tiilien lisääminen tilesetistä -> mappiin
4. Kentän tallentaminen txt-filuun
  * tallennetaan myös käytetyn tilesetin tiedot **_yli vaatimusten_**
5. Kentän avaaminen txt-tiedostosta
  * avaa myös käytetyn tilesetin **_yli vaatimusten_**

_* Pohdin suunnitelmassa missä tilesetin lataus ja käsittely kannattaisi tehdä, ja päätin tehdä sille kokonaan oman luokan_

**Toteuttamatta jääneet toiminnalliset vaatimukset:**

1. Tiilien poistaminen kentästä (totesin turhaksi, sillä uusia tiiliä voi pistää vanhojen päälle, jolloin vanha poistuu automaattisesti)
2. Kentän zoomaus (ehkä toteutan vielä jos kerkeän)
3. Mapin tallennus muihin tietovarastoihin kuin txt-filuun (totesin turhaksi, sillä käytän omissa peleissäni vain txt-filu pohjaisia kenttiä)

**Ei-toiminnalliset vaatimukset:**

* Suunnitelman mukaan piti toteuttaa 3-kerros arkkitehtuurilla
* Data Access kerros jäi kuitenkin pois, sillä kaikki muut tietovarastot paitsi txt-filu jäivät myös pois. Pelkästään sen takia olisi ollut aivan turhaa tehdä kokonaan uutta kerrosta.
* Tuli siis 2-kerros arkkitehtuuri, jossa UI ja logiikka ovat eroteltuna toisistaan
* Poikkeusten käsittely tehty kaikkialle missä virheitä voi tapahtua
* Käyttäjän syötteet tarkistetaan kaikkialla missä virheellistä tietoa voi syöttää

## 3. Kuvat + käyttöohjeet

![](http://i.imgur.com/CiYHU8v.png)
![](http://i.imgur.com/abs0h4p.png)
![](http://i.imgur.com/q2VENtK.png)
![](http://i.imgur.com/brusTUt.png)
![](http://i.imgur.com/B1bDU8n.png)

## 4. Ohjelman tarvitsemat tiedostot

* Vaatii jonkin tileset-kuvan ja sen speksit eli:
    * yhden tiilen leveys + korkeus pikseleinä, sekä
    * margin tiilien välillä pikseleinä
* Mukana tulee _tileset.png_ kuva, jonka speksit ovat 16x16 ja 1 px margin
    * kuva voi olla missä tahansa hakemistossa, haetaan ohjelmassa sieltä OpenFileDialogilla
    * App.configiin voidaan myös määrittää polku, jos samaa kuvaa käytetään usein. Oletuksena polku on _"d:\\tileset.png"_
    * Myös kaikki muut uuden mapin luonnin yhteydessä tarvittavat tiedot voidaan määrittää App.configiin.

## 5. Ongelmat + jatkokehitysideat

**Ongelmat**

* Jos tilesetistä laitetaan tiili mappiin, vaihdetaan tilesetistä tiiltä, ja laitetaan uudestaan samaan paikkaan mapissa (klikkaamatta välissä muualle mapissa), tiili ei vaihdu mappiin
    * Johtuu siitä, että tiilen lisäys mappiin tapahtuu, kun mapin listviewin (lvMap) SelectionChanged-event tapahtuu
* Jos annetut tilesetin tiedot (leveys, korkeus, margin) eivät vastaa täsmälleen sitä, mitä ne todellisuudessa ovat kuvassa, ei tilesetin luominen onnistu
    * Jo yhden pikselin heitto aiheuttaa tämän, sillä kuvan palasteluun liittyvät laskut eivät mene tasan

**Jatkokehitysideat**

* Mapin zoomaus
* Minimap, joka näyttää missä kohtaa mappia ollaan (kun mappi ei mahdu kokonaan ruudulle)
* Tabit, jotta voisi olla useampi mappi auki yhtä aikaa
* Undo/redo -toiminnot
* Useamman kuin yhden tiilen valitseminen tilesetistä ja lisääminen mappiin kerralla (shift/control pohjassa ja valitaan hiirellä)

## 6. Tuntikirjanpito

* https://github.com/vuoale/IIO11300-Harjoitustyo/wiki/Tuntikirjanpito
* Yht. 44 h eli speksissä arvioimani 50 h meni aika nappiin

## 7. Analyysi

**Mitä opin?**

* Harkkatyötä tehdessäni kurssilla opitut asiat "vahvistuivat": 
    * C# (olio-ohjelmointi, tietorakenteet, tiedostojen käsittely), 
    * WPF, 
    * XAML, 
    * DataBindaus, 
    * poikkeusten käsittely, 
    * syötteiden tarkistus,
    * kerrosarkkitehtuuri,
    * INotifyPropertyChanged,
    * LINQ,
    * App.configiin kaikki muuttuva data

* Opin myös uusia asioita, joita kurssilla ei ollut: 
    * kuvien käsittely (bitmap, croppedbitmap ym.),
    * XAML templaatit ja tyylit

**Suurimmat haasteet**

* UI:n saaminen siistin näköiseksi
    * Aina jäi tiilien väliin jotain rakoja ja muuta hässäkkää
    * Piti käydä läpi käyttämieni eri kontrollien Microsoftin default templaatteja sekä tyylejä ja kaivella niistä, mitkä määritykset aiheuttivat ongelmia
    * Opettelin tekemään omia XAML templaatteja ja tyylejä, joilla ylikirjoitin defaultit

* Mapin (+ tilesetin) avaaminen tiedostosta
    * Tämän miettimisessä meni kauan
    * Etenkin oikean tiilen hakemisessa tilesetistä numeron perusteella LINQ:lla

* Tilesetin (+ tiilien) luominen kuvasta

**Mitä kannattaisi tutkia**

* Jatkokehitysideoista pidän tärkeimpänä "Undo/redo" -toimintoa
* Tämän toteuttaminen vaatisi MVVM-mallin opiskelua
* Mallia voisi muuttaa vain komennoilla, ja jokainen komento olisi suoritettavissa nurin päin
* Kun käyttäjä tekee jonkin toiminnon, ohjelma luo komennon, suorittaa sen ja laittaa nurin päin käännetyn komennon undo-pinoon. 
* Kun käyttäjä klikkaa "undo", ohjelma suorittaa ylimmän komennon undo-pinosta, kääntää sen taas nurin päin (jotta saadaan alkuperäinen komento takaisin) ja laittaa sen redo-pinoon.

## 8. Tekijä + itsearvio

* Tekijä: Aleksi Vuorela (H8346 / IIO14S1)
* Antaisin itselleni pisteitä harkkatyöstä 27/30 pojoa
    * Mielestäni käytin ja sovelsin monipuolisesti kurssilla opetettuja asioita.
    * Opiskelin harkkatyötä varten myös täysin uusia asioita.
    * Sain aikaiseksi toimivan, suunnitelman mukaisen ohjelman, jossa on useita haasteellisia toimintoja. Ohjelmasta tulee olemaan itselleni oikeasti hyötyä myös jatkossa.
    * Mielestäni tein kaiken dokumentaation huolellisesti. Myös koodi on mielestäni laadukasta ja olen kommentoinut kaiken, mikä ei selitä itse itseään.
    * Muutaman pisteen ottaisin pois, sillä en käyttänyt ADO.NETiä lainkaan, mutta en keksinyt sille oikein mitään järkevää käyttöä ohjelmaani.