**Trello**
- [Project Management Board](https://trello.com/b/7DcF76J1/project-management-board)
- [Sprint 1 Board](https://trello.com/b/6VTe2MSg/sprint-1)
- [Sprint 2 Board](https://trello.com/b/xxJBwTe1/sprint-2)
- [Sprint 3 Board](https://trello.com/b/H709EOXt/sprint-3)
- [Sprint 4 Board](https://trello.com/b/6AcQo19T/sprint-4)
- [Sprint 5 Board](https://trello.com/b/TOlLUDxX/sprint-5)

**Prototip**
- [MarvelApp](https://marvelapp.com/51cj4f6)

**GitHub**
- [GitHub/Foosh](https://github.com/mpohizek/Foosh)
__________________________________________________________________________________________________________________________
SOFTWARE REQUIREMENTS SPECIFICATION
# Uvod
Svrha specifikacije korisničkih zahtjeva je opisati riječima i Use Case dijagramom koji su zahtjevi korisnika prema sustavu. SRS ne objašnjava u potpunosti kako aplikacija radi te kako bi ju trebalo koristiti. Ova specifikacija korisničkih zahtjeva namijenjena je razvojnom timu kako bi znali koje sve funkcionalnosti treba implementirati.

Mobilna aplikacija Foosh omogućava povezivanje naručitelja manjih poslova (poljoprivredni radovi, odlazak u trgovinu...) s izvršiteljem.

Ovaj dokument napravljen je prema IEEE Std 830-1998. U nastavku je opisana aplikacija, interakcija korisnika i aplikacije.
# Opis aplikacije
Mobilna aplikacija Foosh pomaže naručiteljima u traženju izvršitelja za njihove poslove. Također pomaže osobama koje imaju odgovarajuća znanja i alate (izvršiteljima) da nude svoje usluge i da si traže poslove. Komunikacija između naručitelja i izvršitelja je intuitivna i jasna stoga je proces sklapanja poslova brži. Aplikacija je povezana s Facebook-om i Google računom. 
## Funkcionalnosti aplikacije
- Upravljanje korisničkim računima
- Upravljanje oglasima
- Glavni feed (prikaz, pretraživanje, sortiranje i filtriranje oglasa)
- Upravljanje procesom prijave na oglas, dogovaranja posla i završavanja posla
- Prikaz notifikacija 
## Korisnici aplikacije
Unutar aplikacije implementirane su dvije uloge: naručitelj i izvršitelj. Korisnik istovremeno može imati dvije uloge. 
## Operacijski sustav
Aplikacija je razvijena za Android operacijski sustav minimalne verzije 6.0 (Marshmallow). 
## Dostupnost
Aplikacija je dostupna za korištenje nakon instaliranja i prijave. Aplikaciju je moguće instalirati na sve Android mobilne uređaje minimalne verzije 6.0 (Marshmallow).
## Ograničenja
Aplikacija je programirana za rad isključivo na Android operacijskom sustavu. Aplikacija se ne može koristiti bez pristupa internetu.
## Prenosivost
Aplikacija je prenosiva na sve Android uređaje s minimalnom verzijom 6.0 (Marshmallow).
# Opis interakcije korisnika i aplikacije, aplikacije i Firebase-a, administratora i Firebase-a
<a href="https://imgur.com/6NIHdqa"><img src="https://i.imgur.com/6NIHdqa.png" title="source: imgur.com" /></a>
Slika 1: Dijagram slučaja korištenja skraćene detaljnosti
## Interakcija korisnika i aplikacije
U ovom poglavlju detaljnije su prikazani slučajevi korištenja iz sustava Foosh prikazani na slici 1. Na detaljnijim dijagramima nema prikaza interakcije aplikacije i Firebase-a i administratora i Firebase-a jer se to podrazumijeva budući da je prikazano na slici 1.
<a href="https://imgur.com/YkcVGDd"><img src="https://i.imgur.com/YkcVGDd.png" title="source: imgur.com" /></a>
Slika 2: Detaljni dijagram slučaja korištenja za upravljanje korisničkim računima

<a href="https://imgur.com/aQ8UCiG"><img src="https://i.imgur.com/aQ8UCiG.png" title="source: imgur.com" /></a>
Slika 3: Detaljni dijagram slučaja korištenja za upravljanje oglasima

<a href="https://imgur.com/ywLD2yG"><img src="https://i.imgur.com/ywLD2yG.png" title="source: imgur.com" /></a>
Slika 4: Detaljni dijagram slučaja korištenja za prikaz glavnog feed-a

<a href="https://imgur.com/4cVNAfY"><img src="https://i.imgur.com/4cVNAfY.png" title="source: imgur.com" /></a>
Slika 5: Detaljni dijagram slučaja korištenja za obavljanje poslova sa stajališta izvršitelja

<a href="https://imgur.com/cedNsOi"><img src="https://i.imgur.com/cedNsOi.png" title="source: imgur.com" /></a>
Slika 6: Detaljni dijagram slučaja korištenja za obavljanje poslova sa stajališta naručitelja

# Nefunkcionalni zahtjevi
- za implementaciju je korišten IDE Android Studio i programski jezik Java
- aplikacija mora raditi na Android uređajima s minimalnom verzijom 6.0 (Marshmallow)
- koristi se mobilna platforma Firebase
- aplikacija se razvija prema Scrum metodici razvoja programskih proizvoda uz pomoć alata Trello
- poštivanje standarda IEEE Std 830-1998
- u dokumentaciji se koriste UML dijagrami
__________________________________________________________________________________________________________________________
SOFTWARE DESIGN SPECIFICATION
# Uvod
Svrha SDS-a je opisati riječima i dijagramima (dijagram objekata) kako je sustav dizajniran. SDS sadrži poglavlje o radu s podacima. Ova specifikacija softverskog dizajna namijenjena je razvojnom timu kako bi znali na koji način treba implementirati funkcionalnosti.
# Rad s podacima
Rad s podacima je prikazan pomoću UML dijagrama objekata (slika 7). 
<a href="https://imgur.com/ooikcwt"><img src="https://i.imgur.com/ooikcwt.png" title="source: imgur.com" /></a>
Slika 7: Shema dokumenata Firebase Realtime baze podataka
# Fizički razmještaj komponenata u prostoru
Aplikacija Foosh koristi mobilnu platformu Firebase i koristi četiri funkcije koje nudi Firebase, a to su:
- Authentication (koristi se za upravljanje korisničkim računima - registracija, prijava, zaboravljena lozinka)
- Database (koristi se za spremanje korisničkih podataka)
- Storage (koristi se za spremanje slika)
- Cloud Functions (pisanje funkcija unutar Firebase Backend projekta koje se automatski pokreću na određene događaje)
<a href="https://imgur.com/dTJRPff"><img src="https://i.imgur.com/dTJRPff.png" title="source: imgur.com" /></a>
Slika 8: UML dijagram razmještaja

# API dokumentacija
Za potrebe aplikacije izrađena su 2 API endpoint-a koja su opisana u [Postman Documenter Link](https://documenter.getpostman.com/view/4524705/RzteUYYf#996739d6-6164-4517-b9ad-617e5b82c4cc)
