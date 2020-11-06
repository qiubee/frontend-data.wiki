Het data opschonen en transformeren heb ik niet gedaan in JavaScript maar in Python. Ik heb in Jupyter Notebooks geschreven wat ik heb gedaan om de data op te schonen en te transformeren. In de repo **[car-city-data-analysis](https://github.com/qiubee/car-city-data-analysis)** staat een mapje *notebooks* waar alles in beschreven staat.

Eerst heb ik `pandas` uitgeprobeerd als eerste stap om met datasets te werken. Daarnaast heb ik met `matplotlib` een voorbeeld plot gemaakt.

[> **Lees hier hoe ik `pandas` en `matplotlib` voor het eerst gebruik**](https://github.com/qiubee/car-city-data-analysis/blob/master/notebooks/DataClean.ipynb)

Vervolgens heb ik geprobeerd twee datasets met elkaar samen te voegen. Dit deed ik met `pandas` en deze twee datasets:

* [Open Data Parkeren: TARIEFDEEL](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg)
* [Open Data Parkeren: GEBIEDSBEHEERDER](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIEDSBEHEERDER/2uc2-nnv3)

Het bleek makkelijk te zijn om de kolommen samen te voegen op een key en om de waarden van de kolommen en de rijen te veranderen.

[> **Lees hier hoe ik de twee datasets heb samengevoegd**](https://github.com/qiubee/car-city-data-analysis/blob/master/notebooks/Combine.ipynb)

Daarna ben ik overgegaan op het combineren van meerdere datasets. Dit bleek al een stuk lastiger, want niet elke dataset had dezelfde kolomwaarden. Ik heb daarom meerdere keren verschillende twee datasets proberen samen te voegen en elke keer aan een list toe te voegen. Het is uiteindelijk gelukt om met een paar functies alle datasets samen te voegen en heb ik een dataset van duizenden rijen en 23 kolommen als csv-bestand.

[> **Lees hier hoe ik d.m.v. functies meerdere datasets heb samengevoegd**](https://github.com/qiubee/car-city-data-analysis/blob/master/notebooks/CombineDatasets.ipynb)

Voor het combineren van geometrische gegevens met de grote dataset die ik eerder heb gecreërd, heb ik `geopandas` gebruikt voor het uitlezen van gpkg-bestand van het CBS en het gecombineerd met de grote dataset.

[> **Lees hier hoe ik met `geopandas` geo-data combineer met de grote dataset**](https://github.com/qiubee/car-city-data-analysis/blob/master/notebooks/Geometry.ipynb)