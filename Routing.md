Routing gebruik je door de volgende packages te gebruiken:

```react.js
import {
  BrowserRouter as Router,
  Route,
  Link,
  Routes as Switch,
} from 'react-router-dom';

```
De routing is bij mij in het component Header gebruikt voor de navigatie.

Er zijn wat namen veranderd bij de nieuwe release waardoor ik bij heel veel stackOverflow artikelen het verkeerde deed, omdat `<Switch/>` niet meer werkte. Daarom heb ik in de import `Routes as Switch` geïmporteerd zodat ik deze alsnog kan gebruiken en het voor mij duidelijk blijft met de hulp van de artikelen.

Je begint het routen met element `<Router>` en je kunt hier HTML elementen inzetten zodat je de routing in bijvoorbeeld een knop kunt zetten. In mijn geval staan het in een unordereld list en zijn de li elementen knoppen naar een nieuwe pagina. In dit <li> element staat dan de volgende code:

```js
            <Link to="/" >Home</Link>
```
Dit creeert een klikbaar element die de localhost naar "/" stuurt. Dit kan ook "/help" of wat dan ook zijn.
Om te zorgen dat er ook daadwerkelijk een andere pagina wordt teruggekeerd, gebruik je een switch waar je de routes leidt naar een component. 
Dat ziet er dan zo uit: 
```js
<Switch>
          <Route exact path='/barchart' element={<Grafiek />}></Route>
          <Route exact path='/apidata' element={<API />}></Route>
        </Switch>
```

Het element is geïmporteerd en kan dus gebruikt worden in deze route. Het is een omslachtige manier om door pagina's te navigeren, maar de gebruiker merkt hier niets van.