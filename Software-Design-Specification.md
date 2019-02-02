# Uvod
Svrha SDS-a je opisati riječima i dijagramima kako je sustav dizajniran. SDS sadrži poglavlja o radu s podacima, strukturi i organizaciji klasa, fizičkom razmještaju komponenata u prostoru, arhitekturi i interakciji objekata tijekom vremena. Ova specifikacija softverskog dizajna namijenjena je razvojnom timu kako bi znali na koji način treba implementirati funkcionalnosti.
# Modularnost

<a href="https://imgur.com/KdUdsoL"><img src="https://i.imgur.com/KdUdsoL.png" title="source: imgur.com" /></a>
Slika 1: Prikaz modula aplikacije

# Rad s podacima

<a href="https://imgur.com/1IHfG0X"><img src="https://i.imgur.com/1IHfG0X.png" title="source: imgur.com" /></a>
Slika 2: Shema dokumenata Firebase Realtime baze podataka

# Struktura klasa
Sljedeća slika prikazuje dijagram klasa generiran pomoću plugina simpleUMLCE.

<a href="https://imgur.com/5RWKimO"><img src="https://i.imgur.com/5RWKimO.png" title="source: imgur.com" /></a>
Slika 3: Dijagram klasa

# Organizacija klasa
Sljedeća slika prikazuje dijagram paketa. Dijagram paketa služi grupiranju klasa. 

<a href="https://imgur.com/wbEqgPp"><img src="https://i.imgur.com/wbEqgPp.png" title="source: imgur.com" /></a>
Slika 4: Dijagram paketa.

# Fizički razmještaj komponenata u prostoru
Aplikacija Foosh koristi mobilnu platformu Firebase i koristi pet funkcija koje nudi Firebase, a to su:
- Authentication (koristi se za upravljanje korisničkim računima - registracija, prijava, zaboravljena lozinka)
- Database (koristi se za spremanje korisničkih podataka)
- Storage (koristi se za spremanje slika)
- Cloud Functions (pisanje funkcija unutar Firebase Backend projekta koje se automatski pokreću na određene događaje)
- Cloud Messaging (koristi se za slanje push notifikacija)
<a href="https://imgur.com/splHfB3"><img src="https://i.imgur.com/splHfB3.png" title="source: imgur.com" /></a>
Slika 5: UML dijagram razmještaja

# Arhitektura "debelog" klijenta
Sljedeća slika prikazuje arhitekturu aplikacije. S jedne strane su debeli klijenti, a s druge strane Firebase mobilna platforma. 

<a href="https://imgur.com/2vjMkSg"><img src="https://i.imgur.com/2vjMkSg.png" title="source: imgur.com" /></a>

Slika 6: 2-tier klijent / server arhitektura

# Interakcija objekata tijekom vremena

Interakcija app modula sa fragmentima:

<a href="https://imgur.com/NvIMyg4"><img src="https://i.imgur.com/NvIMyg4.png" title="source: imgur.com" /></a>

Slika 7: Dijagram slijeda

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost generiranja PINa.

<a href="https://imgur.com/8NA85c5"><img src="https://i.imgur.com/8NA85c5.png" title="source: imgur.com" /></a>

Slika 8: Dijagram slijeda - generiranje PINa

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost unos PINa.

<a href="https://imgur.com/ezr5imt"><img src="https://i.imgur.com/ezr5imt.png" title="source: imgur.com" /></a>

Slika 9: Dijagram slijeda - unos PINa

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost skeniranja QR koda.

<a href="https://imgur.com/7fIYgQH"><img src="https://i.imgur.com/7fIYgQH.png" title="source: imgur.com" /></a>

Slika 10: Dijagram slijeda - QR scanner

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost generiranja QR koda.

<a href="https://imgur.com/5rRxVif"><img src="https://i.imgur.com/5rRxVif.png" title="source: imgur.com" /></a>

Slika 11: Dijagram slijeda - QR generator