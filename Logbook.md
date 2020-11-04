# Week 1 (2 tot 6 november)

## Maandag

Github repo aangemaakt. Express server opgezet. Ik heb de kickoff van de Volkskrant en college van Serena bekeken. Ik heb een debriefing geschreven na de kickoff-video te hebben bekeken. Toen heb ik onderzoek gedaan naar het beleid voor auto en wat er gebeurd in de steden en gemeenten. Daarna ben ik gestart met het verzamelen van data uit de RDW database. Ik heb het als csv-bestanden gedownload en in een map *datasets* gezet. Toen met Python begonnen data om te schonen om het later om te zetten en te exporteren naar json.

## Dinsdag

Gezocht naar openbare datasets over autogebruik en gerelateerde zaken. Links naar bronnen van gevonden datasets toegevoegd aan research doc. Verder gegaan met data transformeren. Ik heb met `pandas` de twee datasets *GEBIEDSBEHEER* en *TARIEFDEEL* samengevoegd. Nu staan er een paar van de gebiedsbeheerders in de nieuwe dataset. Ik heb ook een demo'tje met de `matplotlib` package gedaan over het maken van een grafiek. Verder wil ik kijken of ik meerdere datasets bij de gecombineerde dataset kan toevoegen.

Ik heb in Jupyterbook de stappen beschreven voor het combineren van de data. Ook heb ik een begin gemaakt met het combineren van andere datasets in een nieuw script. Daar heb ik nu alleen nog een functie die alle data in elke Dataframe laat zien. De Jupyterbooks die ik heb gemaakt vandaag zijn *Combine*, *DataClean* & *CombineDatasets* en zijn te vinden in de ***car-city-data-analysis*** repo.

## Woensdag

Ik ben verder gegaan met het combineren van meerdere datasets. Ik heb een functie gemaakt om alle keys die overeenkomen te geven. Daarmee kan ik de datasets mee samenvoegen. Om dat te doen heb ik een functie gemaakt die de datasets samenvoegd op basis van de keys die meegegeven wordt. Als er geen match is wordt het overgeslagen. Verder heb ik een probleem dat ik niet in een keer alle datasets kan samenvoegen op 1 key. Daarom heb ik een loop gemaakt die twee datasets met elkaar samenvoegd als er wel een match is van de key. Om dit te doen wil ik loopen over de lijst met DataFrames en met de index twee datasets mee te geven om samen te voegen. Dit lukte alleen niet. Ik heb toen gezocht hoe je moet wrappen over een lijst. Ik heb een oplossing gevonden en daar een functie van gemaakt, zodat ik later dat niet een voor een hoef te doen. Ik moet alleen nog voor elkaar krijgen om de index van de DataFrames te krijgen.

## Donderdag

## Vrijdag

# Week 2 (9 tot 13 november)

## Maandag

## Dinsdag

## Woensdag

## Donderdag

## Vrijdag
