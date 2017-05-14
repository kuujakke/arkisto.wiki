# Arkisto

Tämän sovelluksen tarkoitus on arkistoida mediatiedostoja eri muodoissa ja esittää sitä kaikille käyttäjille sekä antaa kirjautuneille käyttäjille mahdollisuuden arvostella tai asettaa aihetunnisteita.

## Media

Sovellus tukee tiedostomuotoja:
* jpeg
* png
* gif
* webp
* webm

Tulevaisuudessa ehkä useampia formaatteja testattavaksi, 
mutta toistaiseksi vain yllämainittuja testataan. Muut formaatit
voivat toimia, mutta käyttäjän omalla vastuulla.

Sovellus muuntaa tiedostot joko .webm tai .webp tiedostoksi 
ja tekee lisäksi 3 eri kokoista kuvaa.

* Thumbnail, 75x75 pikseliä
* Small, 250x250 pikseliä
* Large, max. 1024x680 pikseliä, tai alkuperäinen kuva.
* Original, max. 1920x1680 pikseliä, tai alkuperäinen kuva.


## Käyttäjät
*Toiminnallisuutta ei vielä toteutettu!*

Kirjautuneet käyttäjät voivat antaa kuville plus tai miinus pisteen. Käyttäjät voivat myös asettaa kuvalle aihetunnisteen, jonka avulla kuvia voidaan listata tietyn tunnisteen mukaan.

## Ylläpitäjät

Voivat hallinnoida arkistoa lisäämällä tai poistamalla kuvia. 