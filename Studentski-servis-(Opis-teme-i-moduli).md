
# Opis teme

Studentski servis je web aplikacija koja omogućava studentima pronalazak praksi i poslova. Poslodavcima je omogućeno dodavanje oglasa. Nakon prijave na stranicu i popunjavanja osnovih podataka, studentu je omogućen pregled oglasa za poslove koristeći kategorije ili pretragu. U slučaju da se student prijavi na neki od poslova, poslodavacu stiže obavijest o prijavi, te može pogledati profil studenta. 

# Moduli

### 1. Prijava

_1.1. Kreiranje korisničkog računa i unos podataka o studentu/poslodavcu._

Prilikom kreiranja novog korisničkog računa potrebno je odabrati da li je u pitanju student ili poslodavac. Ukoliko korisnički račun kreira student, unose se sljedeći podaci:
* ime i prezime
* korisničko ime (duga minimalno 5, a maksimalno 15 znakova)
* šifra (minimalno 5 znakova, MD5 heširanje)
* lokacija
* podaci o obrazovanju
* CV
* kontakt podaci
* tajno pitanje i odgovor (u slučaju da korisnik zaboravi šifru).

Ukoliko je u pitanju poslodavac, unose se sljedeći podaci:
* naziv kompanije
* korisničko ime (duga minimalno 5, a maksimalno 15 znakova)
* šifra (minimalno 5 znakova, MD5 heširanje)
* lokacija
* opis kompanije
* kontakt podaci.

_1.2. Mogućnost logiranja na web stranicu_

_1.3. Opcija "zaboravljena šifra"_

Moguće je da korisnik zaboravi svoju šifru. U tom slučaju je potrebno unijeti e-mail, te mu se prikazuje tajno pitanje, i ukoliko je uneseni odgovor tačan, šalje se e-mail s linkom za izmjenu šifre.

### 2. Pregled i pretraga poslova po kategorijama
_2.1. Pregled aktivnih oglasa_

Na početnoj stranici se prikazuje lista svih aktivnih oglasa. Aktivnim oglasima smatramo oglase čije je vrijeme trajanja važeće. Također ova lista je dostupna svim korisnicima. 

_2.2. Mogućnost filtriranja oglasa_

Korisniku će biti omogućena tri načina filtriranja oglasa. Načini filtiranja su sljedeći:
* Filtriranje pomoću liste kategorija - navigacijska traka će sadržavati predefinisane kategorije. Klikom na određenu kategoriju korisniku će biti prikazani samo oglasi koji pripadaju datoj kategoriji. 
* Filtriranje pomoću ključne riječi - korisniku će biti omogućeno unošenje ključne riječi pri čemu će biti prikazani oglasi koji u opisu sadrže datu riječ ili riječi.
* Kombinovanje filtriranja pomoću liste kategorija i unosa ključne riječi

_2.3. Pregled oglasa_

Svaki korisnik će moći da pogleda željeni oglas. Svaki oglas se sastoji od sljedećih podataka:
* Kategorija kojoj oglas pripada. Ovaj podatak je neka od unaprijed predefinisanih kategorija
* Poslodavac koji je postavio oglas
* Opis samog oglasa. Minimalni broj karaktera je 100.
* Lokacija oglasa
* Datum objave oglasa. 
* Datum do kada traje oglas. Datum trajanja mora biti različit od datuma objave i datum trajanja mora biti veći od datuma objave oglasa

_2.4. Prijava na oglas_

Nakon sto korisnik pregleda oglas, omogućeno mu je da se na isti prijavi. Prijava oglasa je omogućena samo za korisnike tipa studenta, te ukoliko je tip korisnika različit od zadanog tipa isti se redirekta na modul za prijavu korisnika.

### 3. Unos, ažuriranje i pregled oglasa
* poslodavci koji su prijavljeni na stranicu imaju mogućnost kreiranja novih oglasa te ažuriranja postojećih
* kreirane oglase mogu vidjeti svi korisnici  

_3.1. Unos oglasa_

Prilkom kreiranja oglasa potrebno je unijeti sljedeće podatke:
* kategoriju kojoj će pripadati
* opis oglasa
* lokaciju
* trajanje oglasa

_3.2. Ažuriranje oglasa_

* oglas može biti ažuriran samo od strane korsinika koji ga je i objavio
* ovom opcijom će biti omogućena izmjena svih unesenih podataka 

_3.3. Pregled oglasa_

### 4. Pregled prijava na oglas

Poslodavci su u mogućnosti pregledati pristigle prijave na oglase i to:

_4.1. Sve pristigle prijave_

Sve pristigle prijave su sortirane po datumu kreiranja prijave. Prijave su prikazane u gridu. Moguce je otvoriti svaku od pojedinacnih prijava te pregledati detalje. 

_4.2. Aktivne prijave na pojedinacne oglase_

Poslodavas ima mogucnost i da prikaze prijave na aktivne oglase odabirom nekog od oglasa u comboboxu.
 Prijave su prikazane od najnovije do najstarije. 

Prikaz prijave uključuje:
* ime i prezime studenta koji se prijavio, s mogućnošću prikaza podataka o tom studentu
* napomenu koju je napisao student
* oglas na koji je izvrsena prijava
* opciju "Obradi prijavu" kojom se prijava oznacava kao obradjena

### 5. Pregled profila korisnika
_5.1. Pregled profila studenata_
* poslodavcima je omogućen pregled profila studenata koji su se prijavili na oglas

_5.2. Pregled profila poslodavaca_
* studenti su u mogućnosti pregledati profil poslodavca za kog su zainteresirani