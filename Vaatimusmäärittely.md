# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](Vaatimusmäärittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](Vaatimusmäärittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](Vaatimusmäärittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](Vaatimusmäärittely#palveluun-liittyv%C3%A4t-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](Vaatimusmäärittely#palveluun-liittyv%C3%A4t-vaatimukset)
* [Palvelu MockUp](https://ninjamock.com/s/JWLGL)
* [Tärkeimmät ominaisuudet](Vaatimusmäärittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Touchpoint-kuva](Vaatimusmäärittely#touchpoint-kuva)
* [Julkaisun suunnitelma](Vaatimusmäärittely#julkaisun-suunnitelma)
* [Testaus ja laadunvarmistus](https://github.com/Ossskuu/ttos0100/wiki/Testaaminen:-Tunnuksen-aktivoiminen)
* [Lähteet](Vaatimusmäärittely#l%C3%A4hteet)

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
  * [Profiili 1](https://github.com/Ossskuu/ttos0100/wiki/Profiili-1)
  * [Profiili 2](https://github.com/Ossskuu/ttos0100/wiki/Profiili-2)
* vertaisarvioijat, jotka antavat oman arvionsa  
  * [Profiili 3](https://github.com/Ossskuu/ttos0100/wiki/Profiili-3)
* ohjaajat, jotka ohjaavat opinnäytetyötä  
  * [Profiili 4](https://github.com/Ossskuu/ttos0100/wiki/Profiili-4)
* toimeksiantaja, jolle työ mahdollisesti tehdään  
  * [Profiili 5](https://github.com/Ossskuu/ttos0100/wiki/Profiili-5)
* mahdolliset hakkerit, jotka yrittävät estää palvelun toimintaa  
  * [Profiili 6](https://github.com/Ossskuu/ttos0100/wiki/Profiili-6)

## Sidosryhmäkuva (Stakeholder map)


![](http://i.imgur.com/32VpsMf.png)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/O8ThEL4.png)

## Palveluun liittyvät vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| FR01 | Täytyy pystyä näkemään ketkä ovat arvioineet työn | 
| FR02 | Arviointia tulee pystyä kommentoimaan | 
| FR03 | Opinnäytetyön tila on oltava nähtävillä palvelussa | 
| FR04 | Tietojen tallennuksen onnistumisesta tultava kuittaus | 
| FR05 | Tulee pystyä kirjautumaan opiskelijatunnuksilla | 
| FR06 | Tietoja lisätessä/muokatessa tulee näytölle kuittaus |
| FR07 | Palvelu on avoinna kello 06-24, aikaa varattu päivittämiselle |
| FR08 | Jos kirjautumistiedot kirjoitetaan 3 kertaa väärin seuraa tunnin IP-ban |
| FR09 | Järjestelmästä tulee voida hakea tietoa opiskelijanumeron perusteella |
| FR10 | Tekstiviestivarmennus kirjauduttaessa väärinkäytön estämiseksi |

FR = Functional Requirements

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| NFR01 | Palvelinkoneissa oltava riittävästi tehoa | 
| NFR02 | Kielinä suomi, englanti ja ruotsi | 
| NFR03 | Tietokannan tulee päivittyä reaaliajassa | 
| NFR04 | Järjestelmää tulee voida käyttää yhtäaikaisesti satoja käyttäjiä | 
| NFR05 | Toimii kaikilla selaimilla |  

NFR = Non functional requirements

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| PR01 | Tietojen haun järjestelmästä tulee kestää enintään 3s | 
| PR02 | Palvelu isännöidään korkeakoulun verkossa, esim LabraNet | 

PR = Performance requirements

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| SR01 | Arvioinnin tietoja voi katsoa vain henkilöt, jotka ovat mukana siinä | 
| SR02 | Yhteyden tulee olla salattu | 
| SR03 | Yhteyden aikakatkaisu, jos liian kauan käyttämättä

SR = Security requirements

## Yleiset käyttötapaukset (General Use Cases)
| Käyttötapaus | Lyhyt kuvaus |
|:-:|:-:|
| KT1 | Käyttäjätilin akvitoiminen |
| KT2 | Työn lataaminen järjestelmään |



## TouchPoint-kuva
![](https://github.com/Ossskuu/ttos0100/blob/master/kuva2.PNG)


## Palvelu MockUp-prototyyppi
### Koko MockUp nähtävissä osoitteessa:  
https://ninjamock.com/s/JWLGL

![](https://github.com/Ossskuu/ttos0100/blob/master/kuva.PNG)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Kuvaus |
| :-: | :-: | :-: |
| Toimiva sisäänkirjautuminen | Erittäin tärkeä | Kirjautumisen on toimittava määrätyllä tavalla |
| Arvioinnin suorittaminen | Tärkeä | Arvioinnin suorittaminen toimii tietyllä tavalla | 
| Työn lataaminen järjestelmään | Tärkeä | Tulee tukea eri tiedostomuotoja |


## Julkaisun suunnitelma

| Aika + Ominaisuus | Prioriteetti |
|:-:|:-:|
| 15.8.2017 [Ominaisuus 1](https://github.com/Ossskuu/ttos0100/wiki/Ominaisuus-1) | Tärkeä |
| 29.8.2017 [Ominaisuus 2](https://github.com/Ossskuu/ttos0100/wiki/Ominaisuus-2) | Tärkeä |
| 18.9.2017 [Ominaisuus 3](https://github.com/Ossskuu/ttos0100/wiki/Ominaisuus-3) | Tärkeä |


## Lähteet
* [jamk-it.github.io](http://jamk-it.github.io/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/)



