# Specifikacija softverskih zahtjeva za _Sustav za praćenje narudžbi u studentskom restoranu_
# **1. UVOD**
## **1.1 Svrha**
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen praćenju kvalitete hrane u menzi kao i mogućnosti stvaranja à la carte
narudžbi pomoću istog. Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane Studentskog centra Varaždin(SCVZ). 

Ciljana skupina specifikacije zahtjeva su projekt menadžeri, dizajneri i programeri koji trebaju osmisliti i implementirati softversko rješenje, te testeri koji će provjeriti da rješenje uistinu ispunjava postavljene zahtjeve. Dokument specifikacije zahtjeva također služi kao i komunikacijsko sredstvo naručitelja i izvršitelja.

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998
Recommended Practice for Software Requirements Specifications.
## **1.2 Opseg**
Softversko rješenje je potrebno kako bi se poboljšala komunikacija SCVZ-a i studenata tj. kontrole kvalitete proizvoda. Drugi problem koji softver treba nastojati riješiti je problem gužve za vrijeme kritičnih sati. Trenutno SCVZ ne posjeduje prikladne sustave kako bi se ovi problemi riješili tako da se radi o potpuno novom sustavu pod nazivom "RiziBizi". "RiziBizi" će omogućiti studentima recenziranje jela kako bi se lakše komuniciralo i kako bi se lakše provodila kontrola kvalitete. Pravo na recenziju imaju samo studenti čije je ime u sustavu zabilježeno tako da su u posljednjih 24 sata naručili/kupili jelo koje žele recenzirati. Ocjene jela su na skali od 1 (loše) do 5 (odlično) za dvije kategorije: okus i količina. Na kraju recenzije postoji mogućnost komentiranja jela koje je opcionalno. Nakon stvaranja recenzije studentima se poklanjaju poklon bodovi koje se mogu pretvoriti u kupone. Kuponima će studenti moći platiti narudžbu. Studentu bi se trebao smanjiti saldo kupona prilikom evidentiranja narudžbe plaćene kuponima. Druga funkcija koju "RiziBizi" posjeduje je stvaranje à la carte narudžbi preko broje X-ice kao i uživo praćenje statusa narudžbe.Radi lakše evidencije, aplikacija će omogućiti samo upis narudžbe cijelog menija. Neće biti moguće naručivati pojedine stavke. Kako bi se zaposlenicima omogućio uvid u stanje, kroz modul za izvještavanje bit će
omogućeno:
- Praćenje najpopularnijih jela za taj dan/tjedan/mjesec
- Izvještavanje o brzini pripreme - to bi mogao biti indikator da se određena stavka iz
popisa a-la-carte jela stvara gužvu te bi se trebala prilagoditi ili u potpunosti maknuti iz
ponude

U određenom trenutku narudžba može imati jedan od definiranih statusa, a prilikom promjene
svakog od njih bit će zabilježeno trenutno vrijeme u svrhu praćenja. Mogući statusi prikazani su
u Tablici 1.

|**Status**|
------------|
|Narudžba zadana|
|U obradi|
|Jelo pripremljeno|
|Posluženo|

_Tablica 1. Statusi narudžbe_

Zaposlenici SCVZ-a moći će definirati katalog svih dostupnih jela. Za svaki dan u tjednu definirat će se tri menija, gdje svaki od njih mora imati po jednu od stavki iz svake od sljedećih kategorija prikazanih u tablici 2.

|**Stavke menija**|
------------|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|

_Tablica 2. Nužne stavke menija_

Studenti će se u aplikaciju moći prijavljivati s pomoću X-ice ili ručno na temelju JMBAG-a i unaprijed zadane lozinke. Valjanost studentskih prava provjerava se u skladu s Informacijskim sustavom studentskih prava (ISSP).

Unaprjeđenja koja očekujemo od "RiziBizi" su poboljšana: komunikacija sa studentima, jela, vremena čekanja, lakoća rada i snalaženja radnika.

## **1.3. Definicije, akronimi i skraćenice**
- **"RiziBizi"**- ime softvera za rješavanje korisničkog zahtjeva.
- **X-ica** - neformalni naziv za studentsku iskaznicu kojom se dokazuje status studenta. 
- **ISSP**- informacijski sustav studentskih prava.
- **SCVZ** - Studentski centar Varaždin (u ovom sustavu se većinom odnosi na studentsku menzu).
- **JMBAG** - Jedinstveni Matični Broj Akademskog Građana jedinstveno određuje svaku osobu akademske zajednice.

## **1.4. Reference**
- “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
- Dokument opisa problemske domene
- Model praćenja kolegija Programsko inženjerstvo, 2022, [Online]. Available: https://nastava.foi.hr/course/214467

## **1.5. Struktura dokumenta**
U drugom dijelu slijedi općeniti opis programa u kojem će biti opisane: perspektive proizvoda, funkcije proizvoda, karakteristike korisnika, ograničenja, pretpostavke i ovisnosti te ostalo.

Treći dio se sastoji od navođenja i opisivanja funkcionalnih zahtjeva te od dinamike realizacije zahtjeva (engl. Apportioning of requirements).

U četvrtom dijelu obrađuju se sljedeće teme nefunkcionalnih zahtjeva: izgled softvera, upotrebljivost softvera, performanse softvera, izvođenje softvera i okruženje, sigurnost i privatnost te ostalo.

Peti dio se sastoji od skice zaslona programskog rješenja.

# **2.OPĆENITI OPIS**
## **2.1. Perspektiva proizvoda**
"RiziBizi" je osmišljen kao dio većeg sustava koji se sastoji od više sustava i stranica međusobno povezanih kako bi se pratio status i evidencija studenata. Neki od najbitnijih sustava koji su značajni za "RiziBizi" su Studomat (https://www.isvu.hr/studomat/prijava?cookiePostavljen=true), web stranica SCVZ-a (https://www.scvz.unizg.hr/) i Srce (https://issp.srce.hr/). Veza između "RiziBizi"-a i Studomata je takva da bi "RiziBizi" trebao iz Studomata uzimati podatke o statusu studenta (ime, prezime, status..) te JMBAG i broj X-ice kao najbitnije dijelove za praćenje narudžbi. "RiziBizi" bi s web stranice trebao uzimati podatke o dnevnom meniju i vremenu rada menze. Srce "RiziBizi" koristi kako bi se očitalo koliko je preostalo, ili ima li student uopće, subvencije za hranu i ostale proizvode menze.

## **2.2.Funkcije proizvoda**
Neke od funkcija koje korisnici mogu očekivati od "RiziBizi"-a su:
- Praćenje iznosa subvencija studenata
- Mogućnost recenzije jela
- Naručivanje dnevnog menija pomoću sustava
- Praćenje statusa narudžbe
- Izvještavanje o brzini pripreme pojedinih jela

## **2.3. Karakteristike korisnika**
"RiziBizi" je ponajprije namijenjen studentima korisnicima menze te se podrazumijeva kako spomenuti studenti imaju barem osnovno informatičko obrazovanje kako bi bez poteškoća mogli koristiti aplikaciju. Osim studenata kojima je "RiziBizi" namijenjen logička posljedica je kako će i zaposlenici SCVZ-a koristiti aplikaciju kako bi pratili recenzije, brzinu pripreme jela te i same narudžbe koje trebaju pripremiti. Djelatnici na nivou menze trebali samo znati pročitati dospjelu narudžbu iz sustava koju trebaju pripremiti, na narudžbu zapisati broj X-ice studenta te se radi toga ne očekuje nikakva pretjerana informatička pismenost.

## **2.4. Ograničenja**
Kako bi student uopće pristupio "RiziBiziu" pri svakoj prijavi u sustav provjerava se zadovoljava li student sve potrebne preduvjete za jesti u menzi koje sustav provjerava iz međuodnosa sa Studomatom i Srcem. Studenti imaju priliku recenzirati jelo koje su netom konzumirali. Kako bi se spriječila zlouporaba sustava, jednu narudžbu student može recenzirati samo jednom, nadalje u sustavu mora postojati narudžba vezana uz tog studenta za to jelo kako bi student mogao dati recenziju, te ta narudžba ne smije biti starija od 24 sata. Nakon stvaranja recenzije korisnicima se poklanjaju poklon bodovi koje se mogu pretvoriti u kupone. Kuponima će studenti moći platiti narudžbu. Studentu bi se trebao smanjiti saldo kupona prilikom evidentiranja narudžbe plaćene kuponima.  Radi lakše evidencije, aplikacija će omogućiti samo upis narudžbe cijelog menija. Neće biti moguće naručivati pojedine stavke. Svaki student može vidjeti samo svoje narudžbe i status istih dok recenzije može vidjeti svatko.

## **2.5. Pretpostavke i ovisnosti**
Izmjene sustava mogu se dogoditi u slučaju nezadovoljstva studenata nekim od jela tako da se to jelo miče iz sustava. Osim toga ponuda hrane se mijenja svaki dan no osim toga sustav ne bi trebao biti podložan nekim većim promjenama ili zakonskim regulativama.

## **2.6 Ostalo** 
Dodatni aspekti sustava nisu predviđeni.