# Inleiding
Voor een overzicht van het netwerkverkeer tussen de verschillen componenten van de CA-webapp zie het document “CA-Webapp-netwerkverkeer”. Er moeten twee reverse proxy instellingen in de IIS server bij de CA-klant worden aangemaakt. Eén voor de ogc-services (de wms/wfs-kaartlagen) en één voor de featureInfo-service. 
Daarnaast moet er een virtuele directory worden aangemaakt om de documenten beschikbaar te stellen. Ook willen we nog de toegang blokkeren behalve voor de IDgis-server. 

Geef de domeinnaam waaronder IIS via het internet bereikbaar is, door aan IDgis. IDgis heeft deze nodig om de gebruikers van de CA-Webapp toegang te verlenen tot de services.

## IIS Modules instaleren

Er zijn drie modules nodig in IIS.
- [IP Address and Domain Restrictions](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/security/ipsecurity/#setup)
- [application request routing](https://www.iis.net/downloads/microsoft/application-request-routing)
- [url-rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)


Na installatie IIS manager opnieuw openen

## Reverse proxy instellingen

Start IIS Manager en ga naar de juiste ‘site’ (bv. Default Web Site). Klik daar op ‘URL Rewrite’. 



![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/reverse-proxy-url-rewrite.png)

Klik in het rechtervenster op ‘Add Rules(s)...’ en dan ‘Reverse Proxy’. 

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/reverse-proxy-reverse-proxy.png)

Vul bij ‘Inbound Rules’  “localhost” in en klik op ‘ok’. Uiteindelijk moeten er twee rules worden toegevoegd, één voor de ogc-service en één voor de featureInfo-service. 

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/reverse-proxy-add-rule.png)

Er is nu een regel aangemaakt. Deze gaan we aanpassen. Selecteer daarvoor de zojuist aangemaakt regel en klik in het rechter venster op ‘Edit’.

Voor Pattern moeten we het endpoint invullen waarop de services van buiten af bereikbaar zijn. 
Voor de ogc-services is dat “^crs-deegree-webservices/(.\*)”. Dit is gelijk aan de naam van de map in geoide-vfp-config Voor de featureInfo-service is dat “^ca-fi/(.\*)”. Maak ook een nieuwe ‘Conditions” aan. De input moet zijn “{REMOTE_ADDR}” en het ‘Pattern’ is “88.99.154.2 (oud)” / "78.46.104.227 (nieuw)" . Dit is het IP-adres van de IDgis-server waar de CA-webapp op draait. Heb je meerdere conditions, select dan ‘Match any’ of ‘Match all’, naar gelang wat je wilt.

Scroll daarna naar beneden om de Rewrite action aan te passen. Verander de ‘Rewrite URL’ naar ``http://localhost:<port>/{R:<nr>}``. 
Vervang <port> door het poortnummer waar de services op draait. Dit is 7070 voor de featureInfo-service en 8080 voor de ogc-services.
Vervang <nr> door een 0 (bij ogc) of een 1 (bij featureInfo). Dit zorgt ervoor dat bij 0 ook de items na de eerste ‘/’ worden doorgestuurd. Bij een 1 gebeurt dit niet. Klik in rechterkolom op Apply om de wijzigingen door te voeren.

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/reverse-proxy-pattern.png)
![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/reverse-proxy-action.png)

# Virtuele directory
Klik in het linkervenster met de rechtermuisknop op de website (in het voorbeeld ‘Default Web Site) en klik op ‘Add Virtual Directory’. Als ‘Alias’ geef je een logische naam op (bv. “ca-docs”). Deze naam wordt ook gebruikt in de ‘application.properties’ van de featureInfo-service (zie de installatie instructie van de featureInfo-service). Geef bij ‘Physical path’ de root-map op waarin alle documenten (per contractnummer) staan. Het IIS account moet dus ook toegang hebben tot deze documenten.


# IP blokkade virtual directory

Er is een IP-blokkade nodig op de virtuele directory die alle IP-adressen behalve die van de IDgis-server blokkeert.
Selecteer daarvoor in het linkerdeel de virtuele directory onder de website. Klik als het nodig is op het driehoekje om de virtuele directory uit te klappen. Dubbelklik daarna in het middelste venster op ‘IP Address and Domain Restrictions’. Mocht deze module niet aanwezig zijn, installeer deze dan via de Web Platform Installer. De module heet ‘IIS: IP and Domain Restrictions’. Om de module na installeren te zien moet IIS manager opnieuw geopend worden.

Voeg in het venster van ‘IP Address and Domain Restrictions’ een allow entry toe via ‘Add Allow Entry...’. Vul bij ‘pecific IP address’ het ip-adres van de Idgis-server in: 88.99.154.2 (oud) / 78.46.104.227 (nieuw). Voeg daarnaast ook een deny entry toe. Gebruik daarvoor een ‘IP address range’ van 0.0.0.0 met een range van 0.0.0.0 

Zorg er wel voor dat de allow boven de deny staat. Klik daarvoor in het rechterdeel op ‘View Ordered List’ en pas de instellingen zo nodig aan.

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/IIS/ip-blokkade-virtuele-directory.png)
