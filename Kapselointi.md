# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet ** Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. PInossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule). 

![TCPIPINO](https://github.com/user-attachments/assets/5dedc06e-d305-4b40-b234-70cd0b753933)

Edellisessä kuvassa näkyy TCP/IP protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokolla, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimi kaksi protokollaa **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimien välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin(protocol data unit) eli ns. paketteihin (packet).


TCP on tarkoitettu suurempien ja luotettavuuttqa vaativien datasiirto-operaatioiden suorittamiseen UDP taas suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko osan perusteella. **ICMP (Internet Cotrol Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus ( Packet Internet Grapher) käyttää ICMP-protokollaa. **IGMP(INternet Group Management Protocol) mahdollistaa ryhmäosoitteiden ylläpidon(D-luokan osoitteet) **GRE Generic Routin Encapsulation) mahdollistaa erilaisten  VPN-ratkaisujen (Virtual Private Network) toiminnan. 

Liityntäkerrosten Ethernet-protokolla tarjoaa fyysiset  MAC-osoitteet lähiverkkokäyttöön ja sen avlla varmistetaan että vastaanotetut datapaketit ovat ehjiä. 
