


Käyttötapauskuvaus-pohja

# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. 

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

Kiitokset alkuperäisen tekijöille!


## Petcapsule puhelu kotiin

Käyttäjä soittaa petcapsule appillä puhelun kotiinsa petcapsule laitteeseen

## Kuva

![](http://i.imgur.com/u6PWIpw.jpg)

###Laatija	Kirjataan laatijan nimi.

  * 10.02.2016/versio 0.1
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Asiakas 
  * rooli 2	Hallinnoija/palvelin
  * rooli 3	Lemmikkieläin

### Esitiedot/ehdot	

Asiakkalla täytyy olla petcapsule tunnukset ja toimivat laitteet.
Järjestelmällä pitää olla tieto asiakkaan käyttäjätunnuksista ja laitteen tiedoista.


### Käyttötapauksen kuvaus

  * 1	Asiakas kirjautuu petcapsule ohjelmaan
  * 2	Palvelin tarkastaa käyttäjätiedot ja hyväksyy kirjautumisen
  * 3	Asiakas valitsee petcapsule laitteensa ja yhdistää puhelun
  * 4	Palvelin yhdistää asiakkaan puhelimen valittuun petcapsule laitteeseen
  * 5	Toiminnan jälkeen asiakas katkaisee yhteyden petcapsule laiteeseen

### Poikkeukset
 
   * P1	Yhdistäminen Petcapsule laiteeseen ei onnistu

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.