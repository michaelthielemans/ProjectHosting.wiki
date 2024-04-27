## Must Haves:
- Webhosting info pagina voor onze eigen klanten
	- info omtrent prijs, beschikbare diensten,...
- webhosting pagina waarop kmo's kunnen registreren inloggen en vervolgens contact kunnen opnemen met ons.
- Monitoring -> met alerting indien services down zijn.
- CA : letsencrypt
- DNS : mogelijk met 1 domain-naam -> en dan eigen dns server??
	- 1 domain naam gratis bij combell voor alle studenten
	- of 3 public domainnames en geen subdomains.

- Security voor klanten
	- cloud flare implementatie = filter ,public dns server zal pointen naar de cloudflare -> cloudflare doet een scan -> forward naar onze public IP.
- automatisatie -> ansible of/en puppet?
	- ansible = clientless
	- puppet met client
- Backups -> data restoren die per ongeluk verwijderd is
- backups -> voor recovery na een systeem crash

#### Voor kleine ondernemingen:
	- Kant en klaar webwinkel kunnen leveren aan klant ( kleine KMO zonder IT kennis)
	- klant moet items kunnen toevoegen, editeren en wissen ( => basis gebruik van webwinkel)


## Should haves:
- andere webstacks dan lamp , ( django, MEAN, asp??)
#### voor middelgrote ondernemingen
	- uploaden van files via sftp of ftps of scp of ......
	- databases aanmaken
	- databases management
	- nieuwe webpagina aanmaken
	- nieuwe cms installeren ....

## Could haves:
- redundantie op 

## Won't haves
- redundatie op alle niveaus
- Windows based web platform
- asp.net