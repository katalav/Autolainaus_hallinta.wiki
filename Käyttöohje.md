# Autolainasovelluksen hallintakäyttöliittymä

Hallintakäyttöliittymässä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuvat tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväiväkirjatiedot.

# Sovelluksen käyttöönotto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta:

![Näyttökuva 2025-03-14 170621](https://github.com/user-attachments/assets/060ee399-c98f-4ba2-acb0-3f55a86ae313)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa...(2)._

Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![Näyttökuva 2025-03-14 171415](https://github.com/user-attachments/assets/03956116-63f1-468c-803e-31560fade347)

_Tietokantapalvelimen oletusasetukset_

Kysy käytettävä salasana tietopalvelimen pääkäyttäjältä. Salasana tallennetaan tietokoneelle salakirjoitettuna ja syötetään, kun järjestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## Käyttäjien lisääminen

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kentiin ja paina `Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti.


![Näyttökuva 2025-03-14 192758](https://github.com/user-attachments/assets/63e91420-6880-4e7c-a4ab-8d4d206689c4)


Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen:

![Näyttökuva 2025-03-14 181847](https://github.com/user-attachments/assets/6a37fc46-9a2b-4752-a4a7-00fadadeb91f)

_Virheilmoitus joka kertoo, että lainaajan tiedot on jo tietokannassa. Virheilmoitus kuitanaat painamalla_ `OK` _jonka nimi on_ `Show Details...`. _Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta_ `Hide Details`.




## Autojen lisääminen

Autosta syötetään merkki- ja mallitiedot sekä henkilömäärä. Automaattivaihteistolla varustetuissa autoissa rastitetaan automaatti vaihtoehto. Lisätietona merkitään auton vastuuhenkilön nimi. Sen ei tarvitse olla tietokannassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevassa taulukossa näkyvät aiemmin syötettyjen ajoneuvojen tiedot

![Näyttökuva 2025-03-14 165943](https://github.com/user-attachments/assets/f5fac578-9c67-4cf1-aa09-48aedc01e265)

_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2) ja tallennuspainike (3)_

## Auton kuvan lisääminen

Auton lisäämisen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`- kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![Näyttökuva 2025-03-14 195651](https://github.com/user-attachments/assets/79bdfe4c-9edb-46c3-ac53-983f5e382bdf)


## Raportit
Raportit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan tallentuvat autojen lainaus- ja palautusajat sekä kenella auto on ollut käytössä. Raporttisivu näyttää seuraavalta

![Näyttökuva 2025-03-14 170020](https://github.com/user-attachments/assets/41dfdae2-75a4-4380-950a-19c67f283b54)

_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista_ (`Ajopaivakirja`) _tai autoittain lajitellusta ajopäiväkirjasta _(`Autoittain`)_. Raportteja voi tarkastella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tietyyn henkilöön henkilötunnuksen perusteella (4), tai tiettyyn autoon rekisterinumeron perusteella (5). Sekä henkilö- että autorajoitusta voi käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä._



## Käyttäjien ja autojen poistaminen

Käyttäjän tai auton voi poistaa ainoastaan silloin, kun tietokannassa ei ole lainaustapahtumia, joissa auto tai käyttäjä olisi osallisena. Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![Näyttökuva 2025-03-14 201356](https://github.com/user-attachments/assets/f448ecd9-2df4-4af9-b1ff-fae5af0b843c)

_Käyttäjä poistetaan valitsemalla jokin tieto käyttäjän riviltä (1) ja painamalla sen jälkeen_ `Poista` _-painiketta (2)._

![Näyttökuva 2025-03-14 202013](https://github.com/user-attachments/assets/ce90d7ce-7cd8-414f-af5a-3c711ddaf39e)

_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen_ `Poista`_-painiketta (2)._

