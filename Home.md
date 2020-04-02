# Peruskäyttöjärjestelmän asennus
Käyttöjäörjestelmänä on Debian 10.3. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgresql |
| Network | firma.intra |
| Super user | root |
| Super user password | Q2werty |
| User full name | Miikka Hiivola |
| User name | miikka |
| User password | Q2werty |
| Desktop enviroment | KDE Plasma |
| Desktop enviroment | GNOME |
| Desktop enviroment | MATE |

## VMWare Tools
VMWare Tools: asennus ei onnistu 10.3 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
su -l
apt-get update
apt-get install open-vm-tools
```

## Sudoers-ryhmän päivitys
Oma käyttäjätunnus lisättiin super-user käyttäjiin.

```
su -l
usermod -aG sudo miikka
```

# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL versio 11 jakelun virallisesta repositoriosta.

Asentaaksesi pgAdmin 4, sinun on otettava käyttöön PostgreSQL Global Development Group (PGDG) APT -repositorio.
```
su -l
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```
Luo sitten arkistotiedosto nimeltä /etc/apt/sources.list.d/pgdg.list ja lisää seuraava rivi tiedostoon.
```
su -l
nano /etc/apt/sources.list.d/pgdg.list
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
Päivitä nyt APT-pakettivälimuisti (mikä on pakollinen vaihe) ja asenna pgAdmin 4 -paketti seuraavasti. Pgadmin4-apache2-paketti on WSGI-sovellus.
```
su -l
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```

## Asennushakemistot ja asetushakemistot

Tietokantapalvelimen asennushakemisto on `/usr/share/postgresql/11/`

Asetusten hakemisto on `/etc/postgresql/11/main/`

Yhteydet paikalliseen lähiverkkoon on sallittu lisääällä `pg_hba.conf`-tiedostoon seuraavat rivit:
```
# Allow local area network connections to all databases
host	all	all	192.168.222.0/24	md5
```
Palvelimen varsinainen verkkokortti otetaan käyttöön `postgresql.conf´-tiedostossa. Jakelun versiossa ainoastaan loopback-osoite on käytössä. Tiedostoon lisätään rivi, jolla palvelin saadaan kuuntelemaan kaikkia verkkokortteja.

```
listen_addresses = '*'
```

## Pääkäyttäjän määrittely

Lisätään käyttäjälle "postgres" pääkäyttö-salasana.
```
su -l
su - postgres 
psql -c "alter user postgres with password 'StrongDBPassword'" 
```
## Webmin-palvelun asennus

[Webmin löytyy täältä.](http://www.webmin.com/)

Lisää /etc/apt/-hakemiston `sources.list`-tiedostoon:

```
deb https://download.webmin.com/download/repository sarge contrib
```

Seuraavaksi haetaan sertifikaatti-avain:

```
cd /root
wget https://download.webmin.com/jcameron-key.asc
apt-key add jcameron-key.asc
```

Webmin asennetaan komennoilla:

```
apt-get install apt-transport-https
apt-get update
apt-get install webmin
```
Webmin:in asennuksessa ei ole muuta huomioitavaa kuin käytettävä TCP-portti joka on `10000`.
Liikenne tapahtuu HTTPS-protokollalla.

## PostGIS-paikkatietolaajennus
Paikkatietokyselyjen ja funktioiden käyttö edellyttää PostGIS-laajennuksen asentamisen.

```
su -l
apt-get update
apt-get install postgis postgresql-11-postgis-2.5
```

