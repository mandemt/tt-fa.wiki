Components zijn losse onderdelen van functies of pagina' s die je kunt gebruiken in andere pagina's als deze zijn geïmporteerd. Dit zorgt voor meer overzicht in pagina's. De manier van exporteren lijkt op die van modules in javascript. React gebruikt overigens in plaats van camelCase vaak Hoofdletters aan het begin van een component of file. Het wordt dan ook aangeraden om dit consistent te doen zodat je kunt zien wat voor React gebruikt wordt, en wat niet.

Een components creeër je met de volgende code:

```js
class Header extends Component {

```
Dit is een van de manieren, je kunt ook simpelweg een function gebruiken.


`class` geeft aan dat het om een specifieke naam gaat, waarna ook de naam volgt, in dit geval (met hoofdletter) `Header`. 
`extends Component` zorgt dan weer dat het als component gebruikt kan worden.

Om een component te kunnen exporteren moet je dit package wel hebben ingesteld met 
```js
import React, {Component} from 'react';
```
En deze regel onderaan zetten (met in plaats van `Header` de naam van je component):

```js
export default Header
```

Als je een component wilt gebruiken in een bestand, bijvoorbeeld in `App.js` gebruik je deze code:
```js
import Header from './components/header.js'
```

Als je een functie component wilt gebruiken in je pagina, zorg dan dat je er accolades omheen zet zoals hier:

```js
import {createChart} from '../components/createchart.js'
```

Een functie exporteer gewoon als normale export en hoef je geen component package voor te gebruiken.

Als je een component maakt met `class [naam] extends Component`, dan dien je een render() method te gebruiken. Dit zorgt ervoor dat je code wordt uitgevoerd bij het inladen van je component. Al je code en return met de HTML elementen zitten in deze render method.
