This documentation shall be in Finnish, for that is the preferred language for this course.
***

Tämä dokumentaatio tulee pitämään sisällään kaiken tarvittavan tiedon ohjelmasta ja sen toteutuksesta.

# Cougar Ate My Stallion!

## 1. Asennus
### 1.1 Järjestelmävaatimukset
Ohjelma on ohjelmoitu C#-kielellä Visual Studio ympäristössä ja enimmäkseen Windows 7/10:n päällä. Mitään erikoisia järjestelmävaatimuksia pelille ei ole asetettu; sen toiminta on todennäköistä kaikilla Windows XP:n jälkeisillä koneilla.

### 1.2 Huomioitavaa asennettaessa
Asennuksessa ei ole mitään suurta huomiotavaa. Asennus tapahtuu ajamalla mukana tulevan setup.exe-tiedoston, jonka jälkeen peli aukeaa ja se on asennettuna koneelle.

### 1.3 Oletushakemistojen asettaminen
Oletushakemistojen asettamisesta ei tarvitse huolehtia peliä asentaessa. Pelin poistaminen tapahtuu tarvittaessa samoin kuin minkä tahansa muun ohjelman kohdalla.

## 2 Tietoa ohjelmasta
Kyseessä on roguelike-peli, jossa pelaaja ohjaa pelihahmoaan ja yrittää selviytyä Texasin erämaassa verenjanoisten puumien ja kalkkarokäärmeiden hampaista kostamaan uskollisen hevosensa kuoleman. Tarkempi kuvaus pelin toiminnasta löytyy pelin ohjeistuksen puolelta (**ks. 3.2**).

### 2.1 Pelin toiminnallisuus
Pelin suunnitellusta toiminnasta on toteutettu suurin osa. Peli sisältää myös paljon ei-suunniteltua toiminnallisuutta, koska pelisuunnittelu elää projektin edetessä. Tästä esimerkkinä aseet, joilla voi ampua kauaksi (kantama >= 1m) sekä haulikko, jonka haulit leviävät aiheuttaen kollateraalista vahinkoa.

Peli tallentaa high scoret paikallisesti .xml-tiedostoon. Myös kaikki aseet, viholliset ja pelaajan tiedot on tallennettu .xml-tiedostoihin, joita itsehillintä puutteinen pelaaja voi muokata halutessaan.

Toteutumatta jääneitä suunniteltuja ominaisuuksia on muutama, mutta nämä ominaisuudet ovat karsittu projektin aikaisen pelisuunnittelun myötä. Näihin lukeutuu mm. erillinen taistelukohtaus, kun pelaaja kohtaa vihollisen.

### 2.2 Käytetyt teknologiat
* Visual Studio 2015
  * C#, WPF, .NET
* irrKlang (äänikirjasto)

Grafiikat luotiin GIMP2-ohjelmalla. Äänet on otettu Freesound.org-sivustolta sekä Incompetech.com-sivustolta; näitä muokattiin Audacity-ohjelmalla.

## 3 Näyttökaappaukset ja käyttöohjeet
### 3.1 Näyttökaappaukset
![](https://github.com/LauriKorte/CAMS/blob/master/assets/mainMenu.PNG)
***
![](https://github.com/LauriKorte/CAMS/blob/master/assets/bigPicture.PNG)
***
![](https://github.com/LauriKorte/CAMS/blob/master/assets/inventory.PNG)
***
![](https://github.com/LauriKorte/CAMS/blob/master/assets/controls.PNG)
***
![](https://github.com/LauriKorte/CAMS/blob/master/assets/settings.PNG)
***
![](https://github.com/LauriKorte/CAMS/blob/master/assets/highScores.PNG)
***
### 3.2 Pelin ohjeistus
Päävalikko avautuu käyttäjälle pelin käynnistyessä. Täällä pelaaja voi säätää äänenvoimakkuuksia (tulevaisuudessa vielä paremmin), katsoa pelaajien high scoreja ja aloittaa pelin.

Pelin alkaessa näkyviin aukeaa kaksi ikkunaa, pelikenttä ja kontrollit. Pelaaja liikkuu painelemalla kontrolli-ikkunassa olevia nappuloita. Tämän ikkunan keskimmäisestä nappulasta (Sheriffin tähti) painamalla pelaaja voi avata inventoryn, johon on listattuna kaikki pelaajan käytössä olevat aseet ja tavarat. Kontrolli-ikkunan alaosaan tulee tietoa pelin tapahtumista, kuten kuvista nähdään.

Pelaaja aloittaa pelin aseenaan ainoastaan veitsi. Liikkuessaan kentällä pelaaja kerää uusia aseita, jotka kuitenkin tarvitsevat oikeanlaisia ammuksia toimiakseen (pelin sisäiset vihjeet kertovat tästä enemmän). Pelaaja voi vaihtaa asettaan vapaasti, jos hänellä vain on ammuksia kyseiseen aseeseen.

Pelaaja kerää pisteitä ampumalla vihollisia, jotka yrittävät päästellä pelaajan päiviltä. Aseilla voi ampua kohdetta niin kaukaa kuin näköetäisyyttä on; veitsi toimii ainoastaa viereisestä ruudusta.

Pelaajan kuollessa avautuu high score-ikkuna, johon pelaaja antaa oman lempinimensä, jolloin pisteet lisätään listalle. Tämän jälkeen pelaaja voi aloittaa uuden pelin päävalikosta.

## 4 Tarvittavat tiedostot/tietokannat
Peli ei sisällä erikseen haettavia tiedostoja tai tietokantoja. Pelin asennuspaketin mukana tulee Application Files-niminen tiedosto, joka sisältää kaiken tarvittavan pelin toimimiseksi. Pelin high scoret tallennetaan paikallisesti tietokoneelle.

## 5 Bugit ja jatkokehitys
### 5.1 Bugit
Pelissä ei ole havaittavissa mitään massiivista bugia, joka hajoittaisi pelin. Ainoana bugina tässä vaiheessa on pelin Settings-osuuden toiminta; asetuksia ei tallenneta vielä mihinkään. Tämä tullaan korjaamaan jatkokehityksessä. Myös äänenvoimakkuus laitetaan toimimaan jatkokehityksessä.

### 5.2 Jatkokehitys
Jatkokehitykseen tulee siirtymään seuraavia asioita:
  * Yhden ikkunan näkymä
    * kaikki ikkunat liitetään yhteen isoon ikkunaan
  * Lisää sisältöä
    * tavaroita ja kenttätyyppejä
  * Settings-osio toimimaan oikein
    * Äänenvoimakkuuden toiminta ja asetusten tallennus

## 6 Ajan käyttö
Yhteensä aikaa kului pelin kehittämiseen noin 85 tuntia. Aika jakautui enemmän tai vähemmän puoliksi pelilogiikan tekoon ja käyttöliittymän tekemiseen.

## 7 Analyysi
Opimme käyttämään C#-ja WPF-teknologioita. Olemme oppineet toimimaan järkevästi Visual Studio-ympäristössä. Olemme oppineet, ettei .wav-tiedostoa kannata ladata Visual Studion Resursseihin; tämä aiheuttaa pahoja asioita Githubin päässä.

## 8 Tekijät
Peli on tehty keväällä 2016 Windows-ohjelmoinnin kurssille. Pelin ovat tehneet Lauri Korte ja Antti Mäkelä. 

Ehdotus kokonaispisteistä: **54/60**

Pisteiden jakautuminen / henkilö: **Pisteet on katsottu jakautuvan tasan (27 & 27).**