# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

### Palvelukuvaus
Jyväskylän ammattikorkeakoulusta valmistuvat opiskelijat tekevät jokainen oman opinnäytetyön. Opinnäytetyön  arviointiprosessille ei ole tähän mennessä mitään sovellusta tai ohjelmaa, vaan se tehdään täysin manuaalisesti.    

Tavoitteena on saada aikaan sovellus tai ohjelma, jolla työ voidaan arvioida, jotta opinnäytetöitä olisi helpompi arvioida, sekä opinnäytetöistä saatuja arvosanoja on helpompi arkistoida ja silmäillä.    

Sovelluksen ominaisuuksia:  
* pystyä tallentamaan opinnäytetyöhön osallistujat (opiskelija, 2 ohjaavaa opettajaa, vertaisarvioija ja toimeksiantaja)  
* lähettää sekä vastaanottaa opinnäytetyön kommentteja sekä korjattuja versioita  
* laskea saatujen arvioiden mukaan painotettu keskiarvo

### Vaatimusmäärittelytyön tilaaja
Karo Saharinen

### Vaatimusmäärittelyn toimittaja
Minä (Oskari Laulainen)

## Asiakastarina
Opiskelija X on opiskelija, jonka opinnot ovat siinä vaiheessa, että hänen on aloitettava opinnäytetyön tekeminen. 
Opiskelija saa tehtävänannon työnantajalta, jonka hän käyttää hyväksytettävänä koulutusvastaavalla. Koulutusvastaava 
hyväksyy opiskelijan työn aiheen ja määrää työlle kaksi ohjaajaa.  

Opiskelija tekee työtään ja se alkaa olla melkein valmis, tässä vaiheessa hän esittää työnsä ohjaajalle 1, joka 
arvioi työn siihen mennessä uudella arviointityökalulla. Arviointityökalu lähettää sähköpostitse opinnäytetyön 
viimeisimmän version molemmille ohjaajille, vertaisarvioijalle sekä opiskelijalle itselleen. 

Jokainen arvioija käy tämän jälkeen syöttämässä omat arvionsa työstä uudella arviointityökalulla. Kun kaikki arviot 
on annettu, laskee työkalu painotetun keskiarvon opinnäytetyölle, jonka jälkeen työ lähtee lautakuntaan, jossa se 
arvioidaan. Lopuksi pidetään palaveri opiskelijan kanssa, jossa myönnetään lopullinen arvosana työstä.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
Opinnäytetyön arviointityökalua mahdollisesti käyttävät
* opiskelijat, joilla opinnäytetyön on ajankohtainen
- Profiili 1  
- Profiili 2  
* vertaisarvioijat, jotka antavat oman arvionsa  
- Profiili 3  
* ohjaajat, jotka ohjaavat opinnäytetyötä  
- Profiili 4  
* toimeksiantaja, jolle työ mahdollisesti tehdään  
- Profiili 5  
* mahdolliset hakkerit, jotka yrittävät estää palvelun toimintaa  
- Profiili 6  

## Sidosryhmäkuva (Stakeholder map)


![](http://i.imgur.com/32VpsMf.png)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/O8ThEL4.png)

## Palveluun liittyvät vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| FR01 | Käyttöliittymä on helppo ja selkeä | 
| FR02 | Sivusto on käytännöllinen ja se toimii | 
| FR03 | Sivusto on turvallinen eikä kaatuile | 
| FR04 | Tietojen tallennus on luotettavaa | 
| FR05 | Tulee pystyä kirjautumaan opiskelijatunnuksilla | 
| FR06 | Kielinä suomi, englanti ja ruotsi |
| FR07 |  |
| FR08 |  |
| FR09 |  |
| FR10 |  |

FR = Functional Requirements

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| NFR01 | Vaatimuksen kuvaus | 
| NFR02 | Vaatimus? | 
| NFR03 | Vaatimus? | 
| NFR04 | Vaatimus? | 
| NFR05 | Vaatimus? |  
| NFR06 | Vaatimus? |  
| NFR07 | Vaatimus? |  
| NFR08 | Vaatimus? |  
| NFR09 | Vaatimus? |  
| NFR10 | Vaatimus? |  

NFR = Non functional requirements

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

## Yleiset käyttötapaukset (General Use Cases)
### Käyttötapaus 1 - Opinnäytetyön lisääminen arviointityökaluun


## Palvelu MockUp-prototyyppi


![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

