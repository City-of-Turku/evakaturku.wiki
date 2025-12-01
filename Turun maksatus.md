
# Turun palvelusetelimaksatus – Tekninen käyttöohje

## 1. Johdanto
**Tarkoitus:**  
Tässä käyttöohjeessa kuvataan Turun palvelusetelimaksatuksen integraatiota. Tarkoituksena on auttaa sovelluksen kehittäjiä ymmärtämään integraatiota.

Palvelustelimaksatus on eVakan kuntakohtainen mukautus, joka on rakennettu Turun kaupungin tarpeisiin. Palvelusetelimaksatusjärjestelmä on SAP.

## 2. Kohderyhmät ja lähdekoodi

**Kohderyhmät:**
- Kehittäjät
- Ylläpitäjät
- Tuotantotuki

**Lähdekoodi:**

Määrittelyt palvelustelimaksatuksesta löytyvät kunnan [Teamsista](https://turku.sharepoint.com/:f:/r/sites/eVakaTurkuimplementaatio/Shared%20Documents/Talouden%20j%C3%A4rjestelm%C3%A4%20SAP/Palvelusetelin%20maksatus?csf=1&web=1&e=LBeM3l)

Määrittelyn perusteella tehty Turun palvelusetelimaksatuksen lähdekoodi löytyy täältä: [Payment](https://github.com/City-of-Turku/evakaturku/tree/main/service/src/main/kotlin/fi/turku/evakaturku/payment/service) 


---

## 3. Tietovirta ja asetukset

![img_1.png](data/Maksatus.png)

Data palvelusetelimaksatukselle tulee eVakan Maksatus-välilehden kautta, jota kautta generoidaan palvelusetelimaksatusaineistot.


![img.png](data/SiirraMaksatus.png)

Käyttäjä valitsee palvelusetelimaksatusaineiston ja siirtää ne SAP-järjestelmään määritelly muodon mukaisesti. Tiedot siirtyvät SFTP-siirron kautta. SFTP palvelusta tiedot siirtyvät eteenpäin maksatusjärjestelmään.

### Feature-flagit
Palvelusetelimaksatus aktivoidaan frontendin featureflagilla `voucherUnitPayments`, jotta yllä oleva käyttöliittymä on nähtävillä.

### Ympäristömuuttujat jne.
- Palvelustelimaksatuksen salaisuudet löytyvät parameter storesta. 
- SFTP osoite löytyy infrasta.


