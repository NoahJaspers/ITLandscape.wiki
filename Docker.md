<img src="https://github.com/user-attachments/assets/60c03de8-792d-4523-b158-e5124296c128" >

## **Inleiding Docker**
Docker is een software waar gebruikers makkelijk en eigen applicatie kunnen maken en verpakken op een veilige manier. Het helpt developers om een applicatie te maken zonder zich zorgen te maken over de besturingssystemen en hardware. Met Docker kunnen applicaties draaien in containers, een soort visueel doosje waarin alle bestanden zijn opgenomen in een image. Dit betekent dat een container niet kan draaien zonder een image. Een image is een soort blueprint voor de container en bevat alles wat nodig is voor de applicatie te runnen. Zodra het image is aangemaakt, kan het worden gedeeld en op verschillende machines worden uitgevoerd zonder dat er extra configuratie of installatie van afhankelijkheden nodig is. Dit zorgt ook voor stabiliteit, veiligheid en flexibiliteit. Dit maakt het niet alleen makkelijker voor developers, maar ook voor bedrijven om hun software sneller en makkelijker te deployen. Daarnaast zorgt Docker ervoor dat verschillende applicaties op dezelfde machine kunnen runnen zonder elkaar te storen, omdat elke container zijn eigen omgeving heeft. Dit maakt het ook veiliger omdat bugs in één container geen invloed hebben op elkaar. Ook is het handig om Docker Hub te gebruiken, daar staan al kant-en-klare images klaar voor jou. Zo gaat het developen en testen van de applicaties nog sneller gaan.

## Installatie- Instructies  
<img src="https://github.com/user-attachments/assets/f092459e-4d11-4fa1-9416-1f3ba2f9cf33" width="800" height="550">

**Stap 1** 

Klik op download docker desktop en daarna op download for Windows  

**Stap 2**

Klik de installatie file open en dan klik je als een shortcut app icon wilt daarna klik op volgende en dan gaat hij docker desktop installeren 

<img src="https://github.com/user-attachments/assets/34e43192-c763-4fd0-ad7b-b8b8c3083763" width="800" height="550">

## Basis commands 
**1. Als je met de commands wilt beginnen moet je eerst navigeren naar de dockerfile in je VS code dit doe je met "cd"**

<img src="https://github.com/user-attachments/assets/325abe14-40a3-4ece-ae74-a264991ab983" >

**2. Voor de zekerheid kan je altijd eerst inloggen op docker met docker login –u <username>**

<img src="https://github.com/user-attachments/assets/ee96327f-6026-490a-81b8-68b371430e5a" >
* Voor dan je wachtwoord in 

**3. de basis commands zijn docker run -dp 80:80 docker/getting-started**
<img src="https://github.com/user-attachments/assets/b53929e0-b8b7-45ad-b60c-48a95c69080a" >

* docker run staat voor een container aant maken op basis van een image 

* -d staat voor detached mode dit betekent dat word gestart op de achtergrond en zo word te terminal niet bezet gehouden 

* -p staat voor port mapping dit betekent dat hij poort 80 van de container mapt met de poort80 van de host

* docker/getting-started word verwezen naar een image getting-started 

**4.docker build –t [naam van de image]**

<img src="https://github.com/user-attachments/assets/46f0d40e-dd2c-44ef-a9b0-e57b12a1a38a" width="600" height="400">

* Dit is voor het aanmaken van image
* -t is voor de image een naam te geven
* de . is om te zeggen maak het in de huidige folder 

**5. docker ps**

<img src="https://github.com/user-attachments/assets/8348709d-c84f-4464-b3bf-8754d7320b1f" >

* Hier kan je alle containers zien die actief zijn 

* Dit is vooral nodig voor de container id te weten 

* docker ps -all Dit is voor alle containers ook de genen die niet actief zijn

**6. docker stop <container_id>**

<img src="https://github.com/user-attachments/assets/44561abc-b5a0-486f-a4d5-4a71f06ea420" >

* Deze command zet de container op stop dit betekent dat de container niet meer actief is 

**7. Docker rm <container_id>**

<img src="https://github.com/user-attachments/assets/82cd492a-8ddb-4233-80be-5c5466052578" >

* Deze verwijderd hem helemaal 

**8. Docker --version**

<img src="https://github.com/user-attachments/assets/16006197-742e-471b-a26f-92455720897f" >

* Haalt de versie van je docker op 

**9. docker run <image-naam>**

<img src="https://github.com/user-attachments/assets/cb6bb129-f656-4b68-a3ab-eb773e00c608" >

**10.docker logs <container-id>**

<img src="https://github.com/user-attachments/assets/35be3c9a-652a-46bc-8325-3ee75eb47360" >

## Dockerfile

Een dockerfile is een script van instructies voor een image te maken.

De volgende instructies zitten er in 

<img src="https://github.com/user-attachments/assets/a74cf45b-1c33-4ab2-823f-4a9648b45d05" >

* FROM node:18: is de basis image met versie 18

* WORDKIR /app: Dit betekent dat alle commandos in de app map word  uitgevoerd 

* COPY package.json: Dit kopieert het bestand van je computer naar de container

* RUN nmp install: Dit installeert Node.js

*COPY . .: Kopieert alles uit de huidige map naar de huidige workdir in de container

- De eerst . is je lokale map

- De tweede . is de bestemming in de container dit is de workdir

* CMD ["node", "server.js"]: Dit commando zegt start de container en voer node, server.js uit

## DockerCompose
Dit is een tool waar meerdere containers tegelijk kunnen beheren en opzetten met file en dat is de docker-compose.yml. Je kunt applicaties bouwen met meerdere diensten zoals een database en een backend. Het wordt meestal gebruikt voor te ontwikkelen en testen omdat het proces van het beheren van verschillende containers makkelijker is. Je moet nu ook niet meer via de commands werken zoals docker run, alle services en instellingen zitten al in de docker-compose file. Om deze file te starten doe je het commando docker compose up. Met compose hoef je ook maar één file te maken waarin je alles zet wat je app nodig heeft zoals poorten, netwerken en de image die hij moet starten. Hierdoor is het makkelijker om je project klaar te zetten en andere developers kunnen juist dezelfde docker-compose.yml file gebruiken zonder iets aan te passen. Je kan ook makkelijk containers stoppen met docker compose down, zo is je hele container offline. Docker compose maakt het ook heel makkelijk om moeilijkere apps te testen zonder dat je alle containers zelf moet opstarten of linken.

Een Docker-compose.yml file

<img src="https://github.com/user-attachments/assets/5a516b77-70d2-4f7c-b19c-617ec710e4ab" >

* image: node:18-alpine: Gebruikt de node.js 18 alpine image 

*command: sh -c "yarn install && yarn run dev": Dit zorgt ervoor dat hij yarn installeert en daarna de ontwikkelomgeving opstart 

* Ports 3000:3000: Dit betekent dat het runt op poort 3000 

* working_dir: /app: Dit betekent dat app de werkfolder is 

* volumes: ./:/app: Dit betekent dat wijzigingen die je lokaal maakt in je project meteen zichtbaar zijn in de container.

* environment: Hier worden de variabelen gedefinieerd die de applicatie heelpen om verbinding te maken met de sql db
> MYSQL_HOST: Dit geeft aan date de database zich bevind in de mysql container 

> MYSQL_USER, MYSQL_PASSWORD, MYSQL_DB: Dit is voor de login van de databse

* image: mysql:8.0: Dit is de image dat word gebruikt 

* volumes: - todo-mysql-data: **volume** zorgt ervoor dat de data in de container een opslag heeft. **todo-mysql-data** is de naam van de volume. 

Dus hier word een applicatie aangemaakt met een database aan 











