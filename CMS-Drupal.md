## Inleiding Drupal

Ik heb voor Drupal gekozen omdat ik het qua uiterlijk het meest gebruiksvriendelijk vind. Het design vind ik ook gewoon heel mooi. Je kan er direct aan beginnen, hiermee bedoel ik dat iedereen dit kan. Het is ook perfect voor iets grotere bedrijven.

Belangrijke concepten van Drupal zijn dat ze PHP gebruiken, voor de database ook MySQL en MariaDB.
Er zijn veel populaire websites die door Drupal zijn gemaakt, zoals [www.nasa.gov](https://www.nasa.gov/), [The White House](https://www.whitehouse.gov/) en [Harvard University](https://www.harvard.edu/). De editors van Drupal heb je er wel veel van: WYSIWYG (What You See Is What You Get), Admin Interface (Back-end Editor), Layout Builder, Plain Text Editor. Daarnaast is Drupal ook open source en heeft het een krachtig systeem voor gebruikersbeheer, wat ideaal kan zijn voor complexe websites waar je verschillende rollen en rechten kunt instellen. Je kunt dus bepalen wie toegang heeft tot verschillende functionaliteiten. Drupal biedt ook API's aan die je kunt gebruiken voor je website. Als laatste is de community van Drupal heel actief, dus als je iets niet snapt of bij iets vastzit, moet je het maar even opzoeken en krijg je genoeg pagina's met hulp van andere mensen die ook met Drupal bezig zijn.
## Opstart instructies voor Drupal op docker 

### Waarom Drupal?
* GebruiksVriendelijk, maar ook diepgaand- ideaal als je wil doorgroeien.
* Mooie, cleane user interface.
* Wordt vaak gebruikt  voor grotere website zo wist ik zeker dat drupal mijn cv kan runnen :). 

### Belangrijke concepten:
* Taal: Drupal is in PHP gemaakt.
* Database: Drapal werkt met MySQL of MariaDB.
* Editors: Meerdere WYSIWYG(zoals Word), Layout Builder, Admin Interface, Plain Text Editor.
* Open Source: Iedereen kan de code bekijken verbeteren en uitbreiden.
* Gebruikersbeheer: Rollen en rechten per type gebruiker
* API's: Drupal biedt REST API’s aan – handig voor koppelingen met andere tools
* Community: Heel actief, voor elk probleem bestaat er wel een oplossing

**Stap 1.**
Open de je Visual studio code en maak een docker-compose.yml file zoals dit 

<img src="https://github.com/user-attachments/assets/901b4d48-824f-4498-a0b1-7a4590b514be" >
Maar hier een beetje meer uitleg over 
- **Image:** `drupal:9`  
  Draait een Drupal 9 website.

- **Poorten:**  
  `"8080:80"` → Je kan in je browser naar `localhost:8080` om Drupal te bezoeken.

- **Volumes:**  
  `drupal-data:/var/www/html` → Bewaart de Drupal bestanden buiten de container.

- **Omgevingsvariabelen:**  
  - `MYSQL_PASSWORD=secret`  
  - `MYSQL_DATABASE=drupal`  
  - `MYSQL_USER=root`  
  - `MYSQL_HOST=db` (verwijst naar de database service)

- **Netwerk:**  
  Verbonden met `drupal-network` om communicatie met de database mogelijk te maken.

### Database (db)

- **Image:** `mysql:5.7`  
  Draait een MySQL database.

- **Omgevingsvariabelen:**  
  - `MYSQL_ROOT_PASSWORD=secret`  
  - `MYSQL_DATABASE=drupal` (maakt automatisch de database aan)

- **Volumes:**  
  `db-data:/var/lib/mysql` → Bewaart de database data buiten de container.

- **Netwerk:**  
  Ook verbonden met `drupal-network`.

## Volumes

- `drupal-data` → Bewaart Drupal websitebestanden permanent.  
- `db-data` → Bewaart MySQL database data permanent.

## Networks

- `drupal-network` → Virtueel netwerk voor veilige communicatie tussen `web` en `db`.

En dit is juist hetzelfde voor de db(mysql)

**Stap 2. Start je containers**

Gebruik dan de command docker-compose up -d

<img src="https://github.com/user-attachments/assets/ae7ee7ad-4d2f-4987-a663-8ad2ef0dddb8" >



## CV maken 

Nu gaan we een eigen mini-website maken: een online vesie van je cv

**Stap 1. Inloggen**
Surf naar localhost:<de poort die je hebt ingetypt> en dan vul je daar de gegevens normaal zoals dit

<img src="https://github.com/user-attachments/assets/2c9e39da-c639-4cc1-88eb-105402723484" >

**Stap 2 Nieuwe pagina aanmaken**
1. Ga naar content> Add context > Basic page
2. Titel:bijv. "CV van <jou naam> bij mij is dat cv Noah
3. In het veld Body schrijf je:
 * Wie je bent
 * Studies
 * Werkervaring
 * Skills 
 * Contact

**Stap 3. Styling**
* Voeg een afbeelding toe bv: je profielfoto
* Gebruik headings voor overzicht
* Bulletpoints voor tools/skills

**Stap 4. publiceer**
Klik op Save and publish.

<img src="https://github.com/user-attachments/assets/6a77a4e3-89e0-46bd-a5d4-9946a90ca6e0">

 EN dan krijg je zoeits te zien 


