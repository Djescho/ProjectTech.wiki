# Overal toegang
De rede waarom ik dit blok heb gekozen is omdat we bij CMD ontzettend veel leren over ontwerpen, maar we maken eigenlijk nooit een 'werkend' product. Daarom vind ik dit de gaafste stap van het hele proces, het live zetten van de applicatie. 
Ik heb gekozen voor Heroku, maar er zijn nog vele andere platformen waar je jouw applicatie op kan laten draaien. Heroku is prima voor één en kleinschalige projectjes, maar een platform als Firebase is bijvoorbeeld weer een stuk goedkopen als het gaat om het draaien van applicaties met meer gebruikers. 

Anyway, het live zetten van je app op deze platformen gaat ongeveer overal het zelfde, maar er zijn wel een paar dingen waar je op moet letten.

1. Verbind je Github repo met je gekozen hosting platform.
2. Depoly je applicatie
3. Zorg dat je hosting toegang heeft tot je database


### Mijn ervaring
Uiteraard ging het bij mij niet zo makkelijk. Er was ergens iets mis gegaan met mijn dependencies, waardoor de app niet kon draaien. Het duurde ook echt even voordat dit opgelost was, want ik had geen idee waar ik moest vinden wat er fout ging. Met wat hulp van een ICT vriend zijn we er uit gekomen. Gek genoeg heeft deze 'bug' er voor gezorgd dat ik een heel helder begrip heb van hoe applicaties geïnstalleerd worden, en wat nou de rol van het json bestand is. Na de dependenties op de juiste plek te hebben gezet was het gelukt! De app staat live. Het enige probleem was dat hij niks kom laden. Ik was vergeten het nieuwe IP adres te whitelisten in mijn database op MongoDB. Hierna was mijn app dan echt live. Dat voelt goed!
een tip: doe het lekker via de GUI interface, de terminal doet exact het zelfde, maar maakt alles 10x ingewikkelder.

## Bronnen
* Rizvi, S. (2020, 27 juli). 7 of the best Heroku alternatives (free|paid). GeekyMint. https://geekymint.com/heroku-alternatives/
* Node.js | Heroku Dev Center. (z.d.). Heroku. Geraadpleegd op 8 februari 2021, van https://devcenter.heroku.com/categories/nodejs-support