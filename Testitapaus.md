### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Lajuri
  * Testitapauksen hyväksyjä:
  * Luontipvm : 23.03.2016

### Päivityshistoria


### Testin kuvaus

Testataan HelpDeskiin yhdistäminen

### Testin tavoite

Testataan että yhdistäminen HelpDeskiin toimii nopeasti ja luotettavasti.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX](https://github.com/Lajuri/Lajuris-school-stuff/wiki/Ominaisuudet)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautumistunnus luotu, ajanmittaus mahdollista, Yhteys luotettava

### Testiaskeleet (Test Steps)

Toista yhdistämistä 1000 kertaa ja mittaa yhdistämis aika tarkista yhteyden toimivuus
 1. Käynnistä sovellus
 2. Yhdistä HelpDeskiin
 3. Mittaa yhdistämisen aika
 4. Tarkista yhteyden toimivuus
 5. Sulje yhteys

### Huomioitava testin aikana


 * *Huomioi:* Ohjelma ei saa jumittua yhdistämisen aikana


### Testin lopputilanne (End-State)

Jokainen yhdistäminen onnistuu tavoite ajassa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Yhdistämiseen kului aikaa =< 10 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 10 sekuntia



### Testitapaus ID  : TCID1235

  * Testitapauksen suunnittelija: Lajuri
  * Testitapauksen hyväksyjä:
  * Luontipvm : 23.03.2016

### Päivityshistoria


### Testin kuvaus

Testataan HelpDeskin chattipalvelua

### Testin tavoite

Testataan että helpdeskin chattiviestit liikkuvat oikein ja nopeasti

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX](https://github.com/Lajuri/Lajuris-school-stuff/wiki/Ominaisuudet)

### Alkutilanne (Pre-state): 

Palvelu saavutettavissa, kirjautumistunnus luotu, ajanmittaus mahdollista, Yhteys luotettava

### Testiaskeleet (Test Steps)

Toista yhdistämistä 1000 kertaa ja mittaa yhdistämis aika tarkista yhteyden toimivuus
 1. Käynnistä sovellus
 2. Yhdistä HelpDeskiin
 3. Valitse chat-palvelu
 4. Lähetä 50 viestiä molempiin suuntiin
 5. Mittaa viesteissä kulunut aika
 6. Sulje sovellus


 * *Huomioi:* Ohjelma ei saa jumittua yhdistämisen aikana


### Testin lopputilanne (End-State)

Jokainen viesti siirtyy onnistuneesti ja tavoite ajassa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Viestin siirtymiseen aikaa =< 3 sekuntia
FAIL viestin siirrtymiseen aikaa  > 4 sekuntia