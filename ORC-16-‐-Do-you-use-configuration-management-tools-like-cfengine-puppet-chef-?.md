Ansible zal gebruikt worden om de initiële configuratie uit te voeren op het OS. De puppet client zal geïnstalleerd worden op alle hosts die ervoor zal zorgen dat de host op ieder moment correct geconfigureerd blijven.

Puppet werkt met een pull-based architectuur. Op elke host moet er een client daemon worden geïnstalleerd. De client zal de nodige controles uitvoeren op vaste tijds intervallen.

#### Voordelen van ansible:
- client-less
- maakt enkel gebruik van SSH protocol -> er moeten geen extra poorten worden gebruikt
- gebruikt standaard yaml files en zijn duidelijk.

#### nadelen van ansible:
- enkel push configuratie mogelijk

#### voordelen van puppet:
- de client zorgt er continue voor dat de host dezelfde configuratie behoud.

#### nadelen van puppet:
- een extra tool -> extra complexiteit
- 