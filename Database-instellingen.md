# Inleiding
Voor het goed functioneren van de CA-Webapp moet een aantal aanpassingen gemaakt worden in relatie tot de database. Als eerste moet het database-account toegang krijgen tot de map met documenten. Daarnaast is er een sql-script dat vanuit de taakplanner moet worden aangeroepen. Dit script zorgt ervoor dat er een tabel gevuld wordt met de juiste gegevens.

# Database toegang tot documenten map
## Beschikbaarheid
In de documenten map staat per contract(nummer) alle bijbehorende documenten. Deze map moet op het pad beschikbaar zijn, zoals in de CA3 applicatie is ingesteld (Extra/Opties/Basismap Documenten). Deze locatie is ook te vinden in de view v_app_config. 
## Toegang
Ga naar de services van windows en zoek de service “SQL Server (\<Instancenaam>)”. Open hiervan de eigenschappen en daarna het tabblad “Aanmelden”. Zorg dat dit account ook lees-toegang heeft tot de map waarin de documenten staan. Hiervoor kun je het beste de hoofdmap gebruiken. De share is bijvoorbeeld '\Meulenkamp\Documenten\'. Dan moet de map Meulenkamp al toegankelijk zijn voor de sql-user. Een gekoppelde netwerk-schijf werkt niet. Deze wordt namelijk pas gekoppeld op het moment dat een gebruiker is ingelogd en dat gebeurt normaliter niet. Gebruik daarom een unc-pad ('\\server01\Documenten\') of een lokaal pad ('C:\Meulenkamp\Documenten\').

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/user-services.png)
![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/user-directory.png)


De user moet ook de role sysadmin hebben in de database. Controleer dat ook. 

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/sql_sysadmin.png)

Als het goed is kan de database nu bij de documenten. Controleer dit door de Stored Procedure 'sp_app_getContractDocumenten' uit te voeren. Kies voor 'value' dan wel een contractnummer met een document (zie de map met documenten).

# SQL script kopieren
Zorg dat het sql-script 'geoide-vfp/sql/refresh_table_app_contract_gebruiker_env.sql' uit de release van [geoide-vfp](https://github.com/IDgis/geoide-vfp/releases) gekopieerd wordt naar de installatie map van de ca-featureInfo-service. Dit script wordt uitgevoerd door de taakplanner om een tabel in de database te vullen.

# Taak aanmaken in taakplanner
Open de windows taakplanner. Klik in het rechterdeel op ‘Taak maken...’ om een nieuwe taak te maken. 

## Algemeen
In het tabblad algemeen vul je een logische naam (bv ca-mobiel) in. Zet de optie aan dat de gebruiker niet hoeft te zijn aangemeld. De gebruiker moet wel lees-rechten hebben op de installatie map en schrijfrechten op de map waarin de logs komen (zie onder bij ‘acties’).

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/task-create.png)

## Triggers
Op het tabblad triggers kun je een nieuwe trigger aanmaken. Hier kun je instellen wanneer en hoe vaak de taak moet worden uitgevoerd.  In dit voorbeeld wordt twee keer per dag de taak uitgevoerd. Pas dit indien gewenst aan. De data is vrij statisch, dus vaker dan twee keer per dag is niet nodig nodig. Het “Taak herhalen elke” veld heeft maar een beperkte keuzelijst. Je kunt hier gewoon ‘12 uur’ (of ‘12 hours’) in typen.

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/tasks-trigger.png)

## Acties
Op het tabblad ‘Acties’ kan een nieuwe actie aangemaakt worden. Hier wordt aangegeven welk script moet worden uitgevoerd. Er moet een sql-script worden aangeroepen via het programma sqlcmd.
Sqlcmd kent veel parameters. De hieronder genoemde moeten uiteindelijk in het veld ‘Parameters toevoegen’ worden ingevuld.
-S <Server>\<Instantie>  (bv localhost\MSSQL2014)
-d <Database> (bv CA3)
-U <User>
-P <Password>
-o <outputfile>  (bv logs\geoide-refresh-table.log)
-i <inputfile> (refresh_table_app_contract_gebruiker_env.sql)

Het ‘beginnen in’ veld is de directory waar bovengenoemd inputfile staat. Het logbestand (outputfile) is relatief ten opzicht van deze map.

Wat goed werkt is eerst het commando via de terminal/command prompt uitvoeren. Dan zie je de fouten direct. In het aangemaakte logbestand staat bij een goede werking hoeveel rijen aangepast zijn (rows affected). 

Ga hiervoor in een command prompt naar de de map waarin je het sql-script hebt opgeslagen, toe.
Voer om te testen bijvoorbeeld het volgende commando uit (controleer wel de parameters):

```sqlcmd -S localhost\MSSQL2014 -d CA3 -U CA3 -P CA3 -o ..\..\logs\geoide-refresh-table.log -i refresh_table_app_contract_gebruiker_env.sql```

Als dit goed gaat kun je de parameters overnemen in de taakplanner. 
Het parameterveld heeft dan bijvoorbeeld de volgende waarde:

```-S localhost\MSSQL2014 -d CA3 -U CA3 -P CA3 -o ..\..\logs\geoide-refresh-table.log -i refresh_table_app_contract_gebruiker_env.sql```

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/task-action.png)
![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/task-action-result.png)

## Instellingen
Op het laatste tabblad ‘instellingen’ moeten nog een aantal vinkjes worden gezet. 
Vink de volgende opties aan: ‘Taak so snel mogelijk uitvoeren, nadat een geplande activering is gemist’ en ‘Als de taak mislukt, opnieuw opstarten elke:’ 
Zet de tijdsduur van ‘Stoppen als deze taak langer duurt dan:’ op 1 uur.

![](https://github.com/IDgis/CA-featureInfo-service-deployment/blob/master/db/task-settings.png)

### Controle

- beschikbaarheid en toegang tot documenten map
- controleer views en stored procedure
- De views komen mee met de installatie van CA3 door EJM. 
- Er wordt dan ook een Stored procedure geinstalleerd. Als de docu map er is, controleer dan met de stored procedure of deze een lijst met documenten (van een contractnummer) oplevert.
- taakplanner om tabel up to date te houden.

