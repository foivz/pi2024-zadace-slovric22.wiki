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

# **3.FUNKCIONALNI ZAHTJEVI**
|**Identifikator**| **FZ-1** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti pristup samo studentima koji imaju ostvarene preduvjete. | 
|**Obrazloženje**|"RiziBizi" mogu koristiti samo studenti koji imaju prava na korištenje menze kako ostatak studenata pa čak i građana ne bi mogli zloupotrebljavati funkcije programa, a te podatke dohvaća iz Srca i Studomata.|
|**Način provjere**|Prijava studenata preko korisničkog računa koji je zadovoljio sve preduvjete treba rezultirati uspješnom prijavom dok prijava pomoću korisničkog računa koji te uvjete ne ispunjava treba rezultirati greškom i vraćanjem na stranicu za registraciju.|
|**Prioritet [1-5]**|1|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-2** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti stvaranje narudžbe. | 
|**Obrazloženje**|Studenti prijavljeni u "RiziBizi" moraju imati mogućnost unijeti narudžbe u vrijeme koje je predviđeno za iste. Student bira jedan od ponuđenih menija te unosi broj X-ice kako bi se narudžba mogla identificirati.|
|**Način provjere**|Student unosi narudžbu u "RiziBizi" te radnik menze provjerava je li narudžba stigla, a u slučaju potvrdnog odgovora radnik dalje potvrđuje identitet studenta pomoću broja X-ice.|
|**Prioritet [1-5]**|1|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-3** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti pregled povijesti zadnjih deset narudžbi studenta. | 
|**Obrazloženje**|"RiziBizi" treba biti u mogućnosti pohraniti posljednjih deset narudžbi pojedinog studenta. Na zahtjev studenta "RiziBizi" ispisuje deset posljednjih pohranjenih narudžbi.|
|**Način provjere**|Student zapisuje deset narudžbi te traži od "RiziBizi"-a da ispiše te narudžbe. Sustav je funkcionalan ako je ispis istinit.|
|**Prioritet [1-5]**|3|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-4** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti prikaz prosječnog tjednog broja obroka. | 
|**Obrazloženje**|"RiziBizi" na zahtjev studenta prikazuje statistički prikaz prosjeka tjednog broja obroka pomoću kojeg student može pratiti količinu unosa hrane po tjednoj bazi.|
|**Način provjere**|Student u tjednu kupi x broj obroka te se taj broj dijeli sa sedam. Ako je računica točna sustav je funkcionalan.|
|**Prioritet [1-5]**|4|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-5** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti unos recenzije. | 
|**Obrazloženje**|"RiziBizi" treba imati poseban sustav za recenzije u kojem student ima mogućnost ocijeniti jelo po okusu i količini. Osim ocjene (1-5) student može ostaviti komentar ispod recenzije.|
|**Način provjere**|Student ostavlja recenziju pod odabranim jelom. Recenzija treba biti točno ispisana i ispod pravilnog jela kako bi sustav bio funkcionalan.|
|**Prioritet [1-5]**|2|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-6** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti ispis broja X-ice. | 
|**Obrazloženje**|S obzirom kako se broj X-ice vrlo rijetko koristi jer je u većini slučajeva on automatiziran, velika olakšica studentima bio bi ispis broja X-ice. Na zahtjev studenta "RiziBizi" ispisuje traženi broj.|
|**Način provjere**|Student traži ispis broja X-ice te ispisani broj mora odgovarati broju na X-ici kako bi sustav bio funkcionalan.|
|**Prioritet [1-5]**|5|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-7** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti prikaz najčešćih narudžbi jednog studenta. | 
|**Obrazloženje**|"RiziBizi" na zahtjev studenta ispisuje postotak ušestalosti naručivanja određenih obroka poredanih od najučestalijih prema najrjeđem.|
|**Način provjere**|Student naruči deset obroka od kojih je pet istih (npr. meni_bečki) dok je ostalih pet svaki različit. Ako je računica dobra i dobro prikazana u postotcima tada je sustav funkcionalan.|
|**Prioritet [1-5]**|4|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-8** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti ispis izvještaja najpopularnijih obroka. | 
|**Obrazloženje**|"RiziBizi" na zahtjev SCVZ-a mora ispisati popis sa svim obrocima koji su prodani poredanih od najpopularnijih do najnepopularnijih s njihovom količinom.|
|**Način provjere**|Radnik provjerava broj prodanih obroka te ako potvrdi popis koji sustav ispiše onda je on funkcionalan.|
|**Prioritet [1-5]**|2|
|**Izvor/Porijeklo**|SCVZ|

|**Identifikator**| **FZ-9** |
|-------------|------------|
|**Zahtjev**|Sustav će omogućiti automatsko brisanje jela iz ponude ako ne zadovoljavaju određene uvjete. | 
|**Obrazloženje**|"RiziBizi" treba prepoznati koja jela imaju previše negativnih ocjena te ista automatski izbrisati iz ponude. Također će ograničiti broj narudžbi nekog jela tako da ako to jelo ima više od određenih x broja narudžbi tada "RiziBizi" onemogućava daljnje narudžbe toga jela.|
|**Način provjere**|Neko jelo ocijenimo negativnom ocjenom x puta koliko je taj x određen. Ako se jelo izbriše taj dio sustava je funkcionalan. SCVZ odredi granicu na narudžbe jednog jela te naručimo više od dozvoljenog broja. Ako sustav ograniči i ne dopusti narudžbu onda je taj dio sustava funkcionalan. |
|**Prioritet [1-5]**|1|
|**Izvor/Porijeklo**|SCVZ|

## **3.1 Dinamika realizacije zahtjeva (engl. Apportioning of requirements)**
U inicijalnoj verziji softvera bit će potpuno realizirani svi zahtjevi s prioritetima 1, 2 i 3 dok će ostali zahtjevi biti djelomično odrađeni s prostorom za popravkama i nadogradnjama na iste.

# **4. NEFUNKCIONALNI ZAHTJEVI** 
## **4.1. Izgled softvera**
**NFZ-1** - Sustav će se koristiti grafičkim sučeljem.

## **4.2. Upotrebljivost softvera**
**NFZ-2** - Sustav će koristiti automatsku dopunu riječi kako bi se proces ubrzao.

**NFZ-3** - Sustav će koristiti slike obroka kako bi se rad slabovidnim olakšao.

##  **4.3 Performanse softvera**
**NFZ-4** - Sustav će biti otključan samo za radno vrijeme menze.

##  **4.4 Izvođenje softvera i okruženje**
**NFZ-5** - Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.

## **4.5 Sigurnost i privatnost**
**NFZ-6** - Sustav će omogućiti prijavu samo studentima koji su ispunili preduvjete korištenja sustava.

## **4.6 Ostalo**
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

# **5. SKICE ZASLONA**
## **5.1.Skica zaslona za prijavu u sustav**
![Pi1](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/691ee2bc-318f-4c3c-a168-12839d9a287d)

## **5.2 Skica izvještaja najpopularnijih jela**
![Pi2 (1)](https://github.com/foivz/pi2024-zadace-slovric22/assets/162331911/1cc07cba-bddb-4ed3-b1cf-fa1799b9ee77)

