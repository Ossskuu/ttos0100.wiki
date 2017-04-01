# Toimiva sisäänkirjautuminen
## Kuvaus
Palveluun täytyy pystyä kirjautumaan opiskelijatunnuksella ja salasanalla, joita käytetään myös LabraNetin ympäristössä, eli omat LabraNet-tunnukset toimivat sisäänkirjautumistunnuksina, jotta estetään asiattomien pääsy järjestelmään, sekä se, että kukaan ulkopuolinen ei pääse käsiksi toisien henkilöiden arviointeihin.



### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/Ossskuu/ttos0100/wiki/K%C3%A4ytt%C3%B6tapaus-1)


### Mahdolliset käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että pääsen kirjautumaan tunnuksillani ilman ongelmia
* Ylläpitäjänä toivon, että kirjautuiminen toimii, jotta järjestelmää voidaan käyttää

### Ominaisuuteen liittyvät käyttöliittymänäkymät tai mockup

![](https://github.com/Ossskuu/ttos0100/blob/master/kuva6.PNG)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* FR05 - Tulee pystyä kirjautua opiskelijatunnuksilla
* FR08 - Jos kirjautuminen menee 3krt väärin seuraa ip-ban

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Kirjautuminen ei saa kestää enempää kuin 0.5s

### Ominaisuuteen liittyvät rajaukset

* Kirjaudutaan Labranet-tunnuksilla, jotta ulkopuoliset eivät pääse järjestelmään


### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  
|:-: | :-:|
| [Testitapaus 1](https://github.com/Ossskuu/ttos0100/wiki/Testitapaus-1) 


###  Aikataulu

| Status | PASS/FAIL |
|:----:|:----:|
| Kirjautuminen toimii opiskelijatunnuksilla | PASS |
| Ei voi kirjautua jos toinen kenttä tyhjä | PASS |
| Kirjautuminen ei saa kestää yli 0.5s | FAIL |
| Kirjautuminen johtaa oikealle sivulle | PASS |
