### Testitapaus ID  : TID3

  * Testitapauksen suunnittelija: Oskari Laulainen
  * Testitapauksen hyväksyjä: Oskari Laulainen
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - päivitetty - Oskari Laulainen

### Testitapauksen kuvaus

Tiedostojen lataaminen järjestelmään

### Lähde testille

* [Käyttötapaus 2](https://github.com/Ossskuu/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-2)



### Alkutilanne (Pre-state): 

* Käyttäjä tahtoo ladata järjestelmään oman versionsa opinnäytetyöstä

### Testiaskeleet (Test Steps)
1. Kirjaudutaan järjestelmään
2. Mennään sivustolle, jolla tiedostot ladataan
3. Valitaan haluttu tiedosto
4. Ladataan tiedosto järjestelmään
5. Saadaan kuittaus, että lataus onnistui

Askel ja odotettu tulos

 1. Kirjautuminen onnistuu
 2. Sivusto aukeaa
 3. Tiedoston saa valittua
 4. Tiedosto latautuu järjestelmään
 5. Näytölle tulee kuittaus

### Huomioitava testin aikana

* Tuettava eri tiedostomuotoja
* Tiedosto ei saa ylittää tiettyä kokoa

### Testin lopputilanne (End-State)
Käyttäjä saa ladattua opinnäytetyönsä järjestelmään, jotta se voidaan arvioida

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: PASS
* FAIL: 