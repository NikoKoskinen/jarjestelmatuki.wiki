#Järjestelmätuen palvelin ympäristö

Palvelimet on toteutettu virtualisoituna**VMWARE** alustalle. Rakenne on seuraava:

![jt verkko](https://user-images.githubusercontent.com/111054049/212891788-352d16dc-fd42-4947-996b-310f6f9d092a.png)

## **JTAD1**

Järjestelmä ensimmäinen hakemistopalvelin on otsikon mukaisesti nimetty.
Hakemistopalvelimen metsä on luotu: **systemmaintenance.intra** ja sillä on kiinteä IP-osoite: `192.168.192.10`.

Laiteasetukset ilmenevät taulukosta:
| Asetus | Arvo |
|---|---|
Ram | 4 GB
Prosessors | 4
Hard disc | 60 GB
Net adapter | VMnet2 Host only

Käyttöjärjestelmänä Microsoft Windows server 2022 Standard 21H2 

### Asennetut Roolit

Kone on metsän ensimmäinen kontrolleri jossa on roolit:
1. Active Directory Domain services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:
``` powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```
AD:n palautuksen salasana: Q2werty

AD- asennus luo myös DNS palvelimen siihen lisätään **Forwarder**-asetukset luokan dns-palvelimiin.
| Asetus | Arvo |
|---|---|
UseRootHint | True
Timeout(s) | 3
EnableReordering | True
IPAddress | {10.66.0.2, 10.66.0.3}
ReorderedIPAddress | {10.66.0.2, 10.66.0.3}

DNS-vyöhykkeet ovat seuraaavat:
 | DNS-nimi | IP-osoite |
|---|---|
JTAD1|192.168.192.10
JTAD2|192.168.192.11
Linuxtesti|192.168.162.60
postgres|192.168.192.128

# PostgreSQL-tietokantapalvelin
**W10** koneeseen on asennettu PostgreSQL 15 **EDB**-jakeluna. Palvelimeen tehtii seuraavat asetukset:

* Datahakemisto c:\Program fiels\PostgreSQL\15\data
* Windows-palvelutunnus postgres
* pääkäyttäjä postgres
* Salasana Q2werty
* TCP-portti 5432
* PGBouncer-portti 6432
* PGadgetti
* PostGIS-laajennus
* Ajurit: JDBC, ODBC 64Bit sekä .net

Palvelua varten DNS- palvelimelle luotiin CNAME
(`aliastietue postgreSQL.systemmaintenance.intra.` )

Palvelimeen sallitaan liikenne kaikista verkon `192.168.192.0/24` osoitteista.
Windows-palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osotteista.

Yhteyksien sallimiseksi `pg_hba.conf` tiedostoon lisättiin sääntö:
```
# Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256
# replication privilege.
local   replication     all                                     scram-sha-256
```

## JTAD2

Laiteasetukset ilmenevät taulukosta:
| Asetus | Arvo |
|---|---|
Ram | 4 GB
Prosessors | 4
Hard disc | 60 GB
Net adapter | VMnet2 Host only

Käyttöjärjestelmänä Microsoft Windows server 2019 Standard. `192.168.192.11`.

### Asennetut roolit:

Kone on metsään liitetty toinen kontrolleri jossa on roolit:
1. Active Directory Domain services
2. Domain Name Services
3. Dynamic Host Configuration Services