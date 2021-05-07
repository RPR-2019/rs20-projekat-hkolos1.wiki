# 🔌Aplikacija za naplatu električne energije⚡

Korisnički interfejs će biti namijenjen za korisnike putem `UserPanel` i za uposlenike putem `AdminPanel`
Korisnik aplikacije putem SignUp forme kreira svoj nalog na platformi. Potrebne informacije za bazu podataka unutar registracije na aplikaciji su lični podaci `Ime, Prezime, Username, Password, Spol, Email adresa, Fotografija, Mjerno mjesto(ID brojila)`

1. Da li je potrebno da korisnik restartuje lozinku?
Lično smatram da treba ostaviti opciju da se manuelno restartuje lozinka korisnika. 
Odnosno, da prethodno korisnik pošalje zahtjev za restartovanje lozinke sa podacima `Username` i `ID električnog brojila`, te putem `AdminPanel` se korisniku može restartovati lozinka za pristup aplikaciji.

## User Panel👤

Na User Panelu će biti jasno naglašen ID Brojila, kao i dva interaktivna buttona. Prvi button odvodi nas na panel plaćanja računa, gdje se ostavlja korisniku da popuni validne podatke `IZNOS UPLATE, PODACI O KARTIČNOM PLAĆANJU`, i ukoliko su podaci validni oni će biti proslijeđeni na `Admin Panel`.
Još jedna opcija na `User Panelu` je da se ostavi mogućnost slanja Support Ticketa ili jednostavno ostavi sugestija, uloži žalba na račun i slično.

## Admin Panel👨‍✈️

Na Admin Panelu su planirana četiri interaktivna buttona na dashboardu. 
`Prvi button` vodi do ekrana gdje se uplata računa za električnu energiju odobrava i skladišti u bazu podataka. 
`Drugi button` je namijenjen za dodavanje i slanje novih računa korisnicima upisivanjem `ID Brojila korisnika`, potom automatskim putem `formule za računanje potrošnje električne energije`(Formula za računanje tarife i potrošnje izražene u mjernjoj jednici kWh/BAM), potom unose se podaci sa mjernog mjesta i sama tarifa, gdje dobijamo mjesečni račun u valuti BAM.
`Treći buton` nas vodi do ekrana gdje se skladište neplaćeni računi od strane korisnika, ukoliko nisu izvršili svoje obaveze prema kompaniji koja isporučuje električnu energiju, te ih na taj način možemo obavijestiti o neizmirenim dugovanjima.
`Četvrti button` nas vodi do ekrana koji je namijenjen za monitorning feedbacka korisnika, sugestija, žalbi, kao i izvršavanje Support Ticketa.

1. Plaćanje računa sa bilo koje udaljenosti (pogodno u vremenima pandemije izazvane virusom _COVID-19_).
2. Prijateljski nastrojen korisnički interfejs, znatno olakšan koji mogu koristiti i korisnici treće životne dobi.
3. Tehnologije koje sam planirao koristiti: **JavaFX, SQLite i CSS.**

**P.S. Obzirom da će ovo biti akademski projekat, nisam planirao raditi na zaštiti podataka.**

### Odgovori na pitanja:

1. Za prvo pitanje je vrlo dobra zamisao ona koju ste i sami predložili, pa u skladu s tim neću dodavati neke nove zahtjeve po tom pitanju.

User panel i Admin panel su jako dobro osmišljeni. Savjetujem da user panel bude što jednostavniji za upotrebu, kako bi odgovarao i korisnicima koji nisu na visokom nivou informatičke pismenosti.



