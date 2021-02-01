# MobiFinance aplikacija
Tim r18061.

Goran Sinovčić 43988/15-R

Ivan Sršen 44151/15-R

### Sadržaj

* [1. Uvod](#1-uvod)
  * [1.1 Svrha](#11-zahtjevi-aplikacije)
  * [1.2 Opseg Autor: Ivan Sršen](#12-opseg-autor-ivan-sršen)
  * [1.3 Definicija Autor: Ivan Sršen, Goran Sinovčić](#13-definicija-autor-ivan-sršen-goran-sinovčić)
  * [1.4 Alati Autor: Ivan Sršen](#14-alati-autor-ivan-sršen)
  * [1.5 Reference Autor: Ivan Sršen](#15-reference-autor-ivan-sršen)
  * [1.6 Opis aplikacije Autor: Ivan Sršen](#161-perspektiva-proizvoda)
     * [1.6.1 Perspektiva proizvoda](#171-perspektiva-proizvoda---autor-kre%C5%A1imir-zelenika)
     * [1.6.2 Funkcionalnosti Aplikacije](#162-funkcije-proizvoda)
  * [1.7 Specifični zahtjevi Autor: Ivan Sršen](#17-specifični-zahtjevi-autor-ivan-sršen)
     * [1.7.1 Zaposlenik](#171-zaposlenik)
     * [1.7.2 Administrator](#172-administrator)
  * [1.8 Nefunkcionalni zahtjevi Autor: Goran Sinovčić](#18-nefunkcionalni-zahtjevi-autor-goran-sinovčić)
     * [1.8.1 Korisničko sučelje](#181-korisničko-sučelje)
     * [1.8.2 Upotrebljivost](#182-upotrebljivost)
  * [1.9 Zahtjevi aplikacije Autor: Goran Sinovčić](#19-zahtjevi-aplikacije-autor-goran-sinovčić)
* [2. Opis Dizajna Sustava](#2-opis-dizajna-sustava)
  * [2.1 Arhitektura aplikacije Autor:Goran Sinovčić](#21-arhitektura-aplikacije-autorgoran-sinovčić)
  * [2.2 Dijagram slučajeva korištenja: Ivan Sršen, Goran Sinovčić](#22-dijagram-slučajeva-korištenja-ivan-sršen-goran-sinovčić)
  * [2.3 Dijagram aktivnosti](#23-dijagram-aktivnosti-autor-hrvoje-Šoštarić)
     * [2.3.1 Sustav za otvaranje zahtjeva, otvaranja računa i usluga Autor:Ivan Sršen](#231-sustav-za-otvaranje-zahtjeva-otvaranja-računa-i-usluga--autor-ivan-sršen)
     * [2.3.2 Sustav za izradu otplatne tablice kredita](#232-sustav-za-izradu-otplatne-tablice-kredita)
     * [2.3.3 Sustav za izradu uplatnice rate kredita](#233-sustav-za-izradu-uplatnice-rate-kredita)
     * [2.3.4 Sustav za ulaz u aplikaciju Autor: Goran Sinovčić](#234-sustav-za-ulaz-u-aplikaciju-autor-goran-sinovčić)
  * [2.6 ERA model Autor: Ivan Sršen, Goran Sinovčić](26-era-model-autor-ivan-sršen-goran-sinovčić)
* [3. Ostali Artefakti](#3-ostali-artefakti---autorhrvoje-Šoštarić)
  * [3.1 Sposobnost Dorade](#31-sposobnost-dorade)
  * [3.2 Sigurnost](#33-sigurnost)
  * [3.3 Prenosivost](#33-prenosivost)

## 1. Uvod 
Tehnička dokumentacija se sastoji od sljedećih komponenata:
Specifikacija zahtjeva

-Dijagram slučajeva korištenja (Use Case)

-Dijagram aktivnosti (Activity)

-Dijagram slijeda (Sequence)

-Dijagram klasa (Class)

-ERA model baze podataka


### 1.1 Svrha 

Svrha ovog dokumenta je dati detaljan opis zahtjeva za MobiFinance aplikaciju. Prikazati ćemo svrhu i prikazati kako bi sustav trebao funkcionirati. Objasniti ćemo neka ograničenja, korisničko sučelje i interakciju s bazom podataka.

### 1.2 Opseg Autor: Ivan Sršen
-	Aplikacija MobiFinance namijenjena je jednoj bankarskoj instituciji. To je programsko rješenje koje bi pomoglo zaposlenicima bankarske institucije u pregledu i kreiranju računa i usluga klijenata, ali i kao pomoć u odobravanju kredita za poslovne i privatne korisnike. Prije početka korištenja aplikacije korisnik bi se morao prijaviti. Nakon uspješne prijave korisnik bi na raspolaganju imao opcije kao što su:

*	Sustav za odobravanje usluga – koji bi prvenstveno prikazivao zahtjeve za kreditima i koji bi napravio procjenu 
        kredita za privatne korisnike
* Sustav za otvaranje usluga - korisnik bi trebao odabrati jedan od ponuđenih tipova usluga i upisati validne 
        podatke
* 	Sustav za pregled računa i statusa klijenta – koji bi prikazivao račune traženih klijenata, stanje na računu...
*	Tečajnu listu – koja bi u realnom vremenu sadržavala informacije o valutnim tečajevima. Postojale bi još i opcije
        kao što su pretraživanje tečajeva po datumu i valuti.
*	Izračun otplatne tablice – koja bi se generirala na temelju postojećih informacija o klijentu
*	Generiranje uplatnica za kunske kredite

### 1.3 Definicija Autor: Ivan Sršen, Goran Sinovčić

-	Administrator – ima mogućnost dodavanja novih zaposlenika i usluga, kao i svih ostalih mogućnosti koje ima zaposlenik

-	Viši zaposlenik - Mogućnost odobravanja zahtjeva za kreditom, kao i sve ostale mogućnosti koje ima zaposlenik

-	Zaposlenik – Sve mogućnosti navedene u opsegu aplikacije

      


### 1.4 Alati Autor: Ivan Sršen

Alati
Visual Paradigm Community Edition 15.0 
Visual Studio 2017 
SQL Server 2017 
Microsoft SQL Server Management Studio 2017 
Microsoft Word 
Microsoft Project 2016 
GitHub

### 1.5 Reference Autor: Ivan Sršen

IEEE Software Engineering Standards Committee, "IEEE Std 830-1998", IEEE Recommended Practice for Software Requirements Specifications” October 20, 1998
"Procjena kreditnog rizika poduzeća u hrvatskoj" , Ivičić, Cerovac

### 1.6 Opis aplikacije Autor: Ivan Sršen

#### 1.6.1 Perspektiva proizvoda

Rješenje smo zamislili kao desktop aplikaciju koja će pomagati zaposlenicima bankarske institucije. Aplikacija je orijentirana prema bazi podataka, koja će se nalaziti na udaljenom serveru i bit će nam potrebna internet konekcija. Baza će omogućavati dohvat podataka, koje će naša aplikacija transformirati i prikazivati korisniku aplikacije. Također, bit će moguće upisivati nove podatke u bazu.
#### 1.6.2 Funkcije proizvoda


 • 1. Prijava djelatnika (Goran Sinovčić)

 o Prilikom ulaska u aplikaciju za početak rada od djelatnika se traži da unese login podatke i sigurnosnu šifru koja mu je dana od administratora. 

• 2. Sustav za odobrenje zahtjeva otvaranja računa i usluga (Ivan Sršen) 

o Sustav računa procjenu kreditnog rizika za privatne korisnike kako bi im pomogao u odobravanju zahtjeva za kreditom.

• 3. Sustav za pregled računa i statusa za određenog klijenta (Goran Sinovčić) 

o Djelatnik može pregledavati koje usluge i račune imaju trenutno otvorene pojedni klijenti. 

• 3. Sustav za Izmjenu i dodavanje djelatnika (Goran Sinovčić) 

o Djelatnik tipa administrator može pregledavati, izmjenjivati i dodavati nove djelatnike.

• 4. Prikaz tečajne liste (Ivan Sršen) 

o Prikazuje se trenutno stanje tečajne liste stranih valuta po HNB-u. 

• 5. Izračun otplatne tablice i export (Hrvoje Šoštarić) 

o Generira otplatnu tablicu za kredit i exporta je u neki format (npr. pdf) 

• 6. Generiranje uplatnica za kunske kredite (Hrvoje Šoštarić) 

o Ukoliko je kredit kunski, generira se uplatnica za sljedeću ratu otplate.




### 1.7 Specifični zahtjevi Autor: Ivan Sršen


#### 1.7.1 Zaposlenik

* Sustav za otvaranje novih usluga - koji bi prikazivao tipove usluga banke. Korisnik bi trebao odabrati jedan od 
        ponuđenih tipova i upisati validne podatke.
*	Sustav za pregled računa i statusa klijenta – koji bi prikazivao račune traženih klijenata, stanje na računu, 
        transakcije...
*	Tečajnu listu – koja bi u realnom vremenu sadržavala informacije o valutnim tečajevima
*	Izračun otplatne tablice – koja bi se generirala na temelju postojećih informacija o klijentu
*	Generiranje uplatnica za kunske kredite


#### 1.7.2 Viši zaposlenik
* Nasljeđuje mogučnosti zaposlenika
* Odobravanje zahtjeva za kreditom - ima mogučnost pregleda zahtjeva za kreditom, odobravanja ili odbijanja

#### 1.7.3 Administrator
* Nasljeđuje mogučnosti višeg zaposlenika
*	Mogučnost dodavanja novih zaposlenika u bazu podataka i brisanja postojećih iz baze podataka
*	Mogučnost dodavanja novih usluga i brisanja postojećih
*	Odobravanje kredita na temelju izvještaja procjene zaposlenika

### 1.8 Nefunkcionalni zahtjevi Autor: Goran Sinovčić
#### 1.8.1 Korisničko sučelje 
za razvoj korisničkog sučelja korišteno je razvojno okruženje Microsoft Visual Studio 2017 Community Edition. 
#### 1.8.2 Upotrebljivost 
Pomoć korisnicima je implementirana pomoću F1 tipke, koja omogućava da se brzo i efikasno pronađu sve relevantne informacije kornisniku kako bi mu se olakšala upotreba aplikacije.

### 1.9 Zahtjevi aplikacije Autor: Goran Sinovčić
Računalo: Windows 7, Windows 8, Windows 10
CPU: Intel Pentium ili više
RAM: 1GB
Internet konekcija.


### 2. Opis dizajna sustava
Ovdje ćemo obraditi opis dizajna sustava. Pokazati ćemo arhitekturu sustava, dizajn dijagrama slučajeva korištenja, dijagrama aktivnosti, dijagrama slijeda, Klasa i Era model.

### 2.1 Arhitektura aplikacije Autor:Goran Sinovčić, Ivan Sršen


![Arhitektura aplikacije](https://github.com/gsinovcic/MobiFinance/blob/master/Arhitektura%20aplikacije.png)

Za aplikaciju MobiFinance odlučio sam se za arhitekturu koju ću pobliže objasniti. Za komunikaciju s bazom koristimo Microsoftov Entity Framework. Preslikani modeli baze podataka nalaze se u MobiFinance.Model projektu. Svaka klasa u tom projektu predstavlja jednu tablicu u bazi podataka. Odlučio sam se u ovom projektu koristiti code-first pristup, što znači da izmjenama u klasama modela, mijenjamo model baze podataka.  

Napravili smo sloj iznad baze podataka i Entity Frameworka koji smo nazvali data access layer ili sloj pristupa podacima. Njega smo odvojili u zaseban projekt koji smo nazvali MobiFinance.DAL. S obzirom da smo odlučili koristiti code-first pristup, u sloj za pristup podacima smo smjestili migracijski folder, koji sprema sve promjene u modelu i u kojem se nalazi konfiguracijska klasa za migracije. Također, u sloj za pristup podacima smjestili smo repozitorije. Svaka klasa modela ima svoj repozitorij preko kojeg pristupamo podacima. Repozitorij nam prvenstveno služi da se ne ponavlja logika za dohvaćanje i spremanje podataka kroz projekt.

Sloj u kojem obavljamo poslovnu logiku nazvali smo servisom. Taj sloj smo odvojili u zaseban projekt koji smo nazvali MobiFinance.Services. Servis koristimo uglavnom kada želimo obraditi podatke između korisničkog sučelja i repozitorija.

Posljednji sloj nam je glavni projekt u kojem se većinom obrađuju podaci za prikaz ili pakiraju podaci za servis i repozitorij. 

## 2.3 Prikaz podsustava
Pomoću diagrama aktivnosti ćemo prikazati kako će se odvijati aktivnosti vođene unutarnjom logikom procesiranja. Ovim dijagramima se ne prikazuju detaljno sve aktivnosti unutar nekog procesa. Ovaj dijagram služi za prikazivanje stanja i prijelaza između stanja, a ta stanja nazivamo aktivnostima, a svaki od tih prijelaza mora imati početak i završetak u nekom stanju, ne mogu se nalaziti u nekom stanju između.

### 2.3.1 Sustav za otvaranje usluga - Autor Ivan Sršen

Zaposlenik u izborniku aktivira prikaz forme za pregled klijenata. Na formi za pregled klijenata nude mu se opcije za filtriranje klijenata po imenu, prezimenu, tipu klijenta(privatni, poslovni) i nazivu tvrtke(ako je korisnik poslovni).
U tablici u kojoj je prikazan popis klijenata, korisnik aplikacije ima mogućnost označiti klijenta za kojeg želi otvoriti određenu uslugu. Označavanjem reda i pritiskom gumba za otvaranje novih usluga, otvara se forma sa popisom svih usluga banke.
Usluge možemo filtrirati po tipu usluge(račun, štednja i kredit) i s obzirom na odabrani tip, prikazuje nam se pripadajuća tablica s popisom svih usluga tog tipa. Označavanjem određenog retka biramo uslugu i pritiskom na gumb otvori uslugu otvara nam se forma za otvaranje usluge. 

Ako smo izabrali opciju za otvaranje računa, otvara nam se forma za otvaranje računa. Na njoj još možemo vidjeti pregled detalja klijenta i pregled tipa računa koje smo prethodno izabrali. Polje za IBAN i broj kartice sadrže placeholdere koji nam ukazuju na format oba polja. U slučaju nepoštivanja formata određenih polja, otvorit će se skočna poruka s upozorenjem. Format polja se provjerava pomoću regularnih izraza.
U slučaju da su svi podaci upisani u dobrom formatu, poziva se repozitorij metoda 'Add' koja se brine za komunikaciju s bazom podataka. Metoda preko konteksta ubacuje objekt u bazu. U slučaju neuspjelog pristupa bazi, repozitorij baca iznimku i skočni prozor dojavljuje korisniku da podaci nisu uspješno uneseni. Ako su podaci uspješno uneseni, otvara se skočni prozor koji informira korisnika da je operacija uspješno izvršena.

![Otvaranje računa dijagram aktivnosti](https://github.com/gsinovcic/MobiFinance/blob/master/Slike/ActivityAccount.png)

U slučaju da je izabrana opcija za kreiranje zahtjeva za kredit, otvara se forma za kreiranje zahtjeva za kredit. Na formi su prikazani detalji klijenta i detalji tipa kredita koju je odabran. Sama forma sadrži element za numerički unos u koji možemo unijeti vrijednost glavnice kredita. Drugi element je datepicker pomoću kojeg možemo izabrati datum od kojeg je kredit važeći. S obzirom na izbor trajanja kredita računa se datum završetka. Ukoliko odaberemo opciju trajni nalog, otvara se datagridview na kojem možemo izabrati neki od postojećih računa klijenta. Zamišljeno je da se kasnije nadogradi funkcionalnost za automatsko skidanje iznosa kredita sa računa. Nakon unosa svih podataka, pritiskom na gumb 'Napravi procjenu', podaci se prosljeđuju u servis za izračun kreditnog rizika. Na temelju izračunatog rizika napuniti će se progress bar koji će korisniku pomoći u odobravanju kredita.

U slučaju da je izabrana opcija za otvaranje štednje, otvara se forma za otvaranje štednje. Na formi su prikazani detalji klijenta i detalji tipa štednje koji je odabran. Sama forma sadrži element za numerički unos u koji možemo unijeti vrijednost glavnice štednje. Drugi element je datepicker pomoću kojeg možemo izabrati datum početka štednje. U slučaju da odaberemo opciju trajni nalog, otvara se tablica na kojoj možemo izabrati neki od računa koji će se trajno teretiti. Pritiskom na gumb "Otvori štednju" otvara se štednja.
 
![sad](https://github.com/gsinovcic/MobiFinance/blob/master/Slike/OpeningBankServices.png)
Slika 1. Dijagram klasa za sustav za otvaranje usluga

### 2.3.2 Sustav za izradu otplatne tablice kredita

Na samome početku zaposlenik aktivira prikaz forme za prikaz otplatne tablice, te mu se ista prikazuje na ekranu. Prilikom samog učitavanja forme upit iz baze dohvaća popis svih kredita i pohranjuje im nazive u padajući izbornik. Nakon toga korisnik odabire kedit te krećemo sa izračunavanjem otplatne tablice odabranog kredita.Prov se izračuna rekurzivna kamatna stopa te prema njoj i anuitet te se pomoću njih izračunavamo vrijednosti kamate razdoblja, ostatka duga, otplatne kvote, te otplaćenog dijela duga onoliko puta kolika je vrijednost roka otplate. Dok je brojač manji od broja otplate izračunavamo navedene vrijednosti te ih pohranjujemo u listu otplatne tablice. Nakon toga pohranjujemo izračunate vrijednosti pohranjujemo u listu koju prikazujemo na datagridViewu. Zatim korisnik ima mogućnost odabrati ispis otplatne tablice. Ako se odluči za odabir navedene naredbe odabire vrstu radnje te se ona izvrši(u slučaju izvoza u .pdf datoteku generira se na računalu).Ako se ne odluči za ispis podataka može zatvoriti formu te se dealociraju svi objekti i završava se rad sa funkcionalnošću.

![aktivnost](https://github.com/gsinovcic/MobiFinance/blob/master/Slike/Aktivnost%20pravi.jpg)

### 2.3.3 Sustav za izradu uplatnice rate kredita

Kod samog učitavanja forme FrmKreditiKorisnika u modulu baze podataka se šalju prema bazi podataka popis svih korisnika u bazi podataka.Baza podataka izvršava upit te vraća modulu rezultat upita. Modul vraća rezultat upita aplikaciji, te ga sama aplikacija sprema u listu te se rezutat prikazuje zaposleniku u datagrid-u. Zatim zaposlenik ima mogućnost odabrati korisnika, te se zatim modul pošalje bazi podataka upit za dohvaćanje svih aktivnih kredita odabranog klijenta/korisnika naše banke. Zatim slijedi odabir kredita ako postoje za prethodno odabranog klijenta, a ako klijent nema aktivnih kredita pristiskom na dugme za generiranje uplatnice će se javiti Messagebox sa porukom neuspjeha. Ako klijent posjeduje aktivne kredite onda se otvara forma FrmGotovaUplatnica. Novoj formi preko konstruktora proslijedimo odabrani kredit i klijenta, te se zatim računaju rekurzivna kamatna stopa, anuitet, anuitetu se decimalna točka zamjenjuje sa praznim stringom te se pomoću ovih parametara i još dodatnih generira PDF417 QR kod koji se zajedno sa prethodnim podacima prikazuje na uplatnici.

![AktivnostGeneriranjaUplatnice](https://github.com/gsinovcic/MobiFinance/blob/master/MobiFinanceGeneriranjeUplatniceActivity.jpg)

### 2.3.4 Sustav za ulaz u aplikaciju Autor: Goran Sinovčić

Zaposlenik otvara aplikaciju i pokazuje mu je ekran za login na kojem su dva polja za unos šifre i korisničkog imena, te gumb za prihvaćanje. Sve naše forme nasljeđuju od TemplateForm klase, pa tako i LoginForm. LoginForm sadrži LoginEmployeeData klasu koji sadrži zaposlenikov unos u spomenuta dva polja za unos. IMenuForm nam je potreban za otvoriti glavni izbornik kasnije, ukoliko je unos šifre dobar. ILoginVmService klasa je sadržana te služi za vraćanje Employee klase iz baze. Ta klasa sadrži metodu implementiranu iz svog sučelja GetLoginData koja nas vodi u service sloj aplikacije.

LoginService klasa je servisna klasa koja služi za pristup bazi kroz DAL. Sadrži u sebi klasu IEmployeeRepository i HashedPassword. Implementira metodu CheckCredentials iz svog sučelja koja služi za provjeru ispravnosti korisničkog unosa naspram sadržaja na bazi. Pozivajući EmployeeRepository klasu ona vraća Employee tip podataka koji sadrži Hash i Salt enkodiran u Base64. Za to nam služi metoda Base64Decode, nakon čega imamo izvorni hash i salt. Klasa HashedPassword sadrži ta dva tipa podataka, te u sebi sadrži metodu Check koja nam služi za provjeru ispravnosti. 


![Dijagram Sustava za login](https://github.com/gsinovcic/MobiFinance/blob/master/loginClassD.jpg)

## 2.6 ERA model Autor: Ivan Sršen, Goran Sinovčić

Ovdje prikazujemo ERA model. To je model podataka koji ćemo koristiti u našoj aplikaciji.

![ERA_model](https://github.com/gsinovcic/MobiFinance/blob/master/Slike/eramodel.png)

### 3. Ostali Artefakti
 
#### 3.1 Sposobnost Dorade
Svi blokovi koda unutar klasa su komentirani. To znači da je mogućnost dorade i snalaženja u kodu pojednostavljena.

#### 3.2 Sigurnost
Baza se nalazi na odvojenom serveru. Osim te baze postoji backup baza podataka na računalu developera.

#### 3.3 Prenosivost
Uz aplikaciju napravljen je i setup, što bi značilo da je korisniku aplikacije omogućena instalacija softwarea na bilo kojem računalu koje podržava ovu aplikaciju. Sistemske zahtjeve možete pronaći iznad.
