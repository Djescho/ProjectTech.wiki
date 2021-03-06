# Tray tables up please!
Vroeger wilde ik altijd Steward worden. De glamour, dé glimlach, "koffie/thee?" en de o zo door mij beaamde veiligheid demo. Wat een show.
Wat ik vroeger nooit begreep is waarom ze daarna altijd nog even kwamen kijken voor dat we de lucht in gingen. Dat we onze riemen vast moesten doen oké, maar kon dat raampje open en mijn tafeltje naar benenden nou echt zo veel kwaat? Well, it does, daar ben ik inmiddels achter gekomen. De hele waarom is niet zo interessant, maar kort gezegd doen ze een cabine check om de cabine helemaal veilig, netjes, en schoon te maken voordat ze de lucht in gaan. 
![Afbeelding van stewardess die man met laptop aan kijkt met jas over haar arm](https://images.pexels.com/photos/3119978/pexels-photo-3119978.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=750&w=1260)
_Afbeelding 1_

Hoisting is één van die stewards binnen javascript. Zodra een javascript bestand ingelezen wordt door een computer, zorgt hoitsting er voor dat alle variabele die we zonder een var/let/const gedefineerd hebben naar de top van hun scope gaan. Dit is ongeacht of dit local of global scopes gaat. Dit betekend dat declaraties die vòòr (hun gelijke) variabele staan gebruikt kunnen worden door andere functies. In het voorbeeld hieronder wordt bij het uitvoeren van deze code de declaratie op de global scope 'gehoist'.

```
function geHoist() {
    x = 18
    var y = 22
}
geHoist()
console.log(x)// console: 18
console.log(y)// undefiend
```

Met hosting kan je dus zonder functies aan te roepen output krijgen van een declaratie binnen een functie.

Closures zijn functies in functies. Een specifiek kenmerk van closures is dat functies de scope van hun parent functie kunnen onthouden.
Hierdoor is het mogelijk om meerdere functies met verschillende functionaliteiten (die dezelfde data nodig hebben), binnen één functie te laten draaien. Dit klinkt nog een beetje cryptisch, maar het voorbeeld hieronder moet het wat verhelderen
```
function zegEensBoe( message ){
  let grootsteAngst = "wezel";
  setInterval( function timer() {
    console.log( message + grootsteAngst ) //console: BOE zegt de wezel
  }, 1000)
}

zegEensBoe('BOE zegt de')
```

Wat er gebeurt is dat de data in de buitenste functie (zegEensBoe) binnen komt, en de binnenste functie die data (of andere vastgestelde variabele) kan gebruiken. Closures zijn heel gebruikelijk in Javascript en zorgen er voor dat je code een stuk compacter wordt. Als Hoisting de steward is, is Closure de trolley; een karretje serveert veel verschillen dingen.

### Bronnen
* GeeksforGeeks. (2020, 8 januari). JavaScript | Hoisting. https://www.geeksforgeeks.org/javascript-hoisting/
* W3C. (z.d.). JavaScript Hoisting. w3schools. Geraadpleegd op 7 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp
* Cosset, D. (z.d.). Explaining Closures. CodinGame. Geraadpleegd op 7 maart 2021, van https://www.codingame.com/playgrounds/5339/explaining-closures
* Lacy, K. (z.d.). [Stewardess in gangpad]. Pexels. https://www.pexels.com/nl-nl/foto/persoon-die-zich-in-het-passagiersvliegtuig-bevindt-3119978/