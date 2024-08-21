# TCP/IP-verkot

Nykyisin lähes kaikki tietoverkot toimivat **TCP/IP**-protokollan varassa. Se on lyhenne sanoista **Transmission Control Protocol / Internet Protocol**.
Liikenne internetissä liikkuu IP-osoitteen perusteella. KÖyttäjät eivät kuitenkaan kirjoita osoitteita suoraan, vaan käyttävät koneiden nimiä. Yleensä nimi selviää hakukonetta kuten Googlea tai Bingiö käyttämällä. **DNS-palvelu ( Domain Name Service)** vaihtaa nimen sitä vastaavaksi IP-osoitteeksi.

## IP-osoitteet 

Nykyisin käytetään rinnan kahta erillaista IP-osoitetietojärjestelmää **IP6** ja **IP4**.
IPV6 on uudempi standardi, jossa osoitteen pituus on 128 bittiä, josta 48 bittiä on koneen verkkokortin osoitetta. Pääosa järjestelmistä  kuitenkin käyttää edelleen vanhaa 32 bittistä IPv4 standardia. Siinä IP-osoite on ns. looginen osoite , jonka käyttäjä tai koneen asentaja määrittelee koneelle. Sen lisäksi määritellään ns. **verkkopeite** eli  **maski**, joka kertoo mitkä bitit osoitteesta kuuluvat verkon osoitteeseen ja mitkä ovat koneen osoitetta verkon sisällä. Lisäksi tarvitaan vielä erillinen fyysinen osoite, jota kutsutaan **MAC-osoitteeksi** (Media Access Control) 

## Luokan A253 koneen asetukset
`ipconfig /all`-komennolla katsottuna koneen verkkoasetukset ovat seuraavat:


```shell
Windows IP Configuration

   Host Name . . . . . . . . . . . . : A253-04
   Primary Dns Suffix  . . . . . . . : starasoft.intra
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : starasoft.intra

Ethernet adapter vEthernet (Bridged):

   Connection-specific DNS Suffix  . : starasoft.intra
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 84-A9-3E-8C-24-92
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::abc7:12ae:9436:3f96%12(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.253.104(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, 21 August 2024 8.48.26
   Lease Expires . . . . . . . . . . : Thursday, 29 August 2024 8.48.24
   Default Gateway . . . . . . . . . : 192.168.253.1
   DHCP Server . . . . . . . . . . . : 10.66.0.2
   DHCPv6 IAID . . . . . . . . . . . : 411347262
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-2D-E0-AE-C5-84-A9-3E-8C-24-92
   DNS Servers . . . . . . . . . . . : 10.66.0.2
                                       10.66.0.3
   NetBIOS over Tcpip. . . . . . . . : Enabled

```