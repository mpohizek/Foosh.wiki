# Uvod
Svrha SDS-a je opisati riječima i dijagramima (dijagram objekata) kako je sustav dizajniran. SDS sadrži poglavlje o radu s podacima. Ova specifikacija softverskog dizajna namijenjena je razvojnom timu kako bi znali na koji način treba implementirati funkcionalnosti.
# Rad s podacima
Rad s podacima je prikazan pomoću UML dijagrama objekata (slika 7). 
<a href="https://imgur.com/1IHfG0X"><img src="https://i.imgur.com/1IHfG0X.png" title="source: imgur.com" /></a>
Slika 7: Shema dokumenata Firebase Realtime baze podataka

# Struktura klasa

<a href="https://imgur.com/lOXXhPe"><img src="https://i.imgur.com/lOXXhPe.png" title="source: imgur.com" /></a>
Slika 8: Dijagram klasa


# Fizički razmještaj komponenata u prostoru
Aplikacija Foosh koristi mobilnu platformu Firebase i koristi pet funkcija koje nudi Firebase, a to su:
- Authentication (koristi se za upravljanje korisničkim računima - registracija, prijava, zaboravljena lozinka)
- Database (koristi se za spremanje korisničkih podataka)
- Storage (koristi se za spremanje slika)
- Cloud Functions (pisanje funkcija unutar Firebase Backend projekta koje se automatski pokreću na određene događaje)
- Cloud Messaging (koristi se za slanje push notifikacija)
<a href="https://imgur.com/splHfB3"><img src="https://i.imgur.com/splHfB3.png" title="source: imgur.com" /></a>
Slika 8: UML dijagram razmještaja

# Arhitektura "debelog" klijenta
Sljedeća slika prikazuje arhitekturu aplikacije. S jedne strane su debeli klijenti, a s druge strane Firebase mobilna platforma. 

<a href="https://imgur.com/2vjMkSg"><img src="https://i.imgur.com/2vjMkSg.png" title="source: imgur.com" /></a>

Slika 9: 2-tier klijent / server arhitektura

# API dokumentacija
Za potrebe aplikacije izrađena su 2 API endpoint-a koja su opisana u [Postman Documenter Link](https://documenter.getpostman.com/view/4524705/RzteUYYf#996739d6-6164-4517-b9ad-617e5b82c4cc)

