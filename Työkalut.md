# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnan selvittämiseen ja vianhakuun on valmiit työkalut. Ne ovat
pääosin komentopohjaisia.

| Ohjelma | Käyttötarkoitus |
|---|---
PING ( Packet Internet Groper) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimille
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows) IFCONFIG (Linux) | Koneen IP-asetukset ja MAC-osoitteet
TRACERT | Reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen 

## PING
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää IMCP Echo Request -viestinä testipaketin vastaanootajalle. Vastaanottaja lähettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

`ping www.raseko.fi` selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan
IP-sooite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NSLOOKUP-komentoa.

`ping 10.66.0.2` selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen.

```
Hakasulut `[]` tarkoittavat valinnaista (optional) parametriä.

## NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila. `nslookup www.raseko.fi` selvittää oletusnimipalvleimelta , mitä IP-osotteita kohdejärjestelmä käyttää. `nsllookup` käynnistää interaktiivisen tilan, jossa voi kysyä usemamman koneen tietoja tai hakea muita kuin osoitetietueita DNS-palvelimelta. Interaktiivisesta tilasta poistutaan `exit`- komennolla.

Komennon ohjeen saa näkyville interaktiivisessa tilassa `help`. Ohjeen alku näyttää seuraavalta

```
```
`nslookup www.raseko.fi 8.8.8.8` komennolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta `8.8.8.8`.

```
![DNS-forward](https://github.com/user-attachments/assets/ff89bf24-5923-441e-b04f-44ffbe101c79)
```


Koneen asetuksissa on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-integroidut oman sisäverkon / DNS-palvelimet. Niiden tehtävä on oman organisaation koneita koskeviin kyselyihin.  Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaattorin DNS-plvelimille. Niiden välimuistista tieto löytyy suurella todennäköisyydellä. JOs tietoa ei saada kysytään osoitetta juuritason palvelimilta.  