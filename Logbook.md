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

# Week 2 (9 tot 13 november)

## Maandag

## Dinsdag

## Woensdag

## Donderdag

## Vrijdag
