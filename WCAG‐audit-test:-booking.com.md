Welcome to the wcag-audit wiki!

Ik heb de website Booking.com uitgekozen voor deze opdracht omdat ik minimaal ongeveer 4 keer per week op deze website aan het kijken ben naar nieuwe deals, aangezien ik zo een fan ben van dit bedrijf leek het mij leuk om te kijken hoe goed hun website gebouwd is. Aangezien het een vrij groot bedrijf is zou je denken dat de website goed in elkaar zit maar dat is niet altijd het geval, dit zijn mijn bevindingen over de website.


<img width="1275" alt="Scherm­afbeelding 2024-10-16 om 01 07 46" src="https://github.com/user-attachments/assets/497c3221-1c06-4613-b1d9-b0effce96d99">




# Lighthouse test

<img width="852" alt="Scherm­afbeelding 2024-10-14 om 11 59 26" src="https://github.com/user-attachments/assets/af23a42a-7644-44de-88d1-f7ebf3c6751c">


## Gedetailleerde performance metrics:

### First Contentful Paint (FCP): 1.3s
Dit is de tijd die nodig is voordat de eerste visuele inhoud zichtbaar is. Hoewel 1.3 seconden acceptabel is, valt dit in de oranje categorie, wat aangeeft dat er ruimte is voor optimalisatie.

### Largest Contentful Paint (LCP): 3.7s
Dit meet de tijd die nodig is om het grootste zichtbare element te laden. Met 3.7 seconden valt dit in de rode categorie, wat betekent dat de website te traag is in het tonen van belangrijke inhoud. Mogelijke oplossingen kunnen zijn:
Verminderen van de bestandsgrootte van grote afbeeldingen of video's.
Lazy-loading voor afbeeldingen toepassen.

### Total Blocking Time (TBT): 100ms
Deze meet de hoeveelheid tijd dat de hoofddraad wordt geblokkeerd. 100ms is een goede score en valt in de groene categorie. Dit betekent dat er weinig belemmering is bij de laadtijd van de website.

### Speed Index: 2.3s
Dit geeft aan hoe snel de inhoud van de pagina zichtbaar wordt. Een index van 2.3 seconden valt in de rode categorie. Het verminderen van zware scripts en het optimaliseren van bronnen kan helpen om de snelheid te verbeteren.
Cumulative Layout Shift (CLS): 0.045
Deze meet of de pagina verschuift tijdens het laden, wat kan zorgen voor een slechte gebruikerservaring. Met een score van 0.045, wat zeer laag is, scoort de website goed en valt dit in de groene categorie. Dit betekent dat er weinig onverwachte lay-outverschuivingen zijn tijdens het laden.

### Verbeteringsmogelijkheden:
Largest Contentful Paint (LCP): Dit is de belangrijkste metric die aandacht nodig heeft. Optimalisaties zoals het verkleinen van grote bestanden, het versnellen van serverreactietijden of het gebruik van CDN kunnen de laadtijd van het grootste element op de pagina verbeteren.
Speed Index: Kan worden verbeterd door afbeeldingen en scripts beter te comprimeren en te optimaliseren, en door kritieke CSS en JavaScript op te splitsen of te vertragen.
