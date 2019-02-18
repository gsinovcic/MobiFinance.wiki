## MobiFinance aplikacija
Tim r18061.

Goran Sinovčić 43988/15-R

Ivan Sršen 44151/15-R

Hrvoje Šoštarić 44151/15-R

* [1. O projektu - Autor: Hrvoje Šoštarić ](#o-projektu---autor-hrvoje-Šoštarić)
* [2. Zaduženja članova tima - Autor: Hrvoje Šoštarić](#zaduženja-članova-tima---autor-hrvoje-Šoštarić)
* [3. Korištene tehnologije- Autor: Hrvoje Šoštarić](#korištene-tehnologije--autor-hrvoje-Šoštarić)
* [4.Projektni tim- Autor:Hrvoje Šoštarić](#projektni-tim---autor-hrvoje-Šoštarić-ivan-sršen-goran-sinovčić)
* [5. Radno vrijeme projektnog tima](#radno-vrijeme-projektnog-tima---autor-hrvoje-Šoštarić)
* [6. Metodika razvoja softvera- Autor: Hrvoje Šoštarić](#metodika-razvoja-softvera---autor-hrvoje-Šoštarić)
* [7. Projektni plan -Autor: Hrvoje Šoštarić](#projektni-plan--autor-hrvoje-Šoštarić)
* [8. Terminski plan -Autor: Hrvoje Šoštarić](#terminski-plan--autor-hrvoje-Šoštarić)
* [9. Troškovnik projekta -Autor: Hrvoje Šoštarić](#troškovnik-projekta--autor-hrvoje-Šoštarić)
* [10. Ponuda naručitelju -Autor: Hrvoje Šoštarić](#ponuda-naručitelju--autor-hrvoje-Šoštarić)

## O projektu - Autor: Hrvoje Šoštarić
Aplikacija je namijenjena djelatnicima jedne bankarske institucije. Aplikacija omogućava djelatnicima da pregledavaju račune klijenta, izračunava otplatne tablice i generira uplatnicu za sljedeću ratu kredita. Sustav za odobravanje kredita sam daje prijedloge o procjeni rizika klijenta te daje svoj prijedlog djelatniku, koji daje svoju konačnu odluku. Dio za odobravanje kredita realizirali bi kao DLL. Djelatnik može pregledati račune i ugovorene usluge za sve klijente. Aplikacija omogućava izračun otplatne tablice koja korisniku može pomoći u planiranju financijskih obveza u budućnosti. Također, naš sustav omogućio bi djelatniku generiranje uplatnica za kunske kredite. Plan je napraviti barem aplikaciju za minimalno dva tipa korisnika.

## Zaduženja članova tima - Autor: Hrvoje Šoštarić

1. Prijava djelatnika (Goran Sinovčić)
    o Prilikom ulaska u aplikaciju za početak rada od djelatnika se traži da unese login podatke i sigurnosnu šifru koja 
       mu je dana od administratora.
2. Sustav za otvaranje  računa i usluga (Ivan Sršen)
   Sustav radi izračun procjene rizika kako bi predložio i pobližio djelatniku rizik odobravanja za pojedinog klijenta te 
   donio konačnu odluku.
3. Sustav za pregled računa i statusa za određenog klijenta (Goran Sinovčić)
    Djelatnik može pregledavati koje usluge i račune imaju trenutno otvorene pojedni klijenti.
4. Prikaz tečajne liste (Ivan Sršen)
   o Prikazuje se trenutno stanje tečajne liste stranih valuta po HNB-u.
5. Izračun otplatne tablice i export (Hrvoje Šoštarić)
   Generira otplatnu tablicu za kredit i exporta je u neki format (npr. pdf)
6. Generiranje uplatnica za kunske kredite (Hrvoje Šoštarić)
   Ukoliko je kredit kunski, generira se uplatnica za sljedeću ratu otplate.
7. Administratorski panel (Goran Sinovčić)
   Upravljačka ploča pomoću koje administrator može upravljati zaposlenicima, dodavajući nove ili izmjenjujući postojeće.

## Korištene tehnologije- Autor: Hrvoje Šoštarić
  1. Visual Paradigm Community Edition 15.0
  2.  Visual Studio 2017
  3.  SQL Server 2017 
  4. Microsoft SQL Server Management Studio 2017 
  5. Microsoft Word 
  6. Microsoft Project 2016 
  7. GitHub
  8. MySQL WorkBench

## Projektni plan -Autor: Hrvoje Šoštarić
Za potrebe izrade našeg projektnog zadatka odabrali smo vodopadnu metodu razvoja što bi bilo i logično s odnosom da svaka faza prethodi drugoj. Naš plan sadrži 5 faza: planiranje projekta gdje specificiramo zahtjeve i izrađujemo plan/proračun, modeliranje i izrada dijagrama što uključuje 5 različitih vrsta dijagrama, implementaciju, testiranje te isporuku i primjenu koja podrazumijeva izradu korisničke dokumentacije i publikaciju gotove aplikacije.

## Projektni tim - Autor: Hrvoje Šoštarić, Ivan Sršen, Goran Sinovčić
Projektni tim se sastoji od tri člana: Hrvoje Šoštarić,Ivan Sršen i Goran Sinovčić . Svakom članu dodijelili smo ulogu i zadatke koje mora obaviti tokom izrade projekta. Prikaz članova i uloga se nalazi u tablici ispod: 

Član | Uloga | Opis posla
:--: | :--: | :--:
Hrvoje Šoštarić | Voditelj tima | Snosi odgovornost za izradu plana i razvijanje projektnih planova, izrađuje proračun, nadzire poslove prilikom izrade projekta, prati napredak projekta, uklanja probleme nastale unutar tima, organizira sastanke. 
Ivan Sršen| Član razvojnog tima | Analiza podataka, Dizajn aplikacije, Implementacija, Testiranje
Goran Sinovčić | Član razvojnog tima | Analiza podataka, Dizajn aplikacije, Implementacija, Testiranje

Svaki član tima dobio je zaduženja koja mora odraditi tokom izrade.

## Radno vrijeme projektnog tima - Autor: Hrvoje Šoštarić

BASE CALENDAR - Dan | Standard - Sati
:--: | :--: 
Ponedjeljak | 9:00-12:00, 13:00-16:00
Utorak| 9:00-12:00, 13:00-16:00
Srijeda |  9:00-12:00, 13:00-16:00 
Četvrtak |  9:00-12:00, 13:00-16:00 
Petak|  9:00-12:00, 13:00-16:00  
Subota | Neradni dan  
Nedjelja | Neradni dan

Iznimke- Neradni dani | Sati
:--: | :--: 
Čet, 01.05.2018.| Neradni dan

## Metodika razvoja softvera - Autor: Hrvoje Šoštarić

Metodiku koju smo odabrali za razvoj softvera je vodopadni model. Plan projekta izrađen je u Microsoft Project alatu, a svrha je prikaz svih korištenih resursa, radnji i aktivnosti, uvid u vremenski raspon projekta te elemente koji su vezani uz financije. 

![Metodologia](https://github.com/foivz/r18061/blob/master/Slike/MetodologijaRazvoja.jpg)

## Terminski plan -Autor: Hrvoje Šoštarić

Sljedeće slike prikazuju terminski plan izvedbe našeg projektnog plana, te prikazuje tko je zadužen za koju aktivnost.

![RasporedFaza](https://github.com/foivz/r18061/blob/master/Slike/PiPlanfinalRaspored.gif)

![Gantogram](https://github.com/foivz/r18061/blob/master/Slike/PiPlanfinalGantogram.gif)

## Troškovnik projekta -Autor: Hrvoje Šoštarić
Na sljedećoj slici su prikazani troškovi svake faze izrade našeg projekta izrađenog pomoću Microsoft Projecta 2016.

![Troškovi](https://github.com/foivz/r18061/blob/master/Slike/PiPlanfinal.gif)

## Ponuda naručitelju -Autor: Hrvoje Šoštarić
   
   Našu ponudu možete pregledati preko priloženog linka  [ovdje](https://github.com/foivz/r18061/blob/master/Ponuda.pdf).