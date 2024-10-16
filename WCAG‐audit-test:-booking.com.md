Welcome to the wcag-audit wiki!

Ik heb de website Booking.com uitgekozen voor deze opdracht omdat ik minimaal ongeveer 4 keer per week op deze website aan het kijken ben naar nieuwe deals, aangezien ik zo een fan ben van dit bedrijf leek het mij leuk om te kijken hoe goed hun website gebouwd is. Aangezien het een vrij groot bedrijf is zou je denken dat de website goed in elkaar zit maar dat is niet altijd het geval, dit zijn mijn bevindingen over de website.


<img width="1275" alt="Scherm­afbeelding 2024-10-16 om 01 07 46" src="https://github.com/user-attachments/assets/497c3221-1c06-4613-b1d9-b0effce96d99">




# Lighthouse test

<img width="864" alt="Scherm­afbeelding 2024-10-14 om 11 59 17" src="https://github.com/user-attachments/assets/61e19fc2-7c19-4637-9e6f-6b72d3fb1fe3">

<img width="852" alt="Scherm­afbeelding 2024-10-14 om 11 59 26" src="https://github.com/user-attachments/assets/af23a42a-7644-44de-88d1-f7ebf3c6751c">


## Gedetailleerde performance metrics:

Hier is een eenvoudige en gedetailleerde uitleg van de **bevindingen (resultaten)** van je Lighthouse-test:

### Prestatiescore: 71
De prestatiescore van je website is 71, wat betekent dat de website redelijk goed presteert, maar er zijn enkele verbeterpunten om de snelheid en soepelheid te optimaliseren.

#### Belangrijkste prestatiescores:
1. **First Contentful Paint (1,3 s)**: Dit is de tijd die het duurt voordat de eerste inhoud zichtbaar wordt op het scherm. Een tijd van 1,3 seconden is redelijk goed, maar kan nog sneller. Hoe sneller de gebruiker iets ziet, hoe beter de ervaring.

2. **Largest Contentful Paint (3,7 s)**: Dit is de tijd die het duurt voordat het grootste deel van de inhoud zichtbaar wordt. Met 3,7 seconden duurt dit langer dan het ideale maximum van 2,5 seconden. Dit kan gebruikers het gevoel geven dat de site traag is. Je kunt dit verbeteren door grote afbeeldingen te optimaliseren of onnodige elementen uit te stellen.

3. **Total Blocking Time (100 ms)**: Dit is de tijd dat de website reageert op gebruikersinvoer, zoals klikken. 100 milliseconden is snel en goed, wat betekent dat de website weinig tijd verspilt aan het verwerken van taken die de interactie blokkeren.

4. **Cumulative Layout Shift (0,045)**: Dit meet of de inhoud van de pagina verschuift terwijl deze wordt geladen. Een waarde van 0,045 is uitstekend, want gebruikers willen niet dat knoppen en inhoud plotseling verschuiven terwijl ze iets proberen te klikken.

5. **Speed Index (2,3 s)**: Dit laat zien hoe snel de inhoud zichtbaar wordt voor de gebruiker. Met een score van 2,3 seconden zit je in het rode gebied, wat betekent dat er ruimte is voor verbetering. Dit kan worden verbeterd door de pagina efficiënter te maken, zoals het verminderen van grote bestanden of ongebruikte scripts.

#### Algemene verbeterpunten voor prestaties:
- **Optimaliseer afbeeldingen**:verklein afbeeldingen zodat ze sneller laden.
- **Gebruik efficiëntere code**: Minimaliseer JavaScript en CSS-bestanden en verwijder ongebruikte code.
- **Lazy Loading**: Laad afbeeldingen en video's pas als de gebruiker er naartoe scrolt (lazy loading).
- **Caching**: Gebruik browsercaching om ervoor te zorgen dat terugkerende bezoekers de site sneller laden.

### SEO-score: 100
Dit betekent dat je website zeer goed is geoptimaliseerd voor zoekmachines zoals Google. Dit helpt om de website beter vindbaar te maken.

### Best Practices: 74
De best practices score is 74, wat aangeeft dat er enkele verbeterpunten zijn op het gebied van veiligheid en prestaties. Hier zijn een paar tips:
- **Gebruik veilige verbindingen**: Zorg ervoor dat je website altijd HTTPS gebruikt om de veiligheid te garanderen.
- **Vermijd verouderde of onveilige technologieën**: Gebruik altijd de nieuwste en veiligste methoden om je website te bouwen.

Door deze verbeteringen door te voeren, kun je de prestaties en gebruiksvriendelijkheid van je website flink verbeteren.

# Handmatigheids test

<img width="869" alt="Scherm­afbeelding 2024-10-14 om 12 00 37" src="https://github.com/user-attachments/assets/0994eb70-8cc8-4432-a1a6-9a08a0f7e69f">


### Toegankelijkheid van Booking.com

**Algemene Beoordeling:**
Booking.com heeft een goede toegankelijkheidsscore van **88** volgens de Lighthouse-test. Dit geeft aan dat de website relatief goed is ingericht voor gebruikers met verschillende toegankelijkheidsbehoeften. De testen zijn uitgevoerd met behulp van tools zoals Lighthouse, en er zijn handmatige beoordelingen gedaan om aanvullende inzichten te verkrijgen.

#### Bevindingen van de Lighthouse-toegankelijkheidstest:

1. **Navigatie en structuur:**
   - De navigatie op de website is over het algemeen eenvoudig, met duidelijke menu's en knoppen. 
   - Het gebruik van koppen is goed georganiseerd, waardoor gebruikers gemakkelijk door secties kunnen navigeren.
   - Sommige knoppen zijn echter onbenoemd, wat betekent dat ze geen beschrijvende tekst hebben. Dit kan verwarrend zijn voor gebruikers van schermlezers.

2. **Formulieren:**
   - Invoervelden voor zoekopdrachten en boekingen zijn toegankelijk en worden goed herkend door schermlezers.
   - De datumpickers en selectievakken functioneren goed, maar de interface kan verwarrend zijn voor gebruikers zonder visuele aanwijzingen.

3. **Contrast en leesbaarheid:**
   - De website heeft een goed kleurcontrast tussen tekst en achtergrond, wat essentieel is voor slechtzienden. 
   - De tekstgrootte is voldoende, maar sommige gebruikers kunnen de voorkeur geven aan grotere lettertypen of meer ruimte tussen tekstregels voor betere leesbaarheid.

4. **Sneltoetsen en toetsenbordbediening:**
   - Booking.com kan worden genavigeerd met een toetsenbord, wat belangrijk is voor gebruikers die geen muis kunnen gebruiken.
   - Er zijn echter enkele interactieve elementen waar extra aandacht aan besteed moet worden om de toegankelijkheid te verbeteren.

5. **Overbodige informatie:**
   - Soms kan de hoeveelheid informatie die op een pagina wordt weergegeven overweldigend zijn voor gebruikers van schermlezers, waardoor het moeilijker wordt om relevante details te vinden. 
   - Het is belangrijk om informatie logisch te groeperen en te structureren.

#### Handmatige Testresultaten met VoiceOver:

1. **Schermlezerfunctionaliteit:**
   - VoiceOver kan de meeste secties van de website goed lezen, maar er zijn momenten waarop het onbenoemde knoppen vermeldt, wat de navigatie bemoeilijkt.
   - Gebruikers moeten mogelijk meer tijd besteden aan het ontdekken van wat bepaalde knoppen doen zonder visuele aanwijzingen.

2. **Formulieren en invoer:**
   - Gebruikers kunnen gemakkelijk door de formulieren navigeren, maar de complexiteit van sommige elementen kan frustrerend zijn.
   - Het is aan te raden om visuele en gesproken instructies toe te voegen om gebruikers te helpen bij het invullen van formulieren.

3. **Gebruikservaring:**
   - De website is over het algemeen gebruiksvriendelijk voor mensen die VoiceOver gebruiken, maar enkele verbeteringen kunnen de ervaring aanzienlijk verbeteren.
   - Het organiseren van inhoud in duidelijk afgebakende secties kan de navigatie vergemakkelijken.

### Verbeterpunten voor Toegankelijkheid:

- **Duidelijke benamingen:** Zorg ervoor dat alle knoppen en interactieve elementen duidelijke, beschrijvende labels hebben.
- **Verbeterde structuur:** Organiseer inhoud zo dat deze gemakkelijk te volgen is voor gebruikers van schermlezers en mensen met andere toegankelijkheidsbehoeften.
- **Visuele ondersteuning:** Voeg visuele aanwijzingen toe om gebruikers te helpen bij het navigeren en invullen van formulieren, vooral voor complexe elementen.
- **Aandacht voor informatie-overload:** Beperk de hoeveelheid informatie die tegelijk wordt weergegeven, zodat gebruikers zich kunnen concentreren op wat belangrijk is.

Door deze verbeteringen door te voeren, kan Booking.com een nog toegankelijkere en gebruiksvriendelijkere ervaring bieden voor alle gebruikers, ongeacht hun vaardigheden.

Laat het me weten als je nog meer aanpassingen of aanvullingen wilt!