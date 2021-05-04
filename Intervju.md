# Aplikacija za naplatu električne energije

Korisnički interfejs namijenjen za `User` i `Admin` panele.
Korisnik aplikacije putem SignUp forme kreira svoj nalog na platformi. Potrebne informacije za bazu podataka unutar registracije na aplikaciji su lični podaci (`Ime, Prezime, Username, Password, Spol, Email adresa, Fotografija, Mjerno mjesto(ID brojila)`).

1. Da li je potrebno da korisnik restartuje lozinku?
Lično smatram da treba ostaviti opciju da se manuelno restartuje lozinka korisnika. 
Odnosno, da prethodno korisnik pošalje zahtjev za restartovanje lozinke sa podacima Username i ID električnog brojila.

## User Panel

Na User Panelu će biti jasno naglašen ID Brojila, kao i dva interaktivna buttona. Prvi button odvodi nas na panel plaćanja računa. Gdje se ostavlja korisniku da popuni validne podatke (IZNOS UPLATE, PODACI O KARTIČNOM PLAĆANJU), i ukoliko su podaci validni oni će biti proslijeđeni na Admin Panel.
Još jedna opcija na User Panelu je da se ostavi mogućnost slanja Support Ticketa ili jednostavno ostaviti sugestiju, uložiti žalbu na račun i slično.

## Admin Panel


