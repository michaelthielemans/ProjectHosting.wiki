Automatische backups zullen genomen worden op verschillende niveaus.

## Niveau HyperVisor proxmox

Elke Virtuele machine zal op bepaalde tijdstippen gebackuped worden. Indien er problemen optreden met een virtuele machine kan er snel een restore worden uitgevoerd van deze machine. De backups zullen worden opgeslagen op een NFS share zowel binnen als buiten de server infrastructuur. Ook worden er backups opgeslagen voor lange tijd op externe media.

## Niveau applicaties

De persistent storage die gekoppeld is aan de productie applicatie zal door truenas worden aangeboden in de vorm van een NFS share. We zullen daarom ook truenas gebruiken om de backup jobs van de NFS shares uit te voeren.


## 'dedicated' kubernetes backup oplossing met Veeam Kasten K10

Veeam Kasten K10 is een enterprise grade backup tool. Gratis versie mogelijk tot 5 nodes.
Ondersteund een zeer brede waaier aan technologieën , verschillende cloud providers, ....
Kan eenvoudig geïnstalleerd worden met een helm chart op je eigen cluster. https://charts.kasten.io/
Na de installatie van kasten zal het alle componenten binnen het Kubernetes cluster herkennen. Kasten bied een overzichtelijk dashboard aan waarop alle applicaties zichtbaar zijn. Snapshots kunnen genomen worden van gehele applicaties of enkel van specifieke componenten van die applicatie.

Snapshots kunnen lokaal worden opgeslagen, binnen het Kubernetes cluster. Het is echter aan te raden om de data van de snapshots buiten het cluster te bewaren, dit is mogelijk met 'Kasten K10 Export Locations'. S3 bucket storage is ondersteund alsook NFS storage.