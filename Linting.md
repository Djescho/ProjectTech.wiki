# Nog meer mooie code
Toen ik begon met coderen in Brackets moesten we de plugin 'beautify' installeren, en wow! Het maakte mijn code gewoon netjes. Linters doen het zelfde, maar dan net even ietsjes anders. Linters zijn stukjes code die jouw geschreven code controleert op fouten en alles visueel netjes ordent en neer zet. Hier een spatie weg, daar dubbele aanhalingstekens vervangen met enkele, de Linter kan het allemaal. Ik heb voor ESLint gekozen. In combinatie met de formatter Prettier is het idee dat bij opslaan je code gestyled wordt en de Linter de code gaat controleren.

## Linters vs formatters
Om goed te begrijpen wat linters zijn is het belangrijk om het onderscheidt tussen linters en formatters te begrijpen. Formatter zorgen voor mooie code. Met plugins zoals de hierboven genoemde beautify of prettier kan je er voor zorgen dat je code er overal hetzelfde uit ziet. Formatters corrigeren ook code die niet net staat geschreven, maar geeft geen error als er iets mis is met de code zelf. Linters daarentegen doen dit wel. Zij checken je code ook op syntactische fouten en geven vaak ook de mogelijkheid deze aan te passen. Hieronder heb ik een voorbeeld van hoe dit werkt.

**Formatters zorgen dat het er mooi uit ziet**
```
funcion hiThere () 
{
	console.log("hey you!"  )
}
hi There()
```

```
funcion hiThere() {
  console.log("hey you!")
}
hi There()
``` 

**Een linter lost syntactische errors op waarvan je code kan vast lopen. Ook geven ze foutmeldingen aan als de linter niet weet hoe die iets moet oplossen.**
```jsx
function hiThere() {
  console.log("hey you!")
}
hiThere()
``` 
<img width="1123" alt="Schermafbeelding 2021-04-09 om 00 53 25" src="https://user-images.githubusercontent.com/70486952/114106343-d8a04880-98ce-11eb-90b5-937bbeb7ee33.png">
eslint
<img width="1140" alt="Schermafbeelding 2021-04-09 om 00 54 15" src="https://user-images.githubusercontent.com/70486952/114106349-da6a0c00-98ce-11eb-85b5-8d8cca03471b.png">
stylelint

### Mijn keuze
Voor mijn Linter heb ik EsLint gekozen. Het was even puzzelen om er achter te komen hoe het nou werkt, maar het is gelukt. ESLint geeft mij errors in de terminal die me helpen problemen op te lossen. Dit kan bijvoorbeeld een ongedeclareerde variabele zijn. De linter checkt onderandere ook of er geen dubbele quotes worden gebruikt en of er semicolons worden gebruikt. Pagina's linten doe je met het volgende commando

```
npx eslint [file path] --fix
``` 

Voor stylelint gebruik ik het volgende commando

```
 npx stylelint "**/*.css"
```

npx zorgt er voor dat je direct eslint als keyword kan gebruiken in plaats van de hele path moet uit schrijven. 

Voor mijn CSS heb ik stylelint geïnstalleerd. Hoewel deze linter niet je code kan fixen, geeft het wel errors als je css niet netjes gebruikt (zoals ik). Wat ik er zo tof aan vind is dat het ook direct tips geeft over hoe je het kan aanpassen.
Als laatst heb ik ook nog prettier geïnstalleerd. Dit was eigenlijk mijn eerste formatter die ik als vscode plugin heb gedownload. Momenteel gebruik ik hem vooral voor het formatteren van HTML bestanden.

## Bronnen
* T. (2020, 23 september). What Is a Linter? Here’s a Definition and Quick-Start Guide. AI-driven E2E automation with code-like flexibility for your most resilient tests. https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
* The Coding Train. (2018, 13 maart). Linting with ESLint. YouTube. https://www.youtube.com/watch?v=clzTwZgMlqE
* Wes Bos. (2019, 12 maart). ESLint + Prettier + VS Code — The Perfect Setup. YouTube. https://www.youtube.com/watch?v=lHAeK8t94as
* Command Line Interface. (z.d.). ESLint - Pluggable JavaScript Linter. Geraadpleegd op 8 april 2021, van https://eslint.org/docs/user-guide/command-line-interface
* Getting started · stylelint. (z.d.). Stylelint. Geraadpleegd op 8 april 2021, van https://stylelint.io/user-guide/get-started
