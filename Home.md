<div align="right"><A href="https://github.com/IDgis/geoide-develop/wiki">Geoide-overzicht</A></div> 

De CA-featureInfo-service is een service die vanuit de CA-database een aantal gegevens ophaalt. De gegevens worden in een json-formaat teruggestuurd. De data is zo gestructeerd dat de opmaak erin is verwerkt. Een parser weet zo hoe de data opgemaakt moet worden.

### Systeemvereisten
- CA3
- Windows versie 2008R2, 2012, 2012R2 of 2016 met IIS 7 of hoger (voor 'url-rewrite').

### Installatie/configuratie

De installatie van de CA-webapp bestaat uit vier onderdelen. 

1. Als basis dient de CA-database. Hierin zijn een aantal views geconfigureerd. Daarnaast is er een stored procedure beschikbaar die de documenten bij een contract(nummer) teruggeeft. Voor prestatie redenen is van 1 view een tabel gemaakt. Deze tabel moet regelmatig ververst worden om eventuele wijzigingen te verwerken. De verversen gebeurt door een sql bestand uit te voeren via de taakplanner. [Aan de slag](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Database-instellingen).

2. Geoide-vfp/deegree consumeert de views en de tabel uit de database voor de wms en wfs. Bij een nieuwe installatie van CA3 word geoide-vfp al goed geconfigureerd. Volg de [aanwijzingen](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/deegree-instellingen) om het te controleren.

3. De ca-webapp vraagt informatie uit de database op via de featureInfo services. De service vereist Java 8 en draait default op poort 7070. Deze service heeft toegang nodig tot de CA-database. De installatie staat in de [wiki](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Installatie-FeatureInfo-service).

4. De geoide-vfp-service, de featureInfo-service en de documenten moeten beschikbaar zijn van buitenaf over een https-verbinding. Er moet dus een url beschikbaar zijn waarop de map en services beschikbaar zijn. Een lokale IIS installatie die requests op ```https://<url>/ca-fi/```, ```https://<url>/crs-deegree-webservices/``` en  ```https://<url>/ca-docs/``` doorstuurt naar de lokale services werkt goed. Het beschikbaar maken van de map met documenten en het doorsturen wordt beschreven in de [wiki pagina voor IIS](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Configuratie-IIS). 



Er moet een aantal dingen gedaan worden om de service te laten werken.
- [Database instellingen](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Database-instellingen)
- [deegree instellingen](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/deegree-instellingen)
- [Installatie featureInfo-service](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Installatie-FeatureInfo-service)
- [Configuratie IIS (incl installatie)](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Configuratie-IIS)
