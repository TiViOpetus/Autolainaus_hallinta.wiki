# Autolainaussovelluksen hallintakäyttöliittymä
Hallintakäyttöliittymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuva tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirjatiedot. Sovelluksen käyttölittymä koostuu sivuista ja valikkoriviltä päästään muuttamaan sovelluksen asetuksia ja lukemaan käyttöohjetta.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/uiOwerAll.png)

_Sovelluksen ikkunassa näkyy valikko-rivi (1), sivut eri toimenpiteille (2) ja yksityiskohtaiset tiedot (3)._

## Sovelluksen käyttöönotto
Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta:

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/openSettingsMenu.png)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa... (2)._ 

Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/settingsDialog.png)

_Tietokantapalvelimen oletusasetukset_

Kysy käytettävä salasana tietokantapalvelimen pääkäyttäjältä. Salasanan tallenetaan tietokoneelle salakirjoitettuna ja se syötetään, kun järestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## Käyttäjien lisääminen
Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kentiin ja paina `Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti. 

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/addNewLender.png)

_Tietokenttä (1), kentän tyhjennyspainike (2) ja tallennuspainike (3)._

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen: 

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/lenderError.png)


_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokannassa. Virheimoitus kuitataan painamalla `OK`-painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeell (2), jonka nimi on `Show Details...`. Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta `Hide Details` (2)._

## Autojen lisääminen
Autosta syötetään merkki- ja mallitiedot sekä henkilömäärä, mukaanlukien kuljettaja. Automaattivaihteistolla varustetuissa autoissa rastitetaan ko. vaihtoehto. Lisätietona merkitään auton vastuuhenkilön nimi. Sen ei tarvitse olla tietokannassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevassa taulukossa näkyvät aiemmin syötettyjen ajoneuvojen tiedot.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/addNewVehicle.png)

_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2), ajoneuvon kuva (3) ja tallennuspainike (4)_

### Auton kuva
Auton lisäämisen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`-kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/openPicture.png)

_Valitse auton kuva (1) ja paina avaa-painiketta (2). Ohjelma etsii kuvia oletuksena käyttänä Kuvat-kansiosta._


## Raportit
Raporttit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan talletuvat autojen lainaus- ja palautusajat sekä kenellä auto on ollut käytössä. Raporttisivu näyttää seuraavalta:

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/raportsPage.png)

_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista (`Ajopaivakirja`) tai autoittain lajitellusta ajopäiväkirjasta (`Autoittain`). Raporttjeja voi tarkastella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tietyyn henkilöön henkilötunnuksen perusteella (4), tiettyyn autoon rekisterinumeron (5) tai ajon tarkoituksen perusteella (6). Kaikkia rajoituksia voi myös käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä. Tiedot tulevat näkyviin Hae-painikeen painamisen jälkeen (7)._

## Käyttäjien ja autojen poistaminen
Käyttäjän tai auton voi poistaa ainoastaan silloin, kun tietokannassa ei ole lainaustapahtumia, joissa auto tai käyttäjä olisi osallisena. Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/removeLender.png)

_Käyttäjä poistetaan valitsemalla jokin solu käyttäjän riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (3). Valitun käyttäjän henkilötunnus näkyy sovelluksen tilarivillä (2)_

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/update.png)

_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (5). Auton lainaaminen voidaan lopettaa valitsemalla auto (1) ja painamalla Ei lainattavissa -painiketta (4). Auton kuva voidaan päivittää valitsemalla se taulukosta (1), lataamalla uusi kuva (2) ja painamalla Päivitä kuva -painiketta (3)._

## Ylläpito-välilehti
Välilehden toimintojen avulla voidaan lisätä ja poistaa ajoneuvotyyppejä tai ajon tarkoituksia. Ajononeuvotyyppiä ei voi poistaa, jos järjestelmässä on sen tyyppinen ajoneuvo, jolla on ajopäiväkirjamerkintöjä. Sama pätee ajon tarkoituksiin.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/maintenancePage.png)

_Ajoneuvotyypin voi tai ajon tarkoituksen voi lisätä kirjoittamalla tiedon sille varattuun kenttään (1) ja painamalla Lisää-painiketta (2). Painike tulee näkyviin, kun kentää muokataan. Poistaminen tapahtuu valitsemalla tieto listasta (3). Valinta aktivoi Poista-painikkeen (5). Samalla poistettava tieto näkyy sovelluksen tilarivillä (4)._


