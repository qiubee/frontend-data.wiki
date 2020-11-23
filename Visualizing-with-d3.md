# Visualizing with d3

Met de data van het GeoJSON-bestand ben ik begonnen met het visualiseren van een kaart van Nederland. Mijn doel is om een *choropleth-map* te maken die de verdeling van het aantal parkeerplaatsen per provincie laat zien.

## Setting up the map with `setupMap()`

Voordat ik de kaart kan maken, heb ik eerst een functie aangemaakt die de elementen aanmaakt waar de visualisatie in komt te staan.

In die functie, `setupMap()`, maak ik een `<svg>` aan met daarin twee `<g>` elementen waar de legenda en de kaart worden gemaakt. Daarna heb ik een `<defs>` element aangemaakt voor het maken van een gradient die de kleurtransitie laat zien van geen parkeerplaatsen tot veel parkeerplaatsen en in de legenda komt te staan.

Daarna maak ik de legenda aan en gebruik ik de data van de *color scale* uit de `drawMap()` functie die bij de kleur het aantal parkeerplaatsen laat zien. Dit doe ik in de `setupMap()` functie, omdat in de `drawMap()` de functie zelf meerdere keren wordt aangeroepen en ik nog geen oplossing heb gevonden om de enter-update-exit-pattern uit te voeren op de legenda. Eigenlijk is de legenda een variant van een lijngrafiek die alleen de x-as laat zien en waar de as en de gradient verandert op basis van de data. Alleen het updaten van de gradient zit wel in de `drawMap()` functie.

En als laatst maak ik de projectie van de kaart aan en geef ik die mee aan de `geoPath()` functie. Die zet ik in een variabele `path` die teruggegeven wordt als de `setupMap()` functie wordt uitgevoerd.

## Add visualization options with `addSelectForm()`

Nu ik een opzet heb om de kaart in te maken, heb ik eerst nog de opties nodig waarop de gebruiker kan kiezen welke data kan worden getoond op de kaart. Dit doe ik door een `<form>` aan te maken met daarin opties waar je uit kunt kiezen.

In de `addSelectForm()` filter ik eerst de data waarop de waarden alleen nummers zijn en bewaar de keys die daar uit komen. Dit doe ik met de functie `listKeysWithNumberValue()`.

De `listKeysWithNumberValue()` functie gaat met `map()` over de hele dataset en kijk met `reduce` of de waarde een type `number` is en voegt de `key` toe aan een lege `Array`. Hieruit komen meerdere arrays met steeds dezelfde keys erin. Om deze kopieen in een arrat te zetten gebruik ik eerst `reduce()` om van een array met arrays een array te maken. Daarna gebruik ik `filter()` om de `keys` kopieen eruit te halen. Hieruit krijg ik de keys die ik later kan meegeven aan de `value` en `data-key` attributen van de `<option>` elementen.

Nu ik de keys heb, maak ik het formulier aan.

Ik maak eerst een `<form>` element aan met daarin een `<label>` element en daarin een `<select>` element. Ik bewaar het `<select>` element in een variabele en maak meerdere `<option>` elementen aan op basis van de array met keys. Ik voeg bij het attribuut `value` de key toe in *lowercase*.

Daarna gebruik ik het `data` attribuut om eigen data toe te voegen aan het `<option>` element. Ik voeg daar de key toe van de array die ik later kan gebruiken in de `drawMap()` functie om het interactief te maken.

En als laatst voeg ik de tekst beschrijving toe voor elk `<option>` element door te loopen over de `descriptions` parameter die een array bevat met daarin beschrijvingen van elke optie.

## Draw the map and make interactive with `drawMap()`

Nu komt de functie waar het eigenlijk over gaat: `drawMap()`. Deze functie regelt dat de visualisatie wordt gemaakt en kaart veranderd op basis van welke optie is gekozen in het formulier.

In de `drawMap()` functie zitten de parameters `path`, `data` en `node`. Met de parameters `path` en `data` parameters wordt de kaart gemaakt en met `node` wordt de kaart interactief. Het werkt als volgt:

Eerst wordt gekeken welke optie geselecteerd is in het formulier. Omdat de `node` parameter bij het eerste keer uitvoeren van de functie nog niet bestaat, wordt de geselecteerde waarde, of de geselecteerde key *parkingTotal*. Hiermee kan worden gefilterd op de data. Daar gebruik ik een functie `dataFromKey()` voor.

Met `dataFromKey()` wordt de data gefilterd op de key die meegegeven wordt en geeft het een nieuwe array terug met daarin de gefilterde data. Deze data sla ik op in de variabele `selectedData`.

Daarna wordt de kaart gemaakt. Maar eerst moet ik de `color scale` berekenen: de kleuren die worden gemaakt op basis van het verschil in de data. Dat doe ik door met `d3.max()` het maximum te berekenen van de `selectedData` en die als `domain` mee te geven aan de `d3.scaleSequential` functie. Deze functie heeft nog een `range()` nodig en daarvoor gebruik ik `d3.interpolateBuPu` om de kleuren mee te geven.

Voordat ik de kaart visualiseer, maak ik nog eerst de gradient voor de legenda. Ik gebruik hiervoor dezelfde kleuren als bij `d3.interpolatePuBu` maar dan geef ik met `d3.schemePuBu` het aantal kleuren aan waarop de gradient kan worden gemaakt.

En nu wordt de kaart gemaakt. Ik gebruik hiervoor het enter-update-exit-pattern. Ik heb met `join()` elk deel als functie gebruikt:

### Create the map with `enter()`

Om de kaart te maken gebruik ik de `enter()` functie.

```javascript
function (enter) {
    enter.append("path")
        .attr("class", "province")
        .attr("d", path)
        .attr("stroke", "#ffffff")
        .attr("fill", function (d) {
            return color(d.properties[selected]);
        })
        .append("title")
        .text(function (d) {
            const info = d.properties;
            return `Provincie ${info.province} \n${info        [selected]} parkeerplaatsen`;
});
```

Ik maak voor elke provincie een `<path>` element aan en gebruik met de `path` parameter de functie die de vorm van elke provincie maakt.

Daarna voeg ik voor elke provincie een kleur toe die hoort bij de waarde van de geselecteerde key. Hierdoor krijg je voor kleine waarden een lichte kleur en voor grote waarden een donkere kleur.

Als laatst voeg ik een `<title>` element toe met daarin de provincie en het aantal parkeerplaatsen. Als je dan over een provincie gaat met de muis, krijg je de provincie en het aantal parkeerplaatsen te zien.

### Update the map with `update()`

Om de kaart te updaten gebruik ik de `update()` functie.

```javascript
function (update) {
    update.attr("fill", function (d) {
            return color(d.properties[selected]);
        })
        .selectAll("title")
        .text(function (d) {
            const info = d.properties;
            return `Provincie ${info.province}\n$    {info    [selected]    } parkeerplaatsen`;
});
```

Hier wordt de kleur van de provincie geupdate op basis van nieuwe data. Ook wordt het `<title>` element geupdate met de nieuwe waarde.

### Remove obselete elements with `exit()`

Voor het verwijderen van provincies gebruik ik de `exit()` functie.

```javascript
function (exit) {
    exit.remove();
}
```

Deze functie is heel simpel en haalt met `remove()` de elementen weg die niet meer gebruikt worden. In dit geval de vorm van de provincie.

### Interactivity with events

Om de kaart interactief te maken gebruik ik een `change` event op het `<select>` element.

```javascript
select.on("change", function (event) {
    drawMap(path, data, event.target);
});
```

Als er een nieuwe optie is gekozen wordt de `drawMap()` functie opnieuw uitgevoerd. De functie krijgt nu wel de *node* mee, het html-element waar de event is uitgevoegd. Met `event.target` wordt het html-element, namelijk `<select>` meegegeven aan de `drawMap()` functie. In de `drawMap()` functie wordt weer gekeken of de node bestaat. En omdat het nu het `<select>` element is, wordt de key in het `data-key` attribuut van het geselecteerde `<option>` element bewaard in de `selected` variabele. Daarna wordt er opnieuw gefilterd op de geselecteerde key en wordt de kaart daarop geupdate.
