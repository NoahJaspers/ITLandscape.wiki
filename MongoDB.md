# Inleiding mongodb

MongoDB is een database waar je zeer makkelijk en snel je data kan vinden en opslaan. MongoDB is ook een NoSQL database dat betekent dat je geen tabellen of regels nodig hebt zoals een SQL database. Maar hoe slaat die dan wel op? De data die je aan MongoDB geeft wordt opgeslagen als een JSON zo lijkt het toch maar MongoDB noemt het BSON. Dit zorgt ervoor dat het heel handig is voor developers omdat je niet als eerst allemaal strikte structuren en links hoeft te maken, je kunt je data erin steken hoe jij het wilt. Het is heel populair bij webapplicaties en apps die snel data erin steken, omdat het makkelijk grote hoeveelheden data aankan. Je kunt ook makkelijk collecties. Een voordeel is dus ook dat je geen rekening moet maken met complexe relaties in je database en dat moet bij SQL wel. Het is ook makkelijk te gebruiken met Docker/Docker Compose zoals ik nu doe. Een ander voordeel van MongoDB is dat het super goed werkt met een grote hoeveelheid data. Dit betekent dus als je app ineens heel veel mensen heeft dat de database niet overvloeit met data. MongoDB kan dit dus zonder problemen aan. Dit komt omdat de database over meerdere servers draait waardoor de data verdeeld wordt, ze noemen dit sharding. Het is ook heel flexibel als je data ineens verandert, je hoeft niet je hele structuur om te gooien zoals bij SQL, je voegt gewoon een nieuw veld toe aan je document.

# Praktische toepassingen 

De database wordt vaak gebruikt voor de snelheid, flexibiliteit en schaalbaarheid, bijvoorbeeld bij webapplicaties waar de gebruikers veel data opslaan of ophalen. Omdat MongoDB super goed werkt met grote hoeveelheden ongestructureerde data wordt het dus vaak gebruikt bij sociale media apps. Een andere toepassing is tijdelijke data opslaan die snel beschikbaar moet zijn.

# Instalatie MongoDB via Docker

**Stap 1. Zorg dat je de Docker desktop hebt geïnstalleerd**

Heb je dit nog niet? Ga dan terug naar het begin van de Docker wiki en volg daar de stappen voor de installatie van Docker Desktop.

**Stap 2. Zoek je MongoDB image**

Je kan veel kant-en-klare MongoDB images vinden via Docker Hub.
Bijvoorbeeld: https://hub.docker.com/_/mongo

**Stap 3. Download en start de MongoDB container**

Gebruik bevoordeeld commando om de MongoDB container te downloaden en te starten:

docker run -d --name mongodb -p 27017:27017 mongo




