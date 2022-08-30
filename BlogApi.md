O projektu : Projekat predstavlja web API koji bi sluzio Blog aplikaciji. Pokrivene su najbitnije funkcionalnosti koje blog treba da ima. Za koriscenje aplikacije je neophodno da je korisnik ulogovan.

Solution je razdvojen u posebne celine : Domain, DataAccess, Application, Implementation i API.

Korisceni jezici : C#
Framework : ASP.NET, EntityFramework
Biblioteke : BCrypt.NET, FluentValidation..

Swagger specifikacija dostupna na /swagger

Koriscen je Code first pristup i kroz isti omoguceni su inicijalni podaci koji omogucuju testiranje endpointa.

Dostupni korisnici su : 
username:admin, password:Sifra1! koji moze izvrsiti sve slucajeve koriscenja
username:mark86, password:Sifra1! - korisnik sa dosta vise privilegija
username:elenore86, password:Sifra1 kojoj su dostupni kreiranje/izmena/brisanje naloga i prikaz svih blogova/jednog bloga

ConnectionString se moze izmeniti kroz BlogContext.cs




