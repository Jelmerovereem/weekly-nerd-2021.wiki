# Wat zijn cron jobs en hoe kan je deze gebruiken in je Node.js app

## Wat zijn cron jobs?
Het kan best zijn de je al wel een keer hebt gehoord van _cron jobs_. Een cron job is een commando die op een gegeven tijdstip een script of een stuk code uitvoert. Het instellen van dit tijdstip kan een heel specifiek tijdstip zijn maar ook bijvoorbeeld om de zoveel dagen, maar daarover later meer. Deze jobs zitten op Unix (besturings)systemen.

## Waarvoor worden cron jobs gebruikt?
Cron jobs worden vooral gebruikt bij servers en andere systemen. Met cron jobs kan je bijvoorbeeld geplande back-ups uitvoeren, bestanden verwijderen(zoals log bestanden die niet meer nodig zijn) en nog veel meer. Maar cron jobs zijn ook te gebruiken bij web applicaties, in Node.js bijvoorbeeld. Voor web applicaties heb je de volgende use cases:
* Abonnementen met een vervaldatum eindigen
* Je emails/nieuwsbrieven plannen
* Het vervallen/verwijderen van cached data
* Bepaalde fetches uitvoeren en die data opslaan
* En nog veel meer... (misschien heb je zelf een leuk idee?)

## Waar bestaat een cron job uit?
Een cron job bestaat uit 2 delen.
1. De timing
2. De command/functie die uitgevoerd wordt

### Timing
De timing van een cron job heeft 5 delen:

<img src="https://help.hosticron.com/wp-content/uploads/2019/12/cron-job-format-1.png" width="500">

[Bron](https://help.hosticron.com/how-to-setup-cron-job-in-directadmin/)

Je bent helemaal vrij in het invullen van deze timer.

Als we iets **elke minuut** willen uitvoeren:
```
* * * * *
```

Je kan ook heel specifiek zijn door middel van alle 5 delen in te vullen, bijvoorbeeld:
```
0 17 2 7 5
```

Dit geeft aan dat om **17:00 op 2 juli, vrijdag** iets moet worden uitgevoerd.

Maar je kan ook minder specifiek zijn door middel van een deel te vervangen met een *. Dit betekent dat elke mogelijkheid van dat deel geldt.  
Stel we vullen dit in:
```
0 17 2 7 *
```

Dit representeert elke "day of week". Dus nu wordt elke 2 juli om 17:00 iets uitgevoerd i.p.v. dat het een vrijdag **moet** zijn.

Dit zijn de basics voor een cron job, er zijn nog meer mogelijkheden om de timing in te stellen, bijvoorbeeld om elke 30 minuten iets uit te voeren. Kijk hiervoor op google of kijk [hier](https://ostechnix.com/a-beginners-guide-to-cron-jobs/#cron-jobs-tutorial).

### Commando/functie die uitgevoerd moet worden
Nadat je de timing hebt bepaald kan je de commando/functie noemen die dan uitgevoerd moet worden. Normaal gezien maak je in je terminal een cron job aan met:
```
$ crontab -e
```

En schrijf je je cron job zo:
```
* * * * * /path/to/script/script.sh
```

## Cron jobs in Node.js
In Node.js kan je ook cron jobs maken en gebruiken met behulp van een npm package zoals [node-cron](https://www.npmjs.com/package/node-cron).

Nadat je deze package hebt geïnstalleerd in je project gebruik je dit als volgt:
```js
const cron = require('node-cron');

cron.schedule('0 17 2 7 *', () => {
  console.log('Deze log wordt uitgevoerd op elke 2 juli om 17:00')
})

// of

function sendNewsLetter() {
  mail.send();
}

cron.schedule('0 17 2 7 *', sendNewsLetter);
```

Er zijn nog meer functies die deze package aanbied, kijk daarvoor in de documentatie van je package.


## Bronnen
* [A Beginners Guide To Cron Jobs](https://ostechnix.com/a-beginners-guide-to-cron-jobs/)
* [Scheduling Tasks with Cron Jobs
](https://code.tutsplus.com/tutorials/scheduling-tasks-with-cron-jobs--net-8800)