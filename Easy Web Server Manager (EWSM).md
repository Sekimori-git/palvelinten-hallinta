# Easy Web Server Manager (EWSM)

**Verkkopalvelimen helppo käyttöönotto ja ylläpito Ansiblella.**

Tämän projektin tarkoitus oli helpottaa verkkosivujen käyttöönottoa ja ylläpitoa.

Tämän playbookin avulla voit luoda tyhjälle VPS-palvelimelle Caddyn ja sivut, jotka näyttävät tekemäsi verkkosivun.

## Tekijät ja lisenssi

- Olli Keinänen
- Tapio Mikkola

Lisenssi: [GNU GPLv3](https://www.gnu.org/licenses/gpl-3.0.html)

## Tiedostot ja hakemistorakenne

<img width="255" height="420" alt="Hakemistorakenne" src="https://github.com/user-attachments/assets/b3c94daf-2848-43b3-bd0b-0cdd80c71878" />

## Latauslinkki

[Lataa Easy Web Server Manager (ZIP)](./ewsm.zip?raw=true)

ZIP sisältää tarvittavat kansiot ja tiedostot playbookkien suorittamista varten.

## Ohjeet käyttöönottoa varten ja järjestelmävaatimukset

Vaatimukset järjestelmältä: Linux-hallintakone, jolle asennettuna Ansible ja Debian 13. VPS tulee olla myös Debian 13 asennettuna.

Tee sitten seuraavat toimenpiteet:

1. Mene Ansiblen kansioon ja pura `ewsm.zip` sinne. Sen jälkeen siirry ewsm kansioon `cd ewsm`.
2. Vaihda `hosts.ini`-tiedoston molemmat `192.0.2.10`-osoitteet käyttämäsi VPS:n julkiseen IP-osoitteeseen.
3. Jos sinulla on oma domainnimi, vaihda `roles/infra/files/Caddyfile`-tiedoston `:80` tilalle oma domainisi osoite. Mikäli sinulla ei ole omaa domainia, jätä `:80` ennalleen (HTTP).
4. Korvaa `roles/update/files/index.html` omalla HTML-sivullasi.
5. Luo tarvittaessa SSH-avain `ssh-keygen`. Muodosta ensimmäinen SSH-yhteys rootina manuaalisesti ja varmista palvelimen tunniste ennen hyväksymistä. Kun olet saanut tarkistettua, että yhteys toimii voit poistua palvelimelta `exit`.
6. Aja playbookit seuraavassa järjestyksessä:


Aloita tällä `ansible-playbook users.yml`.
Mikäli ensimmäinen playbook toimi ilman ongelmia voit ajaa seuraavaksi `ansible-playbook infra.yml`.
Jos toinenkin playbook toimi aja lopuksi vielä `ansible-playbook update.yml`. 

Tässä vielä lyhyesti mitä playbookit tekevät:
USERS luo käyttäjän ja salasanattoman sudo-oikeuden. 
INFRA asentaa Caddyn ja UFW:n sekä määrittää asetukset. 
UPDATE päivittää paketit ja HTML-tiedoston. 

Mikäli et tee mitään muutoksia käyttämiisi IP-osoitteisiin tai lisää uusia käyttäjiä, riittää jatkossa pelkän UPDATE-playbookin ajo kun olet tehnyt muutoksia HTML-sivullesi.

Nyt sinun pitäisi voida avata selaimessa käyttämäsi VPS:n IP-osoite tai oma domainisi. Sivuilla pitäisi näkyä tiedot, jotka lisäsit HTML-tiedostoon.

## Huomioitavaa ja pieniä virheitä

- Huom! Tämä playbook on tarkoitettu ajettavaksi puhtaalle palvelimelle jolla on vain Debian 13 asennettuna.
- Usean palvelimen ympäristössä tavoittamaton palvelin voi keskeyttää UPDATE-ajon. Oletuskokoonpano on yhdelle VPS:lle, tämä todennäköisesti toimii kyllä usealle niin kauan kuin kaikki palvelimet ovat käynnissä silloin kun
  playbookin suorittaa. Mikäli jokin koneista on poissa päältä niin playbookin ajo katkeaa, kun tulee kyseisen palvelimen vuoro. Playbook jättää siis muut palvelimet jotka olisivat olleet vuorossa päivittämättä.
- Lisenssi: [GNU GPLv3](LICENSE).

