# Käyttötapaus 1 - Käyttäjätilin aktivoiminen

## Kuva
![](https://github.com/Ossskuu/ttos0100/blob/master/kuva5.PNG)

#### Laatija: Oskari Laulainen
 * 20.3.2017 versio 0.1
 * Asiakastietojen käsittely

### Käyttäjäroolit
| Rooli | Oikeudet |
|:-:|:-:|
| Käyttäjä | RW |
| Tietokanta | RW |
| Admin | RWX |

### Esitiedot/ehdot
 * Käyttäjä on kirjautunut järjestelmään ensimmäisen kerran
 * Käyttäjän täytyy aktivoida tilinsä voidakseen jatkaa

### Käyttötapauksen kuvaus
- Käyttäjä kirjautuu ensimmäisen kerran järjestelmään
- Käyttäjälle lähetetään sähköpostiin linkki
- Käyttäjä menee sähköpostiinsa
- Käyttäjä klikkaa sähköpostiviestissä olevaa linkkiä
- Käyttäjätili aktivoituu ja järjestelmä on käyttäjälle käytettävissä


### Poikkeukset
#### Poikkeus 1
Käyttäjän sähköpostiin saama linkki on voimassa vain 24 tuntia sähköpostin lähetyksestä,  
jos hän ei klikkaa linkkiä siihen mennessä menee se vanhaksi, ja järjestelmästä on  
käytävä noutamassa uusi linkki

### Lopputulos
Käyttäjä saa varmennettua henkillöllisyytensä järjestelmään, ja pystyy täten käyttämään  
järjestelmää luotettavasti.    

### Käyttötiheys
Toimintoa käytetään toivottavasti vain kerta/oppilas, arvioilta noin 10krt/päivä  
ja 3000krt/vuosi


# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!