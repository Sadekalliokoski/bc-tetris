# Tetris-peli

Klassinen Tetris-peli, rakennettu HTML5 Canvasin ja JavaScriptin avulla. Mukana moderni käyttöliittymä ja istuntokohtainen ennätysten seuranta.  

## Pelin suorittaminen paikallisesti

Voit ajaa pelin selaimessasi näin:

1. Avaa tämä projektikansio Visual Studio Codessa  
2. Varmista, että sinulla on **Live Server** -laajennus asennettuna  
3. Napsauta `index.html`-tiedostoa tiedostoselaimessa oikealla ja valitse **Open with Live Server**  
4. Selain avautuu, ja voit pelata peliä heti  
5. Kaikki tekemäsi muutokset latautuvat automaattisesti uudelleen selaimessa, koska käytössä on Live Server  

## Ominaisuudet

- **Klassinen Tetris-pelattavuus**: Mukana kaikki 7 standardipalaa (I, O, T, S, Z, J, L)  
- **Istuntokohtainen ennätys**: Paras pistemäärä tallentuu nykyisen selainistunnon ajaksi  
- **Nouseva vaikeustaso**: Nopeus kasvaa tason noustessa  
- **Moderni käyttöliittymä**: Kaunis liukuvärjätty ulkoasu ja responsiivinen asettelu  
- **Seuraavan palan esikatselu**: Näet etukäteen, mikä pala tulee seuraavaksi  
- **Tauko-toiminto**: Voit pysäyttää ja jatkaa peliä milloin tahansa  
- **Responsiivinen**: Toimii sekä tietokoneella että mobiililaitteilla  

## Näin pelaat

1. **Aloita peli**: Paina "Start Game" -painiketta  
2. **Liikuta paloja**: Nuolinäppäimillä vasemmalle ja oikealle  
3. **Pyöritä**: Ylös-nuolella pyörität palaa  
4. **Pehmeä pudotus**: Alas-nuolella pala putoaa nopeammin  
5. **Kova pudotus**: Välilyönnillä pala putoaa heti pohjalle  
6. **Tauko**: P-näppäimellä tai taukopainikkeella pysäytät/jatkat pelin  

## Näppäinkomennot

| Näppäin | Toiminto                   |
| ------- | -------------------------- |
| ← →     | Liikuta palaa vasen/oikea |
| ↓       | Pehmeä pudotus (nopeampi) |
| ↑       | Pyöritä palaa             |
| SPACE   | Kova pudotus (välitön)    |
| P       | Tauko/Jatka               |

## Pistelasku

- **Yksi rivi**: 100 × taso  
- **Kaksi riviä**: 300 × taso  
- **Kolme riviä**: 500 × taso  
- **Tetris (4 riviä)**: 800 × taso  
- **Kova pudotus**: 2 pistettä per pudotettu solu  

## Tasojärjestelmä

- Taso nousee joka 10. poistettu rivi  
- Pelin nopeus kasvaa tason myötä  
- Korkeammilla tasoilla myös pisteet kasvavat  

## Asennus

1. Lataa kaikki tiedostot yhteen kansioon  
2. Avaa `index.html` selaimessa  
3. Pelaa!  

## Tiedostot

- `index.html` – Pelin HTML-rakenne  
- `style.css` – Ulkoasu ja responsiivinen muotoilu  
- `tetris.js` – Pelilogiikka ja mekaniikat  
- `README.md` – Tämä tiedosto  

## Selainyhteensopivuus

Toimii kaikissa nykyaikaisissa selaimissa, jotka tukevat:  

- HTML5 Canvasia  
- ES6-luokkia  
- Session Storagea  

## Session Storage

Peli käyttää selaimen **session storagea** ennätyksen tallennukseen. Tämä tarkoittaa:  

- Paras pistemäärä tallentuu nykyisen selainistunnon ajaksi  
- Ennätystiedot nollautuvat, kun suljet selaimen  
- Kirjautumista ei tarvita – pelaa ja nauti!  

Nauti Tetriksestä!  
