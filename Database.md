# De databank
Als je iets met gebruikers of data opslag wil doen heb je een database nodig. MongoDB Atlas werd aangeraden dus dit is wat ik heb gebruikt. Omdat we een nodeJs applicatie willen runnen kunnen we niet zomaar elke database host kiezen, maar eentje die data opslaat als simpele objecten. 
Het eerste wat gedaan moet worden is het instellen van je database. Dit proces spreekt voor zich en gebeurt via de MongoDB website. Zodra je een cluster hebt aangemaakt kan je beginnen met het installeren van de MongoDB node module. Dit doe je met het volgende commando in je terminal in te voeren:

```
npm install mongodb --save
```

Nu is het tijd om de applicatie te verbinden met de MongoDB database. Dit wordt bij mij in een apart javascript bestand gedaan waarbij er verschillende functies aanroepen kunnen worden, die verschillende CRUD (create read update delete) commando's uitvoeren. In het geval van mijn applicatie gebruik ik de database voor het opslaan van profielen. 

## Database structuur
Nu ik data vanuit mijn programma naar mijn database kan sturen, is het tijd om die verstuurde data onder de loop te nemen. Net zoals in JavaScript werkt mongo db met objecten als database entries. Dit betekend dat ik in mijn scripts objecten kan opbouwen en deze vervolgens naar de server kan sturen. Ik heb hieronder een diagram gemaakt van hoe dit communicatie proces er uit ziet:

![Database model](https://github.com/Djescho/ProjectTech/blob/main/public/images/databasemodel.png)

## Bronnen
* Get Started with Atlas — MongoDB Atlas. (z.d.). MongoDB. Geraadpleegd op 3 maart 2021, van https://docs.atlas.mongodb.com/getting-started/
* Slant - 16 Best databases to use for Node.js applications as of 2021. (2021, 6 maart). Slant. https://www.slant.co/topics/179/%7Ebest-databases-to-use-for-node-js-applications