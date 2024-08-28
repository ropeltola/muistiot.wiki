``TCP/IP-verkot

Nykyisin lähes kaikki tietoverkot toimivat TCP/IP-protokollan varassa. Se on lyhenne sanoista Transmission Control Protocol / Internet Protocol. Liikenne internetissä liikkuu IP-osoitteen perusteella. Käyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukonetta, kuten Googlea tai Bingiä käyttämällä. DNS-palvelu (Domain Name Service vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.

IP-osoitteet

Nykysin käytetään rinnan kahta erilaista IP-osoitejärjestelmää IPv6 ja IPv4. IPv6 on uudempi standardi, jossa osoitteen pituus 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite, jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellään ns. verkkopeite eli maski, joka kertoo, mitkä bitit osoitteesta kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan MAC-osoitteeksi (Media Access Control).



IPv4-osoitteet

IPv4 osoitteessa on 32 bittiä. Osoite koostuu koneosasta (host) ja verkko-osasta (network). Teoriassa verkko-osassa voi olla 1-31 bittiä, mutta käytännössä raja yleensä vedetään 8 bitin välein, jolloin puhutaan luokallisista (class based) osoitteista. Reitittimissä ja operaattoreiden asiakasverkoissa käytetään yleensä luokattomia(Classless Inter Domain Routing, CIDR) osoitteita, joissa maski määritellään tarpeen mukaan.


Luokalliset IP-osoitteet

A | /8 | 255.0.0.0 | 0.0.0.0 - 127.255.255.255 | 16 milj.
B | /16 | 255.255.0.0 | 128.0.0.0 - 191.255.255.255 | 65 536
C | /24 | 255.255.255.0 | 192.0.0.0 - 223.255.255.255 | 256

Näiden lisäksi on myös D- ja E-luokka. Ne eivät kuitenkaan ota kantaa verkkobittien määrään. D-luokka on ryhmäosoitteita varten (multicast group). Osoitteen alkuosa (ensimmäinen oktetti) on väliltä 224 - 239. E-luokka (Experimental), johon loput osoitteet kuuluvat, on tarkoitettu tilapäiseen käyttöön, kun kehitetään uusia protokollia.

Luokattomat osoitteet

Luokallisia osoitteita käytettäessä konemäärät ovat joko liian suuria tai liian pieniä. Suuret osoitesarjat (A- ja B-luokat) voidaan jakaa pienempiin osiin, jolloin puhutaan aliverkottamisesta (subnetting) tai pieniä osoitesarjoja voi yhdistää suuremmaksi verkoksi yliverkottamalla (supernetting).

Esimerkiksi jaetaan A-luokka kahdeksi n. 8 miljoonan koneen verkoksi

Alkuperäinan A-luokka 10.0.0.0/8 16 miljoonaa konetta. Desimaalimaski on 255.0.0.0 (255 on binäärilukuna 11111111 eli 8 kpl. 1-bittejä)

Jaetaan verkko kahtia lisäämällä maskiin 1 bitti 10.0.0.0/9 ja uusi desimaalimaski on 255.128.0.0

1111111 00000000 00000000 00000000 on 8 bitin maski ja desimaaliesityksenä 255.0.0.0 1111111 10000000 00000000 00000000 on 9 bitin maski ja se desimaalimaskina 255.128.0.0

💡 Oktetti (octet) tarkoittaa 8 bitin ryhmää. Tietoliikenteessä ei käytetä termiä tavu, koska tavu voi olla myös lyhyempi tai pidempi. Oktetti, jossa kaikki bitit ovat 1-bittejä on desimaalilukuna 255. Jos kaikki bitit ovat 0:a desimaaliarvo on 0.

Painoarvo | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0
-- | -- | -- | -- | -- | -- | -- | -- | --
2:n potenssi | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20
Desimaaliluku | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
Bittikuvio | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1
Tulo | 128 | 0 | 0 | 16 | 0 | 0 | 0 | 1


Sallitut oktetit ovat

128
192
224
240
248
252
Lisäksi muissa kuin viimeissä oktetissa voi käyttää 254 ja 255 arvoja.

####Laitemäärän mitoitus


Konebittien määrä ratkaisee kuinka monta laitetta verkkoon mahtuu. Jos verkkobittejä on 8 (A-luokka) koneosoitteelle jää 24 bittiä. Osoitteita on silloin 224 kpl. Tässä tapauksessa n. 16 miljoonaa. Koneita verkossa voi kuitenkin olla vain 224 - 2 kpl, koska itse verkolle varataan osoite. Toinen osoite tarvitaan, kun halutaan lähettää sama viesti verkon kaikille koneille.






#### verkon osoite 
verkon osoiteessa kaikki koneosan bitit ovat 0-bittejä. esim luokan verkon verkko-osoite on 192.168.253.0/24 viimeinen oktetti on binäärilukuna 00000000 ja desimaalilukuna 0.


#### levitysosoite  

kaikille koneille osoitetut viestit lähetetään IP-osoitteeseen, jonka koneosan kaikki
bitit ovat 1-bittejä. luokan verkossa se on 192.168.253.255/24, jossa viimeinen oktetti on binäärimuodossa 11111111 ja desimaalimuodossa 255. tästä osoiteesta  käytetään yleisesti nimitystä **broadcast-osoite



IP-OSOITE | VERKON OSOITE | SUUNNATTU LEVITYSOSOITE|
|---|---|---|
10.66.0.62/16 | 10.66.0.0 | 10.66.255.255
172.18.64.1/16 | 172.18.0.0 | 172.18.255.255
192.168.253.100/24 | 192.168.253.0 | 192.168.253.255
83.38.132.1/30 | 83.38.132.0 | 83.38.132.3 

Taulukon  kolmessa ensimmäisessä esimerkissä verkko- ja koneosan raja menee oktetettain. viimeisissä on tehty maksimaalinen aliverkotus. koneosaan jää ainoastaan 2 bittiä. 

* `00` verkko-osoite, 0 desimaalilukuna 
* `01` koneosoite, 1 desimaalilukuna 
* `10` koneosoite  2 desimaalilukuna 
* `11` suunattu levitysosoite, 3 desimaalilukuna 



### yliverkotus 
yliverkoituksessa (supernetting) yhdistetään peräkkäisiä osoitesarjoja toisiinsa. yleensä tätä tehdään c-luokkien osoteilla. esim käytössä  on 192.168.- alkuisia luokkia.

192.168.0.0/24 ja 192.168.1.0/24 voidaan yhdistään toisiinsa pienentämällä maski 23 bittiin. tällöin syntyy uusi verkko 192.168.0.0/23, jonka verkko-osoite on 192.168.0.0 ja levitysosoite 192.168.1.255. tällöin saadaan aikaiseksi n. 500 koneen verkko. jos bittimäärää maskissa pienennetään 22:een saadaan yhdistettyä 4 peräkkäistä verkkoa yhdeksi 1000 koneen verkoksi. 192.168.0.0, 192.168.1.0 192.168.2.0 ja 192.168.3.0 osoitesarjat voidaan yhdistää keskenään, jolloin saadaan verkko 192.168.0.0/22, jonka verkko-osoite on 192.168.3.255.

>warning: yhdistäminen pitää aina aloittaa alusta eli esim. verkosta 192.168.0.0. esim verkkojen 192.168.1.0 ja 192.168.2.0 yhdistäminen ei ole mahdollista. suuremman osoite sarjan jakaminen pienempiin verkkoihin on paljon helpompaa. yliverkoituksessa kannattaa käyttää

### julkiset ja yksityiset osoitteet 
internetissä tapahtuvassa liikenteessä IP-osoite on ostettava ja rekisteröitävä organisaatiolle. julkisesti näkyvillä palvelemille ja organisaation internettiin yhdistävällä reittitittemellä pit
![kaavio](https://github.com/user-attachments/assets/9f3c7d2e-743c-4c4e-af01-80e6d2187e69)
![kaavio](https://github.com/user-attachments/assets/a11de742-6dce-447d-884f-c037b8de5e6d)
ää olla tälläinen **julkinen (public)** osoite. 
organisaatioiden sisäisissä verkoissa sen sijaan käytetään **yksityisiä (private)** osotteita, joita kukaan ei omista. nämä osoitetteet muutetaan internettiin suuntautuvassa liikenteessä julkisiksi osotteiksi **osoitteenkääntöpalvelu (nat, 
network address translation)**  avulla. yksityisiä osotteita kutsutaan myös **intranet** osotteiksi. käytettävissä olevat yksityisosotteet ilmenevät seuraavasta taulukosta:

| luokka | sarjat | 
| ---|---| 
A | 10.0.0.0/8
B | 172.16.0.0/16 - 172.31.0.0/16
C | 192.168.0.0/24 - 192.168.255.0/24





### looginen ja fyysinen osoite 
kun tietokone haluaa lähettää dataa toiselle tietokonelle, se selvittää ensin ovatko IP-osoitteet samassa verkossa,
1. verrataan omaa IP-osoitetta ja maskia toisen koneen IP-osoitteeseen ja omaan maskiin.
2. jos tuloksena on sama verkko-osa, ollaan samassa verkossa, jolloin lähettäminen onnistuu suoraan.
3. selvitetään **ARP-kyselyllä**, mikä on vastaanottavan koneen fyysinen osoite.
4. lähetetään viesti saatuun fyysiseen osoitteeseen


![kaavio 2](https://github.com/user-attachments/assets/459731d3-14e9-4f68-9e27-c01824f43b28)


## lähettäjä ja vastaanottaja eri verkoissa 

1. verrataan omaa IP-osoitetta `192.168.253.100` ja maskia `/24` toiseen koneen IP-osoitteeseen ja omaan maskiin.
2.jos tulos ei ole sama, vastaanottaja 




