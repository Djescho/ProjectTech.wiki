# git strategy
Om te beginnen, wat is een git strategie? 
Een git strategie is de manier waarop jij de versie console van je project instelt. Bijvoorbeeld werk je binnen één branch, welke eisen stel je aan je commits, en hoe hou je bij wat je gedaan hebt. Later meer over deze onderwerpen. Om een goede git strategie op te kunnen stellen, is het belangrijk dat je weet hoe je met git werkt in de terminal.

De eerste stap is het initiëren van git. Hierdoor kan je git commando's gaan gebruiken om je project's versiecontrole te beheren. Hiervoor is de volgende code in de terminal voor nodig (in de root van je project).

```
git init
```

Nu is het tijd om je online GitHub repository te koppelen aan je lokale map. Hierbij beginnen we met het klonen van de repository. Hier heb je de url van je gifhup project nodig.

```
git clone <url> 
```

Git heeft nu een kopie van de online repositorie gemaakt, èn heeft direct verbinding met het project gelegd. Mocht hier iets fout gaan kan je je project url veranderen veranderen met het `git remote origin` commando.

Nu is het tijd om je eerste documenten naar je gifhup repository te versturen. Om te beginnen moet je alle bestanden die je wilt meesturen en opslaan. Bestanden die je wel op slaat maar **niet** wilt meesturen vermeld je in een .gitignore bestand. Nu is het tijd om git te laten weten dat we wat willen versturen. Om al je bestanden naar GitHub te synchroniseren gebruik je het volgende commando in je terminal:

```
git add .
//vergeet hier de punt niet!
```

Dit selecteert alle bestanden met een '.' in hun naam, om naar github gestuurd te worden. Elke keer als we wat versturen wordt er een nieuwe commit aangemaakt. Dit is de huidige versie van je project, en elke keer als je een nieuw commit maakt wordt er een nieuwe versie aangemaakt. Super handig! Bij deze commits hoort een commit message, een korte omschrijving van de aanpassingen in je nieuwe versie.
Na je `git add .` is het tijd om een commit aan te maken. Dit doe je met het volgende commando:

```
git commit -m"typ hier iets over deze versie van je project"
```

Nu heeft git alle bestanden die klaar staan om verstuurd te worden aan je laatste commit gelinkt. Nu is het tijd om het daadwerkelijk naar gifhup te versturen. Dit heet pushen en doe je met het volgende commando:

```
git push
```

git pusht nu al je bestanden naar de main branch in je repository. Als je nu naar je gifhup pagina gaat zul je zien dat er een nieuwe committee is binnengekomen. 

## Branches
GitHub werkt met branches. De standaard branch waar een project op wordt toegewezen is main of master. Branches maken het mogelijk om aan verschillende takken van je project te werken. Zo kan je een nieuwe branch aanmaken die development heet. Hierin kan je dingen testen zonder dat het de app op je main branch aantast. Dit is perfect als je de code van je project gebruikt in je main branch, om een webapplicatie ergens anders te laten draaien. Om code naar een andere branch te pushen hoef je alleen de naam van je branch achter je `git push` commando zetten. Hieronder pushen we naar de branch dev:

```
git push origin dev
```

## Nog meer handige git commando's

```
git status
//Doe je na git add om te kijken welke bestanden er meegestuurd gaan worden, super handig! Deze gebruik ik zelf veel
```
```
git pull
//Download je GitHub repository om met je lokale bestanen te updaten. Dit is handig als je iets op GitHub hebt aangepast en je die veranderingen lokaalt wilt meenemen
```

## Mijn git strategie
Ik vind coderen nogal eng. Één verkeerde letter en je hele code kan niet meer werken. Daarom kies ik er voor om elke keer als ik aan een stukje code heb gewerkt een commit te maken. Zo verlies ik niet te veel voorgang, mocht er iets mis gaan. Omdat ik voor veel commits ga, vind ik het belangrijk dat mijn commit messages kort en bondig blijven. Bij elke nieuwe 'grote' update leg ik in de message uit wat er nieuw is en wat er is veranderd. Een kleine verandering zal bestaan uit een simpele update + onderdeel.

### Commit message tips en tricks
Commit messages kan je zo uitgebreid mogelijk maken als je zelf wilt. Om lange commits structuur te geven, en om ze correct binnen te laten kopen zijn er een aantal dingen waar je op moet letten. 
* Als eerst sluit je de titel van je commit nooit af met een punt.
* Houd je bericht kort en bondig. Zorg dat het duidelijk was je hebt gedaan en of ze invloed hebben op andere onderdelen.
* zorg dat je commit antwoord kan geven op de volgende zin: "Als je deze commit toevoegt, gebeurt er dit:..."

### Mijn ervaring
Als eerste is mijn eerste repo stuk gegaan. Ik had moeite met het pushen van mijn code, dus ging ik op zoek naar een antwoord op google. Waarschijnlijk hebben deze oplossingen er voor gezorgd dat ik naar een niet bestaande branch ging pushen. Dit gecombineerd van mijn toen nog minimale begrip zorgde er uiteindelijk voor dat zowel git push als git fetch niet meer werkte. Hierna heb ik een nieuwe repo aangemaakt en ben ik daar opnieuw begonnen. Voor dat ik aan git begon heb ik nog eens goed dorogelzen hoe het zou moeten, en sinds dien heb ik er geen problemen meer mee gehad. Mij heeft het commando `git status` heel erg geholpen om dingen te verhelderen.
Ook kwam ik er heel erg laat achter dat je commits titels kan geven.

### Bronnen
* Beams, C. (2021, 27 januari). How to Write a Git Commit Message. Chris Beams. https://chris.beams.io/posts/git-commit/
* Codecademy. (2019, 12 juni). How to Push Code to Github. YouTube. https://www.youtube.com/watch?v=wrb7Gge9yoE
* K. (z.d.). k88hudson/git-flight-rules. GitHub. Geraadpleegd op 17 februari 2021, van https://github.com/k88hudson/git-flight-rules/#i-want-to-start-a-local-repository
* Traversy Media. (2017, 5 februari). Git & GitHub Crash Course For Beginners. YouTube. https://www.youtube.com/watch?v=SWYqp7iY_Tc