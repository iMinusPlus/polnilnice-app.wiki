# Projektne specifikacije
## Opredelitev namena projekta
Namen študijskega projekta je razviti aplikacijo za administracijo podatkovne baze za potrebe prikazovanja električnih polnilnic s sledečimi funckionalnostmi. 

- prikaz vseh uporabnikov
- prikaz vseh polnilnic
- dodajanje uporabnikov
- dodajanje naslovov
- dodajanje polnilnic s pomočjo spletne storitve OpenChargeMap
- generiranje naključnih polnilnic

## Opis rešitve
### Prikaz uporabnikov
Ob izbiri gumba "Users" na stranskem meniju se nam prikažejo vsi uporabniki, ki jih imamo shranjene v podatkovni bazi.

### Prikaz polnilnic
Ob izbiri gumba "Charging stations" na stranskem meniju se nam prikažejo vse električne polnilnice, ki jih imamo shranjene v podatkovni bazi.

### Dodajanje uporabnikov
Ob izbiri gumba "+ Add user" na stranskem meniju se nam prikaže možnost dodajanja uporabnika v bazo. Potrebno je dodati uporabniško ime, geslo in e-pošto.

### Dodajanje naslovov
Ob izbiri gumba "+ Add charging station" na stranskem meniju se nam prikaže možnost dodajanja naslovov polnilnic v bazo. Potrebno je dodati državo, mesto, poštno številko, naslov, ID polnilnice in koordinate

### Dodajanje polnilnic s pomočjo spletne storitve OpenChargeMap
Ob izbiri "Scraper" na stranskem meniju se nam ponudi možnost pridobivanja in vnašanja električnih polnilnic iz spletne storitve OpenChargeMap v našo bazo.

### Generiranje naključnih polnilnic
Ob izbiri "Generator" na stranskem meniju se nam ponudi možnost generiranja naključnih naslovov in uporabnikov. S pomočjo drsnika nadzorujemo koliko le teh bo dodanih.

## Funkcionalne zahteve
Ključne funkcionalnosti projekta vključujejo:
- Prikaz uporabnikov in električnih polnilnic: Njihove osnovne komponente kot je na primer ime uporabnika in naslov polnilnice.
- Uporabniški vmesnik: Intuitiven in uporabniku prijazen vmesnik, ki omogoča enostavno uporabo.

## Sistemske zahteve
- Platforma: namizna aplikacija.
- POvezljivost: Internetna povezava za povezavo z zalednim delom, ki upravlja s podatkovno bazo