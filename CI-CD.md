# Inleiding CI/CD

<img src="https://github.com/user-attachments/assets/9ce038a5-9812-41ca-abe0-cd4fa4bc13e0">

## Wat is CI/CD

### CI: Continuous Integration  
CI zorgt ervoor dat iedereen zijn code op één plek samenbrengt, en dat die code direct gecontroleerd wordt. Daardoor weet je meteen of iets werkt of niet, nog voordat andere developers rare issues tegenkomen. 

Elke keer dat je pusht, wordt er automatisch een build gestart en draaien er tests zoals:

* **Unit tests** – checken kleine stukjes code (zoals functies) en kijken of die doen wat je verwacht.
* **Integratietests** – kijken of verschillende onderdelen van je applicatie goed samenwerken.

Bij CI wordt dus alles automatisch gecheckt bij elke wijziging. Resultaat? Minder bugs, snellere feedback, en geen paniek vlak voor de deadline.


## CD: Continuous Delivery of Continuous Deployment

<img src="https://github.com/user-attachments/assets/77a4681c-5042-4fd5-9f6b-36f6e86d48ac">

Afhankelijk van je setup betekent CD:

* **Continuous Delivery** – je app is altijd klaar voor release. Eén klik en hij kan live.
* **Continuous Deployment** – je app **gaat** automatisch live na een geslaagde test. Geen “wie gaat het vandaag deployen?” meer. Gewoon: `push` → `test` → `deploy` → `klaar`.

CI/CD maakt het proces dus:

* Sneller  
* Minder foutgevoelig  
* Chill voor developers 😌

Denk: een lopende band die foute code eruit filtert en goeie doorstuurt naar productie.

<img src="https://github.com/user-attachments/assets/ece8b6ef-d9dd-4975-964a-f674c1a98389">
## Hoe het vroeger was (a.k.a. het stenen tijdperk)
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


## GitHub Actions – CI/CD Pipeline bouwen

Hier leg ik uit hoe je een CI/CD pipeline opzet met **GitHub Actions**.  
Zo wordt je code automatisch getest en gedeployed zonder dat je er telkens manueel op moet zitten loeren. Lekker handig.

---

## Wat is GitHub Actions?

GitHub Actions is een tool binnen GitHub waarmee je **workflows** maakt.  
Een workflow is een set van taken die automatisch uitgevoerd worden wanneer er iets met je code gebeurt, zoals:

* Een push naar je repo
* Een pull request
* Een bepaalde tag aanmaken

Je kan er je code mee laten testen, een Docker image bouwen, of die zelfs meteen deployen naar een server. Alles automatisch.

---

## Stap 1: Workflow starten

Klik in de menubalk van je repository op **"Actions"**.

<img src="https://github.com/user-attachments/assets/db7aeb65-4be1-4e1b-a9ab-76719264e8e3">

---

## Stap 2: Kies Docker image template

Kies in de lijst het sjabloon met Docker image.

<img src="https://github.com/user-attachments/assets/0926ead1-b8c8-4b0b-b6e4-e3944c72094a">

---

## Stap 3: Workflow-bestand aanmaken

Klik op **Configure**, en GitHub maakt automatisch een `.yml`-bestand aan in `.github/workflows/`.

<img src="https://github.com/user-attachments/assets/41848620-096a-4295-b2cb-ed39e8e4b815">

---

## Stap 4: Pas het workflowbestand aan

Je kan nu zelf je workflow uitbouwen, bijvoorbeeld zoals hieronder:

<img src="https://github.com/user-attachments/assets/367f1e2a-428a-49e9-aade-8ac288c2325d">

## Uitleg: Wat doet deze workflow juist?

🔹 `on: push → branches: main`  
Elke keer dat je iets pusht naar de `main` branch, wordt deze workflow automatisch gestart.

🔹 `runs-on: ubuntu-latest`  
De job wordt uitgevoerd op een virtuele machine met Ubuntu als besturingssysteem.

🔹 `actions/checkout@v3`  
Deze stap zorgt ervoor dat de workflow de volledige code van je repository kan ophalen. Dat is nodig om ermee te kunnen bouwen of testen.

🔹 `docker/login-action`  
Logt automatisch in op de GitHub Container Registry (GHCR) met een gegenereerde `GITHUB_TOKEN`. Daardoor heeft de workflow toegang tot je container registry zonder extra logingegevens.

🔹 `docker build`  
Bouwt een Docker image op basis van de Dockerfile in de map `WorldClocks/`.  
De image krijgt de naam `ghcr.io/<jouw-username>/itlandscape:latest`.

🔹 `docker push`  
Stuurt de gemaakte Docker image naar de GitHub Container Registry.  
Zo zit de image direct in jouw repo als package, klaar om gebruikt of gedeployed te worden.
En dan zou de structuur er zo moeten uit zien in je VS code 

**!!!Zorg wel dat je een dockerfile in je applicatie hebt want de docker-image file heeft dit nodig**

# Wat als je workflow faalt?

Geen stress als je workflow niet lukt. GitHub Actions houdt namelijk een logboek bij waarin je precies kunt zien wat er misging. Zo check je dat:

1. Klik in je repo op de **Actions** tab.  
2. Zoek de mislukte workflow-run (die met het rode kruisje).  
3. Klik erop en scroll door de logs van elke job en stap.  
4. Check de foutmeldingen om te begrijpen wat er fout ging.  
5. Fix het probleem, push je code opnieuw, en nu een foutloze workflow starten. 

Zo weet je direct wat er mis is met de workflow. Dis is heel handig als je in de avond een workflow wilt maken en direct de error wilt vinden.
Ik spreek uitervaring ;).


En in het mapje Github ziet het er zo uit.

<img src="https://github.com/user-attachments/assets/a47f124a-56b9-45af-a52d-7db6cd477bcd">

Dus nu elke keer dat er iets wordt gepusht dan wordt er automatisch een package gemaakt in de repo dat jij hebt gekozen.

<img src="https://github.com/user-attachments/assets/c65012b2-2c94-431d-acdc-1bf1c5a9ef6a">

