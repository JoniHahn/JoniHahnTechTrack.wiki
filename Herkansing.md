# Aanpassingen
Voor mijn herskansing heb ik wat kleine aanpassingen gemaakt. Ik gebruik nog steeds een barchart maar inplaats van een artist kiezen en daarvan alle albums te laten zien en hoveelheid tracks erop staan heb ik de populariteit van een artist gevisualiseerd. 
Ik vond it wel grapig want ik heb eerder dit project de populariteit gefetch maar toen kreeg ik altijd het nummer 0 dus dat vond ik wel toevallig. 
Dus mijn nieuwe onderzoeksvraag is **Hoe populair is een artist?**
Ik heb dit dus gevisualiseerd in een horizontal barchart maar inplaats van dat hey echt een bar is zijn het sterren omdat ik dat wel vond passen bij populariteit en bijvoorbeeld de walk of fame in Hollywood. De reden waarom ik uiteindelijk toch nog voor populariteit ben gegaan is omdat ik denk dat dit meer intressant is dan welke albums een artist heeft en hoeveel daarop staan dan zou je door het internet door te spitsen ook achter komen en dit niet perse. Ik denk ook dat je misschien verrast kan worden hoe populair iemand kan zijn.
Wat uit de feedback ook bleek is dat de artisten hardcoded waren nu heb ik ze dat je alle artiesten kan zoeken je krijgt hier dan in totaal 10 artiesten te zien waar de naam op lijkt of iets wat er misschien mee te maken heeft.
Ik heb ook nog wat meer design toe gevoegd in het kleuren palet van Spotify https://x.com/ColorHex/status/1496359057778696192/photo/1.
Waardoor ik uiteindelijk om de volgende uitkomst ben gekomen.
<img width="1385" alt="Schermafbeelding 2025-01-28 om 11 06 31 AM" src="https://github.com/user-attachments/assets/1280aa59-9448-47aa-abe1-6246537aae71" />

# Technisch onderzoek
Ik wil mijn technisch onderzoek doen over het gebruiksvriendelijkeheid voor blinden mensen door de vraag te stellen: _**Hoe screen readers omgaan met D3.js-grafieken** en of de huidige technologieën voldoende ondersteuning bieden._ 
De reden waarom ik hier voor heb gekozen is omdat ik eigenlijk nog niks weet van dat ik weet bijvoorbeeld dat je aria-labels kan toevoegen aan knoppen of foto's zodat een screen reader daar doorheen kan lezen maar weet nog niet hoe d3.js daar mee om gaat. Mijn doel is dan ook om te kijken of ik he ook kan toevoegen in mijn aplicaties zover dat niet de rest verstoord. en daarnaast ook de nodige aria-labels toevoegen.
## Onderzoek
Ik begon met zelf door mijn aplicatie gaan met een voice over en uit mijn eigen ervaring komt het zo dat je niet op de chart komt de screenrecorder maar ik moet ook toegeven dat ik geen voice over gebruik en dus ook kan zijn dat ik het fout heb gedaan. Maar we houden het er nu op de dat d3 geen voice over heeft en dus niet gebruiksvriendelijk is voor blinden.
Ik heb nu gekeken naar verschillende teks naar spraak functies die je kan combineren met d3.js
<ul>
<li>**SpeechSynthesis API** Voordelen van de SpeechSynthesis is dat het alleen javascript nodig heeft en geen externe bibliotheek en het si gratis nadelen zijn dat niet alle brouwsers het ondersteunen en de kwaliteit is wat minder.</li>
<li>**ResponsiveVoice<** Voordelen van responsiveVoize zijn dat het eenvoudig is en dat het meerdere talen ondersteunt en wertk zowel goed op desktop en mobiel nadeel is dat de gratis versie beperkingen heeft./li>
<li>**Google Cloud TTS** Voordelen van Google CLoud TTS is dat het goede kwaliteit heeft nadeel ervan is dat het betaald is en de gratis versie limiten heeft in het gebruik.</li>
</ul>