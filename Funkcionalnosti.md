Neautorizovani korisnici mogu pristupiti Token i User endpoint-u, metod POST.

Autorizacija je odradjena koriscenjem JWT tokena. Za svakog korisnika je definisano koji slucaj koriscenja moze da izvrsi. 
Korisnik moze upravljati svojim nalogom(izmena podataka, brisanje naloga), dodati/obrisati blog, dodati/obrisati komentare. Komentari mogu imati svoje komentare.

Omogucena je manipulacija Kategorijama i Tagovima koje ce korisnici dodati prilikom pravljenja bloga.

Za sve endpointe koji dohvataju zapise, sem komentara, je omogucena pretraga dok je za prikaz svih postova odradjena i paginacija.

Izvrsavanje svakog slucaja koriscenja je belezeno u bazi. Omogucena je detaljna pretraga tih podataka na UseCaseLogs endpointu.
Za potencijalne izuzetke se vracaju adekvatni statusni kodovi.

Validacija je odradjena za dodavanje korisnika, kategorija i tagova, i bloga.
