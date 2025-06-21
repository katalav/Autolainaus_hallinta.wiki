# Tietokantapalvelin

Tietokanta asennetaan samaan koneeseen hallintaohjelman kanssa tai tarvittaessa erilliselle tietokantapalvelimelle. Sovellus on toteutettu **PostgreSQL 16** -version avulla. Palvelimen asennuspaketti saadaan osoitteesta:
 https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Jos palvelin asennetaan Linux-alustalle, tarvitaan jakelukohtainen asennus, Esim. **Debian 12**-ohje löytyy osoitteesta: 
https://docs.vultr.com/how-to-install-postgresql-on-debian-12

# Käyttäjätunnukset

Sovelluksenkäyttämistä varten palvelimelle luodaan käyttäjätunnus `autolainaus`. Sen asetukset ovat seuraavat: 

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
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:rVRhOtXm8vD5zzFE0JGkfw==$l86pcW9FrsE483D5cIaiSf5zAWD+Yd8K3WvSnzGbHOw=:WkxjgIDBrgUpjMA3OfCcLpM5yQwXdU0yAYsizBuNqwE=';

COMMENT ON ROLE autolainaus IS 'Autolainaus-sovelluksen käyttäjätunnus autolainaus-tietokantaan.';
```

> 🎗️ Esimerkissä näkyy salakirjoitettu salasana. Tunnukselle määritellään jokin salasana, joka annetaan myöhemmin hallintaohjelman asetukset valikosta itse sovellukselle, joka tallentaa sen `settings.json`-tiedostoon salattuna.
Salausavain on kovakoodattuna sovelluksessa.

## Tietokannan luominen

```sql
-- Database: autolainaus

-- DROP DATABASE IF EXISTS autolainaus;

CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

COMMENT ON DATABASE autolainaus
    IS 'Rasekon auto-osaston ajopäiväkirja sovellus';
```

## Taulujen luominen

Taulujen luominen pitää tehdä käsimallin mukaisessa järjestyksessä. Seuraavat skriptit noudattavat tätä järjestystä.


### Lainaaja-taulu

```sql
-- Table: public.lainaaja

-- DROP TABLE IF EXISTS public.lainaaja;

CREATE TABLE IF NOT EXISTS public.lainaaja
(
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    etunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    ajokorttiluokka character varying(6) COLLATE pg_catalog."default" NOT NULL,
    automaatti boolean NOT NULL,
    sahkoposti character varying(30) COLLATE pg_catalog."default",
    CONSTRAINT lainaaja_pkey PRIMARY KEY (hetu)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaaja
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaaja FROM autolainaus;

GRANT DELETE, INSERT, REFERENCES, SELECT, TRIGGER, UPDATE ON TABLE public.lainaaja TO autolainaus;

GRANT ALL ON TABLE public.lainaaja TO postgres;

COMMENT ON TABLE public.lainaaja
    IS 'Lainaajan (opiskelija tai ope) perustiedot';

COMMENT ON COLUMN public.lainaaja.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaaja.ajokorttiluokka
    IS 'Esim. AB tai ABCE';

COMMENT ON COLUMN public.lainaaja.sahkoposti
    IS 'Rasekon sähköpostiosoite';
```

### Ajoneuvotyyppi- taulu

```sql
-- Table: public.ajoneuvotyyppi

-- DROP TABLE IF EXISTS public.ajoneuvotyyppi;

CREATE TABLE IF NOT EXISTS public.ajoneuvotyyppi
(
    tyyppi character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT ajoneuvotyyppi_pkey PRIMARY KEY (tyyppi)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.ajoneuvotyyppi
    OWNER to postgres;

REVOKE ALL ON TABLE public.ajoneuvotyyppi FROM autolainaus;

GRANT DELETE, INSERT, REFERENCES, SELECT, TRIGGER, UPDATE ON TABLE public.ajoneuvotyyppi TO autolainaus;

GRANT ALL ON TABLE public.ajoneuvotyyppi TO postgres;
```
### Auto-taulu

```sql
-- Table: public.auto

-- DROP TABLE IF EXISTS public.auto;

CREATE TABLE IF NOT EXISTS public.auto
(
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    kaytettavissa boolean NOT NULL DEFAULT true,
    merkki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    malli character varying(20) COLLATE pg_catalog."default" NOT NULL,
    vuosimalli character(4) COLLATE pg_catalog."default" NOT NULL,
    henkilomaara integer,
    tyyppi character varying COLLATE pg_catalog."default",
    automaatti boolean NOT NULL,
    vastuuhenkilo character varying(30) COLLATE pg_catalog."default",
    kuva bytea,
    CONSTRAINT auto_pkey PRIMARY KEY (rekisterinumero),
    CONSTRAINT ajoneuvotyyppi_fk FOREIGN KEY (tyyppi)
        REFERENCES public.ajoneuvotyyppi (tyyppi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.auto
    OWNER to postgres;

REVOKE ALL ON TABLE public.auto FROM autolainaus;

GRANT DELETE, INSERT, REFERENCES, SELECT, TRIGGER, UPDATE ON TABLE public.auto TO autolainaus;

GRANT ALL ON TABLE public.auto TO postgres;
```
### Lainaus-taulu

```sql
-- Table: public.lainaus

-- DROP TABLE IF EXISTS public.lainaus;

CREATE TABLE IF NOT EXISTS public.lainaus
(
    lainausnumero integer NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'::regclass),
    tarkoitus character varying(30) COLLATE pg_catalog."default",
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    palautus timestamp without time zone,
    lainausaika timestamp without time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT lainaus_pkey PRIMARY KEY (lainausnumero),
    CONSTRAINT auto_lainaus_fk FOREIGN KEY (rekisterinumero)
        REFERENCES public.auto (rekisterinumero) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT lainaaja_lainaus_fk FOREIGN KEY (hetu)
        REFERENCES public.lainaaja (hetu) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaus
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaus FROM autolainaus;

GRANT REFERENCES, INSERT, SELECT, UPDATE, DELETE ON TABLE public.lainaus TO autolainaus;

GRANT ALL ON TABLE public.lainaus TO postgres;
```

### Tarkoitus- taulu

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

## Näkymät

Reportit ja osa käyttöliittymän liitoista perustuu näkymiin. Sovellus tarvitsee seuraavat näkymät:

### Ajossa-näkymä

```sql
-- View: public.ajossa

-- DROP VIEW public.ajossa;

CREATE OR REPLACE VIEW public.ajossa
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    auto.malli,
    auto.automaatti,
    auto.henkilomaara,
    (lainaaja.etunimi::text || ' '::text) || lainaaja.sukunimi::text AS kuljettaja
   FROM lainaaja
     JOIN lainaus ON lainaaja.hetu = lainaus.hetu
     JOIN auto ON lainaus.rekisterinumero::text = auto.rekisterinumero::text
  WHERE lainaus.palautus IS NULL;

ALTER TABLE public.ajossa
    OWNER TO postgres;

GRANT SELECT ON TABLE public.ajossa TO autolainaus;
GRANT ALL ON TABLE public.ajossa TO postgres;


```
### Vapaana 
```sql
-- View: public.vapaana

-- DROP VIEW public.vapaana;

CREATE OR REPLACE VIEW public.vapaana
 AS
 SELECT rekisterinumero,
    merkki,
    malli,
    automaatti,
    henkilomaara
   FROM auto
  WHERE NOT (rekisterinumero::text IN ( SELECT ajossa.rekisterinumero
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
    lainaus.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    date_trunc('minute'::text, lainaus.lainausaika) AS otto,
    date_trunc('minute'::text, lainaus.palautus) AS palautus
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
    lainaaja.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    lainaus.lainausaika AS otto,
    lainaus.palautus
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
# Toimenpiteet käyttöliittymän asennuksen jälkeen.

Kun sovellus on asennettu joko asennusohjelman avulla tai pakatusta tiedostosta, käyttäjälle on annettava oikeudet asetustiedostoon `ettings.json` ja auton kuvaan `currentCar.png`. Jos asennus tehdään `Program Files`-tiedostoon käyttöoikeusmuutos tarvitaan. Jos käyttäjän profiiliin kuuluvaan hakemistoon oikeuspäivitystä ei tarvita.


