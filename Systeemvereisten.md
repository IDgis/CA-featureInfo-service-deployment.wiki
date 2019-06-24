- CA3
- Java 8
- Een werkende installatie van IIS, versie 7.5 of hoger. 

Systeemoverzicht
De installatie van de CA-webapp bestaat uit vier onderdelen. 

Als basis dient de CA-database. Hierin zijn een aantal views geconfigureerd. Daarnaast is er een stored procedure beschikbaar die de documenten bij een contract(nummer) teruggeeft. Voor prestatie redenen is van 1 view een tabel gemaakt. Deze tabel moet regelmatig ververst worden om eventuele wijzigingen te verwerken. De verversen gebeurt door een sql bestand uit te voeren via de taakplanner. [Aan de slag](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Database-instellingen)

Geoide-vfp/deegree consumeert de views en de tabel uit de database voor de wms en wfs. Bij een nieuwe installatie van CA3 word geoide-vfp al goed geconfigureerd. Volg de [aanwijzingen](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/deegree-instellingen) om het te controleren

De ca-webapp vraagt informatie uit de database op via de featureInfo services. De service vereist Java 8 en draait default op poort 7070. Deze service heeft toegang nodig tot de CA-database. De installatie staat in de [wiki](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Installatie-FeatureInfo-service) 

De geoide-vfp-service, de featureInfo-service en de documenten moeten beschikbaar zijn van buitenaf over een https-verbinding. Er moet dus een url beschikbaar zijn waarop de map en services beschikbaar zijn. Een lokale IIS installatie die requests op ```https://<url>/ca-fi/```, ```https://<url>/crs-deegree-webservices/``` en  ```https://<url>/ca-docs/``` doorstuurt naar de lokale services werkt goed. Het beschikbaar maken van de map met documenten en het doorsturen wordt beschreven in de [wiki pagina voor IIS](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Configuratie-IIS). 

