<img src="https://github.com/user-attachments/assets/f4b0c8a8-55cb-4e9e-b1b8-2335c5b81bdc" >

# Inleiding mongodb

MongoDB is een database waar je zeer makkelijk en snel je data kan vinden en opslaan. MongoDB is ook een NoSQL database, dat betekent dat je geen tabellen of regels nodig hebt zoals een SQL database. Maar hoe slaat die dan wel op? De data die je aan MongoDB geeft wordt opgeslagen als een JSON, zo lijkt het toch, maar MongoDB noemt het BSON. Dit zorgt ervoor dat het heel handig is voor developers omdat je niet als eerst allemaal strikte structuren en links hoeft te maken, je kunt je data erin steken hoe jij het wilt. Het is heel populair bij webapplicaties en apps die snel data erin steken, omdat het makkelijk grote hoeveelheden data aankan. Je kunt ook makkelijk collecties aanmaken. Een voordeel is dus ook dat je geen rekening moet houden met complexe relaties in je database en dat moet bij SQL wel. Het is ook makkelijk te gebruiken met Docker/Docker Compose zoals ik nu doe. Een ander voordeel van MongoDB is dat het super goed werkt met een grote hoeveelheid data. Dit betekent dus als je app ineens heel veel mensen heeft dat de database niet overloopt met data. MongoDB kan dit dus zonder problemen aan. Dit komt omdat de database over meerdere servers draait waardoor de data verdeeld wordt, ze noemen dit sharding. Het is ook heel flexibel als je data ineens verandert, je hoeft niet je hele structuur om te gooien zoals bij SQL, je voegt gewoon een nieuw veld toe aan je document.

# Praktische toepassingen 

De database wordt vaak gebruikt voor de snelheid, flexibiliteit en schaalbaarheid, bijvoorbeeld bij webapplicaties waar de gebruikers veel data opslaan of ophalen. Omdat MongoDB super goed werkt met grote hoeveelheden ongestructureerde data, wordt het dus vaak gebruikt bij sociale media apps. Een andere toepassing is tijdelijke data opslaan die snel beschikbaar moet zijn.

# Instalatie MongoDB via Docker

**Stap 1. Zorg dat je Docker Desktop hebt geïnstalleerd**

Heb je dit nog niet? Ga dan terug naar het begin van de Docker wiki en volg daar de stappen voor de installatie van Docker Desktop.

**Stap 2. Zoek je MongoDB image**

Je kan veel kant-en-klare MongoDB images vinden via Docker Hub.
Bijvoorbeeld: https://hub.docker.com/_/mongo

**Stap 3. Download en start de MongoDB container**

Gebruik bijvoorbeeld dit commando om de MongoDB container te downloaden en te starten:

docker run -d --name mongodb -p 27017:27017 mongo

<img src="https://github.com/user-attachments/assets/8db66506-6832-43dd-94fb-1f9cf05fa697" >

* -d: Run in de achtergrond 

* --name mongodb: geeft de container de naam mongodb

* -p 27017:27017: Zet de poort van je localhost op 27017

* mongo: gebruikt de image met naam mongo 

**Stap 4. Container stoppen**

Command: docker stop mongodb

<img src="https://github.com/user-attachments/assets/b5dd419d-2cca-4447-8dec-7d8a7df37a71">

Stopt de actieve MongoDB container.

**Stap 5. Container terug opstarten**

<img src="https://github.com/user-attachments/assets/435b68fc-7421-474b-8c45-a08c5273c645">

**Stap 6. Container verwijderen**

<img src="https://github.com/user-attachments/assets/f781ca21-895f-46a8-be4e-e37a9df2aefc">

# Gebruik van Docker volumes voor data die blijft 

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















