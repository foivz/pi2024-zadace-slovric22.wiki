# 2. Specifikacija dizajna programskog proizvoda za _Sustav za praćenje narudžbi u studentskom restoranu_
## **2.1. Opis slučajeva korištenja**
Funkcionalni zahtjevi koji će se koristiti u ovom zadatku obrađeni su na prvoj stranici repozitorija pod nazivom _Specifikacija softverskih zahtjeva za Sustav za praćenje narudžbi u studentskom restoranu_. Na te već obrađene zahtjeve u ovoj zadaći bit će nadodane operacije brisanja, pregleda i ažuriranja. Definirana uloga koja je u interakciji sa sustavom "RiziBizi" je korisnik tj. student.

Dijagram slučajeva korištenja za "RiziBizi":

![Snimka zaslona 2024-04-20 144534](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/385a807f-50c6-4e88-8dde-9451e5fb6a31)

Student se prijavljuje u aplikaciju što je preduvjet za ostale operacije i funkcionalne zahtjeve unutar sustava.

Prijavljeni student može unijeti narudžbu preko aplikacije koju menza zaprima i priprema. Sustav pamti do deset posljednjih narudžbi čiji ispis tj. pregled student može zatražiti bilo kada. Osim što student može zatražiti spomenuti pregled, također postoji opcija za ispis najpopularnijih obroka s njihovim nazivom i količinom koja je prodana taj tjedan.

Kako bi student mogao ocijeniti jelo pomoću aplikacije mora biti ispunjen preduvjet za recenziju a to je da jelo koje se planira ocijeniti mora postojati u pregledu prošlih narudžbi. Osim ocjene (1-5) student može ostaviti komentar ispod recenzije. "RiziBizi" treba prepoznati koja jela imaju previše negativnih ocjena te ista automatski izbrisati iz ponude. Također će ograničiti broj narudžbi nekog jela tako da ako to jelo ima više od određenih x broja narudžbi tada "RiziBizi" onemogućava daljnje narudžbe toga jela.

Neke od dodatnih funkcija su ispis broja X-ice (s obzirom kako se broj X-ice vrlo rijetko koristi jer je u većini slučajeva on automatiziran, velika olakšica studentima bio bi ispis broja X-ice, na zahtjev studenta "RiziBizi" ispisuje traženi broj), prikaz čestih narudžbi ("RiziBizi" na zahtjev studenta ispisuje postotak učestalosti naručivanja određenih obroka poredanih od najučestalijih prema najrjeđem) i prikaz broja obroka ("RiziBizi" na zahtjev studenta prikazuje statistički prikaz prosjeka tjednog broja obroka pomoću kojeg student može pratiti količinu unosa hrane po tjednoj bazi).

Slučajevi koji će biti detaljnije obrađene su _Stvaranje recenzije_ i _Generiranje prikaza čestih narudžbi_.

## **2.2 Specifikacija slučaja korištenja _Stvaranje recenzije_**
### **2.2.1 Detaljna specifikacija _Stvaranje recenzije_**
Uzimajući u obzir kako se za slučaj korištenja _Stvaranje recenzije_ koriste unos, pregled, ažuriranje i brisanje koristit će se četiri tablice za svaki slučaj.

Opis slučaja korištenja _Stvaranje recenzije - unos recenzije_:

|**Naziv**|**Opis**|
|------------------------|--------------------------------|
| Naziv | Unos recenzije u "RiziBizi".|
| Funkcija | "RiziBizi" omogućuje studentu unos recenzije nakon ostvarenog spomenutog preduvjeta. Nakon unosa ocjena i komentar bit će spremljeni u aplikaciji ispod jela. |
| Sudionici | Studenti. |
| Okidači | Student želi ocijeniti jelo. |
| Preduvjet | Jelo koje se planira ocijeniti mora postojati u pregledu prošlih narudžbi. |
| Stanje sustava nakon izvršenja funkcije | Recenzija je unesena i vidljiva u aplikaciji ispod jela. |
| Iznimke | Jelo ne postoji u pregledu prošlih narudžbi. Preduvjet nije ispunjen. |
| Stanje sustava nakon pojave iznimke | Recenzija nije unesena niti vidljiva u "RiziBizi"-u. |
| Standardni proces | (1) Student odabire opciju unosa recenzije koja se nalazi u aplikaciji.  <br> (2) "RiziBizi" prikazuje obrazac za unos recenzije. <br> (3) Student unosi recenziju (od jedan do pet) te postoji opcionalni unos koji je komentar jela. <br> (4) "RiziBizi" prikazuje recenziju. <br> (5) Student provjerava svoju recenziju i odlučuje treba li istu mijenjati. <br> (6) Student traži pohranu podataka u sustav. <br> (7) "RiziBizi" sprema sve upisane podatke recenzije. <br> (8) Obrazac za unos podataka se zatvara. <br> (9) "RiziBizi" prikazuje poruku o uspješnom unosu podataka.  |
| Alternativni procesi | **(1)** <br> (1-5) Kao i standardni proces. <br> (6*) Korisnik odustaje od unosa recenzije. <br> (7*-9*) "RiziBizi" zatvara obrazac recenzije bez ikakvih promjena unutar sustava s obzirom da je student odustao od unosa.<br>**(2)**<br> (1-2) Kao i standardni proces. <br> (3*) Student unosi recenziju za jelo koja već postoji. <br> (4-6) Kao i standardni proces. <br> (7*) "RiziBizi" vraća upozorenje koje studentu govori da je jelo već ocijenio. <br> (8-9*) Obrazac se zatvara kao i kod standardnog procesa no sustav ne prikazuje nikakvu potvrdu s obzirom da je unos bio neispravan i podatci nisu spremljeni. |