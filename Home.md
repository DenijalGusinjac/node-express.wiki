Welcome to the node-express wiki!

# Struktura Foldera
"public" koristio za css js icone itd
"routes" koristio za rutiranje s tim da u njemu su posebno sub folderi za rutiranje usera i admin profila
"views" koristio za view filove
"db" koristio za spasavanje migracija i seedova

db.js za kreiranje konekcije sa bazom
app.js za inicializaciju svih paketa itd
.env koristit za konekciju sa bazom 

# Migracije i Seedovi
Se nalaze u folderu db/migration, seeds se nalazi u folderu db/seeds ispred svakog seeda je redni broj po kojem treba seedat.

# Admin user
Se kreira pomocu seeda, a njegovi login podatci su:
* username: admin@admin.com
* password: admin1234

# Nisam stigao uraditi
* Validacije prilikom unosa istog emaila pri registraciji.
* Error poruke prilikom logina.
* Ukoliko probate uzeti ispit sa userom a nema questiona stranica ce puci.

# Poboljsanja
* Baza bi se mogla i bolje postaviti tako da tabela pages bude many to many iz razloga da razliciti upitnici mogu imati isti set pitanja, isto tako i sa tabelom questions tako da bi razlicite stranice mogle birati ista pitanja.
* Takoder ubacivanjem jednog od front-end frameworka i ajax pozive na validacije.






