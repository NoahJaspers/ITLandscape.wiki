## Inleiding Drupal

Ik heb voor Drupal gekozen omdat ik het qua uiterlijk het meest gebruiksvriendelijk vind. Het design vind ik ook gewoon heel mooi. Je kan er direct aan beginnen, hiermee bedoel ik dat iedereen dit kan. Het is ook perfect voor iets grotere bedrijven.

Belangrijke concepten van Drupal zijn dat ze PHP gebruiken, voor de database ook MySQL en MariaDB.
Er zijn veel populaire websites die door Drupal zijn gemaakt, zoals [www.nasa.gov](https://www.nasa.gov/), [The White House](https://www.whitehouse.gov/) en [Harvard University](https://www.harvard.edu/). De editors van Drupal heb je er wel veel van: WYSIWYG (What You See Is What You Get), Admin Interface (Back-end Editor), Layout Builder, Plain Text Editor. Daarnaast is Drupal ook open source en heeft het een krachtig systeem voor gebruikersbeheer, wat ideaal kan zijn voor complexe websites waar je verschillende rollen en rechten kunt instellen. Je kunt dus bepalen wie toegang heeft tot verschillende functionaliteiten. Drupal biedt ook API's aan die je kunt gebruiken voor je website. Als laatste is de community van Drupal heel actief, dus als je iets niet snapt of bij iets vastzit, moet je het maar even opzoeken en krijg je genoeg pagina's met hulp van andere mensen die ook met Drupal bezig zijn.
## Opstart instructies voor Drupal op docker 

**1.** Stap 1 

* Voor de eerste keer drupal te gebruiken type je in de opdrachtpronpt "docker pull drupal" voor de image van drupal te halen 

<img src=" https://github.com/user-attachments/assets/908b9f0a-03d4-4edd-9a44-13718c018ed1" >

**2.** Stap 2

Daarna maak je een nieuwe folder zoals dit 

<img src="https://github.com/user-attachments/assets/ce314d90-d5fb-4458-93b9-e6de8218a075" >

**3.** Stap 3

Open de je Visual studio code en maak een docker-compose.yml file zoals dit 

<img src="https://github.com/user-attachments/assets/901b4d48-824f-4498-a0b1-7a4590b514be" >Maar hier een beetje mmeer uitleg over 

* image: drupal:9:  Dit is een drupal image

* Port 8080:80 : nu staat die actief op poort 8080 van je localhost 

* Volumes: dat alle data naar daar word geschreven

* environment: variable voor je sql server zoals wachtwoord en username

* Networks: zo kan hij babbelen met de database 

En dit is juist hetzelfde voor de db(mysal)

**4.** Stap 4

Gebruik dan de command docker-compose up -d

<img src="https://github.com/user-attachments/assets/ae7ee7ad-4d2f-4987-a663-8ad2ef0dddb8" >

**5.** Stap 5

Surf naar localhost:<de poort die je hebt ingetypt> en dan vul je daar de gegevens noraaml zoals dit

<img src="https://github.com/user-attachments/assets/2c9e39da-c639-4cc1-88eb-105402723484" >

## Cv maken

Als alles is gelukt zou je normaal op de drupal pagina zijn en kan je inhoud schrijven 

<img src="https://github.com/user-attachments/assets/a40df645-742f-425c-a7fb-fb64f0335991" >


 


