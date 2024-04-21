# 2. Specifikacija dizajna programskog proizvoda za _Sustav za praćenje narudžbi u studentskom restoranu_
## **2.1. Opis slučajeva korištenja**
Funkcionalni zahtjevi koji će se koristiti u ovom zadatku obrađeni su na prvoj stranici repozitorija pod nazivom _Specifikacija softverskih zahtjeva za Sustav za praćenje narudžbi u studentskom restoranu_. Na te već obrađene zahtjeve u ovoj zadaći bit će nadodane operacije brisanja, pregleda i ažuriranja. Definirana uloga koja je u interakciji sa sustavom "RiziBizi" je korisnik tj. student.

Dijagram slučajeva korištenja za "RiziBizi":

![Snimka zaslona 2024-04-20 144534](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/385a807f-50c6-4e88-8dde-9451e5fb6a31)

Student se prijavljuje u aplikaciju što je preduvjet za ostale operacije i funkcionalne zahtjeve unutar sustava.

Prijavljeni student može unijeti narudžbu preko aplikacije koju menza zaprima i priprema. Sustav pamti do deset posljednjih narudžbi čiji ispis tj. pregled student može zatražiti bilo kada. Osim što student može zatražiti spomenuti pregled, također postoji opcija za ispis najpopularnijih obroka s njihovim nazivom i količinom koja je prodana taj tjedan.

Kako bi student mogao ocijeniti jelo pomoću aplikacije mora biti ispunjen preduvjet za recenziju a to je da jelo koje se planira ocijeniti mora postojati u pregledu prošlih narudžbi. Osim ocjene (1-5) student može ostaviti komentar ispod recenzije. "RiziBizi" treba prepoznati koja jela imaju previše negativnih ocjena te ista automatski izbrisati iz ponude. Također će ograničiti broj narudžbi nekog jela tako da ako to jelo ima više od određenih x broja narudžbi tada "RiziBizi" onemogućava daljnje narudžbe toga jela.

Neke od dodatnih funkcija su ispis broja X-ice (s obzirom kako se broj X-ice vrlo rijetko koristi jer je u većini slučajeva on automatiziran, velika olakšica studentima bio bi ispis broja X-ice, na zahtjev studenta "RiziBizi" ispisuje traženi broj), prikaz čestih narudžbi ("RiziBizi" na zahtjev studenta ispisuje postotak učestalosti naručivanja određenih obroka poredanih od najučestalijih prema najrjeđem) i prikaz broja obroka ("RiziBizi" na zahtjev studenta prikazuje statistički prikaz prosjeka tjednog broja obroka pomoću kojeg student može pratiti količinu unosa hrane po tjednoj bazi).

Slučajevi koji će biti detaljnije obrađene su _Stvaranje recenzije_ i _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_.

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

Opis slučaja korištenja _Stvaranje recenzije - pregled recenzije:_

| **Naziv** | **Opis** |
|---------------------------------|----------------------|
| Naziv | Pregled recenzija jela. |
| Funkcija | Pregled recenzija studentu omogućuje pregled ocjena i komentara drugih studenata kao i pregled svojih ocjena i komentara za svako jelo koje se nalazi u ponudi u menzi. Pomoću ove operacije studenti mogu znati što očekivati od kojega jela. |
| Sudionici | Studenti. |
| Okidači | Studenti žele znati kvalitetu jela radi lakšeg planiranja i odlučivanja. |
| Preduvjet | Student je prijavljen u "RiziBizi". |
| Stanje sustava nakon uspješnog izvršenja | Studentu se prikazuju recenzije traženog jela. |
| Iznimke | Traženo jelo ne postoji u ponudi jela. |
| Stanje sustava nakon pojave iznimke | Studentu se ne mogu prikazati recenzije. |
| Standardni procesi | (1) Korisnik odabire jelo čije recenzije želi vidjeti. <br> (2) "RiziBizi" prikazuje recenziju jela.  |
| Alternativni procesi | **(1)**<br> (1*) Korisnik unosi jelo koje ne postoji u sustavu. <br> (2*) "RiziBizi" vraća poruku greške u kojoj piše kako traženo jelo ne postoji. |

Opis slučaja korištenja _Stvaranje recenzije - ažuriranje recenzije:_
| **Naziv** | **Opis** |
|-------------------------|-----------------------|
| Naziv | Ažuriranje recenzije. |
| Funkcija | Ažuriranje recenzije postoji kao operacija s obzirom kako se, osim jela, i kvaliteta jela mijenja. Osim unosa i pregleda ažuriranje je jedna od temeljnih operacija pomoću koje se svaka recenzija (ocjena i komentar) može mijenjati u skladu s promjenama kvalitete jela u menzi. |
| Sudionici | Studenti. |
| Okidači | Okidač za promjenu recenzije jela je promjena mišljenja studenta ili kvalitete hrane. |
| Preduvjet | Student mora biti prijavljen u "RiziBizi". Kako bi se recenzija mogla ažurirati ista mora već postojati u sustavu. |
| Stanje nakon uspješnog izvršenja | Studentu se prikazuju sve njihove recenzije koje je "RiziBizi" zabilježio. |
| Iznimke | Nije odabrana recenzija. |
|Stanje sustava nakon pojave iznimke | Recenzija nije ažurirana. |
| Standarni proces | (1) Student odabire jelo čiju recenziju planira mijenjati.<br> (2)"RiziBizi" sprema odabrano jelo. <br> (3) Student otvara obrazac za ažuriranje recenzije. <br> (4)"RiziBizi" prikazuje obrazac za ažuriranje recenzije.<br>(5)"RiziBizi" prikazuje recenziju odabranog jela. <br> (6) Student mijenja recenziju.<br>(7)"RiziBizi" prikazuje promjene recenzije. <br> (8)"RiziBizi" provjerava ispravnost ažuriranja. <br> (9) Student potvrđuje promjene. <br> (10)"RiziBizi" pohranjuje nove recenzije. <br>(11)"RiziBizi" zatvara obrazac za ažuriranje recenzije.<br> (12)"RiziBizi" prikazuje potvrdu o uspješnom ažuriranju recenzije.  |
|Alternativni procesi| **(1)** <br> (1-5) Kao i standarni. <br>(6*) Student upisuje istu recenziju kao što je bila i prethodna za isto jelo. <br> (7*) "RiziBizi" vraća poruku greške. <br> (6-12) Kao i standardni proces (uz uvjet ispravnog unosa podataka). <br> **(2)** <br> (1-8) Kao i standardni proces. <br> (9*) Student odustaje od spremanja ažurirane recenzije. <br> (10-12)"RiziBizi" zatvara obrazac bez spremanja podataka. |

Opsi slučaja korištenja _Stvaranje recenzije - brisanje recenzije:_

| **Naziv** | **Opis** |
|------------------------------|---------------------------------|
| Naziv | Brisanje recenzije iz sustava. |
| Funkcija | Student ulazi u svoje recenzije te bira recenziju koju želi izbrisati. Nakon brisanja recenzija više nije vidljiva u sustavu. |
| Sudionici | Studenti. |
| Okidači | Student želi obrisati neku od svojih recenzija. |
| Preduvjet | Student mora biti prijavljen u sustav te mora imati barem jednu recenziju u sutavu. |
| Stanje sustava nakon uspješnog izvršenja | Izbrisana recenzija ne postoji u sustavu. |
| Iznimke | Ne postoji niti jedna recenzija studenta u sustavu. |
| Stanje sustava nakon pojave iznimke | Nijedna recenzija nije izbrisana. |
| Standardni procesi | (1) Student bira recenziju koju želi izbrisati. <br> (2)"RiziBizi" sprema odabranu recenziju.<br> (3) Student bira opciju brisanja recenzije.<br>(4)"RiziBizi" prikazuje upit o brisanju recenzije.<br>(5)"RiziBizi" prikazuje podatke odabrane recenzije. <br> (6) Student potvrđuje brisanje odabrane recenzije.<br>(7)"RiziBizi" briše recenziju.<br>(8) Sustav zatvara upit o brisanju recenzije.<br>(9)"RiziBizi" prikazuje potvrdu o uspješnom brisanju recenzije. |
| Alternativni procesi | **(1)**<br>(1-5) Kao i standardni proces.<br>(6*) Student odustaje od brisanja recenzije.<br>(7-9) "RiziBizi" zatvara upit o brisanju recenzije bez brisanja podataka iz baze. |

### **2.2.2 Skice ekrana uključenih u _Stvaranje recenzije_**

Skica zaslona za pregled recenzija studenta:

![Z2 (1)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/fadbe55f-9f5a-4963-a7de-8a8558c08ab5)


Skica zaslona za unos nove recenzije:

![Z22 (1)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/f0535a81-50af-420a-98ee-2862840065ba)


Popup za uspješan unos recenzije:

![Z22 (2)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/4137facb-4050-431c-a911-bb4bcaaa6388)

Skica zaslona za brisanje recenzije: 

![Z22 (4)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/ce539140-44e1-482a-9122-0e140f84e55a)


Popup za uspješno brisanje recenzije:

![Z22 (5)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/ed4f4c06-b330-4079-afd2-58b8d6c30030)


### **2.2.3 Dijagram slijeda _Stvaranje recenzije_**

Dijagram slijeda za unos nove recenzije u "RiziBizi":

![Sequence Diagram1](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/b66f973b-e3a8-4b00-8cbd-070c5c504107)


Na dijagramu možemo vidjeti kako interakcija počinje tako da student odabere opciju unosa nove recenzije. Nakon odabira te opcije sustav mu prikazuje formu gdje se unose podaci nove recenzije. Student unosi podatke te ih "RiziBizi" dohvaća nakon čega uspostavlja vezu s bazom gdje će izvršiti upit s kojim ispituje prisutnost recenzija s unesenim podacima u bazi. Ukoliko takav zapis postoji vraća se poruka neuspješnog dodavanja recenzije. U suprotnom slučaju kreira se nova instanca recenzije koja će biti spremljena u bazu podataka ako student ne odustane od dodavanja recenzije. Nakon toga sustav zatvara vezu s bazom podataka. U slučaju odustajanja forma unosa se zatvara, dok se u slučaju potvrde dodavanja recenzija sprema u bazu i vraća se poruka o uspješnom dodavanju nove recenzije.

Dijagram slijeda za pregled recenzija u sustavu:

![Pregled](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/fdcaffdd-d7ea-4dd6-a9bd-4cf69440fffb)

Nakon što student odabere opciju pregleda recenzija "RiziBizi" mora dohvatiti sve recenzije uspostavljajući vezu s bazom podataka i stvaranjem instance liste recenzija u koju će pohraniti recenzije nakon čega će se zatvoriti veza s bazom. Student ima i mogućnost pretrage recenzije po nazivu. U tom slučaju sustav mora izvršit pretragu nad kreiranom listom recenzija preko ranije uspostavljene veze koristeći se metodom pronadiRecenziju(podaci) s unesenim podacima kao parametrima. U slučaju da recenzija s traženim podacima ne postoji sustav vraća poruku greške dok se u suprotnom slučaju prikazuje tražena recenzija.

Dijagram slijeda za ažuriranje recenzije u sustavu:

![Ažuriranje](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/5f711572-5285-4ff2-a885-3eeb0e8ab2fa)

Kada student želi izmijeniti podatke odabrane recenzije bira opciju "Ažuriraj recenziju" nakon odabira recenzije za koju želi izmijeniti podatke. Sustav prvo mora provjeriti sve promjene u slučaju nepotpunosti odnosno neispravnosti unosa ažuriranih podataka. Student ima opciju odustajanja od spremanja napravljenih izmjena te u tom slučaju sustav zatvara formu. Ako se student odluči za spremanje promjena "RiziBizi" će uspostaviti vezu s bazom podataka, stvoriti novu instancu recenzije s podacima odabrane recenzije u kojoj će ažurirati podatke metodom setAttributes(podaci). Sustav odabrane recenzije, sukladno zatraženim promjenama, ažurira u bazi nakon čega se zatvara veza s bazom podataka te vraća potvrda uspješnog ažuriranja recenzije.

Dijagram slijeda za brisanje recenzije iz sustava:

![Brisanje](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/9f021b03-ec6d-42ba-9613-4d8727c06dc1)

Kod brisanja recenzije iz sustava Student prvo bira recenziju koju želi ukloniti te opciju brisanja recenzije. Nakon odabira opcije brisanja sustav mu prikazuje upit o uklanjanju odabrane recenzije, uspostavlja vezu s bazom te sprema podatke odabrane recenzije pomoću instance klase Recenzija. U slučaju potvrde brisanja sustav briše recenziju iz baze te vraća potvrdu o uspješnom brisanju odabrane recenzije.


### **2.2.4 Dijagram aktivnosti _Stvaranje recenzije_**

Dijagram aktivnosti za unos recenzije:

![UnosA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/92216c15-6985-4869-96ac-80d831e9a6b5)

Nakon što student otvori formu za unos sustav mu prikazuje istu nakon čega student unosi podatke recenzije. Sustav prikazuje unesene podatke i provjerava ih. Ukoliko su podaci neispravno uneseni sustav obavještava studenta koji onda ispravlja unos. U slučaju da je unos ispravan student pregledava unesene podatke te može potvrditi unos (sustav sprema recenziju u BP i zatvara formu) ili odustati od unosa (sustav zatvara formu).

Dijagram aktivnosti za pregled recenzije:


![PregledA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/b8554a37-f1fa-4b1b-bffb-8d170235bca7)

Student bira opciju prikaza recenzije nakon čega "RiziBizi" dohvaća i prikazuje recenzije. Nakon toga student može pretraživati recenzije unosom podataka recenzija i potvrdom pretrage. Sustav zatim dohvaća traženu recenziju te ukoliko ona nije prisutna u BP "RiziBizi" vraća poruku pogreške. Ako je prisutna U BP sustav prikazuje podatke recenzije te zatvara formu na zahtjev.

Dijagram aktivnosti za ažuriranje recenzije:


![AžuriranjeA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/668f4169-788d-40fd-b734-56b1f56ba248)

Nakon odabira recenzije student bira opciju ažuriranja. Sustav dohvaća odabranu recenziju i prikazuje obrazac za ažuriranje. Student unosi potrebne izmjene, a sustav mu prikazuje napravljene promjene i provjerava njihovu ispravnost. U slučaju neispravnog unos sustav vraća odgovarajuću obavijest te student ponavlja unos. Ako je unos ispravan student pregledava unesene podatke te može potvrditi promjene (sustav sprema recenziju u BP i zatvara formu) ili odustati od promjena (sustav zatvara formu).

Dijagram aktivnosti za brisanje recenzije:

![BrisanjeA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/471ca7eb-0695-42b1-a4c6-ed4eefabb99f)


Student odabire recenziju koju želi izbrisati iz sustava uz biranje opcije brisanja. Sustav dohvaća podatke odabrane recenzije te prikazuje upit o potvrdi brisanja. Student pregledava odabranu recenziju te potvrđuje brisanje (sustav uklanja recenziju i zatvara formu) ili odustaje od brisanja (sustav zatvara formu).

### **2.2.5 Dijagram klasa _Stvaranje recenzije_**

![Klase](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/e65edea4-94b6-4b9e-bd63-30ba43ae1893)


## **2.3 Specifikacija slučaja korištenja _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

### **2.3.1 Detaljna specifikacija _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

Opis slučaja korištenja _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_:

| **Naziv** | **Opis** |
|------------------------|------------------------|
| Naziv | Generiranje pregleda povijesti zadnjih deset narudžbi studenta |
| Funkcija | "RiziBizi" treba biti u mogućnosti pohraniti posljednjih deset narudžbi pojedinog studenta. Na zahtjev studenta "RiziBizi" ispisuje deset posljednjih pohranjenih narudžbi. |
| Sudionici | Studenti. |
| Okidači | Student želi uvid u deset posljednjih narudžbi radi praćenja ishrane. |
| Preduvjet | Student treba biti prijavljen u sustav. |
| Stanje sustava nakon uspješnog izvršenja | Student ima uvid u pregled deset posljednjih narudžbi koje "RiziBizi" generira. |
| Iznimke | Iznimke nema s obzirom da se generira samo ispis tj. pregled. |
| Stanje sustava nakon pojave iznimke | Stanje je isto kao i kod uspješnog izvršenja. |
| Standardni proces | (1) Student odabire opciju generiranja pregleda narudžbi. <br> (2) Sustav prikazuje pregled. |
| Alternativni procesi | Kao i standardni procesi. |

### **2.3.2 Skice ekrana za _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

Skica zaslona za zahtjev ispisa pregleda: 

![Skica2](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/f66eea16-537c-451f-ba68-29c8a885e04d)

Skica zaslona generiranog pregleda: 

![Skica2 1](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/0794ef89-1f9c-49e2-924a-2cd5f4ee831f)

### **2.3.3 Dijagram slijeda za _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

![Pregled2](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/cd7c243b-8acf-4259-b558-d6b784e35309)

Biranjem opcije generiranja pregleda posljednjih deset narudžbi sustav odgovara na zahtjev tako što iz repozitorija narudžbi povlači sa sobom zadnjih deset te tu poruku prenosi studentu.

### **Dijagram aktivnosti za _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

![AktivnostA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/e0526c22-6bab-4ac6-9bf2-b5abe3cd4041)

Student bira opciju generiranja pregleda. Nakon odabira pojavljuje popup prozor koji pita studenta je li siguran da želi pregled narudžbi. Ako student odgovori negativno forma se zatvara i pregled se ne generira, a ako odgovori pozitivno pregled se ispisuje i forma zatvara.

### **2.3.5 Dijagram klasa za _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_**

![KlasaA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/43c67267-ff82-4afc-910a-1986a57e61cd)


## **2.4 Kompletan dijagram klasa**

Kompletan dijagram klasa spaja dijagrame klasa prethodno specificiranih slučajeva korištenja (sivom su označene klase _Generiranje pregleda povijesti zadnjih deset narudžbi studenta_, a plavom klase slučaja korištenja _Stvaranje narudžbe_):

![Klase2](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/0dd0acc5-e7a1-4cda-acd1-9bf2fb4d0bc6)

## **2.5 Kompletan model podataka (ERA dijagram)**

![ERA](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/243d1a49-a1e8-4de8-b32c-90e7077aaf15)

U ERA modelu specifiranih slučajeva korištenja imamo četiri entiteta. Svaki pregled ima od jednu do deset narudžbi. Student je odgovoran za recenziranje jela, a pregled može vući podatke iz narudžbi i recenzija.