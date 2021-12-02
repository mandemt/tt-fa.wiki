<img src="https://github.com/mandemt/tt-fa/blob/main/images/file-structure.png"></img>
Folders:
- `img`
Dit zijn de afbeeldingen die ik gebruik voor de wiki waaronder deze. Er staan screenshots in om te verduidelijken om welk onderdeel de informatie gaat.

- `node_modules`
Hier staan alle bestanden die uiteindelijk het geheel react.js creeëren. Deze pakketten worden automatisch gedownload als je react initialiseert.

- `public`
Standaard wat afbeeldingen en een `index.html` waarbij een div is aangemaakt waar alle dynamische data in gerenderd wordt. Hier zit een nieuwe favicon.ico in, wat zorgt voor een klein icoontje bij het tabblad naast de titel van de pagina. Origineel is dit een react logo.


- `src`
Hier kun je alle scripts, modules en components neerzetten die ieder op een ander moment gebruikt kunnen worden. De standaard bestanden zijn


`index.js`, hier kun je een router toevoegen, om met andere urls andere data te laten zien in de browser. Standaard staat erin dat de App uit `App.js` gerenderd wordt in de div met id 'root' 
In `App.js` zitten de elementen die overal voorkomen, het is de index.html voor deze applicatie. Alle andere pagina' s worden eigenlijk gerenderd in de App.js tijdens het wisselen van pagina. 

Daarnaast zitten hier ook folders in.
  - `components`
Dit bevat de componenten die worden gebruikt op meerdere pagina's. Door het als component te gebruiken, hoef je niet de code opnieuw in iedere pagina te zetten, maar kun je het als element of functie later toevoegen. Bijvoorbeeld hier in `app.js`: 

```js
function App() {
    return (
        <>
            <Header />
            <Footer />
        </>
    )
}

```

- `pages`

In deze map zit het script voor de pagina's op de server. In dit geval de bar chart en de API data converter.
Om overzicht te behouden heb ik deze in de map pages gestopt, omdat ik op een gegeven moment met heel veel bestanden bezig was met ieder eigen functies of return statements, veel meer dan in voorgaande projecten.

- `style`

Hier zitten de .css bestanden in voor het stylen van pagina's. Hiermee kun je dus verschillende styles inladen per pagina, maar het is vooral om overzicht te behouden. Alles dat ik in app.css style, wordt overal toegepast omdat alles in App.js wordt gerenderd. Om per pagina te stylen maak ik dus deze folder aan.


Al deze bestanden in de repository worden uiteindelijk gebruikt door heroku op een server op te zetten. Hiermee kan je de applicatie deployen. Je kunt de applicatie niet zomaar met ftp of github website deployen, omdat het een server is en er dus andere manieren zijn van het serveren van de pagina' s dan de simpele statische versie waarin een index.html bestand wordt geladen.