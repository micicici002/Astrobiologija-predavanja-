# Predavanja 09: Rani život i evolucija biosfere

Kako život menja atmosferu planete i kada aktivna biosfera ostaje nevidljiva našim instrumentima?

## Šta se tražilo

**Notebook 01**
- postaviti hipoteze pre računanja;
- naći kada kiseonik prelazi zadati prag i ispitati uticaj parametara;
- simulirati niz retkih evolucionih koraka i objasniti selekciju posmatrača.

**Notebook 02**
- preuzeti atmosferske profile i izračunati kolonu ozona u DU;
- proveriti jedinice i tačnost integracije;
- ispitati kako ozon zavisi od količine kiseonika i sačuvati rezultat.

**Notebook 03**
- napraviti matched filter i proveriti stopu lažno pozitivnih nalaza;
- napraviti mapu verovatnoće detekcije za tri nivoa kiseonika;
- objasniti zašto odsustvo signala ne isključuje život;
- dodatno: pravi PSG spektar, korelisani šum i nepoznati kontinuum.

**Zajedno:** matrica čitanja obaveznih radova i završna sinteza od 150–200 reči, obe u notebooku 03.

## Fajlovi

| Fajl | Opis |
|---|---|
| `01_Origin_and_Biosphere_Evolution.ipynb` | biosfera i nakupljanje kiseonika |
| `02_Atmospheric_Photochemistry.ipynb` | ozon i fotohemija atmosfere |
| `03_Exoplanet_Biosignatures_za_predaju_konacno.ipynb` | detekcija kiseonika, matrica čitanja i završna sinteza |
| `ozone_summary.csv` | kolona ozona za 7 nivoa O₂; rezultat notebooka 02, ulaz za 03 |
| `psg_trn.txt` | NASA PSG: transmitansa Zemljine atmosfere |
| `psg_rad.txt` | NASA PSG: radijansa sa atmosferom |
| `psg_rad_prazno.txt` | NASA PSG: radijansa bez atmosferskih doprinosa |

## Notebookovi i rezultati

**01. Biosfera.** Model biomase, kiseonika i redukovanog rezervoara, i model „teških koraka“ u evoluciji. Kiseonik može naglo da poraste i bez skoka biomase, kada se potroši rezervoar koji ga vezuje. Za 43% ispitanih parametara prag se ne dostiže do kraja simulacije.

**02. Fotohemija.** Kolona ozona iz profila modela Photochem (Kumar i Cooke, 2026). Kada se O₂ poveća 1000 puta, ozon poraste samo oko 5 puta, sa 64 na 342 DU. Ozon zato slabo razlikuje visoke nivoe kiseonika.

**03. Detekcija.** Matched filter za ilustrativnu O₂ A-traku i poređenje sa NASA PSG spektrom. Pri 0,1% današnjeg nivoa O₂ detekcija je praktično nemoguća, iako biosfera postoji. Odsustvo signala zato nije dokaz odsustva života.

## Pokretanje

Potrebni su `numpy`, `scipy`, `pandas`, `matplotlib` i `requests`. Notebookove pokretati redom 01, 02, 03.

- Notebook 02 preuzima profile sa interneta i ponovo pravi `ozone_summary.csv`.
- Notebook 03 radi i bez dodatnih fajlova, ali tada preskače deo sa pravim PSG spektrom.
- Grafikoni se pri pokretanju čuvaju kao `.png` fajlovi.

## Izvori podataka

- [Kumar i Cooke: 1D simulacije atmosfere](https://github.com/Paleo-Exo-Atmospheres/1D-atmospheric-simulations-of-the-Early-Earth-and-Exoplanets)
- [NASA Planetary Spectrum Generator](https://psg.gsfc.nasa.gov/), preuzeto 3. 12. 2026.
