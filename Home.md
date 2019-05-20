De CA-featureInfo-service is een service die vanuit de CA-database een aantal gegevens ophaalt. De gegevens worden in een json-formaat teruggestuurd. De data is zo gestructeerd dat de opmaak erin is verwerkt. Een parser weet zo hoe de data opgemaakt moet worden.

Er moet een aantal dingen gedaan worden om de service te laten werken.
- Database instellingen
- [Deegree instellingen](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Deegree-instellingen)
- [Installatie featureInfo-service](https://github.com/IDgis/CA-featureInfo-service-deployment/wiki/Installatie-FeatureInfo-service)
- Configuratie IIS (incl intallatie)

# Database
- beschikbaarheid en toegang tot documenten map
- controleer views en stored procedure
-- De views komen mee met de installatie van CA3 door EJM. 
Er wordt dan ook een Stored procedure geinstalleerd. Als de docu map er is, controleer dan met de stored procedure of deze een lijst met documenten (van een contractnummer) oplevert.
- taakplanner om tabel up to date te houden.
-- kopieer het sql bestand vanuit de release naar <installatiemap>/geoide-vfp/sql/*.sql
-- `sqlcmd -S server01\CA3 -d CA3 -U CA3 -P CA3 -o ..\..\logs\geoide-refresh-table.log -i refresh_table_app_contract_gebruiker_env.sql`
 -- Voer het commando eerst op de console uit. Dan zie je de fouten direct. In het aangemaakt logbestand staat bij een goede werking hoeveel rijen aangepast zijn (rows affected).

# Deegree 
De wms/wfs lagen die gebruikt worden in de ca-webapp zijn Contractpercelen en Kadastrale percelen.
De wms-lagen worden geleverd door resp `v_app_contr_perc_contr_en_gebr` en `v_app_kad_percelen`. De laatste is direct ook de basis voor het wfs featureType. Voor de contractpercelen wfs featureType wordt de tabel `app_contract_gebruiker_env`.
Als het goed is zijn deze featureTypes, lagen, stylen en themes al aangemaakt tijdens de installatie van CA3 door EJM. Controleer of de wms/wfs GetCapabilities deze lagen en FeatureTypes bevat. Zo ja, dan is Deegree gereed. Zo nee, lees dan verder hieronder bij 'Update van bestaande installatie'.

## Update van bestaande installatie
Zijn de bestanden niet tijdens de installatie aangemaakt, kopieer dan de volgende bestanden uit de release naar de installatie:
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
