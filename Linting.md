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


![screenshot uit vscode](https://github.com/Djescho/ProjectTech/blob/main/public/images/wiki/linter.png)

### Mijn ervaring
Voor mijn Linter heb ik EsLint gekozen en ik krijg het maar niet lekker aan de praat. Misschien heb ik het incorrect geinstaleered, maar hij doet z'n werk niet (of ik kom er niet achter hoe het wel moet). Voordat ik Eslint installeerde deed Prettier naar mijn idee al het werk al, maar toen de Linter er bij kwam deed niks het meer kwa formatting. Gelukkig heb ik de Linter pas laat in het project geïnstalleerd dus het leverde niet te veel problemen op.

## Bronnen
* T. (2020, 23 september). What Is a Linter? Here’s a Definition and Quick-Start Guide. AI-driven E2E automation with code-like flexibility for your most resilient tests. https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
* The Coding Train. (2018, 13 maart). Linting with ESLint. YouTube. https://www.youtube.com/watch?v=clzTwZgMlqE
* Wes Bos. (2019, 12 maart). ESLint + Prettier + VS Code — The Perfect Setup. YouTube. https://www.youtube.com/watch?v=lHAeK8t94as
* Command Line Interface. (z.d.). ESLint - Pluggable JavaScript Linter. Geraadpleegd op 8 april 2021, van https://eslint.org/docs/user-guide/command-line-interface
* Getting started · stylelint. (z.d.). Stylelint. Geraadpleegd op 8 april 2021, van https://stylelint.io/user-guide/get-started
