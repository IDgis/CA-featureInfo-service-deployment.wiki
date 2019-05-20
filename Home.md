De CA-featureInfo-service is een service die vanuit de CA-database een aantal gegevens ophaalt. De gegevens worden in een json-formaat teruggestuurd. De data is zo gestructeerd dat de opmaak erin is verwerkt. Een parser weet zo hoe de dat opgemaakt moet worden.

Er moeten een aantal dingen gedaan worden om de service te laten werken.
- Database instellingen
- Deegree instellingen
- Installatie featureInfo-service
- Configuratie IIS (incl intallatie)

Database
- beschikbaarheid en toegang tot documenten map
- controleer views en stored procedure
-- De views komen mee met de installatie van CA3 door EJM. 
Er wordt dan ook een Stored procedure geinstalleerd. Als de docu map er is, controleer dan met de stored procedure of deze een lijst met documenten (van een contractnummer) oplevert.
- taakplanner om tabel up to date te houden.
-- kopieer het sql bestand vanuit de release naar <installatiemap>/geoide-vfp/sql/*.sql
 -- Voer het commando eerst op de console uit. Dan zie je de fouten direct. In het aangemaakt logbestand staat bij een goede werking hoeveel rijen aangepast zijn (rows affected).



