# WMWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto(snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest), se liitetään johonkin kolmesta VMWaren vakioverkosta. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWaren NAT-palvelin vaihtaa sen IP-osoitteen koneen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla  reitittimenä todelliseen lähiverkkoon.


![peruVMWNatTausta](https://github.com/KaroliinaaB/VMWare-verkot/assets/122267859/b3b740e4-3736-4f70-8a51-10b0ae1c2e65)
