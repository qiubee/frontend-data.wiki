# Week 1 (2 tot 6 november)

## Maandag

Github repo aangemaakt. Express server opgezet. Ik heb de kickoff van de Volkskrant en college van Serena bekeken. Ik heb een debriefing geschreven na de kickoff-video te hebben bekeken. Toen heb ik onderzoek gedaan naar het beleid voor auto en wat er gebeurd in de steden en gemeenten. Daarna ben ik gestart met het verzamelen van data uit de RDW database. Ik heb het als csv-bestanden gedownload en in een map *datasets* gezet. Toen met Python begonnen data om te schonen om het later om te zetten en te exporteren naar json.

## Dinsdag

Gezocht naar openbare datasets over autogebruik en gerelateerde zaken. Links naar bronnen van gevonden datasets toegevoegd aan research doc. Verder gegaan met data transformeren. Ik heb met `pandas` de twee datasets *GEBIEDSBEHEER* en *TARIEFDEEL* samengevoegd. Nu staan er een paar van de gebiedsbeheerders in de nieuwe dataset. Ik heb ook een demo'tje met de `matplotlib` package gedaan over het maken van een grafiek. Verder wil ik kijken of ik meerdere datasets bij de gecombineerde dataset kan toevoegen.

Ik heb in Jupyterbook de stappen beschreven voor het combineren van de data. Ook heb ik een begin gemaakt met het combineren van andere datasets in een nieuw script. Daar heb ik nu alleen nog een functie die alle data in elke Dataframe laat zien. De Jupyterbooks die ik heb gemaakt vandaag zijn *Combine*, *DataClean* & *CombineDatasets* en zijn te vinden in de ***car-city-data-analysis*** repo.

## Woensdag

Ik ben verder gegaan met het combineren van meerdere datasets. Ik heb een functie gemaakt om alle keys die overeenkomen te geven. Daarmee kan ik de datasets mee samenvoegen. Om dat te doen heb ik een functie gemaakt die de datasets samenvoegd op basis van de keys die meegegeven wordt. Als er geen match is wordt het overgeslagen. Verder heb ik een probleem dat ik niet in een keer alle datasets kan samenvoegen op 1 key. Daarom heb ik een loop gemaakt die twee datasets met elkaar samenvoegd als er wel een match is van de key. Om dit te doen wil ik loopen over de lijst met DataFrames en met de index twee datasets mee te geven om samen te voegen. Dit lukte alleen niet. Ik heb toen gezocht hoe je moet wrappen over een lijst. Ik heb een oplossing gevonden en daar een functie van gemaakt, zodat ik later dat niet een voor een hoef te doen. Ik moet alleen nog voor elkaar krijgen om de index van de DataFrames te krijgen.

## Donderdag

Ik ben verder gegaan met het samenvoegen van de DataFrames. Ik heb de functie afgemaakt en voegt nu DataFrames samen als er een match is met het key-woord. Als alle matches zijn gevonden geeft het de complete Dataframe terug. Ik zag dat er niet bij alle een match was, dus heb ik de DataFrames die nog missen toegevoegd. Nu ik een complete DataFrame had zag ik dat er subtiele verschillen zaten in de ID's. Die heb ik van elkaar gescheiden en de namen ies verandert. Ook heb ik kolommen eruit gehaald die niet relevant waren of geen waarden hadden. Als laatst heb ik geexporteerd als csv bestand.

Voor de presentatie moest ik nog een concept schrijven om mijn idee uit te leggen. Ik heb onderzoeksvragen en deelvragen geformuleerd en in de wiki gezet.

Tijdens de presentatie kreeg ik goede feedback van Joris Tieleman over mijn onderzoeksvragen en mijn visualisatie concept:

> Goeie fundamentele vraag, en fijn als je dat zo in beeld kan brengen. Zou mooi zijn om het te koppelen aan andere variabelen over de steden, om te zoeken naar conclusies als "steden met relatief veel oude/linkse/... mensen hebben meer parkeerplaatsen per inwoner".

Ik wil daarom verder gaan met het zoeken naar andere datasets over de inwoners van een plaats. Ook had Laurens een goede tip om vijf steden met vijf dorpen te vergelijken. Als ik een dataset heb die ook dorpen of middelgrote dorpen heeft, wil ik dat er aan toevoegen. Maar eerst wil ik een kaart maken en de plaats in de database samenvoegen met de geolocatie van een gemeente of stad. Daarna wil ik de gegevens over de inwoners van de plaats toevoegen om daarmee te vergelijken. Als dat niet lukt wil ik het met meerdere stacked bar-charts of andere visualisatievormen proberen de verschillen over te laten komen.

## Vrijdag

Vandaag ben ik verder gaan zoeken naar geo data voor het combineren van de namen van de plaatsen met de geometrie van Nederland. Ik wil de omtrek van de plaats laten zien waar de parkeerplaatsen zitten. Daarvoor wil ik de namen van gemeenten hebben waar de plaatsen toe behoren, zodat ik bij de plaats de gemeente kan neerzetten. Voor de gemeenten wil ik de geometrie hebben en die laten zien op een kaart.

Ik heb als eerst de namen van de plaatsen gevonden. Alleen is dat een .txt-bestand, dus moet ik het nog omzetten naar csv. Dat doe ik later. Daarna heb ik gezocht naar de geo-data van gemeentegrenzen. Die heb ik gevonden bij het CBS, alleen is het bestandstype *.gpkg*. Dit maakt het iets lastiger om de data uit te halen. Gelukkig is er voor Python een package **`geopandas`** waar je het kan lezen. De moeilijkheid daarbij is dat je eerst meerdere dependencies moet installeren, wil je `geopandas` kunnen laten werken. Dit alles maakt het iets ingewikkelder dan gedacht, maar ik hoop dat het gaat werken.

Ik heb de installatie van `geopandas` gedaaan. Dit ging best wel moeizaam, omdat ik ging installeren met pip. Eerst moest ik de volgende dependencies van `geopandas` installeren:

* **`fiona`**
* **`pyproj`**
* **`shapely`**
* **`rtree`**

Om te beginnen bij `fiona`. Om `fiona` te installeren moet je eerst `gdal` geinstalleerd hebben. Om dat uit te zoeken was een speurwerk, maar uiteindelijk zag ik dat je `libgdal-dev` kon installeren. Ik heb deze [install guide](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/gdal-ubuntu-pkg.html) gevolgd en daarna had ik GDAL geinstalleerd. Toen kon ik ook `fiona` installeren.

Toen kwamen `pyproj` en `shapely`. Die waren makkelijk. Ik kon ze gelijk installeren. Maar toen moest ik `rtree` installeren, maar die hadden geen automatische manier om het te installeren. Ik las in de [documentatie](https://rtree.readthedocs.io/en/latest/install.html) dat ik `libspatialindex` moest installeren. Ik ging naar hun [documentatie](https://libspatialindex.org/en/latest/) maar daar kon je alleen met anaconda installeren. Toen zat ik vast, want ik wilde niet anaconda installeren omdat ik al pip heb en er was geen andere manier om het te doen. Maar na een tijdje zoeken zag ik dat Harvard een [pagina](https://rce-docs.hmdc.harvard.edu/book/installing-modules-source-code) had om modules te installeren van de broncode. Dit werkte, gelukkig! Na het uitgepakt te hebben en heb ik de volgende commands gebruikt om het te installeren:

```bash
$ /configure; make; make install
```

Toen had ik `rtree` eindelijk geinstalleerd. Toen moest ik alleen nog `geopandas` installeren. Dat ging ook goed en kon ik eindelijk `geopandas` gebruiken.

Met `geopandas` heb ik het gpkg-bestand die ik gevonden had van het [CBS](https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/cbs-gebiedsindelingen) kunnen inzien. Ik kon een van de indelingen, namelijk *Arbeidsmarktregio*, uitlezen. Ik wil de gemeenten vinden en die later combineren met het bestand van GeoNames en die met de RDW-dataset die ik al heb gecombineerd.

# Week 2 (9 tot 13 november)

## Maandag

x

## Dinsdag

Ik ben vandaag verder gegaan met het krijgen van alle data uit het gpkg bestand. Ik heb gezoekt hoe je alle lagen uit het gpkg kon halen. Uiteindelijk had ik gevonden dat je met `fiona` alle lagen kunt uitlezen door `.listlayers()` functie te gebruiken en te loopen over de lijst met lagen. Ik heb een functie gemaakt die alle laagnamen in een lijst zet en teruggeeft, want het loopen over de lijst met lagen en uitprinten duurde lang en het was nogal groot om gelijk iets uit te lezen. Met de lijst kon ik de laag die ik wilde gebruiken met `.index()` invoeren op het bestand en de laag opslaan in een variabele.

In de bestanden zitten locatiegegevens met de geometrische vorm van de locatie. Die wil ik samenvoegen met de RDW dataset om de plaatsen onder te verdelen in gemeenten.

Om de gemeenten en plaatsen te matchen heb ik de data opgehaald van GeoNames. Daar staat de postcode op van elke plaats in Nederland. De data staat in een .txt bestand en moet ik op een andere manier uitlezen. Ik heb gevonden dat je met `.read_table()` een .txt-bestand uit kan lezen die met tabs gescheiden is. Daarna kon ik het gebruiken als DataFrame.

Ik ben hierna verder gegaan met het schetsen van mijn concept. Ik heb een paar mogelijke visualisatievormen geschetst en een schets van hoe de uiteindelijke visualisatie eruit moet komen te zien.

Nu ik alle data heb om te combineren, heb ik geprobeerd de RDW-dataset te combineren met de data uit Geonames. Toen kwam ik met een probleem. Ik kreeg een MemoryError. De data is zo groot dat het niet ruimte kan vrijmaken in het geheugen om de opdracht uit te voeren. Ik zocht hoe ik het anders kon doen. Ik zag dat je het in delen, *chunks*, kan doen en kan mergen. Dit heb ik geprobeerd, maar dat ging niet lekker omdat het steeds groter werd totdat het uit zichzelf stopte. Ik heb daarom weer gekeken naar de data, om het kleiner te maken en de informatie die ik niet gebruik eruit te halen.

Ik heb uiteindelijk de RDW-dataset met 100 MB kleiner gemaakt. Toen ik het nog eens probeerde ging het beter, maar toch lukte het niet om het te combineren.

Later zag ik in de data van Geonames dat ik niet de gemeente van de plaats erin had staan. Ik heb gezocht hoe ik dat moest toevoegen en daarbij moest je het bestand met alle landen uitlezen. Ik wil dit gaan doen door eerst te filteren op Nederland, daarna de postcodes eruit te halen en kopieën van de plaatsnaam weg te halen. De rest van de data kan ik dan ook verwijderen, zodat ik een klein bestand overhoud.

Ik ben heel dom geweest. Ik had namelijk de [documentatie](https://download.geonames.org/export/zip/readme.txt) van Geonames niet (goed) gelezen. Het blijkt dat de kolommen *admin name1* en *admin name2* gelijk staan aan de naam van de provincie en de gemeente van de plaatsnaam. Nu ik dit weet hoef ik deze data alleen nog toe te voegen aan de RDW-dataset en daarna kan ik met d3 de kaart maken.

## Woensdag

Vansaag ben ik verder gegaan met het samenvoegen van de Geonames dataset met de RDW dataset. Ik heb bij de Geonames dataset het gemiddelde genomen van de *latitude* en *longitude* en geexporteerd als csv. Daar staat nu de hierarchie van het gebied (provincie, gemeente, plaats) en de coordinaten.

Daarna ben ik verder gegaan met het verwerken van de geometrische data van het CBS. Ik heb een functie geschreven die de laagnaam uitleest van het gpkg-bestand en als csv exporteert. Daar gebruik ik meerdere andere functies die ik geschreven heb, namelijk een functie die meegegeven kolommen verwijderd en de functie die ik eerder heb gemaakt die een DataFrame als csv exporteert. Ook heb ik een functie gemaakt die dat voor meerdere lagen kan doen. Uiteindelijk heb ik twee lagen, namelijk *cbs_gemeente_2020_gegeneraliseerd* en *cbs_provincie_2020_gegeneraliseerd* uit het gpkg-bestand geexporteerd. Deze bestanden bevatten geometrische data over de gebieden van provincies en gemeenten.

Daarna ben ik verder gegaan met het samenvoegen van de RDW-dataset met de Geonames dataset. Eerst heb ik de naam van de kolom van de Geonames-dataset waarop ik de twee wil combineren gelijk gemaakt. Daarna heb ik kolommen weggehaald die niet relevant zijn en de twee datasets gecombineerd.

Toen wilde ik groeperen op provincie, zodat ik een dataset heb gerelateerd aan de provincies, maar het groeperen met DataFrames gaat anders dan ik gedacht had. Je moet namelijk een berekening uitvoeren op de kolommen waarop je niet groepeerd. Dat is mij vandaag niet gelukt. Wat wel gelukt is, is om de som van het aantal type parkeerplaatsen te berekenen en in een nieuwe kolom te plaatsen.

## Donderdag

Vandaag ben ik verder gegaan met het transformeren van de gecombineerde dataset en het groeperen van de provincies. Na een tijd het te proberen heb ik het voor elkaar gekregen om van de boolean waardes van de kolommen *ExitPossibleAllDay* en *OpenAllYear* de som van te berekenen en die waardes te vervangen.

Toen ik alle waarden had berekend, wilde ik beginnen met het transformeren van de dataset. Ik heb gekeken wat het equivalent is van objecten in Python en dat blijken *dictionaries* te zijn: *key* en *value* waarden. Ik heb de DataFrame geconverteerd naar een dictionary met daarin een lijst met dictionaries. Hiermee wil ik de data groeperen op provincie, zodat ik twaalf dictionaries heb met daarin de opgetelde waarden van het type parkeerplek, die ik in een lijst wil zetten als waarde, het aantal parkeerplekken die het hele jaar open zijn en waar je de hele dag uit kunt rijden.

Ik heb gezocht naar hoe je kunt groeperen, maar daar kwam niet een twee een antwoord op. Wat ik eruit begreep is dat je moet loopen over het aantal dictionaries, hetzelfde zoals je met *map* kunt loopen over elk object in een array, en dan een nieuwe dictionariy maakt met daarin de getransformeerde data. Het is nog erg experimenteren hoe ik dat moet doen.

## Vrijdag

x

# Week 3 (16 tot 13 november)

## Maandag

Vandaag de data van de provincie getransformeerd, zodat ik een dictionary heb van elke provincie met daarin het totaal van de type parkeerplaatsen en een lijst met soorten typen parkeerplaatsen. Daarna met `geojson` de geo-data omgezet naar een shapely geometry, dat gecombineerd met de provincie data en in een geojson `Feature` gezet. Elke `Feature` heb ik in een list gezet en naar een `FeatureCollection` omgezet. Daarna de geojson naar een json-bestand geschreven.

Nu heb ik de data die ik kan gebruiken voor het maken van de data-visualisatie. Ik kan later, als ik nog tijd heb, dat ook voor de gemeenten doen.

## Dinsdag

Vandaag eerst een artikel geschreven over wat ik heb geleerd van Python. Daarna begonnen met het maken van een kaart met d3.

Ik heb eerst functie aangemaakt die de svg maakt en de projectie van de kaart opzet. De configuratie die het maakt en terug geeft bewaar ik als variabele `path` om later als argument mee te geven aan de functie die te kaart gaat tekenen. Maar eerst heb ik nog een functie gemaakt die de data ophaald van het geojson-bestand. De data bewaar ik in een variabele `provincesData`.

Daarna heb ik een functie gemaakt die `drawMap` heet en de kaart tekent met parameters `path` en `data`, de configuratie uit `path` en de data van `provincesData` worden meegegevan als argumenten om de kaart te tekenen. Ik maak een group aan met daarin elk een path met de vormen van de coordinaten.

De kaart ziet er nog niet goed uit, want in de path attribuut `d` zie ik `NaN` staan waardoor de vormen niet goed worden getekend. Ik moet nog uitzoeken hoe dit zit.

## Woensdag

Vandaag verder gegaan met het uitzoeken waarom de kaart niet goed wordt getekend. Ik heb gevonden dat in Python de `GeoDataFrame` geen *crs* had, dat staat voor **Coordinate Reference System**. Ik heb daarom gezocht naar de juiste EPSG code, een code voor het weergeven van een kaart voor een gebied, van Nederland. Ik heb in een stackoverflow artikel een site gevonden genaamd [spatialreference.org](https://spatialreference.org) die referenties heeft van elke code. De code voor Nederland is **28992**. Die heb ik toegevoegd aan het `crs` eigenschap in de `GeoDataFrame`, maar dat bleek amper verschil te geven.

Wel heb ik gevonden dat je uit die referentie de projectie van d3 zou kunnen halen. Ik heb dit een beetje uitgezocht en de projectie verandert naar `geoStereographic` in plaats van `geoMercator`. Toen had ik niet meer `NaN` in het `d` attribuut, maar de elementen waren nu cirkels geworden. Omdat ik niet zeker wist of ik wel een goed GeoJSON-bestand had gemaakt heb ik gezocht voor een website die het automatisch in een kaart vertaald. Ik kwam op de site [mapshaper](https://mapshaper.org/). Daar kun je een bestand uploaden en laat de geometrie zien. Dit heb ik gedaan voor het GeoJSON-bestand en het bleek gewoon goed te zijn. Ik weet nu dat het ligt aan hoe ik de projectie heb geconfigureerd in d3 en niet aan het bestand. Nu moet ik alleen nog de juiste projectie uitvinden.

## Donderdag

Ik ben vandaag weer verder gaan kijken naar de projectie van de geometrie in d3. Op een gegeven moment wist ik dat het niet aan de projectie moet zitten maar aan de coordinaten in het geojson-bestand. Na even zoeken en het bekijken van de documentatie van `pyproj` en `geopandas` naar het type coordinaten werd het mij opeens duidelijk dat de `crs` al op het Nederlandse coordinaten systeem zat en de geometrie al geprojecteerd was en daar de coordinaten op gebaseerd waren. Ik heb dit in Python verandert naar WSG 84, wat betekent dat ik in plaats van de projectie de lengte- en breedtegraad coordinaten heb van Nederland. Daarmee kan ik in d3 de projectie zelf toevoegen van Nederland.

Ik heb een nieuw geojson-bestand toegevoegd en geprojecteerd met `d3.geoMercator()`, maar de kaart zag er niet goed uit. De polygonen waren namelijk niet verbonden met elkaar, waardoor de `fill` van `path` de hele svg vulde. Ik heb daarom gekeken of het aan de gekozen projectie ligt, maar dat was geen succes.

Ik heb daarna gekeken of het met `topojson` werkte en dat bleek wel goed te zijn. Ik heb nu eindelijk na 3 dagen de kaart van Nederland kunnen tekenen met d3. Nu kan ik de visualisatie interactief maken door er een *choropleth map* van te maken en de data in het topojson-bestand te gebruiken.

Het lag uiteindelijk aan de `crs` van de geometrie in [convert_gpkg_geo_data.py](https://github.com/qiubee/car-city-data-analysis/blob/5ced3b77f721a4e64c9f244323b3a12a51e3e0f1/convert_gpkg_geo_data.py#L36) die al geprojecteerd was en de polygonen die niet met elkaar verbonden waren.

### Vrijdag

Vandaag ben ik begonnen met de kaart te centreren in de svg. Ik heb de `width` en `height` parameters gebruikt om de hoogte en breedte van de svg te bepalen. Ik gebruik in plaats van deze parameters standaard getallen voor het `viewbox` attribuut.

Daarna heb ik een *colorscale* aangemaakt die op basis van de input de kleur van de `fill` van de geometrie aanpast. Ik gebruik de `scaleSequentialQuantile()` functie met `interpolateBlues()` om de kleur te bepalen. Het werkt alleen nog niet maar daar ga ik later nog aan sleutelen.

Daarna ben ik verder gegaan met het interactief maken van de kaart. Ik heb een functie gemaakt `addForm()` die een formulier toevoegd aan de `<div>` waar de kaart in wordt gemaakt. In die functie maak ik een `<select>` met 3 `<option>` elementen waar ik 3 categorieen in doe die je kunt selecteren waarop de kaart kan updaten. Om de juiste namen en beschrijvingen te gebruiken voor de opties heb ik een functie `createCategories()` gemaakt die op basis van de data de 3 keys uit de data haalt. Die zet ik in het `name` attribuut. Ik heb daarnaast een aparte array waar ik de geschreven beschrijvingen van de categorieen in heb gezet en die tegelijkertijd toevoeg aan de `option` elementen. Ik heb dit kunnen doen doordat ik had gevonden dat je meerdere `data()` methodes kan gebruiken in de chain:

```javascript
select.selectAll("option")
    .data(names)
    .enter()
    .append("option")
    .attr("value", function (d) {
        return d;
    })
    .data(descriptions)
    .text(function (d) {
        return d.toLowerCase();
    });
```

Daarna heb ik een `on("change")` event gemaakt op het `<select>` element. Dus als er een andere categorie wordt gekozen, dan wordt de event naar de `drawMap()` functie meegegeven, zodat ik de key kan krijgen uit het `<option>` element. Als ik die key heb, dan wordt data gefilterd naar de key van die categorie. Hier heb ik een functie voor gemaakt: `filterOnKey()`. Ik heb die functie bijna geheel gekopieerd van de eerdere `createCategories()` functie die ik heb gemaakt, dus ik moet die code in een eigen functie zetten later, zodat ik het kan hergebruiken. Maar als de data is gefilterd, dan wordt die meegegeven aan de `color()` functie die er nog kleuren van moet maken. Dat doe ik later.

Uiteindelijk heb ik vandaag een begin gemaakt aan de interactie en hoef ik alleen nog de kleuren te laten veranderen. En ik ben best blij tot nu toe met hoeveel ik gebruik maak van functies. Als laatst viel mij op dat het aantal regels tot nu toe best wel meevalt, met een max. van 150 regels in totaal.

## Week 4 (23 tot 17 november)

### Maandag

* Interactie toegevoegd
* Kleuren toegevoegd aan kaart
* Legenda toegevoegd
