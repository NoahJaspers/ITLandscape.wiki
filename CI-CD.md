# 1. Inleiding CI/CD 

<img src="https://github.com/user-attachments/assets/9ce038a5-9812-41ca-abe0-cd4fa4bc13e0">

## 1.2 Wat is CI/CD 

## CI: Continuous Integration
CI zorgt ervoor dat iedereen zijn code op één plek samenbrengt, en dat die code direct gecontroleerd wordt. Daardoor weet je meteen of iets werkt of niet, nog voordat andere developers problemen kunnen veroorzaken. Dit vermijdt die last-minute bugpaniek of van die rare issues die pas omhoog komen als de applicatie al gepubliceerd is.

Dus: elke keer dat je pusht, wordt er automatisch een build gestart en draaien er tests, zoals unit tests of integratietests.

* Unit tests checken kleine stukjes code (bijvoorbeeld een functie of methode) en kijken of die precies doet wat je verwacht.

* Integratietests gaan al een stap verder: die kijken of verschillende onderdelen van je applicatie goed samenwerken.

Bij CI wordt alles dus automatisch nagekeken bij elke wijziging. Dat zorgt voor veel minder verrassingen achteraf en snellere feedback.

Maar dit is nog maar de helft — je hebt ook CD.
<img src="https://github.com/user-attachments/assets/77a4681c-5042-4fd5-9f6b-36f6e86d48ac">

## CD: Continuous Delivery of Continuous Deployment
Afhankelijk van hoe je te werk gaat, betekent CD ofwel Continuous Delivery of Continuous Deployment.

Met Continuous Delivery zorg je ervoor dat je applicatie altijd in een staat is waarin hij gedeployed kan worden: volledig getest en klaar voor productie. Develpors kunnen met een druk op de knop een nieuwe versie krijgen.

Bij Continuous Deployment gebeurt de release dan ook echt automatisch na een succelvolle tets. Niks manueel meer geen 'Wie gaat het vandaag deplyen' dus het is gewoon push -> test -> deploy -> done.

Maar CI/CD maakt het hele proces super makkelijk
* Minder bugs
* Snellere release 
* Minders stress voor iedereen 
Het gaat nu eigenlijk zoals een lopende band die slechte code eruit haalt en betere erin steekt voor deploymend.
<img src="https://github.com/user-attachments/assets/ece8b6ef-d9dd-4975-964a-f674c1a98389">

Maar nu de vraag hoe was het voor CI/CD is het nu dan toch zoveel beter?
Het antwoord is ja, voor CI/CD waren er echt verschillende teams je had de develpors , het testteam , het deploy team.

Je had echt aparte silo's:
* Developers schreven hun code gooiden dan op een bepaald moment over de muur zogezegd... 
* Het testteam moest dan alles zelf testen. Als ze bugs vonden, gooiden ze het netjes terug over de muur richting de developers — en zo begon het PingPong-gedoe.
* Na talloze e-mails + bug reports en fixes die soms meer kapotmaakten dan oplosten, werd de code toch eindelijk goedgekeurd.
* Vervolgens ging het naar het Deploy-team, die het in productie moesten zetten. Dat waren ook veel manuele stappen voor het allemaal live te krijgen.

Dus conclusie:
* Het was traag
* Veel fouten 
* super frustrerend voor iedereen
<img src="https://github.com/user-attachments/assets/0b58b838-383c-42a3-999b-34f836e6f1ce">


# Github Actions
Hier ga ik uitleggen hoe je een CI/CD pipeline aanmaakt met Github Actions. Dit zorgt ervoor dat je code automatisch getest word, zonder dat jij er telkens handmatig naar hoeft te kijken. 

## Wat is Github Actions precies?

Github Actions is een tool binnen github warmee je workflows mee kan maken. EEn workflow is een set van taken die automatische uitgevoerd worden als er iets met je code gebeurt, zoals een push naar je repo (repository) of een pull request. Je kan bijvoorbeeld je code automatisch laten testen of direct laten deployen naar een server.

**Stap 1: Een worflow maken**
* Klik op actions op de menu bar van je repo 

<img src="https://github.com/user-attachments/assets/db7aeb65-4be1-4e1b-a9ab-76719264e8e3">

**Stap 2: Docker image aanmaken**

* Daar vind je een tab met docker image

<img src="https://github.com/user-attachments/assets/0926ead1-b8c8-4b0b-b6e4-e3944c72094a">

**Stap 3: Aparte file voor de workflow aanaken**

* Dit wordt automatisch aangemaakt als je op configure klikt  

<img src="https://github.com/user-attachments/assets/41848620-096a-4295-b2cb-ed39e8e4b815">
 
Dit is de default docker-image.yml file. Maar voor elke keer dat je een push doet in je code wil je dat je automatisch een docker image aanmaakt en die in een package steekt in je github repository.

**Stap 4: Volg de staps of maak je eigen file aan zoals ik**

<img src="https://github.com/user-attachments/assets/367f1e2a-428a-49e9-aade-8ac288c2325d">

*  branches:
   - main
> Dit betekent dat elke keer je pusht gaat er een workflow runnen

* build-and-push:
   - runs-on: ubuntu-latest
> De job draait op een virtuele machine met ubuntu

*  name: Checkout repository
        - uses: actions/checkout@v3
> Haalt je volledige repository op zodat de workflow ermee kan werken 

*  name: Log in to GitHub Container Registry
     - uses: docker/login-action@v2
     - registry: ghcr.io
         - username: ${{ github.actor }}
         - password: ${{ secrets.GITHUB_TOKEN }}
> GITHUB_Token wordt automatische gegenereerd door github en heeft toegang om naar je eigen repo's te pushen
> github.actor is de gebruiker die de actie heeft getriggerd

*   - name: Build Docker image
         - OWNER=$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')
         - docker build -t ghcr.io/$OWNER/itlandscape:latest -f WorldClocks/Dockerfile WorldClocks/
> Owner wordt automatisch de github-gebruiker in lowercase
> WorldClocks/ is de contextmap, dus daar moet je Dockerfile zich op baseren.

* - name: Push Docker image
  - OWNER=$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')
  - docker push ghcr.io/$OWNER/itlandscape:latest
> Pusht de image naar je repo package's