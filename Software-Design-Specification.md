# Uvod
Svrha SDS-a je opisati riječima i dijagramima kako je sustav dizajniran. SDS sadrži poglavlja o radu s podacima, strukturi i organizaciji klasa, fizičkom razmještaju komponenata u prostoru, arhitekturi i interakciji objekata tijekom vremena. Ova specifikacija softverskog dizajna namijenjena je razvojnom timu kako bi znali na koji način treba implementirati funkcionalnosti.
# Rad s podacima
Rad s podacima je prikazan pomoću UML dijagrama objekata (slika 1). 
<a href="https://imgur.com/1IHfG0X"><img src="https://i.imgur.com/1IHfG0X.png" title="source: imgur.com" /></a>
Slika 1: Shema dokumenata Firebase Realtime baze podataka

# Struktura klasa
Sljedeća slika prikazuje dijagram klasa generiran pomoću plugina simpleUMLCE.

<a href="https://imgur.com/lOXXhPe"><img src="https://i.imgur.com/lOXXhPe.png" title="source: imgur.com" /></a>
Slika 2: Dijagram klasa

# Organizacija klasa
Sljedeća slika prikazuje dijagram paketa. Dijagram paketa služi grupiranju klasa. 

<a href="https://imgur.com/rEavYHQ"><img src="https://i.imgur.com/rEavYHQ.png" title="source: imgur.com" /></a>
Slika 3: Dijagram paketa.

# Fizički razmještaj komponenata u prostoru
Aplikacija Foosh koristi mobilnu platformu Firebase i koristi pet funkcija koje nudi Firebase, a to su:
- Authentication (koristi se za upravljanje korisničkim računima - registracija, prijava, zaboravljena lozinka)
- Database (koristi se za spremanje korisničkih podataka)
- Storage (koristi se za spremanje slika)
- Cloud Functions (pisanje funkcija unutar Firebase Backend projekta koje se automatski pokreću na određene događaje)
- Cloud Messaging (koristi se za slanje push notifikacija)
<a href="https://imgur.com/splHfB3"><img src="https://i.imgur.com/splHfB3.png" title="source: imgur.com" /></a>
Slika 4: UML dijagram razmještaja

# Arhitektura "debelog" klijenta
Sljedeća slika prikazuje arhitekturu aplikacije. S jedne strane su debeli klijenti, a s druge strane Firebase mobilna platforma. 

<a href="https://imgur.com/2vjMkSg"><img src="https://i.imgur.com/2vjMkSg.png" title="source: imgur.com" /></a>

Slika 5: 2-tier klijent / server arhitektura

# Interakcija objekata tijekom vremena

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost skeniranja QR koda.

<a href="https://imgur.com/7fIYgQH"><img src="https://i.imgur.com/7fIYgQH.png" title="source: imgur.com" /></a>
Slika 6: Dijagram slijeda

Sljedeća slika prikazuje dijagram slijeda za funkcionalnost generiranja QR koda.

<a href="https://imgur.com/fbru50i"><img src="https://i.imgur.com/fbru50i.png" title="source: imgur.com" /></a>
Slika 7: Dijagram slijeda