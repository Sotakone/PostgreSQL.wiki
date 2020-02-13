# Peruskäyttöjärjestelmän asennus
Käyttöjäörjestelmänä on Debian 10.2. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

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

## VMWare Tools
VMWare Tools: asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL
