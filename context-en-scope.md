## 360 No-scope is geen goed idee
De scope van een variable heeft te maken met de plek waarop ze in de code staan. Er zijn twee soorten scopen waar variabele kunnen staan, maar om dat goed te begrijpen moeten we eerst even kijken naar de variabele zelf. 
De meeste van ons leren met Javascript om het keyword 'var' te gebruiker om aan te geven dat je een variabele wilt declareren. Dit gebruiken we nu niet meer omdat 'var' een hele gekke eigenschap heeft:

Als je een variabele op de global scope van een project zet, betekend dit dat **alle** andere blok functies binnen het document gebruik kunnen maken van de gedeclareerde variabelen.

```
var oud = 'ik heb een probleem dus ik verdwijn'
let vervanger = 'ik vervang de var'
const nieuw = 'ik ben nieuw'

function whatsNew() {
	console.log(vervanger)
}
console.log(oud)
whatsNew()
//console: ik heb een probleem dus ik verdwijn
//console: ik vervang de var
```

### Constante

```
const nieuw = 'mij kan je niet aanpasssen'
function() {
	nieuw = 'iets anders'
	//console: error constante kunnen geen nieuwe waarde krijgen
}
```

Maar wat nou als we de variable binnen een blok functie declareren? Dit betekend dat die variabele **alleen** binnen die functie gebruikt kan worden. Hier gaat het niet helemaal goed als we var gebruiken. Variabele gedeclareerd binnen functies gedragen zich zoals verwacht. Als we proberen de variabele buiten de functie aan te roepen krijgen we een error; we proberen een variabele buiten de functie waarin hij gedeclareerd is aan te roepen.

Waar var de mist in gaat is als we het zelfde proberen binnen een blok functie zoals een if statement. Gek genoeg kunnen we deze variabele wel aanroepen buiten zijn blok scope.

```

function setVar() {
	var oud = 'verleden tijd'
}
console.log(oud)
setVar()
//console: error oud bestaat niet

	function scope
<--------------------------------->
	block scope

If (1 == 1) {
	var oud = 'verleden tijd'
}
console.log(oud)
setVar()
//console: 'verleden tijd'
```

'let' lost dit probleem op door in een blokfunctie ook een error te geven als er geprobeerd wordt een blok scope variable in de global scope aan te roepen.

```
function setLet() {
	let vervanger = 'zo hoort het'
}
console.log(oud)
setLet()
//console: error oud bestaat niet

	function scope
<--------------------------------->
	block scope

If (1 == 1) {
	 let vervanger = 'zo hoort het'
}
console.log(oud)
setVar()
//console: error oud bestaat niet
```

Waarom hebben ze dan niet gewoon de eigenschap van 'var' aangepast? Omdat anders miljoenen sites zouten crashen. Ook al heeft het 'var' keyword een bug, miljoenen websites zijn om die bug heen gebouwd. Het updaten van het 'var' keyword zou er voor zorgen dat al die frameworks in zouden storten omdat er opeens wel error komt als je 'var' buiten zijn scope probeert te declareren.

## This, is about Context
Van Variabele scopes gaan we nog even langs Javascript context. De context binnen je Javascript code is **altijd** de waarde van het 'this' keyword. Met dit keyword vraag je het object op van het huidige stukje code waar je in zit. Als je een 'this' global aan roept, krijg je dan ook het window object van de browser terug. Als we kijken naar de functionaliteit binnen methods dan geeft 'this' je de mogelijkheid objecten binnen hun eigen object aan te passen en uit te lezen. Met het voorbeeld hieronder maken we samen met het 'this' keyword een nieuw object aan.  

```
function Song(title, artist) {
	this.title = title
	this.artist = artist
	console.log(this)
	// console: Song {title: "Love Yourself", artist: "Justin Bieber"
}
const t = new Song('Love Yourself', 'Justin Bieber')

```

Wat er gebeurd is dat het new keyword er voor zorgt dat er een nieuw object wordt aangemaakt. Het 'this' keyword maakt hier gebruik van en zegt dat het nieuwe object twee nieuwe eigenschappen krijgt (title en artist), en toont dit nieuwe object vervolgens in de console.

Als laats hebben we nog de execution context van Javascript. Dit is de manier waarop javascript wordt uitgelezen als we heb inladen op het web. Het inladen van een javascript gebeurd in twee stappen, met als eerste stap de 'creation phase'. Hierbij worden de window en/of global objecten aangemaakt, worden alle global variables in het geheugen op geslagen, en wordt er gekeken of er geen errors in zitten (undefined bijvoorbeeld). Vervolgens wordt het script uitgevoerd, de 'execution phase'. Nu gaat Javascript engine in de browser daadwerkelijk de code uitlezen en hier mee aan de slag. Dit gebeurd regel voor regel en hieronder heb ik een kort scriptje staan met uitleg wat er bij welke stap gebeurd.

```
let title = 'MOOO!'
	//zet de vairable title gelijk an de string 'MOOO!'

let artist = 'Doja Cat'
	//zet de vairable artost gelijk an de string 'Doja Cat'

function song(tit, art) {
	//deze functie kan aangroepen worden en geeft het antwoord van de optelsom
	//van mijn argumenten

	console.log(tit + ' ' + art)
	// console: 'MOOO! Doja cat'

}
song(title, artist)
	//start de functie met de variabele title en artist als argumenten
```

### **Bronnen**

- Busbee, K. L. (2018, 15 december). Scope – Programming Fundamentals. Pressbooks. [https://press.rebus.community/programmingfundamentals/chapter/scope/](https://press.rebus.community/programmingfundamentals/chapter/scope/)
- The term “Context” in programming? (2011, 26 mei). Stack Overflow. [https://stackoverflow.com/questions/6145091/the-term-context-in-programming](https://stackoverflow.com/questions/6145091/the-term-context-in-programming)
- What is the meaning of context in programming? - Quora. (2015). Quora. [https://www.quora.com/What-is-the-meaning-of-context-in-programming?share=1](https://www.quora.com/What-is-the-meaning-of-context-in-programming?share=1)
- Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Geraadpleegd op 8 april 2021, van [https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786](https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786)
- Programming with Mosh. (2018, 15 mei). JavaScript this Keyword. Geraadpleegd op 8 april 2021, van [https://www.youtube.com/watch?v=gvicrj31JOM](https://www.youtube.com/watch?v=gvicrj31JOM)
- Understanding JavaScript Execution Context By Examples. (2020, 30 januari). Geraadpleegd op 8 april 2021, van [https://www.javascripttutorial.net/javascript-execution-context/](https://www.javascripttutorial.net/javascript-execution-context/)