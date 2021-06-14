# Statisch builden en serveren van je webpagina's

"Normale" web-apps met servers serveren alle pagina's & content dynamisch. Bij elke request worden pagina-templates gerenderd en geserveerd. Bij dit renderen kunnen er veel stappen komen kijken, zoals data ophalen uit een database, data ophalen van een API, data aanpassen, etc. Bij data dat snel update en ook up-to-date **moet ** zijn is dit wel van belang.  
Maar als je data & content hebt dat niet constant aangepast wordt is statisch builden & serveren van je web-pagina's erg interessant.

Om beter de voordelen te begrijpen van statisch builden gaan we even een vergelijking maken. Een vergelijking tussen dynamisch serveren & statisch serveren.

<img width=800 src="https://about.gitlab.com/images/blogimages/ssg-gitlab-pages-series/part-1-dynamic-x-static-server.png" alt="dynamicvsstatic">

[Bron](https://about.gitlab.com/blog/2016/06/03/ssg-overview-gitlab-pages-part-1-dynamic-x-static/)

Deze afbeelding verduidelijkt wat ik in het begin zei, bij dynamisch serveren moet de server bij elke request allemaal stappen doorlopen(processing), bij statisch serveren hoeft de server alleen de opgevraagde pagina terug te sturen, zonder allemaal stappen door te lopen. Dit kan erg veel tijd winnen.

## Voorbeelden
Eerst een voorbeeld over dynamisch serveren:  
Stel je hebt een web app voor nieuwsartikelen met Node.js & express.

_server.js_
```js
app.get("/overview", async (req, res) => { // request on /overview
  const articles = await db.get("articles"); // artikelen opvragen uit database

  articles.sort(); // voeg logica & verwerkingen toe op de artikelen

  res.render("overviewPage", { // render en serveer de overview pagina met de opgevraagde nieuws artikelen
    articles
  })

})
```
Dit stukje code wordt elke keer uitgevoerd als een bezoeker de pagina opvraagt.

Bij een statische app wordt van te voren voor alle nieuws artikelen de pagina's al gebuild.  
Dit kan je als volgt doen:

* Je stopt je gebuilde pagina's in een map, bijvoorbeeld de `dist` map.
* Deze `dist` map moet je voor elke build weer leeg maken zodat deze map wel up-to-date blijft en geen oude pagina's overhoud.

_package.json_
```json
scripts: {
  "prebuild": "node scripts/clearDist.js",
  "build": "node scripts/buildFiles.js"
}
```
In je package.json zet je je build commands, de server voert deze bij het opstarten/deployen van je app uit.

_clearDist.js_
```js
const rimraf = require("rimraf"); // npm package voor het verwijderen van bestanden
/* of */
import rimraf from "rimraf";

rimraf("./dist/*", () => console.log("cleared dist")); // verwijder alle bestanden & sub-mappen in de dist map
```

Bij het builden van alle bestanden moet je een paar stappen doorgaan:
1. HTML pagina's genereren
2. assets zoals css en js files kopiëren & plakken
3. statische assets zoals images kopiëren & plakken

_buildFiles.js_
```js
const ejs = require("ejs"); // kan ook een andere template engine zijn
const fs = require("fs"); // file system, zit ingebouwd in node.js
const gulp = require("gulp");
const cleanCss = require("gulp-clean-css");
const concat = require("gulp-concat");

async function generateHTML() {
  const articles = await db.get("articles");

  // overview pagina renderen
  const overviewHtml = await ejs.renderFile("views/overviewPage.ejs", {articles}, {/*bepaalde options*/})
  fs.writeFile("./dist/overview.html", overviewHtml, (err) => {
    // vang error op
})

  articles.forEach(article => {
    const html = await ejs.renderFile("views/articleTemplate.ejs", {articleContent, articleMetadata}, {/*bepaalde options*/});
    fs.writeFile(`./dist/article/${articleName}.html`, html, (err) => {
      // vang error op
    })
  })

}

function generateAssets() {
/*
  dit zijn optionele stappen, gulp zorgt ervoor dat de css bestanden kleiner worden en het maar 1 bestand wordt,
  zodat je telkens maar 1 css bestand hoeft te serveren, hierdoor gaat het serveren nog sneller.
  dit kan je ook met js & andere statische bestanden doen op dezelfde manier
*/
  gulp.src([
    "./static/styles/*.css"
  ])
  .pipe(cleanCss()) // minifies the CSS files
  .pipe(concat("main.css")) // concat all css files to one file
  .pipe(gulp.dest("./dist/styles/"))
}

generateHTML()
generateAssets()
```

En voila, je pagina's zijn statisch gegenereerd bij elke build.
Je kan deze builds nog verder uitbreiden door nog meer pagina's te builden en/of technieken toe te passen. Dat ligt aan jouw project en je needs hiervoor.
Bij dit voorbeeld voor de nieuwsartikelen zou je bij elke nieuwe artikel een nieuwe build kunnen laten uitvoeren.