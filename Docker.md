## **Inleiding Docker**
Docker is een software waar gebruikers makkelijk en eigen applicatie kunnen maken en verpakken op een veilige manier. Het helpt developers om een applicatie te maken zonder zorgen te maken over de besturingssystemen en hardware. Met docker kunnen applicaties draaien in container een soort visueel doosje waarin alle bestanden zijn opgenomen in een images. Dit betekent dat een container niet kan draaien zonder een image. Een image is een soort bleuprint voor de container en bevat alles wat nodig is voor de applicatie te runnen. Zodra het image is aangemaakt, kan het worden gedeeld en op verschillende machines worden uitgevoerd zonder dat er extra configuratie of installatie van afhankelijkheden nodig is. 

## Installatie- Instructies  
<img src="https://github.com/user-attachments/assets/f092459e-4d11-4fa1-9416-1f3ba2f9cf33" width="800" height="550">

**Stap 1** 

Klik op download docker desktop en daarna op download for Windows  

**Stap 2**

Klik de installatie file open en dan klik je als een shortcut app icon wilt daarna klik op volgende en dan gaat hij docker desktop installeren 

<img src="https://github.com/user-attachments/assets/34e43192-c763-4fd0-ad7b-b8b8c3083763" width="800" height="550">

## Basis commands 
**1.** Als je met de commands wilt beginnen moet je eerst navigeren naar de dockerfile in je VS code dit doe je met "cd"

<img src="https://github.com/user-attachments/assets/325abe14-40a3-4ece-ae74-a264991ab983" >

**2.** Voor de zekerheid kan je altijd eerst inloggen op docker met docker login –u <username>

<img src="https://github.com/user-attachments/assets/ee96327f-6026-490a-81b8-68b371430e5a" >
* Voor dan je wachtwoord in 

**3.** de basis commands zijn docker run -dp 80:80 docker/getting-started 
<img src="https://github.com/user-attachments/assets/b53929e0-b8b7-45ad-b60c-48a95c69080a" >

* docker run staat voor een container aant maken op basis van een image 

* -d staat voor detached mode dit betekent dat word gestart op de achtergrond en zo word te terminal niet bezet gehouden 

* -p staat voor port mapping dit betekent dat hij poort 80 van de container mapt met de poort80 van de host

* docker/getting-started word verwezen naar een image getting-started 

**4.** docker build –t [naam van de image] .

<img src="https://github.com/user-attachments/assets/46f0d40e-dd2c-44ef-a9b0-e57b12a1a38a" width="600" height="400">

* Dit is voor het aanmaken van image
* -t is voor de image een naam te geven
* de . is om te zeggen maak het in de huidige folder 

**5.** docker ps

<img src="https://github.com/user-attachments/assets/8348709d-c84f-4464-b3bf-8754d7320b1f" >

* Hier kan je alle containers zien die actief zijn 

* Dit is vooral nodig voor de container id te weten 

* docker ps -all Dit is voor alle containers ook de genen die niet actief zijn

**6.** docker stop <container_id>

<img src="https://github.com/user-attachments/assets/44561abc-b5a0-486f-a4d5-4a71f06ea420" >

* Deze command zet de container op stop dit betekent dat de container niet meer actief is 

**7.** Docker rm <container_id>

<img src="https://github.com/user-attachments/assets/82cd492a-8ddb-4233-80be-5c5466052578" >

* Deze verwijderd hem helemaal 

## Dockerfile






