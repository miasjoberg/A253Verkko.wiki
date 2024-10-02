## AGLP-sääntö
Suuremmisssa organisaatioissa on paljon käyttäjiä, jolloin kannattaa miettiä, miten on järkevää jakaa käyttöoikeuksia. Käyttäjätilejä (user account) voidaan luoda sekä konekohtaisesti (local account) että organisaatiotasolla käyttäen hyväksi hakemistopalvelimia (directory server). Windows-maailmassa hakemistopalvelimen toimivat toimialueeen hallinstapalvelimet (Domain Controller) joissa on Active Directory-ohjelmisto. **AGLP** -sääntö (Account to Global groups to Local groups then permission) on suositus siitä, miten käyttäjätunnukset ja ryhmät kannattaa luoda:

1. Luodaan käytäjätunnus ja tehdään siihen liittyvät kirjautumisasetukset.
2. Liitetään käyttäjätunnus AD:n käyttäjäryhmiin. Kaikki tunnukset kuuluvat `Domain Users`-ryhmään.
3. Paikallisissa  työasemaan ja palvelimiin luodaan käyttäjäryhmiä, joiden jäseniksi lisätään AD:ssa luotuja ryhmiä.
4. Käyttöoikeudet annetaan paikallisille ryhmille.
 