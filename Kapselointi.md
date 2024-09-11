# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet ** Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. PInossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule). 

![TCPIPINO](https://github.com/user-attachments/assets/5dedc06e-d305-4b40-b234-70cd0b753933)

Edellisessä kuvassa näkyy TCP/IP protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokolla, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimi kaksi protokollaa **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimien välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin(protocol data unit) eli ns. paketteihin (packet). Kupljetuskerroksen tiesoita tärkein on porttinumero ( port number) , joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.


TCP on tarkoitettu suurempien ja luotettavuuttqa vaativien datasiirto-operaatioiden suorittamiseen UDP taas suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko osan perusteella. **ICMP (Internet Cotrol Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus ( Packet Internet Grapher) käyttää ICMP-protokollaa. **IGMP(INternet Group Management Protocol) mahdollistaa ryhmäosoitteiden ylläpidon(D-luokan osoitteet) **GRE Generic Routin Encapsulation) mahdollistaa erilaisten  VPN-ratkaisujen (Virtual Private Network) toiminnan. 

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns.
**soketin** (socket)**, joka yksilöi asiaakkaan ja palvelimen välisen yhteyden.
Liityntäkerrosten Ethernet-protokolla tarjoaa fyysiset  MAC-osoitteet lähiverkkokäyttöön ja sen avlla varmistetaan että vastaanotetut datapaketit ovat ehjiä. 

![Kapselointi2](https://github.com/user-attachments/assets/66e483b4-0d31-450e-ba27-e5de9f3c2162)

Kuvassa näkyy kapseleoinnin periaate. Ethenet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim, http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header** TCP porttinumeron, IP IP-osoitteen ja verkkokortti  MAC-osoitteesee. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osotteita, eikä ota kansaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen ta aktiivilaitteen reititys tutkii vain IP-osotteita jne.

## Porttinumerot ja socketit

Soketti (socket) tarkoittaa sanamukaisesti pistotulppaa. Töpseissä on kaksi nastaa. Samoin tiekoliikenneyhteys  muodostuu kahden tiedon IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim. Web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma , kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selsin muodostaa yhteyden web-palvelimeen sen IP-osooitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numero, johon halaa ladata sivun TCP.segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat` -a`
