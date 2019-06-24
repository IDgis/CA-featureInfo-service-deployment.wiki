# Inleiding
Het weergeven van de specifieke contract informatie wordt mogelijk gemaakt door de featureInfo-service. Deze service bevraagt de database en serveert de juiste inhoud als json. 
De applicatie wordt geïnstalleerd op de server waar ook al het geoide-vfp component draait als onderdeel van CA3. De installatie bestaat uit het configureren van twee bestanden en het creëren van een windows service. Gebruik het bestand [``CA-FeatureInfo-Service-1.0.3.zip``](http://148.251.183.26/geoide-installatie/CA-FeatureInfo-Service-1.0.3.zip). Pak deze zip uit in een nieuw aan te maken map (bv ‘CA-FeatureInfo-Service-1.0.3’). Deze map wordt hierna aangeduid met ‘installatie map’. Deze map moet in dezelfde map staan waarin ook geoide-vfp staat. Standaard is dit de map C:/geoide-vfp

# Configureren van de service
Acties:
* vul het bestand application.properties met de juiste waarden:

Het bestand “application.properties” bevat de instellingen voor de service zelf. Plaats dit bestand in de installatie map. Bij een eerste installatie wordt dit bestand meegeleverd. Is de service al geïnstalleerd en wil je een nieuwere versie installeren, gebruik dan de application.properties van de vorige versie. Controleer deze wel. 
Vul in het bestand de juiste gegevens van de database in. Vul ook de url in, waarop de services van buitenaf te bereiken is. Het laatste deel is ook de alias van de virtuele directory die ingesteld wordt in IIS. 

# Configureren van de installatie
Acties:
* vul het bestand ca-install.conf met de juiste waarden:
```
SERVICE_NAME_=CA-FeatureInfo-Service
JAR_LOCATION_=c:\geoide-ca\CA-FeatureInfo-Service-1.0.2
JAR_FILE_=ca-featureinfo-service-1.0.2.jar
CONFIG_FILE_=application.properties
```

Het bestand met de naam ca-install.conf bevat de instellingen voor de installatie zelf. Plaats dit bestand in de installatie map. Bij een eerste installatie wordt dit bestand meegeleverd. Is de service al geïnstalleerd en wil je een nieuwere versie installeren, gebruik dan de ca-install.conf van de vorige versie. Verander de versie en controleer of de instellingen nog goed zijn. 
In het bestand zet je onderstaande variabelen. Zorg er voor dat er geen spaties rond de '=' staan.
```
SERVICE_NAME_= de naam zoals de service moet gaan heten
JAR_LOCATION_= het pad waar de jar van de service staat
JAR_FILE_= de naam van de service jar (tov JAR_LOCATION_)
CONFIG_FILE_= het pad naar de configuratie voor de service (tov JAR_LOCATION_)
```
Voorbeeld:
```
SERVICE_NAME_=CA-FeatureInfo-Service
JAR_LOCATION_=c:\geoide-ca\CA-FeatureInfo-Service-1.0.2
JAR_FILE_=ca-featureinfo-service-1.0.2.jar
CONFIG_FILE_=application.properties
```

# Installatie als Windows Service
Acties:
* Voer als beheerder het installatiescript uit: ‘install-ca-service.bat’.

Het installeren van een windows service werkt met het programma ‘nssm’. Dit programma vind je in de installatie map. Er is een *.bat gemaakt wat de daadwerkelijke installatie verzorgt. Zorg ervoor dat je dit script aanroept als administrator. 
Na het configureren (zie vorige twee hoofdstukken) kun je een windows service maken door het script ‘install-ca-service.bat’ uit te voeren als administrator. Klik daarvoor met de rechtermuisknop op het script en kies “Run as administrator”. 
Mocht de service al bestaan dan wordt deze gestopt en er wordt gevraagd om de verwijdering te bevestigen. Na het geven van toestemming wordt de huidige service verwijderd en de nieuwe geïnstalleerd en gestart. 
Mocht de service nog niet bestaan, dan geeft het verwijderen een foutmelding. Klik deze meldingen  weg en de installatie zal succesvol worden afgerond.

# Test de installatie met:
http://localhost:7070/featureInfo?x=1&y=1

Dit zou het volgende resultaat moeten opleveren (waarbij <Random String> een guid is.):
```{“Idgis_Content”:{}, “Idgis_Opmaak”:”v-table”, “Idgis_Collapsed”:true, “Idgis_Collapsable”:true, “Idgis_Guid”:”<RANDOM STRING>”}```

# Handmatig stoppen er verwijderen van de Service
Stoppen met het commando:
`nssm64.exe stop <SERVICE_NAME>`

Verwijderen met het commando::
`nssm_x64.exe remove <SERVICE_NAME>`