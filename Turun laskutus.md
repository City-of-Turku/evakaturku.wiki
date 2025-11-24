
# Turun laskutus – Tekninen käyttöohje

## 1. Johdanto
**Tarkoitus:**  
Tässä käyttöohjeessa kuvataan Turun laskutuksen integraatiota. Tarkoituksena on auttaa sovelluksen kehittäjiä ymmärtämään integraatiota.

Laskutus on eVakan kuntakohtainen mukautus, joka on rakennettu Turun kaupungin tarpeisiin. Laskutusjärjestelmä on SAP.

## 2. Kohderyhmät ja lähdekoodi

**Kohderyhmät:**
- Kehittäjät
- Ylläpitäjät
- Tuotantotuki

**Lähdekoodi:**

Määrittelyt laskutukselle löytyvät [Java-tiedostosta](https://github.com/City-of-Turku/evakaturku/blob/f11a2df868def1af12f8efe1a8b080032beebd66/service/src/main/java/fi/turku/evakaturku/invoice/service/ORDERS05.java) 

Määrittelyn perusteella tehty Turun laskutuksen lähdekoodi löytyy täältä: [Invoice](https://github.com/City-of-Turku/evakaturku/tree/main/service/src/main/kotlin/fi/turku/evakaturku/invoice) 


---

## 3. Tietovirta ja asetukset

![img_1.png](data/img_1.png)

Data laskuille tulee eVakan Laskut-välilehden kautta, jota kautta generoidaan laskut.

![img_2.png](data/img_2.png)

Käyttäjä valitsee laskut ja siirtää ne SAP-järjestelmään määritelly muodon mukaisesti. Tiedot siirtyvät SFTP-siirron kautta. SFTP palvelusta tiedot siirtyvät eteenpäin laskutusjärjestelmään.

### Feature-flagit
Laskutus on aina käytössä sovelluksessa, jolloin tätä ominaisuutta varten ei tarvita feature flageja asettaa.

### Ympäristömuuttujat jne.
- Laskutuksen salaisuudet löytyvät parameter storesta. 
- SFTP osoite löytyy infrasta.


