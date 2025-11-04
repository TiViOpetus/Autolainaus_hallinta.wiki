# Tietokantapalvelin 
Tietokanta asennetaan samaan koneeseen hallintaohjelman kanssa tai tarvittaessa erilliselle tietokantapalvelimelle. Sovellus on toteutettu **PostgreSQL 16** -version avulla. Palvelimen asennuspaketti saadaan osoitteesta: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Jos palvelin asennetaan Linux-alustalle, tarvitaan jakelukohtainen asennus. Esim. **Debian 12**-ohje löytyy osoitteesta:
https://docs.vultr.com/how-to-install-postgresql-on-debian-12

Sovelluksessa tietokantapalvelimen asetukset määritellään seuraavasti:

![image](https://github.com/user-attachments/assets/dc57b709-86dd-42c5-a636-3cc04e2c2b41)

> :warning: Jos samassa koneessa on useita PostgreSQL-instansseja, tarkista porttinumero. Oletusporttinumero on käytössä ensimmäisenä asennetussa instanssissa. Seuraavassa instansissa numeroa kasvatetaan 1:llä. Jos hallintasovellus avaa asetusikkunan automaattisesti uudelleen, jokin asetuksista on väärin tai tietokannassa on objekteja, joihin ei ole annettu riittäviä käyttöoikeuksia.

## Käyttäjätunnukset
Sovelluksen käyttämistä varten palvelimelle luodaan käyttäjätunnus `autolainaus`. Sen asetukset ovat seuraavat:

```sql
-- Role: autolainaus
-- DROP ROLE IF EXISTS autolainaus;

CREATE ROLE autolainaus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:0JY39AHn8pwXaXnPhxVUbA==$qBn13pM483HGKj0BrnPkF30GFXxQ0zrMLqv5I5kNtLo=:TtsBWtolGCLajBPMxh528jXpBHGt73MyPnajf0dXFUY=';

COMMENT ON ROLE autolainaus IS 'Autolainaus-sovellusten käyttäjätunnus autolainaus-tietokantaan.';
```
> 🎗️ Esimerkissä näkyy salakirjoitettu salasana. Tunnukselle määritellään jokin salasana, joka annetaan myöhemmin hallintaohjelman asetukset valikosta itse sovellukselle, joka tallentaa sen `settings.json`-tiedostoon salattuna. Salausavain on kovakoodattuna sovelluksessa.

## Tietokannan luominen 

```sql
-- Database: autolainaus

-- DROP DATABASE IF EXISTS autolainaus;

CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'fi-FI'
    LC_CTYPE = 'fi-FI'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

COMMENT ON DATABASE autolainaus
    IS 'Rasekon auto-osaston ajopäiväkirjasovellus';
```

> :bulb: PGAdimin 4 saattaa ilmoittaa, että tietokantaa ei voi luda transaktion (tapahtuman sisällä). Poista koodista kommentit ja kommentin lisäys. Kommentin voi sen jälkeen lisätä suorittamalla komennon `COMMENT ON DATABASE autolainaus
    IS 'Rasekon auto-osaston ajopäiväkirjasovellus';` tietokannan luomisen jälkeen.

## Taulujen luominen
Taulujen luominen pitää tehdä käsitemallin mukaissa järjestyksessä. Seuraavat skriptit noudattavat tätä järjestystä.

Sovelluksen käsitemalli on seuraavassa kuvassa:

![image](https://github.com/user-attachments/assets/53c028b3-8d89-4072-82f3-4f9f33d64ca9)

Käsitemalli on luotu SQL Power Architect -sovelluksella ja tiedosto löytyy koodi-sivulta [arcitect-tiedostosta](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/dbScripts/autolainaus.architect)

### Lainaaja-taulu

```sql
-- Table: public.lainaaja

-- DROP TABLE IF EXISTS public.lainaaja;

CREATE TABLE IF NOT EXISTS public.lainaaja
(
    hetu character(11) PRIMARY KEY NOT NULL,
    etunimi character varying(50) NOT NULL,
    sukunimi character varying(50) NOT NULL,
    ajokorttiluokka character varying(6) NOT NULL,
    automaatti boolean NOT NULL,
    sahkoposti character varying(30)
    );


ALTER TABLE IF EXISTS public.lainaaja
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaaja FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.lainaaja TO autolainaus;


GRANT ALL ON TABLE public.lainaaja TO postgres;

COMMENT ON TABLE public.lainaaja
    IS 'Lainaajan (opiskelija tai ope) perustiedot';

COMMENT ON COLUMN public.lainaaja.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaaja.sahkoposti
    IS 'Rasekon sähköpostiosoite';

COMMENT ON COLUMN public.lainaaja.ajokorttiluokka
    IS 'Esim. AB tai ABCE';
```

### Ajoneuvotyyppi-taulu

```sql
-- Table: public.ajoneuvotyyppi

-- DROP TABLE IF EXISTS public.ajoneuvotyyppi;

CREATE TABLE IF NOT EXISTS public.ajoneuvotyyppi
(
    tyyppi character varying(30) PRIMARY KEY NOT NULL
);

ALTER TABLE IF EXISTS public.ajoneuvotyyppi
    OWNER to postgres;

REVOKE ALL ON TABLE public.ajoneuvotyyppi FROM autolainaus;

GRANT SELECT ON TABLE public.ajoneuvotyyppi TO autolainaus;

GRANT ALL ON TABLE public.ajoneuvotyyppi TO postgres;
```

### Auto-taulu

```sql
-- Table: public.auto

-- DROP TABLE IF EXISTS public.auto;

CREATE TABLE IF NOT EXISTS public.auto
(
    rekisterinumero character varying(7) PRIMARY KEY NOT NULL,
    kaytettavissa boolean NOT NULL DEFAULT true,
    merkki character varying(30) NOT NULL,
    malli character varying(20) NOT NULL,
    vuosimalli character(4) NOT NULL,
    henkilomaara integer,
    tyyppi character varying,
    automaatti boolean NOT NULL,
    vastuuhenkilo character varying(30),
    kuva bytea,
    CONSTRAINT ajoneuvotyyppi_fk FOREIGN KEY (tyyppi)
        REFERENCES public.ajoneuvotyyppi (tyyppi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);



ALTER TABLE IF EXISTS public.auto
    OWNER to postgres;

REVOKE ALL ON TABLE public.auto FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.auto TO autolainaus;

GRANT ALL ON TABLE public.auto TO postgres;

COMMENT ON TABLE public.auto
    IS 'Ajoneuvon perustiedot';
```
### Tarkoitus-taulu

```sql
-- Table: public.tarkoitus

-- DROP TABLE IF EXISTS public.tarkoitus;

CREATE TABLE IF NOT EXISTS public.tarkoitus
(
    tarkoitus character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT tarkoitus_pk PRIMARY KEY (tarkoitus)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.tarkoitus
    OWNER to postgres;

REVOKE ALL ON TABLE public.tarkoitus FROM autolainaus;

GRANT DELETE, INSERT, REFERENCES, SELECT, TRIGGER, UPDATE ON TABLE public.tarkoitus TO autolainaus;

GRANT ALL ON TABLE public.tarkoitus TO postgres;
```
### Lainaus-taulu

```sql
-- Table: public.lainaus

-- DROP TABLE IF EXISTS public.lainaus;

CREATE TABLE IF NOT EXISTS public.lainaus
(
    lainausnumero serial PRIMARY KEY NOT NULL,
    tarkoitus character varying(30),
    hetu character(11) NOT NULL,
    rekisterinumero character varying(7) NOT NULL,
    palautusaika timestamp without time zone,
    lainausaika timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT tarkoitus_lainaus_fk FOREIGN KEY (tarkoitus)
        REFERENCES public.tarkoitus (tarkoitus) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT auto_lainaus_fk FOREIGN KEY (rekisterinumero)
        REFERENCES public.auto (rekisterinumero) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT lainaaja_lainaus_fk FOREIGN KEY (hetu)
        REFERENCES public.lainaaja (hetu) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);

ALTER TABLE IF EXISTS public.lainaus
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaus FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.lainaus TO autolainaus;

GRANT ALL ON TABLE public.lainaus TO postgres;

COMMENT ON TABLE public.lainaus
    IS 'Lainaustapahtuman tiedot';

COMMENT ON COLUMN public.lainaus.lainausnumero
    IS 'Lainaustapahtumalle automaattisesti annettava juokseva numero';

COMMENT ON COLUMN public.lainaus.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaus.palautusaika
    IS 'Palautuksen päivä ja kellonaika';

-- Rights to use and update lainausnumero serial and the sequence
GRANT ALL ON SEQUENCE public.lainaus_lainausnumero_seq TO postgres;
GRANT ALL ON SEQUENCE public.lainaus_lainausnumero_seq TO autolainaus;

```

## Näkymät
Raportit ja osa käyttöliittymän listoista perustuu näkymiin. Sovellus tarvitsee seuraavat näkymät:

### Ajossa-näkymä

```sql 

CREATE OR REPLACE VIEW public.ajossa
 AS
   SELECT lainaus.rekisterinumero,
 	merkki,
	malli,
	auto.automaatti,
	henkilomaara,
        (lainaaja.etunimi::text || ' '::text) || lainaaja.sukunimi::text AS kuljettaja
   FROM lainaaja
     INNER JOIN lainaus ON lainaaja.hetu = lainaus.hetu
     INNER JOIN auto ON lainaus.rekisterinumero = auto.rekisterinumero
   WHERE lainaus.palautusaika IS NULL AND auto.kaytettavissa = TRUE;

ALTER TABLE public.ajossa
    OWNER TO postgres;

GRANT SELECT ON TABLE public.ajossa TO autolainaus;
GRANT ALL ON TABLE public.ajossa TO postgres;
```

### Vapaana-näkymä

```sql
-- View: public.vapaana

-- DROP VIEW public.vapaana;

CREATE VIEW public.vapaana
AS
   SELECT rekisterinumero,
    merkki,
    malli,
    automaatti,
    henkilomaara
   FROM auto
   WHERE auto.kaytettavissa = TRUE AND NOT (rekisterinumero::text IN ( SELECT ajossa.rekisterinumero
           FROM ajossa))
   ORDER BY rekisterinumero;

ALTER TABLE public.vapaana
    OWNER TO postgres;

GRANT SELECT ON TABLE public.vapaana TO autolainaus;
GRANT ALL ON TABLE public.vapaana TO postgres;
```

### Ajopäiväkirja

```sql
-- View: public.ajopaivakirja

-- DROP VIEW public.ajopaivakirja;

CREATE OR REPLACE VIEW public.ajopaivakirja
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    lainaus.tarkoitus,
    lainaus.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautusaika) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY lainaus.lainausaika DESC;

ALTER TABLE public.ajopaivakirja
    OWNER TO postgres;
COMMENT ON VIEW public.ajopaivakirja
    IS 'Ajopäiväkirja kaikista autoista ja ajoista';

GRANT SELECT ON TABLE public.ajopaivakirja TO autolainaus;
GRANT ALL ON TABLE public.ajopaivakirja TO postgres;
```
### Ajopäiväkirja autoittain

```sql
-- View: public.autoittain

-- DROP VIEW public.autoittain;

CREATE OR REPLACE VIEW public.autoittain
 AS
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    lainaus.tarkoitus,
    lainaaja.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautusaika) AS palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY auto.rekisterinumero, lainaus.lainausaika DESC;

ALTER TABLE public.autoittain
    OWNER TO postgres;
COMMENT ON VIEW public.autoittain
    IS 'Ajopäiväkirja autokohtaisesti käänteisessä aikajärjestyksessä eli uusimmat lainaukset ensin.';

GRANT SELECT ON TABLE public.autoittain TO autolainaus;
GRANT ALL ON TABLE public.autoittain TO postgres;
```
## Testiaineistot
Tietokantapalvelimen toiminta voidaan testata syöttämällä Rasekon autot:

* XUX-682 Volkswagen Transportter 2010 pakettiauto 8 hlö, ei lainattavissa
* FNK-129 Ford Transit Courier 2018 pakettiauto 2 hlö
* FPB-343 Mini Cooper henkilöauto 2020 4 hlö, automaatti, sähkö
* OXZ-915 Volkswagen Golf 2016 henkilöauto 5 hlö, automaatti, hybridi

# Toimenpiteet käyttöliittymän asennuksen jälkeen
Kun sovellus on asennettu joko asennusohjelman avulla tai pakatusta tiedostosta, käyttäjälle on annettava muokkausoikeudet asetustiedostoon `settings.json` ja auton kuvaan `currentCar.png`. Jos asennus tehdään `Program Files`-hakemistoon käyttöoikeusmuutos tarvitaan. Jos asennus tehdään käyttäjän profiiliin kuuluvaan hakemistoon oikeuspäivitystä ei tarvita. Windows-käyttöjärjestelmässä tiedosto-oikeuksiin päästää hiiren 2-painikkeella: `Properties - Security - Edit` tai suomenkielisessä käyttöjärjestelmässä `Ominaisuudet - Suojaus - Muokkaa`. Jos kone on liitetty toimialueeseen (domain) annetaan toimialueen käyttäjille `Domain Users`-ryhmän avulla. Jos kone ei ole toimialueessa, oikeudet annetaan koneen käyttäjät ryhmälle `KONENIMI\Users`, jossa `KONENIMI` korvataan koneelle annetulla nimellä.

![image](https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/userRights.png)

_Esimerkissä toimialueen käyttäjille on annettu `modify`-oikeudet `settings.json`-tiedostoon._

# Tietojen siirto ja talteenotto
Ajopäiväkirjat ovat näkymiä, joita ei voi suoraan viedä tiedostoihin. PostgreQSL:n `copy`-komento edellyttää, että tiedot ovat taulussa, ei näkymässä. Jotta ajopäiväkirjat saadaan tallennettua erilliseen tidostoon, näkymän tiedot tallennetaan `siirto`-tauluun, jonka rakenne on seuraava:

```sql
-- Table: public.siirto

-- DROP TABLE IF EXISTS public.siirto;

CREATE TABLE IF NOT EXISTS public.siirto
(
    rekisterinumero character varying(7),
    merkki character varying(30),
    malli character varying(30),
    tarkoitus character varying(30),
    hetu character varying(11),
    etunimi character varying(50),
    sukunimi character varying(50),
    otto timestamp without time zone,
    palautus timestamp without time zone
)

ALTER TABLE IF EXISTS public.siirto
    OWNER to postgres;
```
Näkymän tiedot saadaan kopioitua tähän tauluun seuraavan SQL-skriptin avulla:

```sql
INSERT INTO public.siirto (SELECT * FROM public.ajopaivakirja)
```
Taulun tiedot saadaan vietyä `csv`-tiedostoon PGAdmin ohjelman `Tools - Export`-toiminnon avulla. **DBeaver** ja monet muut ohjelmat osaavat tuottaa CSV-tiedostoja suoraan näkymistä, joten skriptiä ei ole pakko käyttää.