Te beginnen met de basisimports die je nodig hebt om de pagina te renderen.
```js
import './App.css';
import React from 'react';
import Header from './components/header.js'
import Footer from './components/footer.js'
```
- styling voor deze pagina wordt geïmporteerd
- React packages worden geladen om de pagina' s te serveren
- component voor de navigatiebalk met routing
- component voor de footer met creator naam erbij.

Vervolgens schrijf ik de function `App()`. In react creëer je hiermee een component die je later kan gebruiken. 

Daarin zet ik een `return`. Hierin zet ik de HTML elementen die in deze pagina gerenderd moeten worden. Het fijne aan React.js is dat je variabelen uit functies of functies eenvoudig kan aanroepen en renderen op de pagina. Dit kan ook met andere template enginges, maar niet zomaar met statische html pagina's waardoor React heel veel tijd en moeite kan besparen.

Dit staat er in mijn return: 

```js
 return (
        <>
            <Header />
            <Footer />
        </>
    )

```
In dit geval extreem kort. Ik zie meteen de content van de pagina en raak niet in de war. Dit komt omdat ik components heb gebruikt. De components die ik bovenaan de pagina als `import` heb toegevoegd. Als ik een stukje van het `<Header/>` component bekijk in `header.js`, dan zie je de volgende code: 

```js
    return (
      <Router>
        <ul>
          <li>
            <Link to="/" >Home</Link>
          </li>
          <li>
            <Link to="/barchart">Bar chart</Link>
          </li>
          <li>
            <Link to="/apidata">API data</Link>
          </li>
          <li>
            <a href="https://github.com/mandemt/tt-fa/wiki">Wiki</a>
          </li>
        </ul>

        <Switch>
          <Route exact path='/barchart' element={<Grafiek />}></Route>
          <Route exact path='/apidata' element={<API />}></Route>
        </Switch>
      </Router>
    )
```
Dit is al iets complexer, en daarom is het fijn dat ik Header als component kan gebruiken, dat voorkomt lang zoeken naar fouten die in de app.js voorkomen, maar niet te maken heeft met de header. Ook handig voor error messages, want deze geeft altijd aan in welk bestand de fout voorkomt en als er meerdere bestanden voor verschillende functies zijn, zie je direct waar de fout kan zitten.

In React moet in de return altijd een volledig omsloten tag zijn. Hiervoor kun je een `<div>` gebruiken, maar als je uiteindelijk iets semantischer aan het werk wilt, kun je beter simpelweg een `<>` tag gebruiken om de code. Nadeel is wel dat je niet kunt stylen.

Bovenstaande routing zorgt er dus voor dat je als je op een link klikt, je wordt doorgewezen naar een andere pagina. Je ziet dat het iets anders werkt dan normale html servers en daarom gebruik je een speciaal package voor de routing die aangeeft naar welke pagina je wordt gestuurd.


