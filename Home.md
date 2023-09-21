# WMWare kehitysympäristönä
Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro -versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto(snapshot), joka vastaa ohjelmakoodin versiohallintaa.



## VMWare-verkot
Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest), se liitetään johonkin kolmesta VMWaren vakioverkosta. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan intranet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWaren NAT-palvelin vaihtaa sen IP-osoitteen koneen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osoitteesta `192.168.196.2`. Se toimii samalla  reitittimenä todelliseen lähiverkkoon.


![perusteeetVM](https://github.com/KaroliinaaB/VMWare-verkot/assets/122267859/5c61c848-37a0-4482-9f9d-3378de3a29e5)


### DHCP-palvelin
DHCP (Dynamic Host Configuration Protocol) on palvelu ja protokolla määritys siitä miten tietokone saa automaattisesti toimivat IP-asetukset. VMWaren DHCP jakaa virtuaalikoneille osoitteita väliltä 192.168.196.128 - 192.168.196.250 . Verkkopeitteenä (net mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä IP-osoiteesta kuuluu verkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodostaja `11111111` kertoo, että vastaavat osoitteen 8 bitti3 (octet) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa osoitteesta on viimeinen oktetti `128`. Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on vaihdellut viidestä kahdeksaan bittiin. Koneella ei voi koskaan antaa osoitetta, jonka koneosa on `0` tai `255`. IP-osoitetta, jossa kaikki koneosan bitit olisivat `1`-bittejä ei voi myöskään antaa koneelle. NAT-verkossa osoite `192.168.196.255` on varattu pakettien lähettämiseen verkon kaikille koneille. Osoitetta kutsutaan suunnatuksi levitysosoitteeksi (directed broadcast address). IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast address), jolla paketin voi lähettää kaikkien verkkojen kaikille koneille. Jokaisen reitittimen ja palomuurin tehtävä on suodattaa nämä yleislevitysosoiteella varustetut paketit.

Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein) vaan jakaminen voidaan tehdä vapaasti välillä 2 - 30 bittiä. Tällöin puhutaan ns. CIDR-merkinnästä (Classless Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko-osaan kuuluvien bittien määrän perusteella, virtuaalikoneemme tapauksessa se olisi `192.168.196.128/24`.

DHCP-palvelin antaa koneille, joilla ei ole kiinteästi määriteltyjä IP-asetuksia, tarvittavat tiedot lähiverkko- ja internetliikennettä varten. Perustiedot ovat:

* IP-osoite
* siihen liittyvä verkkopeite
* lähimmän reitittimen (default gateway, oletusyhdyskäytävä), jonka kautta pääsee omasta lähiverkosta ulos, IP-osoite
* nimipalvelimen (DNS), josta saadaan tieto kohdekoneen nimeä vastaavasta IP-osoitteesta, IP-osoite
* muita tietoja kuten toimialueen (domain) nimen ja asetusten maksimikäyttöjan

DHCP-palvelin antaa asetkset aina määräajaksi käyttöön. Kun puolet määräajasta on kulunut, DHCP-asiakas pyytää jatkoaikaa. Jos palvelimen asetuksia ei ole muutettu, se myöntää lisää käyttöaikaa. Jos muutoksia on tehty, asiakas joutuu pyytämään itselleen uudet asetukset.



## IP-osoittet ja verkkopeitteet

Esimerkkejä verkkopeitteistä
| IP-osoite | Perinteinen maski | CIDR- maski | Verkko-osa (net) | Koneosa (host) | Max konemäärä / verkko |
|---|---|---|---|---|---|
192.168.169.128 | 255.255.255.0 | 24 | 192.168.196 | 128 | 254
172.16.184.250 | 255.255.0.0 | 16 | 172.16. | 184.250 | 65534
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 miljoonaa



### Luokalliset ja luokattomat osoitteet

Alunperin verkkopeitettä ei tarvittu, vaan IP-osoitteen ensimmäisestä oktetista voitiin päätellä verkko- ja koneosien välinen raja. Kyseessä ovat ns. luokalliset osoitteet.

* A-luokka 1 - 127 16 miljoonaa konetta / verkko, järjetön määrä yhteen verkkoon
* B-luokka 128 - 191, 65 tuhatta konetta / verkko, edelleen liian suuri määrä koneita yhteen verkkoon
* C-luokka 192 - 223, 254 konetta / verkko, useimmille suuriyritykselle liian pieni
* D-luokka 224 - 239, ryhmälähetysosoitteet (multicast group)
* E-luokka 240 - 255, kokeilut ja kehitysprojektit (experimental)


> 😺  Ja ymmärsivät aikoinaan varata oman koneen sisäiseen liikenteeseen viimeisen A-luokan. Windows-koneiden reititystaulussa ohjataan kaikki 127-alkuisiin osoitteisiin liikenteen yhteen loopback-osoitteeseen 127.0.0.1 eli vedettiin 16 miljoonaa osoitetaa kankkulankaivoon.

Jos verkko- ja kone osan raja on muodostettu muuten kuin 8 bitin välein, kyseessä on luokaton osoite. Esimerkiksi voimme yhdistää kaksi peräkkäistä C-luokan osoitesarjaa yhdeksi n. 500 koneen verkoksi muuttamalla maskia:

Alkuperäiset C-luokat 192.168.2.0/24 ja 192.168.3.0/24 voidaan yhdistää verkoksi 192.168.2.0/23. Desimaalimaskiksi tulisi tässä tapauksessa 255.255.254.0. Verkoon osoite olisi nyt 192.168.2.0 ja levitysosoite 192.168.3.255. Joissakin ohjelmistoissa ei kuitenkaan voida käyttää osoitteita 192.168.2.255 tai 192.168.3.0, vaikka ne ovat standartin mukaisesti toimivia osoitteita.

Toinen tyypillinen tilanne on minimikokoisen verkon luominen kodin ja operaattoriverkon välille. Siinä on 4 osoitetta: verkon osoite, verkon levitysosoite sekä osoite ADSL-reitittimelle ja sen vastinparille operaattorin päätekeskuksessa. CIDR-maski on `/30` ja desimaalimaski `255.255.255.252`. Todellisuudessa sekä osoite että maski ovat 32-bittisiä binäärilukuja. Maskissa oleva 1-bitti kertoo, että vastaava bitti osoitteesta kuuluu osoitteen verkko-osaan, 0-bitti taas kertoo sen kuuluvan koneosaan.

Esim. `/30` tai `255.255.255.252` maski on todellisuudessa  `11111111111111111111111111111100`. Maskissa ei voi koskaan olla nollia ykkösten välissä, eikä viimeinen bitti voi olla 1 (eli pariton, 0 on parillinen).



### Yksityiset ja julkiset osoitteet
Yksityisiä (private, intranet) osoitteita ei omista kukaan vaan kaikki halukkaat voivat käyttää niitä omien sisäisten verkkojensa laitteissa. Tästä syystä niillä ei voi suoraan käydä internet-liikennettä, vaan ne on vaihdettava NAT-palvelussa julkisiksi IP-osoitteiksi (public, internet). Julkiset IP-osoitteet on ostettava ja rekisteröitävä niitä käyttävälle organisaatiolle. Myös yksityishenkilö voi ostaa itselleen osoitteen. Käytännössä yksityishenkilö käyttää oman operaattorinsa julkista IP-osoitetta. Se voi olla muuttumaton (kiinteä, static) tai muuttuva (dynaaminen), jolloin se saadaan operaattorin DHCP-palvelimelta.

Yksityiset osoitteet
* A-luokka 10.0.0.0/8 (1 kpl à 16 miljoonaa konetta)
* B-luokat 172.16.0.0/16 - 172.31.0.0/16 (16 kpl à 65 000 miljoonaa konetta)
* C-luokat 192.168.0.0/24 - 192.168.255.0/24 (256 kpl à 250 konetta)



### DNS-palvelin
Domain Name Services on koko internetin kattava hajautettu tietokanta, josta löytyvät verkkojen ja koneiden nimet ja niitä vastaavat IP-osoitteet. Jokaisella internettiin näkyvällä verkolla pitää olla DNS-palvelin, joka tuntee tämän verkon koneiden nimet ja IP-osoitteet. DNS-palvelimen ei tarvitse olla fyysisesti samassa verkossa, vaan sen voi ostaa palveluna omalta operaattorilta. Yleensä organisaatiot asentavat DNS-palvelimen myös sisäisiin verkkoihinsa, joiden ei haluta näkyvän internettiin. Tähän tarkoitukseen luodaan verkkotyyppi, joka ei sisälly internetin hierarkiaan, esim. `.intra` tai `.local`.



#### Domain-nimet
Internetissä käytetään ns.hierarkisia nimiä, jotka nimeävät yleensä koneen, omistavan organisaation ja verkon tyypin.
Esim. `www.raseko-fi` DNS nimessä wwww on koneen nimi, raseko on organisaation nimi ja verkon tyyppi on kansallinen (suomalainen) verkko. Nimi voidaan muodostaa myös pidemmäksi esim. `www.europe.bigcompany.com`, jossa organisaatioyksikkö (OU) europe tai lyhyeemmäksi esim. `www.fi`, jossa on vain organisaatio (www) ja verkon tyyppi.  Koneet rekisteröidään omaan DNS-palvelimeen osoitetietueina (A-record IPv4:ssä, AAAA-record IPv6:ssa). A-tietue näyttää seuraavalta `postgres1 IN A 192.168.196.10` tietue sijaitsee tietokannassa vyöhykkeessä (zone) `tivi20oa`. Tällä rakenteella voidaan selvittää koneen `postgres.tivi20oa.intra` IP-osoite.



### NAT-palvelin
NAT-palvelin muuttaa lähiverkon sisällä käytettävät yksityiset IP-osoitteet julkisiksi IP-osoitteiksi silloin. kun lähiverkosta liikennöidään internettiin. Monissa organisaatioissa palvelua käytetään myös omien sisäisten lähiverkkojen välillä liikennöitäessä. 
Palvelua käytetään IPv4 osoitteiden kanssa, koska niitä ei riitä enää kaikille maailman internettiin liitetyille koneille. IPv6, jossa osoitteessa on 128 bittiä, ei käytä NAT-palvelua.

![kotiverkko](https://github.com/KaroliinaaB/VMWare-verkot/assets/122267859/cd5b8bea-6ae6-4c08-b068-be17e2c96a33)
