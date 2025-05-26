<img src="https://github.com/user-attachments/assets/f4b0c8a8-55cb-4e9e-b1b8-2335c5b81bdc" >

# Inleiding MongoDB

MongoDB is een database waar je zeer makkelijk en snel je data kan vinden en opslaan. MongoDB is ook een NoSQL database, dat betekent dat je geen tabellen of regels nodig hebt zoals een SQL database. Maar hoe slaat die dan wel op? De data die je aan MongoDB geeft wordt opgeslagen als een JSON, zo lijkt het toch, maar MongoDB noemt het BSON. Dit zorgt ervoor dat het heel handig is voor developers omdat je niet als eerst allemaal strikte structuren en links hoeft te maken, je kunt je data erin steken hoe jij het wilt. Het is heel populair bij webapplicaties en apps die snel data erin steken, omdat het makkelijk grote hoeveelheden data aankan. Je kunt ook makkelijk collecties aanmaken. Een voordeel is dus ook dat je geen rekening moet houden met complexe relaties in je database en dat moet bij SQL wel. Het is ook makkelijk te gebruiken met Docker/Docker Compose zoals ik nu doe. Een ander voordeel van MongoDB is dat het super goed werkt met een grote hoeveelheid data. Dit betekent dus als je app ineens heel veel mensen heeft dat de database niet overloopt met data. MongoDB kan dit dus zonder problemen aan. Dit komt omdat de database over meerdere servers draait waardoor de data verdeeld wordt, ze noemen dit sharding. Het is ook heel flexibel als je data ineens verandert, je hoeft niet je hele structuur om te gooien zoals bij SQL, je voegt gewoon een nieuw veld toe aan je document.

# Praktische toepassingen 

De database wordt vaak gebruikt voor de snelheid, flexibiliteit en schaalbaarheid, bijvoorbeeld bij webapplicaties waar de gebruikers veel data opslaan of ophalen. Omdat MongoDB super goed werkt met grote hoeveelheden ongestructureerde data, wordt het dus vaak gebruikt bij sociale media apps. Een andere toepassing is tijdelijke data opslaan die snel beschikbaar moet zijn.

# Instalatie MongoDB via Docker Compose

**Voorbereiding**


Zorg dat Docker en Docker Compose geïnstalleerd zijn. Nog niet? Check dan eerst het [Docker installatie-gedeelte](https://github.com/NoahJaspers/ITLandscape/wiki/MongoDB/_edit#).

**Docker Compose bestand (voorbeeld)**

<img src="https://github.com/user-attachments/assets/26ce06e9-fe79-4273-bae7-fe7d0209192e">

* Mongo: image: mongo:latest 
> Haalt de nieuwste versie van MongoDB op vanuit Docker Hub

* container_name: mongodb
> Naam van de container

* restart: always
> Herstart de container automatisch als de container crasht of de computer herstart

* ports:- "27017:27017"
> De lokale poort waar je kan verbinden

*environment:
     - MONGO_INITDB_ROOT_USERNAME: root
     - MONGO_INITDB_ROOT_PASSWORD: example
> Hier stel je de authenticatie voor je database

*    volumes:
      - mongo-data:/data/db

*   mongo-express:
    - image: mongo-express
    - container_name: mongo-express
    - restart: always
> Mongo Express service: Dit is een eenvoudige webinteface waarmee je MongoDB via je browser kunt beheren

* Poort:
       - "8081:8081"
> De lokale poort voor deze interface is op localhost: 8081

> DE data wordt permanent bewaard in deze file zodat je geen data kwijt speelt
**Commands**

<img src="https://github.com/user-attachments/assets/c270db08-79c0-4d55-a965-45cce9bd7080">
 
* Start alles op in de achtergrond:

<img src="https://github.com/user-attachments/assets/0f80d4b0-5b2f-4329-aa4a-b0139ab5c7d7">

* Stop en verwijder container

# Gebruik van Docker volumes 

**Als je je MongoDB verwijdert zonder je volumes, verlies je al je data. Maar je kan via volumes die data bijhouden en dat doe je zo.**

command: docker volume create mongodbdate

<img src="https://github.com/user-attachments/assets/ec313b9f-b2ea-4af5-abe7-982de13f07ef">

Hier zie je hoe je een volume aanmaakt met de naam mongodbdata

**Alle data die de MongoDB krijgt wordt opgeslagen in de map /data/db**

Command: docker run -d --name mongodb -p 27017:27017 -v mongodbdata:/data/db mongo
<img src="https://github.com/user-attachments/assets/03eccf4c-0913-4335-9f8a-ece54b0c469d">

* /data/db is de folder waar nu alles word in opgeslagen

# Authenticatie inschakelen in MongoDB

Voor een login te maken op je container moet je wel de oude container stoppen, verwijderen en een nieuwe aanmaken met dit commando: **docker run -d --name mongodb-secure -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=user-e MONGO_INITDB_ROOT_PASSWORD=password mongo**

<img src="https://github.com/user-attachments/assets/f35ab116-9531-4744-b0bd-4fe964ed80dc">

* Je moet dan wel de user en password veranderen hoe dat jij het wilt

# MangoDB compass 

Met MongoDB Compass kan je makkelijk en visueel je database beheren. In dit deeltje leg ik het stappenplan uit.

**Stap 1. Download en installeer MongoDB Compass**

* Dowload MongoDB via deze link: https://www.mongodb.com/try/download/compass

**Stap 2. Start Compass en maak je connectie met de databank**

* Open MongoDB Compass en klik op New Connection 

* Je ziet dit scherm nu normaal

<img src="https://github.com/user-attachments/assets/93268d39-3a4d-4cb9-b84a-f8af82edc34c">

**Stap 3. Vul de connection string correct in**

* Zonder login: mongodb://localhost:27017

* Met login: mongodb://admin:secret@localhost:27017

admin is de gebruikersnaam en secret is je password

**Stap 4. Connect**

* Klik op connect 

* Als alles goed is ingesteld,zie je nu je database in de GUI















