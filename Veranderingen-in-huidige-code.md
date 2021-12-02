Het zetten van de d3 code in react was een uitdaging, gelukkig heb ik met behulp van o.a de codesandboxes het voor elkaar gekregen.
### bar chart
Ik had eerst d3 geïmporteerd in het statische index.html bestand in het vorige project met een <script> element. Dit werkt nu niet en moest ik het op een andere manier doen. Dit deed ik met `npm install d3` en die dan te importeren bovenaan de pagina waarin d3 wordt gebruikt. Dit kostte meer tijd om uit te vogelen dan ik dacht, maar helaas werkte de grafiek natuurlijk nog niet.

In het statische index.js bestand wordt de grafiek vanzelf gemaakt. Helaas lukte dat nu niet. Als ik het als aparte functie met een
 ```react.js
    <button onClick={createChart}>maak grafiek</button>

```
aanriep, werkte het wel dus dat is nu zo gedaan. Echter kan je natuurlijk oneindig veel assen opstellen met die functie dus heb ik de knop op disabled gezet na 1x klikken. Een simpele oplossing. Maar dit zijn wel extra dingen die bij een statische versie niet hoefden worden toegevoegd. 

Ik kon ook niet overal `this` meer gebruiken. Voor de meeste gevallen is het opgelost, maar voor een variant heb ik createChart(e) gebruikt waarin `e` dus eigenlijk de button is. Dan doe ik `e.target.disabled` en krijg ik wel de disabled state, maar met `this.disabled` `zou dat dus niet werken`. 

### API data

Voor deze functie wilde ik het iets anders maken dan ik in de originele versie had, waarbij ik een tabel opschoon. Ik wilde het nu visueel maken door de kleuren van de schidlerijen uit de API de renderen als vijf blokken waar je dus per schilder kon zien welke kleuren het meest voorkwamen in hun schilderijen. Hierbij heb ik een array toegevoegd met de rectangles en de style.backgroundColor werd dan de hex code van de kleuren uit de array facets. Deze waren door de API al gesorteerd op value, en dat is dus hoevaak het voorkomt na het lezen van de documentatie.

## De grote fout
Dit heeft de hele tijd gewerkt, en ook bij de oude code van het vorige project. Tot dat ik vandaag op de laatste dag dezelfde onbewerkte code opnieuw runde en ik een CORS fout kreeg. Dit had ik al vaker en was uiteindelijk opgelost omdat er gewoon een onjuiste link binnenkwam. De url bevatte een / te veel maar dat was deze keer niet genoeg. Na uren proberen deze fout te herstellen is het niet gelukt en ook het oude project werkt niet meer, waardoor ik het vermoeden heb dat het aan de API status ligt. Jammer dat dit niet heeft gewerkt en ik hoop dat het bij het mondeling heel misschien wel weer werkt.
