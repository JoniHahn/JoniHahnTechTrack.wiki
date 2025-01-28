# Herkansing
Op deze pagina vind je alle informatie over de aanpassingen die ik heb gedaan voor mijn herkansing, en de redenen waarom ik deze keuzes heb gemaakt.

## Aanpassingen
Voor mijn herkansing heb ik enkele kleine aanpassingen gemaakt. Ik gebruik nog steeds een staafdiagram, maar in plaats van een artiest te kiezen en vervolgens alle albums en het aantal tracks weer te geven, heb ik de populariteit van een artiest gevisualiseerd.
Ik vond het wel grappig, want ik had eerder in dit project de populariteit opgehaald, maar toen kreeg ik altijd het nummer 0, dus dat vond ik wel toevallig.

Mijn nieuwe onderzoeksvraag is "Hoe populair is een artiest?"
Ik heb dit gevisualiseerd in een horizontaal staafdiagram, maar in plaats van een echte staaf, heb ik sterren gebruikt omdat dit goed past bij het idee van populariteit, bijvoorbeeld zoals de Walk of Fame in Hollywood. De reden waarom ik uiteindelijk toch voor populariteit heb gekozen, is omdat ik denk dat dit interessanter is dan het tonen van welke albums een artiest heeft en hoeveel nummers daarop staan. Dat zou je immers eenvoudig via het internet kunnen vinden, maar de populariteit van een artiest is iets waar je misschien wel door verrast kunt worden. De sterren zijn zo weergegeven dat de aantal sterren ook correct is aan het nummer en ook past op de x-as.

Wat uit de feedback bleek, is dat de artiesten hardcoded waren. Nu heb ik het zo aangepast dat je alle artiesten kunt zoeken. Je krijgt dan in totaal 10 artiesten te zien.
Daarnaast heb ik het ontwerp wat verbeterd door kleuren te gebruiken uit het kleurenpalet van Spotify [link naar palet](https://x.com/ColorHex/status/1496359057778696192/photo/1), waardoor ik uiteindelijk de volgende uitkomst heb bereikt.
<img width="1385" alt="Schermafbeelding 2025-01-28 om 11 06 31 AM" src="https://github.com/user-attachments/assets/1280aa59-9448-47aa-abe1-6246537aae71" />

## Technisch onderzoek
Ik wil mijn technisch onderzoek richten op de gebruiksvriendelijkheid voor blinde mensen door de vraag te stellen: "Hoe gaan screen readers om met D3.js-grafieken en bieden de huidige technologieën voldoende ondersteuning?"

De reden waarom ik voor dit onderwerp heb gekozen, is omdat ik eigenlijk nog niet veel weet over hoe D3.js omgaat met toegankelijkheid. Ik weet bijvoorbeeld dat je aria-labels kunt toevoegen aan knoppen of afbeeldingen, zodat een screen reader deze kan voorlezen, maar ik ben nog niet bekend met hoe D3.js hiermee omgaat. Mijn doel is dan ook om te onderzoeken of ik dergelijke functionaliteit kan toevoegen aan mijn applicaties, zonder dat dit de rest van de functionaliteit verstoort. Daarnaast wil ik de benodigde aria-labels toevoegen voor een betere toegankelijkheid.
### Onderzoek
Ik begon met het zelf door mijn applicatie navigeren met een screen reader. Uit mijn eigen ervaring bleek dat je niet op de grafiek komt met de screen reader. Ik moet echter toegeven dat ik zelf geen screen reader gebruik, dus het is mogelijk dat ik iets verkeerd heb gedaan. Maar we gaan er voorlopig vanuit dat D3.js geen ondersteuning biedt voor screen readers, en daarom niet gebruiksvriendelijk is voor blinden.

Vervolgens heb ik gekeken naar verschillende tekst-naar-spraak functies die je kunt combineren met D3.js.
<ul>
<li> SpeechSynthesis API Voordelen van de SpeechSynthesis is dat het alleen javascript nodig heeft en geen externe bibliotheek en het si gratis nadelen zijn dat niet alle browsers het ondersteunen en de kwaliteit is wat minder. https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis</li>
<li>ResponsiveVoice< Voordelen van responsiveVoice zijn dat het eenvoudig is en dat het meerdere talen ondersteunt en wertk zowel goed op desktop en mobiel nadeel is dat de gratis versie beperkingen heeft. https://responsivevoice.org//li>
<li>Google Cloud TTS Voordelen van Google CLoud TTS is dat het goede kwaliteit heeft nadeel ervan is dat het betaald is en de gratis versie limiten heeft in het gebruik. https://cloud.google.com/text-to-speech</li>
</ul>
### Uitwerken
Ik ga proberen om ResponsiveVoice toe te passen op mijn applicatie.
Ik heb een link toegevoegd die ik van de website heb gekregen met een API-sleutel, en deze heb ik in de app.html gezet. Daarnaast heb ik enkele aanpassingen gedaan in de bar chart. Nu, wanneer je over de grafiek hovert, hoor je een stem die vertelt wat er staat en wat de populariteit is.

<img width="682" alt="Schermafbeelding 2025-01-28 om 12:27:44 PM" src="https://github.com/user-attachments/assets/88ced167-ecca-442f-a8d3-965b3f571209" /> <script src="https://code.responsivevoice.org/responsivevoice.js?key=?"></script>
De API-sleutel is hier weggelaten zodat anderen er geen misbruik van kunnen maken. Ik denk ook dat ik de website van de app zal verwijderen nadat ik mijn eindpresentatie heb gehad.
Het enige wat ik nog wil proberen is om de sleutel in het .env bestand te plaatsen. Dit is uiteindelijk niet gelukt, wat ook een reden is om de website van de applicatie af te halen.

Tip: Zet je geluid uit na het testen van de spraak.
