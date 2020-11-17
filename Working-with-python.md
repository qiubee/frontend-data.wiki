# Working with Python

Het werken met data in Python was heel leerzaam. Ik heb geleerd dat Python heel krachtig is met het verwerken van data. Je hebt namelijk meerdere mogelijkheden om met data te werken. Om de open data te verwerken heb ik verschillende packages gebruikt. De packages die ik heb gebruikt zijn `pandas`, `geopandas` en `geojson`. Daarnaast heb ik tegelijkertijd ook de basis van Python geleerd en hoe je duidelijk en bondig code kan schrijven op de pythonic manier.

## Pandas

Met `pandas` kun je op een database achtige manier berekeningen doen met data. Het gebruikt `Series` en `DataFrame` als datavorm. Dat zijn eigenlijk kolommen en rijen, net zoals een excel-bestand, die je kunt transformeren en waarmee je bijvoorbeeld kolommen kan toevoegen, verwijderen of kolommen van meerdere datasets combineren door te matchen op de naam van een kolom (wat ik gedaan heb) of berekeningen kunt uitvoeren op de rijen, zoals het berekenen van het gemiddelde, de mediaan, het maximum of het mininum. Met pandas kun je ook visualisaties maken van de data. Elke waarde heeft zijn eigen datatype: object, integer, category, datetime, geometry, etc. Ook heeft pandas `matplotlib` geintegreerd om zo makkelijk de data te plotten. Het heeft meerdere vormen van visualisaties, zoals onder andere line charts, bar charts, histograms, box plots, area charts, scatter charts en pie charts.

## Geopandas

Met `geopandas` is een toevoeging op pandas, met name voor het verwerken van geometrische gegevens. In plaats van *Series* en *DataFrames* gebruikt geopandas `GeoSeries` en `GeoDataFrame` als datavorm. Je kunt met geopandas de geometrische data plotten op een kaart. Dit is handig om bijvoorbeeld heatmaps, choropleth maps of bubble maps te maken. Het installeren van geopandas is wel een beetje tricky, omdat je met pip meerdere dependencies eerst moet installeren voordat je geopandas kan installeren om het werkend te krijgen.

## geojson

Als laatst is er `geojson`. Dit is een package die data omzet naar een geojson-formaat. Geojson is een formaat voor het omzetten van Point, LineString, Polygon, MultiPolygon en MultiLineString types naar geojson formaat. Dit formaat kun je bijvoorbeeld gebruiken met d3 om een kaart te maken.

## Python

Naast de packages heb ik eerst de basis van Python moeten leren. Doordat ik al de basis van JavaScript kende, kon ik beter de basis van Python onder de knie krijgen. Ik zag overeenkomsten, maar ook verschillen.

Overeenkomsten waren de datatypes zoals een array en object in JavaScript die in Python list en dictionary heten en de syntax leek op elkaar, bijvoorbeeld het maken van functies of loopen over lijsten of dictionaries.

Verschillen waren onder andere dat er nog andere types zijn, zoals tuples, informatie die in plaats van een list expliciet bij elkaar hoort, en dat je niet voor de variabele het type hoeft te benoemen, zoals `var`, `let` of `const` in JavaScript. Ook zijn er geen curly braces ({}) in Python en wordt in plaats daarvan gewerkt met indentation. Door Tab of vier spaties te gebruiken heb je ruimte dat een code block voorstelt. Verder maak je met `def` een functie en gebruik je voor het maken van een anonieme functie in Python het woord `lambda`.

Het principe wat ik geleerd heb van Python is dat je vooral de kracht van Python moet gebruiken en dat op een Pythonic manier moet schrijven. Dat is het schrijven van code op een duidelijke en bondige manier dat je bijna kunt lezen als een zin. In JavaScript heb je bijvoorbeeld de volgende for loop:

```javascript
const arr = [1, 2, 3]
let otherArr = []
for (let i = 0; i < arr.length; i++) {
    otherArr.push(arr[i] + 1);
}
```

terwijl je dat in Python als volgt schrijft:

```python
arr = [1, 2, 3]
other_arr = []
for i in arr:
    other_arr.append(i + 1)
```

of nog korter door middel van *list comprehension*. Een manier om het loopen en toepassen in een regel te zetten en gelijk in het datatype te plaatsen:

```python
arr = [1, 2, 3]
other_arr = [i + 1 for i in arr]
```

Python vind ik daarom een krachtige programmeertaal wat ik mee kan nemen om andere programmeertalen te begrijpen.
