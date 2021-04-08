# Daar gaat mijn computer
Ik denk dat dit de gedachte was die door veel studenten hun hoofd gingen doen we voor het eerst iets met de terminal moesten doen. Ik viel hier ook onder. Ik heb nog nooit met de terminal gewerkt, en het zag er nog al angstaanjagend uit. Hoewel de kans vrij klein is, voelde het alsof een verkeerde letter mijn hele computer kapot zou maken. Dit viel echter reuze mee. 
Eenmaal een beetje gewend is het net als Finder op je Mac, maar dan voor programmeren. 

## node en NPM
Om te kunnen starten met nodeJS moeten er twee dingen geïnstalleerd worden: nvm (node version manager) en NPM(node pakkage manager. Om nvm te installeren runnen we een bash Command in de terminal:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash
```

nu wordt nvm met node op je computer geïnstalleerd. Nu is het tijd om NPM te installeren. NPM zorgt er voor dat we allemaal verschillende Soren modulen kunnen downloaden voor onze webapplicatie en handhaaft het downloaden en lokaliseren van de bestanen. Om NPN te installeren voer je het volgende commando in de terminal in:

```
nvm install stable
```

nu wordt nam geïnstalleerd en kunnen we aan de slag gaan met node packages. Ook kunnen we nu een project opstarten. Dit doe je door naar de map te navigeren waar je je project wilt opslaan, en het volgende commando te runnen:

```
npm innit
```

Dit creëert alle benodigde bestanden, zoals een package.json bestand, om aan je applicatie te beginnen.

![afbeelding van commandline](https://github.com/Djescho/ProjectTech/blob/main/public/images/wiki/cli.png)

## Terminal navigatie 
Hierboven vergeleek ik de terminal al met de Finder op je MacBook, sterker nog De terminal IS de Finder in je MacBook. Ook hier kunnen we naar mappen navigeren, bestanden maken/verwijderen, bestanden hernomen etc. Het ziet er alleen iets anders uit. Hieronder heb ik een aantal commando's neergezet die de basis leggen van het navigeren binnen de terminal:

```
cd + mapnaam - verander van map
touch + bestandsnaam - creeert een nieuw bestand
mv + bestandsname + nieuw locatie - verplaatst bestanden
mkdir + mapnaam- maakt een nieuwe map (directory)
ls - geeft inhoud van map weer
rm + bestandsnaam - verwijder bestand
cp + bestandsnaam + maak een kopie
```

### Mijn ervaring met de terminal
Ik had vrij snel door hoe de terminal werkte dus er aan wennen was niet heel erg moeilijk. Wel is het ontzettend irritant dat je geen tekst regels kan selecteren om grote stukken tekst in een keer te verwijderen. Wat ik wel gaaf vind aan de terminal is dat je precies ziet wat je computer aan het doen is als die een pakketje download of installeert. Ik heb met wat ingebouwde thema/s rondgespeeld, maar het uiteindelijk mijn eigen gemaakt "Dark Glass". Ook ben ik nog aan de slag gegaan met custom aliases. Ik heb het commando ls -a omgezet tos lsa in een alias. Dit is veel sneller en is gemakkelijk in te stellen door het volgende commando in je terminal in te voeren:

`alias lsa='ls -a'`

<img width="503" alt="Schermafbeelding 2021-04-08 om 16 43 25" src="https://user-images.githubusercontent.com/70486952/114046997-9dc7f180-9889-11eb-91e8-fd314e7e89b3.png">

Ik heb ook nog geprobeerd een custom thema van GitHub te installeren maar dit is nog niet gelukt. Ergens bij het installeren van pip ging het fout. De 'statusbar powertool' die via pip geïnstalleerd moet worden, zorgt er voor dat je dingen als branch status in je terminal promt kan zien.
Sinds ik er in week 3 achter kwam dat de terminal ook beschikbaar is in VS code ben ik daarop overgestapt.

## Bronnen
* A Designer’s Guide to the Terminal. (z.d.). React for Design. Geraadpleegd op 8 februari 2021, van https://react.design/terminal
* CrashCourse. (2017, 2 augustus). Keyboards & Command Line Interfaces: Crash Course Computer Science #22. YouTube. https://www.youtube.com/watch?v=4RPtJ9UyHS0
* Juniper Networks. (z.d.). Getting Started: A Quick Tour of the CLI - TechLibrary. Geraadpleegd op 8 februari 2021, van https://www.juniper.net/documentation/en_US/junos/topics/topic-map/getting-started.html
* Wes Bos. (2015, 9 april). Command Line Basics – Command Line Power User (2/11). YouTube. https://www.youtube.com/watch?v=DP218aBHm1Q
