Tämä sivu pitää sisällään suunnitelman koskien harjoitustyötä Windows-ohjelmoinnin IIO11300 kurssille.

Windows-ohjelmoinnin harjoitustyö (C#)
--------------------------------------

Tekijät: Lauri Korte, Antti Mäkelä

Alhaalla on näytetty kuvin arkkitehtuuri ja alustava mockup pelistä.

![Arkkitehtuuri diagrammi](https://github.com/LauriKorte/CAMS/blob/master/assets/arch.png)

![Suuntaa antava mockup](https://github.com/LauriKorte/CAMS/blob/master/assets/mockup_windows.png)
	
- Pelin nimi: **Cougar ate my stallion!**
  - Labyrintti-peli, jossa on puuma (myös EHKÄ susia, karhuja...)
  - Labyrintistä voi löytää arvotavaraa, joista saa pisteitä
  - Löytyy myös muita esineitä, aseita, viskiä ja muuta...
  - Peli sijoittuu Yhdysvaltain maaperälle Texasin erämaahan 1880-luvulla.
  - Turn based-peli, pelaaja ja viholliset liikkuvat omilla vuoroillaan
  - Mahdollinen minipeli, kun pelaaja kohtaa vihollisen
  - Labyrintistä pääsee pois ovesta... suoraan seuraavaan labyrinttiin
    - peli on kuin loppumaton painajainen
  - Pelaajan kuollessa näytetään highscoret
	
  - Teknologiat:
    - C#, WPF, (GDI+ mahdollisesti???)
		
  - Tarvittavia tietokantoja tai tietovarastoja:
    - Ehkä jokin XML tiedosto, jossa nimet ja tarinat ja muu data(arvotavarat jne...) 
    - Tämä kehittyy pelin edetessä, koska pelisuunnittelu elää projektin mukana.

  - Työhön on arvioitu kuluvan aikaa noin 105 tuntia.