# Korisnička dokumentacija

## MobiFinance aplikacija

### Sadržaj

* [1. Uvod](#1-uvod)
  * [1.1 Korisnički podaci](#11-korisnički-podaci)
  * [1.2 Prijava](#12-prijava)
  * [1.3 Početni prikaz](#13-početni-prikaz)
* [2. Funkcionalnosti aplikacije](#2-funkcionalnosti-aplikacije)
  * [2.1 Izračun otplatne tablice kredita](#21-izračun-otplatne-tablice-kredita)
  * [2.2 Ispis otplatne tablice](#22-ispis-otplatne-tablice)
  * [2.3 Kreiranje uplatnice za otplatu kredita](#23-kreiranje-uplatnice-za-otplatu-kredita)
  * [2.4 Ispis generirane uplatnice](#24-ispis-generirane-uplatnice)
  * [2.5 Pregled klijenata](#25-pregled-klijenata)
    * [2.5.1 Ažuriranje klijenta](#251-ažuriraj-klijenta)
    * [2.5.2 Pregled usluga](#252-pregled-usluga)
  * [2.6 Otvaranje usluga](#26-otvaranje-usluga)
    * [2.6.1 Otvaranje usluge račun](#261-otvaranje-usluge-račun)
    * [2.6.2 Otvaranje usluge štednja](#262-otvaranje-usluge-štednja)
    * [2.6.3 Otvaranje zahtjeva za kredit](#263-otvaranje-zahtjeva-za-kredit)
  * [2.7 Tečajna lista](#27-tečajna-lista)
  * [2.8 Odobravanje zahtjeva za kreditom](#28-odobravanje-zahtjeva-za-kreditom)
  * [2.9 Kreiranje novog klijenta](#29-kreiranje-novog-klijenta)
  * [2.10 Administratorski panel](#210-administratorski-panel)


### 1. Uvod

Projekt je započet u sklopu kolegija Programsko inženjerstvo. Cilj aplikacije je olakšanje zaposlenicima rad u banci

#### 1.1 Korisnički podaci


**Korisničko ime : petarp**

**Lozinka: petarp**

--------------------------------------------
#### 1.2 Prijava

Prilikom pokretanja aplikacije pokreće se početna forma koja zahtijeva unos korisničkog imena i lozinke. Ukoliko se upiše pogrešno korisničko ime ili lozinka, pojavi se poruka o grešci.

![Prijava](https://github.com/foivz/r18061/blob/master/loginform.png)

#### 1.3 Početni prikaz

Ukoliko je unos dobar, otvara se izbornik forma dok se prethodna forma za prijavu zatvara. Pritiskom na gumb odjava vraćamo se na početnu formu "prijava". Osim gumba za odjavu na formi "izbornik" imamo ostale gumbe preko kojih pristupamo funkcionalnostima aplikacije.

![Početni zaslon](https://github.com/foivz/r18061/blob/master/Slike/IzbornikPo%C4%8Detna.png)

## 2. Funkcionalnosti aplikacije

#### 2.1 Izračun otplatne tablice kredita

Pritiskom zaposlenika na gumb koji sadržava opciju "Otplatna Tablica" otvara se forma koja u padajućem izborniku sadrži nazive svih kredita, te nakon odabira kredita se u datagridViewu prikazuje izračunata otplatna tablica. Pritiskom na gumb "Printanje" tablicu je moguće ispisati/prebaciti u drugi format, ali o tome ćemo više u nastavku,a odabirom na dugme u gornjem lijevom kutu se vraćamo na glavnu formu.

![Otplatna](https://github.com/foivz/r18061/blob/master/Slike/OtplatnaTablicaFormaPrikaz.png)

#### 2.2 Ispis otplatne tablice

Kao što smo već u prethodnom poglavlju napomenuli pritiskom na gumb(kontrolu) "Printanje" dobivamo sljedeći zaslon: 

![Ispis](https://github.com/foivz/r18061/blob/master/Slike/PrintanjeSlika.png), te ako se odlučimo za opciju "Microsoft to PDF", što znači da smo se odlučili za ispis u .pdf format zapisa, pojavljuje nam se mogućnost odabira lokacije spremanja i davanjem imena zapisu.

![Odabir](https://github.com/foivz/r18061/blob/master/Slike/OdabirSLika1.png)

---------------------------------------------------------------------------------------------------

#### 2.3 Kreiranje uplatnice za otplatu kredita

Odabirom gumba/kontrole "Uplatnica" na glavnome izborniku, otvara nam se forma sa prikazom popisa svih klijenata i kredita odabranog klijenta. Zaposlenik promjenom odabira klijenta dobiva popis njegovih aktivnih kredita, što je vidljivo na sljedećoj slici:

![KreiditiKorisnika](https://github.com/foivz/r18061/blob/master/Slike/KreditiKorisnikaSlika.png)

Pritiskom na gumb/kontrolu sa desne strane dobivamo u novoj formi kreiranu uplatnicu sa ispunjenim podacima odabranog korisnika i kredita što je vidljivo na idućoj slici:

![Uplatnica](https://github.com/foivz/r18061/blob/master/Slike/UplatnicaSlika.png)

#### 2.4 Ispis generirane uplatnice

Odabirom gumba/komande "Izvoz" dobivamo na ekran "printviewDialog" u kojem imamo prikaz uplatnice. Pritiskom na sličicu pisača (printera) otvara nam se opcija za lokaciju spremanja i dodjelu naziva zapisa. Situacije su prikazane na sljedećim slikama:

![Uplatnica](https://github.com/foivz/r18061/blob/master/Slike/IspisUplatniceSlika123.png)

Te zatim kao što smo već i spomenuli odaberemo lokaciju i naziv fajla:

![Dialog](https://github.com/foivz/r18061/blob/master/Slike/PrintanjeUplatniceSlika.png)

#### 2.5. Pregled klijenata

Pritiskom gumba "Pregled klijenata" otvara se forma za pregled klijenata.
Forma se sastoji od:
* tablice - u kojoj se nalazi popis svih klijenata banke
* filtera - koji može filtrirati po tipu, imenu, prezimenu i kompaniji.
* gumba za otvaranje forme za pregled postojećih usluga
* gumba za otvaranje forme za otvaranje novih usluga

![Pregled klijenata](https://github.com/foivz/r18061/blob/master/pregledKlijenata.png)

Odabirom tipa klijenta u padajućem izborniku, upisivanjem imena ili prezimena klijenta i pritiskom na gumb "Primijeni" možemo filtrirati klijente po unesenim parametrima.

Odabirom klijenta iz tablice i pritiskom na gumb za pregled postojećih usluga možemo pregledati usluge odabranog klijenta.
Odabirom klijenta iz tablice i pritiskom na gumb za otvaranje novih usluga možemo otvoriti nove usluge za odabranog klijenta.

#### 2.5.1 Ažuriraj klijenta

Odabirom klijenta na formi za pregled klijenata i pritiskom na gumb "Ažuriraj klijenta" otvara se forma za kreiranje klijenta. U formi za kreiranje klijenata automatski se popunjavaju polja podacima odabranog klijenta. Zaposlenik može promijeniti podatke po potrebi i pritiskom na gumb "Ažuriraj" spremiti podatke. 

![Azuriraj klijenta](https://github.com/foivz/r18061/blob/master/Slike/AzurirajKlijenta.png)

#### 2.5.2 Pregled usluga

Nakon odabira klijenta na formi pregled klijenta i pritiskom na "Pregled postojećih usluga", otvara se forma gdje su prikazane sve ugovorene usluge za odabranog klijenta. Na desnoj strani se nalazi filter kojim odabiremo koju vrstu usluge želimo vidjeti, te se automatski osvježi prozor s tablicom lijevo sa svim ugovorenim uslugama tog tipa.
![Pregled usluga](https://github.com/foivz/r18061/blob/master/pregledracuna.png)

#### 2.6. Otvaranje usluga

Odabirom klijenta na formi za pregled klijenata i pritiskom gumba "Otvaranje novih usluga" otvara se forma za otvaranje novih usluga. S desne strane imamo padajući izbornih pomoću kojeg možemo mijenjati prikaz tipa usluge na formi. Odabirom jednog od tipa usluge iz padajućeg izbornika, prikazuje nam se tablica sa svim uslugama tog tipa. Odabirom usluge iz tablice i pritiskom na gumb "Otvaranje računa/štednje/kredita" otvara nam se forma za otvaranje jedne od tih usluga.

#### 2.6.1 Otvaranje usluge račun

Odabirom tipa računa na formi za otvaranje usluga i pritiskom gumba "Otvori račun" prikazuje se forma za otvaranje računa klijenta. Prilikom učitavanja forme, ispisuju se detalji klijenta i tip računa koji je odabran. Na zaposleniku je da upiše IBAN i broj kartice po uzorku na tekst koji je inicijalno upisan u polje za unos. Pritiskom gumba kreiran račun pokreće se proces otvaranja računa. U slučaju da se upišu neispravni podaci, prikazat će se poruka upozorenja u skočnom prozoru.

Slučajevi upozorenja s pripadajućim porukama:
* Pogrešan IBAN format - "Pogrešan IBAN format"
* Pogrešan format broja kartice - "Pogrešan format broja kartice"
* Postoji korisnik s upisanim IBANom - "IBAN već postoji u bazi"
* Postoji korisnik s upisanim brojem kartice - "Broj kartice već postoji u bazi"

U slučaju ispravnih podataka, na zaslonu će se pojaviti skočna poruka sa potvrdom otvaranja računa.

![Otvaranje usluge račun](https://github.com/foivz/r18061/blob/master/Slike/OtvaranjeUslugeRacun.png)

#### 2.6.2 Otvaranje usluge štednja

Odabirom tipa štednje na formi za otvaranje štednje i pritiskom gumba "Otvori štednju" prikazuje se forma za otvaranje štednje klijenta. Prilikom učitavanja forme, ispisuju se detalji klijenta i tip štednog računa koji je odabran. Na zaposleniku je da upiše glavnicu koju klijent uplaćuje na štedni račun, datum početka štednje i unese želi li klijent postaviti trajni nalog ili ne. Ograničenja su da glavnica ne smije biti manja od nule i datum ne smije biti manji od današnjeg datuma. U slučaju neispravnog unosa podataka prikazat će se skočni prozor sa porukom upozorenja.

U slučaju da se odabirni prozor označi na trajni nalog, prikazuje se tablica s popisom korisnikovih računa. U tablici s popisom korisnikovih računa odabiremo koji će se korisnikov račun teretiti trajnim nalogom i koliko će ta svota iznositi. 

Pritiskom na gumb "Otvori štednju" pokreće se proces za otvaranje štednje. U slučaju da je označen trajni nalog, a račun u tablici računa nije, prikazat će se skočni prozor sa pripadajućom porukom upozorenja.

![Otvaranje štednje](https://github.com/foivz/r18061/blob/master/Slike/OtvoriUsluguStednja.png)

#### 2.6.3 Otvaranje zahtjeva za kredit

Odabirom tipa kredita na formi za otvaranje kredita i pritiskom gumba "Otvori kredit" prikazuje se forma za otvaranje zahtjeva za kredit. Prilikom učitavanja forme, ispisuju se detalji klijenta i tip kredita koji je odabran. Na zaposleniku je da upiše željenu glavnicu u iznosu koji klijent želi podići, datum početka kredita, trajanje kredita(u godinama) i unese želi li klijent postaviti trajni nalog ili ne. U slučaju neispravnog unosa podataka, prikazat će se skočni prozor s porukom upozorenja.

U slučaju da se odabirni prozor označi na trajni nalog, prikazuje se tablica s popisom korisnikovih računa. U tablici s popisom korisnikovih računa odabiremo koji će se korisnikov račun teretiti trajnim nalogom. 

![Zahtjev za kreditom](https://github.com/foivz/r18061/blob/master/Slike/KreditniZahtjev.png)

#### 2.7. Tečajna lista

Odabirom gumba "Tečajna lista" na formi Izbornik, otvara se format za pregled valutnih tečajeva. Otvaranjem forme, u tablicu za pregled tečajeva učitavaju se podaci za sljedeće valute:

![Tečajna lista](https://github.com/foivz/r18061/blob/master/Slike/mjenjacnica.png)

* Australski dolar (AUD)
* Kanadski dolar (CAD)
* Češka kruna (CZK)
* Danska kruna (DKK)
* Mađarska forinta (HUF)
* Japanski jen (JPY)
* Norveška kruna (NOK)
* Švedska kruna (SEK)
* Švicarski franak (CHF)
* Britanska funta (GBP)
* Američki dolar (USD)
* Bosna i Hercegovina - konvertibilna marka (BAM)
* Europska unija - euro (EUR)
* Poljski zloti (PLN)

Tečajeve možemo filtrirati po datumu (od-do) i valuti.

#### 2.8. Odobravanje zahtjeva za kreditom

Zahtjevi za kreditom su mogučnost koja je dostupna samo višem zaposleniku.
Pritiskom gumba "Kreditni zahtjev" u izborniku, otvara se forma za pregled i odobravanje kreditnih zahtjeva. U tablici su prikazani svi postojeći kreditni zahtjevi. 

Odabirom reda u tablici, sa desne strane se prikazuju podaci o tipu kredita i klijentu. Također, odabirom reda u tablici, automatski se pokreće izračun kreditnog rizika u slučaju da je odabran privatni klijent. Vjerojatnost procjene kredita prikazat će se grafičkim indikatorom. 

Korisnik pritiskom na gumb "Odobri kreditni zahtjev" ili "Odbij kreditni zahtjev" može odobriti ili odbiti postojeći kreditni zahtjev. 

![Kreditni zahtjev](https://github.com/foivz/r18061/blob/master/Slike/KreditniZahtjev.png)
#### 2.9. Kreiranje novog klijenta

Odabirom gumba "Kreiraj klijenta" na izborniku, otvara se forma za kreiranje novih klijenata. Zaposleniku se nude polja za unos s obzirom na izbor tipa klijenta. U slučaju da je izabaran privatni klijent, nude se polja za unos osnovnih informacija o klijentu. Ako odaberemo da je klijent zaposlen, otvaraju nam se dodatna polja za unos prihoda, riskantnog zanimanja i ugovora na neodređeno. Pritiskom na gumb "Kreiraj klijenta", podaci se validiraju i ako je klijent kreiran, prikazat će se skočni prozor sa potvrdom. U slučaju da podaci nisu propisno upisani, otvorit će se skočni prozor s greškom i objašnjenjem.

![Stvori klijenta](https://github.com/foivz/r18061/blob/master/Slike/StvoriKlijenta.png)

### 2.10 Administratorski panel

Ukoliko je trenutno ulogiran korisnik tipa administrator, može pristupiti administratorskom panelu. On služi za uređivanje i dodavanje zaposlenika. Na lijevoj strani nalazi se pregled svih zaposlenika, uključujući njihove informacije, te stanje aktivnosti. Aktivnost označava da li se zaposlenik može ulogirati sa svojom šifrom, primjerice ukoliko je suspendiran ili otpušten, ulaz u aplikaciju mu je onemogućen. Sa desne strane se nalaze polja koja se automatski postavljaju na vrijednosti trenutno pritisnutog zaposlenika, za brže uređivanje. Nakon promjena, pritiskom na gumb prihvati pohraniti će se promjene na zaposleniku. Administrator može odlučiti i unjeti novog zaposlenika, u kojem slučaju je obavezan unos jednistvenog OIB-a i nove šifre.
Pri završetku rada, pritiskom na crveni gumb u gornjem desnom uglu izlazi iz panela.
![Admin panel](https://github.com/foivz/r18061/blob/master/adminpanel.png)