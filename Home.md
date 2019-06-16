Tema: MovieApp

Aplikacija predstavlja online pregledanje i rezervisanje filmova(Videoteka). Sve Crud operacije radi admin. U Api se mogu pregledati filmovi po filterima za zanr, godinu, reziseru.Kada korisnik rezervise film, na email adresu mu stize poruka da je uspesno rezervisan film i vreme do kada mora da vrati isti. Pomocu Cataloga,korisnik moze da pregleda sve filmove po vrsti zanrova. Kada se rezervise film, broj dostupnih filmova se smanjuje za jedan. U Api-iju se vrsi pretraga filmova, direktora po filterima. Postoje odredjen broj definisanih zanrova i nema mogucnost menjanja istih. Svaki film moze imati jedan ili vise zanrova. Prilikom svakog unosa ili update-a imam serversku validaciju da li su zadovoljeni kriterijumi za unos odnosno izmenu. Takodje paginacija postoji za pregled filmova(koliko filmova po strani zelimo da prikazemo,i da se pozicioniramo na koju cemo stranu). Dizajn baze podataka radjen preko code first pristupa sa svim konfiguracijama i migracijama. U kontrolerima Api-ja prikazano je vracanje svih statusnih kodova sa odredjenim porukama. Swagger specifikacija je uradjena za sve CRUD operacije kontrolera. U Web aplikaciji sam odradio CRUD operacije nad dva kljucna elementa a to su Movies i Reservations.

Dijagram baze podataka: 
![Dijagram baze podataka](https://i.postimg.cc/LsMcPhHT/Dijagram-Baze-Podataka.png) -> na ovom linku se nalazi slika dijagrama baze podataka

Argitektura:
Napravio sam prvo Class Library - Domain(u njemu se nalazi svi potrebni entiteti. To je najbitnije deo posto ne zavisi ni od koga).
Class Library - EfDataAcces(u njemu se nalazi DbCOntext,Konfiguracije i Migracije)
Class Library - Application(u njemu se nalaze folderi: DTO(objekti za prenos podataka),Exceptions,Searches(za pretragu po odredjenim filterima), Interfaces(u njemu se nalaze dva bazna interfejsa, jedan sto vraca rezultat i jedan sto ne vraca, i na osnovu njih pravimo ostale potrebne interfejse), Commands(u njemu se nalaze interfejsi koji nasledjuju jedan od 2 bazna interfejsa))
Class Library - EfCommands (u njemu se nalaze klase za implementaciju interfejsa)
Napravio sam folder Applications u kome se nalaze Api i Web aplikacija.

//NAPOMENA: Autorizacija mi ne radi,pravi mi problem sa enkripcijom i dekripijom,probao sam da napravim fejk objekat nekog usera kao Vi,ali opet mi gresku izbacivalo,tako da sam zakomentarisao taj deo za autorizaciju.