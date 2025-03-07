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