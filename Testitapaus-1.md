# Testaus - Tunnusen aktivointi
### Testitapauksen kuvaus:
- Kirjaudutaan sisään koulun käyttäjätunnuksilla
- Varmista, että ne ovat samat kuin tunnuksesi
- Klikkaa linkkiä, joka generoituu sinulle kirjauduttuasi
- Varmista, että se menee oikeaan sähköpostiosoitteeseen
- Kirjaudu sähköpostiin
- Klikkaa linkkiä
- Meneekö linkki sivulle johon sen kuuluu

### Testin tavoite
- Saada varmuus että kirjautuminen toimii
- Varmuus siitä, että käyttäjät saadaan aktivoitua
- Linkki menee oikeaan sähköpostiosoitteeseen
- Linkki aktivoi oikean käyttäjätunnuksen
- Testata että linkki vanhentuu kun se käytetään kerran
- Testata että muut eivät voi käyttää samaa linkkiä

### Testiaskeleet
| ID | Testi | Odotettu tulos | 
|:-:|:-:|:-:|
|1| Kirjaudu väärillä tunnuksilla | Ei onnistu |
|2| Jätä toinen kirjautumiskentistä tyhjäksi | Kirjautuminen ei onnistu | 
|3| Kirjaudu sisään omilla tunnuksilla | Onnistuu |
|4| Päivitä sivua useaan otteeseen | Lähettää silti vain yhden sähköpostin, jossa sama linkki |
|5| Avaa lähetetty sähköposti | Sisältää linkin |
|6| Klikkaa linkkiä | Linkki toimii |
|7| Mene takaisin arviointityökaluun | Tili on aktivoitu |

### Testin tulos (PASS/FAIL)
| ID | PASS/FAIL | 
|:-:|:-:|
| 1 | PASS |
| 2 | PASS |
| 3 | PASS |
| 4 | FAIL |
| 5 | PASS |
| 6 | PASS |
| 7 | PASS |