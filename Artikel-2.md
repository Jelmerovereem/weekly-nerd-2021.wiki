# Het maken van je eigen NPM package
Ik heb onlangs mijn eigen simpele [NPM package](https://docs.npmjs.com/about-packages-and-modules) gemaakt. En heb dit erg positief ervaren.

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

