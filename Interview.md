# Preview aplikacije:
### Kreiranje:
- Korisnicki racun:
1. Ime i prezime
2. Korisnicko ime
3. Password
4. Datum rodjenja
5. Akademska pozadina
6. Titule

- Dokument:
1. Ime dokumenta
2. Datum kada je uradjen dokument
3. Nauka o kojoj se radi u dokumentu
4. Apstrakt rada

### Korisnici:
Svrha aplikacije je da olaksa dostupnost naucnih radova zajednici. Predvidjeno je da postoje tri vrste usera: Guest, User, Moderator.
- Guest - korisnik koji nije prijavljen i nema kreiran korisnicki racun na aplikacij te ima mogucnost samo citanja radova i komentara.
- User - korisnik koji je kreirao i prijavio se na svoj korisnicki racun. Ima mogucnost citanja, dodavanja i brisanja svojih radova. Takodjer moze dodavati i brisati svoje komentare na druge radove, kao i ocijenjivati druge radove.
- Moderator - jednistveni postojeci korisnicki racun koji dolazi uz aplikaciju. Razlike ovlastenja moderatora u odnosu na prijavljenog korisnika su sljedece:
1. Provjera i odobravanje prikaza dokumenata koje su korisnici dodali (Ovim nacinom bi se izbjeglo dodavanje bezveznih i nevezanih dokumenata).
2. Brisanje svojih i korisnikovih komentara i dokumenata.
3. Davanje drugim prijavljenim korisnicima navedena ovlastenja.

### Nacin rada aplikacije:
Rad treba biti u PDF formatu da bi se mogao dodati u aplikaciju, u suprotnom uopste nece biti proslijedjeni moderatoru na provjeru.
Svakom radu ce biti dodijeljen jedinstveni ID broj prilikom odobravanja od strane moderatora.
Primarno su dostupni svi radovi svima, medjutim to ce se moci promjeniti nakon odobravanja rada.
Predvidjeno je da aplikacija takodjer sadrzi i search bar gdje se mogu traziti radovi po imenu ili njihovom jedinstvenom ID.
Pokretanjem aplikacije, rad zapocinje u pocetnoj stranici u kojoj se nalaze najbolje ocijenjeni radovi iz nasumicnih nauka.
Prilikom otvaranja nekog rada pojavljuje se prikaz detalja koje sadrzi dokument, attachment tog rada i naziv autora na koji ce se klikom moci otvoritil profil tog korisnika gdje ce biti njegovi javni podaci biti dostupni kao i njegovi radovi.

# Pitanja:
1. Da li je uredu ovaj sistem sa tri vrste korisnika ili bi trebalo dodati jos neku kategoriju prijave?
2. Da li treba podrzati mogucnost prikazivanja dokumenata kroz aplikaciju? 
3. Da li je potrebno dodati vise pocetnih moderatora?
4. Da li je uredu da moderator moze proglasavati druge korisnike moderatorima?
5. Da li treba autoru omoguciti da odabere prikaz radova i njegovih podataka samo prijavljenim korisnicima ili nikome?
6. Da li treba da dokumenti sadrze path lokalno do datoteka ili treba koristiti url?
7. Da li treba omoguciti moderatoru da moze poslati privatni komentar ukoliko je rad odbijen.
8. Da li je potrebno kreirati pocetnu stranicu u kojoj ce se izbacivati najbolje ocijenjeni radovi u nasumicnim naukama?

# Odgovori:

1. Sistem sa tri vrste korisnika je idealan za ovu vrstu aplikacije.
2. Smatram da je dovoljna mogućnost download-ovanja pdf dokumenta, ali vi svakako ovo uradite po svom izboru.
3. Ne, za početak je dovoljan jedan moderator.
4. Za ovu svrhu neka postoji samo jedan moderator, koji ipak neće moći dodjeljivati takva parva drugim korisnicima.
5. Autoru treba ostaviti na izbor da odluči da li će neki dokument biti javan ili privatan. Kada su u pitanju prijavljeni korisnici i guest korisnici, eventualna razlika može biti u tome što guest korisnik nema pravo download-ovanja dokumenta. 
7. Da, dobra ideja je da moderator ostavlja privatne komentare.
8. Da, poželjno je da se na početnoj stranici nalaze najbolje ocijenjeni radovi. 
