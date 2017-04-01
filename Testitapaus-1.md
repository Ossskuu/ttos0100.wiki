### Testitapaus ID  : TID1

  * Testitapauksen suunnittelija: Oskari Laulainen
  * Testitapauksen hyväksyjä: Oskari Laulainen
  * Luontipvm : 23.03.2017

### Päivityshistoria

* versio 0.1 - 23.03.2017 - päivitetty - Oskari Laulainen


### Testitapauksen kuvaus:
Aktivoidaan ensimmäisen kirjautumisen yhteydessä tunnus, jotta saadaan varmuus, että sitä käyttää oikea henkilö

### Lähde testille

* [Käyttötapaus 1](https://github.com/Ossskuu/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-1)


### Alkutilanne (Pre-state): 

* Käyttäjä kirjautuu ensimmäisen kerran järjestelmään, jolloin hänen on aktivoitava tunnuksensa

### Testin tavoite
- Saada varmuus että kirjautuminen toimii
- Varmuus siitä, että käyttäjät saadaan aktivoitua
- Linkki menee oikeaan sähköpostiosoitteeseen
- Linkki aktivoi oikean käyttäjätunnuksen
- Testata että linkki vanhentuu kun se käytetään kerran
- Testata että muut eivät voi käyttää samaa linkkiä

### Testiaskeleet
1. Kirjaudu väärillä tunnuksilla 
2. Jätä toinen kirjautumiskentistä tyhjäksi  
3. Kirjaudu sisään omilla tunnuksilla 
4. Päivitä sivua useaan otteeseen 
5. Avaa lähetetty sähköposti 
6. Klikkaa linkkiä
7. Mene takaisin arviointityökaluun

### Askel ja odotettu tulos
1. Ei onnistu
2. Ei onnistu
3. Pääsee sisään sivulle
4. Ei lähetä useaa sähköpostia, vaan yhden
5. Sähköposti on saapunut
6. Linkki toimii
7. Tili on aktivoitu

### Testin lopputilanne (End-State)
Käyttäjä saa aktivoitua käyttäjätunnuksensa ja voi alkaa käyttämään sivustoa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: PASS
* FAIL: 
