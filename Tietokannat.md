# Hallintatietokanta

# Roolit
## Excel-käyttäjä

```
-- Role: exceluser
-- DROP ROLE exceluser;

CREATE ROLE exceluser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  ENCRYPTED PASSWORD 'Q2werty';

COMMENT ON ROLE exceluser IS 'Käyttäjätunnus Excel-yhteyksiä varten.';
```
## QGIS-käyttäjä

```
-- Role: gisuser
-- DROP ROLE gisuser;

CREATE ROLE gisuser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  CREATEDB
  NOCREATEROLE
  REPLICATION
  ENCRYPTED PASSWORD 'Q2werty';

COMMENT ON ROLE gisuser IS 'Paikkatieto-ohjelmille tarkoitettu käyttäjätunnus.';
```
# GIS-paikkatietokanta

```
-- Database: paikkatiedot

-- DROP DATABASE paikkatiedot;

CREATE DATABASE paikkatiedot
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'fi_FI.UTF-8'
    LC_CTYPE = 'fi_FI.UTF-8'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

COMMENT ON DATABASE paikkatiedot
    IS 'QGIS-ohjelman tietokanta.';

GRANT ALL ON DATABASE paikkatiedot TO postgres;

GRANT TEMPORARY ON DATABASE paikkatiedot TO gisuser;

GRANT TEMPORARY, CONNECT ON DATABASE paikkatiedot TO PUBLIC;
```

## Paikkatietolaajennus

```
-- Extension: postgis

-- DROP EXTENSION postgis;

CREATE EXTENSION postgis
    SCHEMA public
    VERSION "2.5.4";
```

# Työajanseuranta
