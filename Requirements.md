# Wat heb ik nodig om mijn jobstory uit te werken?
De vraag is natuurlijk nu hoe? Hoe ga ik dit uitwerken tot een werkend prototype. Nu we een richting hebben kunnen we gaan kijken welke features mijn aankomende applicatie nodig gaat hebben. Voor het gemak, nogmaals de jobstory die ik ga uitwerken hieronder:

**_When im creating a playlist i want to add songs from my favourite streaming platform so i can get new matches based on my playlist._**

Om deze feature werkende te kunnen maken ga ik gebruik maken van de Spotify API. Hiermee kan ik de gebruiker liedjes laten opzoeken. Deze feature bevat een aantal functies die ik ga uitwerken:

* **Muziek zoeken en toevoegen aan je playlist +**

binnen de webapplicatie moet mogelijk zijn om in je profiel muziek toe te voegen. Hierin zitten een aantal stappen die de gebruiker zal moeten volgen: 
1. Muziek zoeken
2. Muziek Kiezen
3. Muziek opslaan
* **Muziek verwijderen uit je playlist -**

Als je op basis van andere muziek wilt matchen moet je ook muziek uit je profiel kunnen verwijderen. Voor dit onderdeel ziet het stappenplan er iets simpeler uit:
1. Muziek kiezen
2. Muziek verwijderen

Om deze functies waar te maken is het belangrijk om stap voor stap uit te schrijven wat er gaat gebeuren. Wat hierboven staat is een globale lijn waar ik in het codeplan een gedetailleerd stappen plan van ga maken.

![spotify banner](https://github.com/Djescho/ProjectTech/blob/main/public/images/wiki/SpotifyBanner.png)

## Aanpassing
Ik ben in week 3 er achter gekomen dat mijn eerste jobsporie net iets te ingewikkeld was dus ik heb een nieuwe gekozen. Hier onder is hij nog mails voor herhaling:

**_When I want to change my profile, I want to be able to easily change my traits and add music, so my profile is always up to date._**

Een nieuwe jobstory beukend ook een nieuwe set vereiste om de feature te laten werken. Deze vind je hieronder:
* **Profiel aanpassen**

In mijn webapplicatie wil ik dat de gebruiker de mogelijkheid dingen zoals voorkeur in leeftijd of profiel beschrijving aan te passen. Dit gebeurd in een aantal stappen:
1. Start profiel wijziging
2. Bewerk profiel
3. Bewaar nieuw profiel (sla bewerkingen op)

* **Profiel bekijken**

Ik wil dat de gebruiker de mogelijkheid heeft zijn profiel te bekijken. Deze stap is wel wat technischer aangezien er een profiel ingeladen moet worden. Verdere uitleg vind je in het codeplan.

* **Muziek zoeken**

Weer deze feature? Ja, maar nee. Ik wil proberen de feature middels clientside js te laten werken. Kortom ik ga in eerste instantie geen gebruik maken van de Spotify API, maar het 'faken'. Hoe ik dit doe en vervolgstappen vind je in het codeplan, maar hieronder nog een globaal de stappen;
1. Gebruiker 'zoekt' muziek op
2. Gebruiker voegt muziek toe aan lijst
3. lijst word opgeslagen bij het profiel

### BONUS
Na in week 4 flink wat bijles te hebben gehad heb besloten de spotify API nog een kans te geven. Deze feature bouw ik naast het project en als het werkt (en als er tijd voor is), wil ik deze ook in musicmatch implementeren. Meer informatie over hoe deze feature werkt vind je in het codeplan.

![Spotify API code](https://github.com/Djescho/ProjectTech/blob/main/public/images/wiki/spotiapibanner.png)