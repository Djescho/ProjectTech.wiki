# Binnen of buiten?

Laatst was ik (as usual in 2021) aan het video bellen met een van mijn vrienden. Blijkbaar had zijn robotstofzuiger de boel op stelten gezet thuis, en hij vond het hilarisch. Ik? Ik kon er niet meer dan een glimlachje vanaf brengen. "je had er bij moeten zijn" zei die.
Nu vraag je je waarschijnlijk af: wat heeft dit met javascript te maken? Nou eigenlijk best veel:

Variable zijn een van de fundamentele onderdelen van Javascript, maar op basis van hun locatie bedienen ze verschillende gebieden binnen je code. Laat ik het verhaal van hierboven even in een javascript functie zetten, twee om beter te zeggen. De eerste functie noemen we 'vriendMetRobotstofzuiger'. Hierin declareren we een variabele genaamd 'superLeukverhaal' die we de regel er onder gelijk stallen aan 'haha'. Aan het eind van deze functie loggen we deze naar de console en krijgen we 'haha' terug, tof! Nu maken we daaronder een functie aan die we 'ik' noemen. In deze functie log ik alleen het 'superLeukverhaal' maar in de console krijg ik geen gelach terug. Dit komt omdat ik er niet bij was toen 'superLeukverhaal' werd aangemaakt in de functie 'vriendMetRobotstofzuiger'.

```
function vriendMetRobotStofzuiger() {
  let superLeukverhaal;
  superLeukverhaal = "haha";
  console.log(superLeukverhaal);
  //console: 'haha'
}
function ik() {
  console.log(superLeukverhaal);
  //console: undefiend
}
vriendMetRobotStofzuiger()
ik()
```


Stel we allemaal hebben gezien dat de robotstofzuiger de vaas van oom Jan om stootte, dan kunnen we er allemaal om lachen, want we hebben het allemaal zien gebeuren. Als we de functies van hierboven nemen en de variabele 'superLeukverhaal' buiten de functie plaatsen kunnen beide functies 'haha' loggen op de console.

```
let superleukverhaal;
function vriendMetRobotStofzuiger() {
  superleukverhaal = "haha";
  console.log(superleukverhaal);
  //console: 'haha'
}
function ik() {
  console.log(superleukverhaal);
  //console: 'haha'
}
vriendMetRobotStofzuiger()
ik()
```

Waarom de functie 'ik' deze keer wel 'haha' naar de console logde heeft alles met de scope te maken. Omdat de variabele **buiten** de functies gedeclareerd wordt, kunnen beide functies de variabele gebruiken. Dit heet _Global Scope_.
In het eerste voorbeeld wordt de variabele alleen aangemaakt (en daarbij gebruikt) in de functie 'vriendMetRobotStofzuiger', waardoor deze variabele alleen in die functie beschikbaar is. Dit heet _Local Scope_.