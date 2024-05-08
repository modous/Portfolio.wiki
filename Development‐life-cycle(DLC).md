Welcome to the Portfolio wiki!


# Analyseren

## Opdracht
>03/04/2024

Ik moet binnen 4 weken een portfolio website maken met Express, nodeJS en een headless CMS waar ik Hygraph voor heb gekozen. Ik wil voor dit project 1 pagina maken die toegankelijk en responsive is. Ik moet hier mijn skills kunnen zien en links naar projecten waar ik aan gewerkt heb. Ook moet er een about me komen die uitlegt wie ik ben en wat mijn hobby's bijvoorbeeld zijn.

Waarom ik voor Hygraph heb gekozen is omdat ik hier eerder mee heb gewerkt en er veel documentatie online over te vinden is.

Voor het opstarten van het project heb ik in mijn oude projecten gekeken voor de structuur en deze 2 links gebruikt om de server kant klaar te zetten: https://hygraph.com/blog/working-with-expressjs-and-hygraph en https://expressjs.com/en/starter/hello-world.html.

Dit is de command die ik heb gebruikt om alle benodigde packages te installeren:

```
npm install awesome-graphql-client node-fetch express
```

Om de app lokaal te laten draaien gebruik je deze command:

```
node index.js
```


Omdat ik awesome-graphql-client gebruik was het nodig om een andere versie van node fetch te installeren:

```
npm install node-fetch@2
```

Hiermee zorgde ik ervoor dat hij compatible is met de dependecies van awesome-graphql-client.

Ook moest ik ejs installeren:

```
npm i ejs
```

Nu kon ik mijn code laten draaien en zag ik "Hello world" in beeld.

## Projectboard

Ik ben begonnen met het maken van een projectboard om all mijn taken er in te zetten. Ik heb de Moscow en de DLC aan de taken toegevoegd maar heb ook planning poker toegepast op elke taak. Zo ziet mijn projectboard er uit:

<img width="1203" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/0fd65e8d-4b4c-4b20-bfc3-553dd98bc0f1">

Hierbij nog de link naar mijn projectboard: https://github.com/users/modous/projects/7/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C87257315%2C87257317%2C87257316%2C87257318%2C%22Labels%22%5D



## Code conventies

- Duidelijke benamingen
- Semantische HTML
- Comments bij code waar nodig
- Duidelijke git commits/PR's


# Ontwerpen
>04/04/2024

Ik heb voor het beginnen met ontwerpen eerst even rond gekeken voor inspiratie. Ik heb daarvoor deze link gebruikt: https://colorlib.com/wp/best-portfolio-websites/

Daarna kreeg ik een idee om de hele achtergrond te vullen met een selfie en op de voorgrond allemaal informatie te plaatsen. Ook wou ik een link er in hebben die doorverwees naar mijn Github, om zo ook mijn werk te kunnen bekijken.

Dit is de eerste versie van mijn figma schets:

<img width="861" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e1097513-bc1b-4b98-9884-eb329b5cda5d">

Ik heb daarna nog een figma schets gemaakt met alle details en wat extra aanpassingen. Ik heb hier gelijk een breakdown van gemaakt:

<img width="556" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/73240846-9564-4980-ae50-07c99bcba441">

Ook leek het me een goed idee om een 2e pagina te maken met een display aan al mijn gerichte werk. Ik heb dit in stukjes gedesigned. Zo zie je hier mijn header:

<img width="544" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/1c59abce-faea-42af-a947-7bb375ab3bd4">

En hier een voorbeeld van hoe ik wil dat mijn 2e pagina er uit ziet:

<img width="601" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/96c4b9b0-db28-49f3-9412-76f56300c5a8">

Hier alles op 1 plaatje:

<img width="611" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/f7a9b2ea-1407-4e5d-9fde-b9c6944b00b1">

Ik ben na het krijgen van de feedback die ik kreeg nog een keer gaan schetsen om te kijken hoe het er uit zou zien:

<img width="258" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/ffef2cc6-66f2-4bca-a0a1-737a9860de6e">

Hierna ben ik de aanpassingen gaan toepassen.





# Bouwen

## Feature setup project
>04/04/2024

Ik ben begonnen met het opzetten van mijn project en heb daarvoor allerlei mappen en files aangemaakt. Hierna heb ik een index.js file aangemaakt waar ik express importeer, de url en key van Hygraph koppel, de data uit Hygraph ophaal en de port klaarmaak.

Ik heb een dotenv bestand aangemaakt en daar mijn Hygraph url en key in gestopt die ik zo importeer in mjn index.js:

```js
require("dotenv").config();
```
Dit is hoe je de express module importeert en een nieuwe express app aanmaakt:

```js
// Import the express module
const express = require("express");

// Create a new express app
const app = express();
```

Daarna zet ik een nieuwe graphQL client op die zo geconfigureerd is dat hij verbinding maakt met de hygraph URL en ook geef ik de key mee zodat hij toegang heeft tot de URL:

```js
const { AwesomeGraphQLClient } = require("awesome-graphql-client");
const fetch = require("node-fetch");

const client = new AwesomeGraphQLClient({
  endpoint: process.env.HYGRAPH_URL,
  fetch,
  headers: {
    Authorization: `Bearer ${process.env.HYGRAPH_KEY}`,
  },
});
```

Ook stel ik in wat voor template hij moet renderen. Ik kies hier voor EJS, dit zorgt ervoor dat hij mijn .ejs bestanden op de juiste manier leest:
```js
// Set ejs as the template engine
app.set("view engine", "ejs");
```

Hier maak ik een GET route for mijn index page die dus de query van Hygraph ophaalt. Als de data niet correct wordt opgehaald krijg je een nieuwe pagina met een error message te zien:

```js
// Create a GET route for the index
app.get("/", async function (_, res) {
  try {
    const query = `
      {
        people {
          age
          birthdate
          fullname
          id
          title
          aboutMe {
            text
          }
        }
      }
    `;

    const { people } = await client.request(query);

    res.render("index", { people });
    console.log(people);
  } catch (error) {
    console.error("Error fetching data:", error);
    // Handle the error appropriately, perhaps render an error page
    res.status(500).send("Error fetching data");
  }
});
```

En als laatst stel ik de poort nummer in(in dit geval 8000) en start ik de Express app waarbij ik de poort aanroep:

```js
// Set the port number for express to listen on
app.set("port", process.env.PORT || 8000);

// Start express, using the port number previously set
app.listen(app.get("port"), function () {
  // Log a message in the console and provide the port number
  console.log(`Application started on http://localhost:${app.get("port")}`);
});
```

## Feature add work page
>20-04-2024

Ik heb na het maken van een nieuwe design toch gekozen om voor een 2e pagina te gaan waar ik mijn werk kan laten zien. Ik heb hiervoor een work page aangemaakt in mijn views map en heb in de index.js file een nieuwe route moeten maken voor work. Ook moest ik voor deze pagina nog extra data ophalen. In dit geval de images voor elk project wou ik ook vanuit Hygraph halen. Dit is hoe ik de route heb uitgewerkt in de index.js file:

```js
app.get("/work", async function (_, res) {
  try {
    const query = `
      {
        people {
          fullname
          age
          birthdate
          id
          title
          aboutMe {
            text
          }
          image {
            url
          }
          project1 {
            url
          }
          project2 {
            url
          }
          project3 {
            url
          }
        }
      }
    `;

    const { people } = await client.request(query);

    // Render the 'work' template and pass the 'people' object to the 'head.ejs' partial
    res.render("work", { people });
  } catch (error) {
    console.error("Error fetching data:", error);
    // Handle the error appropriately, perhaps render an error page
    res.status(500).send("Error fetching data");
  }
});
```

Ook heb ik een button waarmee ik terug wou gaan naar de homepage. Ik heb hier ook een route voor gemaakt:

```js
app.get("/goback", function (req, res) {
  res.redirect("/");
});
```

## Feature add for loop
>18/04/2024

Ik heb na het analyseren van mijn code toch even gekeken hoe ik mijn code beter kon maken. Ik merkte dat ik in de HTML mijzelf aan het herhalen was in de work pagina. Ik heb toen gekozen hier een for loop van te maken.

Ik moest hiervoor eerst een nieuwe schema maken op Hygraph. Dit is hoe ik mijn project schema heb opgesteld:

<img width="672" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e3682c36-8620-4801-a84a-0866d6d0dd11">

Ik heb toen in de content 3 nieuwe entry's gemaakt van mijn projecten:

<img width="1336" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/13cfdba3-bd3e-48eb-9312-eedeab634f96">

In de code heb ik toen 2 nieuwe query's aangemaakt. 

De projectQuery:

<img width="544" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/c2b8890d-bd53-45a0-968d-f14172b75f59">

En de peopleQuery:

<img width="737" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/5ab2a902-582f-4d06-b695-6b331758ce45">

Hierna zorg ik ervoor dat ik beide objecten render in de work pagina omdat mijn header natuurlijk nog uit data van people bestaat.

Nadat ik klaar was met het klaarzetten van de data ben ik een for loop gaan schrijven met de juiste data:

```ejs
  <% projects.forEach(function(project) { %>
    <article class="work-article">
      <h2 class="work-title"><%= project.title %></h2>
      <a href="<%= project.url %>" target="_blank">
        <img class="work" src="<%= project.image.url %>" alt="" />
      </a>
    </article>
    <% }); %>
```

Ik schrijf zo veel minder code en het is veel netter op deze manier. Hier zie je hoe mijn code eerst was:

```ejs
<article class="work-article">
      <h2 class="work-title">My todo app</h2>
      <a href="https://github.com/modous/Todo-challenge" target="_blank"
        ><img class="work" src="<%= people[0].project1.url %>" alt=""
      /></a>
    </article>

    <article class="work-article">
      <h2 class="work-title">My we love web app</h2>
      <a href="https://github.com/modous/i-love-web-app" target="_blank"
        ><img class="work" src="<%= people[0].project2.url %>" alt=""
      /></a>
    </article>

    <article class="work-article">
      <h2 class="work-title">My FDND Squad page app</h2>
      <a
        href="https://github.com/modous/connect-your-tribe-squad-page"
        target="_blank"
        ><img class="work" src="<%= people[0].project3.url %>" alt=""
      /></a>
    </article>
```






# Integreren
>23-04-2024

Voor het live zetten van de website heb ik gekozen voor Vercel. Alleen liep ik wel tegen een paar problemen aan voor hij uiteindelijk live kon. 

Nadat ik alles gemerged had met de main heb ik op Vercel het project geïmporteerd:

<img width="626" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/2681d0b0-625b-4ba6-9719-b188ebb31f0d">

het portfolio project gekozen:

<img width="1296" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/0ef263b3-d225-4a8e-8ba4-d96a21a759c0">


Hierna de HYGRAPH_URL en HYGRAPH_KEY toegevoegd:

<img width="929" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/1dfac6cc-6811-4fa2-ad79-1cbf37985353">

Hierna kon ik de omgeving opstarten alleen kreeg ik een 404 error die ik niet lokaal kreeg. Ik heb toen op internet opgezocht wat het probleem zou kunnen zijn. Ik heb toen deze link gevonden: https://stackoverflow.com/questions/72584745/having-problem-deploying-express-server-on-vercel-404-page-not-found

Hier wordt verteld dat ik mijn index.js file in een api folder moet hebben en ik daarom die error kreeg. Dit heb ik toen gedaan maar heb daarnaast ook voor de zekerheid een vercel.json bestand aangemaakt en daar deze guide gevolgd: https://vercel.com/guides/using-express-with-vercel

Zo ziet mijn vercel.json bestand er uit, je ziet hier dat mijn destination "api/" is: 

<img width="1149" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/847c2676-e1fe-473e-8b73-d69547cb1a05">

Ook moest ik de routes veranderen in mijn codes en heb zo de package.json aangepast en api/ toegevoegd voor de correcte path:

<img width="459" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/ba046295-369b-4820-8656-81e812a21910">

In mijn index.js file moest ik ook weer correct pathe naar mijn css files:

<img width="918" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/8242ed8d-3d17-4e3f-a0ff-18aea1486871">

Nadat dit allemaal was gebeurd kon ik de website succesvol live zetten, hier een link naar mijn website: https://portfolio-five-eosin-78.vercel.app/

## Pull request: setup project
>10-04-2024

Ik ben begonnen met het opzetten van mijn project en heb daarna een PR aangemaakt en hem laten checken door Mokhtar:

<img width="1328" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e3764d01-4ca3-4872-9792-43d054c7da59">

Hier een voorbeeld van de comments die hij heeft achtergelaten. Ook zie je dat ik een commit heb gemaakt en zijn gevraagde feedback heb toegepast:

<img width="1303" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/d480cae2-c8fe-4c52-a311-a21e5d0a2c77">


## Pull request implement user feedback in web page
>21-04-2024

<img width="938" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/f81d4a4b-eed5-48fc-86a3-dfe5f861370c">

Ik heb na het maken van een pull request weer de link gedeeld met studenten van FDND Agency. Ik kreeg feedback van David en ben toen door alles heen gegaan en alle feedback netjes toegepast:

<img width="1011" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/2927aaf6-b59d-4fb7-9b71-84e5cd083668">






# Testen

## Lighthouse 
>21-04-2024

Ik heb eerst een lighthouse test gedaan toen ik klaar was met het bouwen van mijn website, dit is wat er uit kwam:

<img width="444" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/99041874-008f-47f5-ae4f-04ded8fe1bd5">

Ik scoor 100% op performance:

<img width="766" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/b0bfb313-2c30-4eff-bc2d-634f12086e26">

Dit zijn alle metrics:

<img width="791" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/9d2f5f46-2bd6-4126-86b0-dea5648611e3">


Voor accessibility scoor ik 91:

<img width="824" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/11038398-b60a-41d8-825a-3868c29c81f8">


## Tab

Ik ben door mijn website gaan tabben en kon gemakkelijk overal bijkomen. Zo ziet een hover van een tab er uit:

<img width="351" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/94c01b13-7d28-4730-9263-f9ce6878a983">

<img width="1151" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/eedf6d0c-add4-4a42-9702-4061962b052d">


## Browser

Mijn website ziet er op elke browser hetzelfde uit dankzij mijn reset.css file van JoshW Comeau: https://www.joshwcomeau.com/css/custom-css-reset/

Chrome: 

<img width="1440" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e75b043f-0f60-41be-bb4b-8c35cb543f2d">


Safari:

<img width="1148" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/c6598a87-8069-481f-932a-6eb4c0202746">


## Device

Ook heb ik de website getest op mijn samsung galaxy s22 ultra op verschillende browsers.

Chrome:

<img width="223" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/84900ad4-300a-4426-81ce-c8269f999dcb">

Samsung Browser:

<img width="221" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/af381fea-d5d1-4178-805e-de475be218f8">


## Responsive

Verder heb ik getest of alles responsive was. Dit was inderdaad zo het geval.

Dit is wat je ziet op een breedte boven de 600px:

<img width="606" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e85c2c63-9384-44b4-a883-cfe3af69fca3">

De padding wordt aangepast en ook worden de links onder de naam weergeven wanneer de schermbreedte onder de 600px is:

<img width="438" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e10f0f35-f06b-4173-9dee-fac454c86419">

## Pagespeed insight

This is the result of the pagespeed insight test: 

<img width="1440" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/8a807159-7361-4db5-9561-8de55f95e2b0">

The biggest issue is the size of my images:

<img width="1072" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/5ee6791a-3c1f-422e-9554-d58b31c36edf">


I also didnt have alt tags for my links:

<img width="1036" alt="image" src="https://github.com/modous/Portfolio/assets/34092733/e20c023a-6766-4d0d-a306-3fdb7342c124">







