# Het maken van je eigen NPM package
Ik heb onlangs mijn [eigen](https://www.npmjs.com/package/localhost-logger) simpele [NPM package](https://docs.npmjs.com/about-packages-and-modules) gemaakt. En heb dit erg positief ervaren.

<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--UBzZNi8---/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://thepracticaldev.s3.amazonaws.com/i/s5c8esu3d7ppmotmb95l.jpg" width="500">

[Bron](https://dev.to/adrianbdesigns/checklist-for-choosing-an-optimal-npm-package-4dpm)

## Waarom zou je een eigen NPM package maken?
Laat ik eerst is uitleggen waarom je een eigen NPM package zou maken.  
1. Als je een zelf geschreven functionaliteit in meerdere projecten wilt gebruiken
2. Als een al bestaande package teveel (sub)dependencies heeft of te groot is
3. Bijdragen aan open-source (software)
   * Je komt zelf met een leuk/goed idee wat andere developers goed zouden kunnen gebruiken
   * Er is vanuit de developer-community veel vraag naar een bepaalde functionaliteit

Ik ga in dit artikel beschrijven hoe ik mijn NPM package tot stand heb gebracht.

## Het idee/concept
Ik was aan een Node.js project aan het werk en wilde graag mijn app zien op mijn telefoon tijdens het developen.  
Ik wist dat je via je IPv4 adres(vervangt `localhost`) je app kon openen. Alleen de laatste 2 cijfers van dit adres veranderen de heletijd, dus ik wilde graag dat ik tijdens het opstarten van mijn app kon loggen wat mijn IPv4 adres is en dit kan openen op mijn telefoon.  
Dus ik zocht op hoe je je IP adres in Node.js kan loggen, ik kwam erachter dat dat wel een stuk code is om elke keer te typen/gebruiken. Dit kan natuurlijk veel makkelijker dacht ik.  
En zo kwam ik op het idee om dit om te zetten naar een simpele package die ik dan bij elk project makkelijk kan aanroepen.

## Initiëren
Maak eerst een git(hub) repo aan om je package bij te houden en straks je package readme aan te passen.
Clone deze repo lokaal en browse in je terminal naar deze repo.  
De informatie over de package staat in een `package.json` bestand, die gaan we eerst aanmaken met `npm init`.  
Hiervoor run je `npm init`.  
Vul het als volgt in met jouw bijpassende informatie:
```
name: localhost-logger
version: 1.0.0
description: A package to log your IPv4 address for developing on your phone
entry point: index.js
```

## De functionaliteit
Nu we de package lokaal hebben geinitiëerd kunnen we beginnen met het schrijven van de functionaliteit.  
Dit is de code die ervoor zorgt dat je IPv4 adres wordt opgevraagd, ik ga hier niet op in omdat hier jouw eigen logica komt:
```js
// index.js
const os = require("os"); // require built-in os module https://nodejs.org/api/os.html

const localLog = (port) => {
        /* get IPv4 address from networkInterfaces */
	const nets = os.networkInterfaces();
	const results = Object.create({});
	for (const name of Object.keys(nets)) {
		for (const net of nets[name]) {
			if (net.family === "IPv4" && !net.internal) {
				if (!results[name]) {
					results[name] = [];
				}
				results[name].push(net.address);
			}
		}
	}
	let ipstring;
	results.wifi0 ? ipstring = `${results.wifi0[0]}:${port}` : ipstring = "...IPv4 not available..."; // if the address is available, set it on ipstring
	return console.log(ipstring); // return a console log with the ip address
}
```
Hier heb ik een functie gemaakt die het ip adres opvraagt en een console.log returned met het ip adres en de meegegeven port.

Deze `localLog` functie moet ik nu exporteren zodat gebruikers deze functie kunnen importeren in hun project.  
Dit doe ik door middel van dit toe te voegen onderaan het bestand:
```js
module.exports = localLog;
```

## Publiceren
Na het maken van de functionaliteit wil je je package publiceren naar de npm registry.  
Eerst moet je hiervoor een account hebben in de registry, dat kan [hier](https://www.npmjs.com/signup).  
Zodra je deze hebt gemaakt moet je in je terminal inloggen met dit account, dit doe je met `npm login`

Als je een account hebt en bent ingelogd run je `npm publish` om je package online te zetten op de registry!  
En klaar ben je. Je package staat nu online op de npm registry.

## Documenteren
Het is nu erg vaag voor gebruikers hoe ze jouw package moeten gebruiken, het is daarom handig om een (korte) documentatie te schrijven. Dit kan je doen in de readme van je git(hub) repo, je moet hiervoor wel in je `package.json` goed je _repository object_ en _homepage entry_ invullen.

In je documentatie schrijf je in het kort wat je package inhoudt.  
Daarna laat je met code snippets zien hoe de gebruiker je package kan gebruiken.  
Bekijk [hier](https://github.com/Jelmerovereem/localhost-logger/blob/main/README.md) de korte documentatie die ik heb geschreven.