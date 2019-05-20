# Database
- beschikbaarheid en toegang tot documenten map
- controleer views en stored procedure
-- De views komen mee met de installatie van CA3 door EJM. 
Er wordt dan ook een Stored procedure geinstalleerd. Als de docu map er is, controleer dan met de stored procedure of deze een lijst met documenten (van een contractnummer) oplevert.
- taakplanner om tabel up to date te houden.
-- kopieer het sql bestand vanuit de release naar <installatiemap>/geoide-vfp/sql/*.sql
-- `sqlcmd -S server01\CA3 -d CA3 -U CA3 -P CA3 -o ..\..\logs\geoide-refresh-table.log -i refresh_table_app_contract_gebruiker_env.sql`
 -- Voer het commando eerst op de console uit. Dan zie je de fouten direct. In het aangemaakt logbestand staat bij een goede werking hoeveel rijen aangepast zijn (rows affected).