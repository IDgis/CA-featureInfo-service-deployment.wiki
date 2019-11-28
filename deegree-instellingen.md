# deegree 
De wms/wfs lagen die gebruikt worden in de ca-webapp zijn Contractpercelen en Kadastrale percelen.
De wms-lagen worden geleverd door resp `v_app_contr_perc_contr_en_gebr` en `v_app_kad_percelen`. De laatste is direct ook de basis voor het wfs featureType. Voor de contractpercelen wfs featureType wordt de tabel `app_contract_gebruiker_env`.
Als het goed is zijn deze featureTypes, lagen, stylen en themes al aangemaakt tijdens de installatie van geoide-vfp en CA3 (door EJM). Controleer of de [wms](http://localhost:8080/crs-deegree-webservices/services?service=WMS&request=GetCapabilities)/[wfs](http://localhost:8080/crs-deegree-webservices/services?service=WFS&version=1.1.0&request=GetCapabilities) GetCapabilities deze lagen en FeatureTypes bevat. Zo ja, dan is deegree gereed. Zo nee, lees dan verder hieronder bij 'Update van bestaande installatie'.

## Update van bestaande installatie
Zijn de bestanden niet tijdens de installatie aangemaakt, kopieer dan de volgende bestanden uit de release van geoide-vfp naar de installatie:
- crs-deegree-webservices/datasources/feature/contract_gebruiker_env.xml
- crs-deegree-webservices/datasources/feature/contractpercelen.xml
- crs-deegree-webservices/datasources/feature/kadpercelen_default.xml
- crs-deegree-webservices/layers/contractpercelen.xml
- crs-deegree-webservices/layers/kadpercelen_default.xml
- crs-deegree-webservices/styles/ca_styles_mobiel.xml
- crs-deegree-webservices/themes/ca-mobiel.xml

Pas ook de wfs service aan. Open het bestand ca_wfs.xml (in C:\geoide-ca-config\crs-deegree-webservices\services) in een tekst editor. Onderstaande regels moeten toegevoegd worden onder de bestaande <FeatureStoreId>’s op de regels 8 t/m 12
```
<FeatureStoreId>contractpercelen</FeatureStoreId>
<FeatureStoreId>contract_gebruiker_env</FeatureStoreId>
<FeatureStoreId>kadpercelen_default</FeatureStoreId> 
```
Sla het bestand daarna weer op.

Het bestand zou er nu zo uit moeten zien:

```
[Weggelaten]

   <SupportedVersions>
        <Version>1.0.0</Version>
        <Version>1.1.0</Version>
        <Version>2.0.0</Version>    
    </SupportedVersions> 
    <FeatureStoreId>afdelingen</FeatureStoreId>
	<FeatureStoreId>gebouwen</FeatureStoreId>
	<FeatureStoreId>percelen</FeatureStoreId>
	<FeatureStoreId>wklassen</FeatureStoreId>
	<FeatureStoreId>gemeenten</FeatureStoreId>
	<FeatureStoreId>contractpercelen</FeatureStoreId>
	<FeatureStoreId>contract_gebruiker_env</FeatureStoreId>
	<FeatureStoreId>kadpercelen_default</FeatureStoreId>
   
    <EnableTransactions>true</EnableTransactions>

[Weggelaten]
```
Pas ook de wms service aan. Open het bestand ca_wms.xml (in C:\geoide-ca-config\crs-deegree-webservices\services) in een tekst editor. Onderstaande regel moet toegevoegd worden onder de bestaande <wms:ThemeId> op regel 5
```
<wms:ThemeId>ca_mobiel</wms:ThemeId>
```
Sla het bestand daarna weer op.

Het bestand zou er nu zo uit moeten zien:

```
<?xml version="1.0" encoding="UTF-8"?>
<wms:deegreeWMS xmlns:wms="http://www.deegree.org/services/wms" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:dgws="http://www.deegree.org/webservices" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" configVersion="3.2.0" xsi:schemaLocation="http://www.deegree.org/services/wms http://schemas.deegree.org/services/wms/3.2.0/wms_configuration.xsd">
    
    <wms:ServiceConfiguration>
        <wms:ThemeId>ca</wms:ThemeId>
        <wms:ThemeId>ca_mobiel</wms:ThemeId>
    </wms:ServiceConfiguration>

    <wms:FeatureInfoFormats>
        <wms:GetFeatureInfoFormat>
            <wms:XSLTFile gmlVersion="GML_32">../wfs2json.xslt</wms:XSLTFile>
            <wms:Format>application/json</wms:Format>
        </wms:GetFeatureInfoFormat>
    </wms:FeatureInfoFormats>
    
</wms:deegreeWMS>
```
Herstart de geoide services om de wijzigingen door te voeren.
Conroleer de wms en wfs GetCapabilities en de logs om te kijken of de lagen en featureTypes nu wel aanwezig zijn.