# Predavanja 10: Komparativna planetarna astrobiologija

Da li su mesta najpogodnija za život ujedno i najbolja za otkrivanje njegovih tragova? Poređenje Marsa, Evrope i Encelada.

## Šta se tražilo

**Notebook 01: Mars**
- ispitati kada temperatura i pritisak istovremeno dozvoljavaju tečnu vodu, uz Monte Carlo analizu i proveru rezolucije;
- uporediti tečnost slanih rastvora sa uslovima za rast;
- izračunati dubinu na kojoj se organski tragovi očuvaju;
- analizirati stvarna REMS merenja za jedan sol;
- uporediti biotičko i abiotičko objašnjenje nalaza Cheyava Falls.

**Notebook 02: Evropa i Encelad**
- izvesti toplotni fluks kroz ledenu koru i proceniti njenu debljinu Bayesovom inverzijom;
- ispitati plimsko zagrevanje;
- izračunati energiju metanogeneze i gornju granicu hemijske snage;
- navesti po dva stvarna opservaciona ograničenja za oba tela.

**Notebook 03: poređenje i dizajn misije**
- izračunati verovatnoće biotičkog porekla, abiotičkog porekla i kontaminacije;
- ispitati zavisnost signala i uticaj početnih pretpostavki;
- izabrati najbolje testove uz ograničen budžet i proveriti stabilnost rangiranja;
- napraviti matricu opažanja i predložiti kalibracioni eksperiment i misiju.

## Fajlovi

| Fajl | Opis |
|---|---|
| `01_Mars_Habitability_resen_v2.ipynb` | Mars: tečna voda i očuvanje organskih tragova |
| `02_Icy_Worlds_Oceans_resen_v2.ipynb` | Evropa i Encelad: ledena kora i hemijska energija |
| `03_Comparative_Biosignature_Inference_resen_v2.ipynb` | poređenje hipoteza i izbor sledećeg merenja |
| `RME_410762632RMD01500000000_______P9.TAB` | merenja instrumenta REMS (Curiosity, sol 150) |
| `RME_410762632RMD01500000000_______P9.xml` | opis kolona i jedinica za `.TAB` fajl |

## Notebookovi i rezultati

**01. Mars.** U sintetičkom danu tečna voda nije isključena smrzavanjem ni ključanjem samo oko 1,3 h po solu. Merenja rovera Curiosity za sol 150 daju oko 1,4 h, i to samo za temperaturu površine tla. Vazduh tog sola nijednom ne prelazi 0 °C, a voda bi u suvoj atmosferi brzo isparila.

**02. Ledeni svetovi.** Jedan podatak o toplotnom fluksu ne određuje debljinu ledene kore: isti fluks dozvoljava od oko 13 do 24 km, zavisno od temperature površine. Na energiju metanogeneze najviše utiče aktivnost vodonika.

**03. Biosignature i dizajn misije.** Dva pozitivna signala povećavaju verovatnoću biološkog porekla sa 1% na samo oko 4%. Uz budžet 4, najbolji par testova je hiralnost i kontrola kontaminacije. Sve verovatnoće u ovom notebooku su sintetičke.

## Pokretanje

Potrebni su `numpy`, `scipy`, `pandas` i `matplotlib`. Notebookovi mogu da se pokreću nezavisno. Za notebook 01 oba REMS fajla moraju biti u istom folderu ili u podfolderu `data/`, i ne treba im menjati nazive.

## Izvor podataka

[PDS Atmospheres Node: MSL REMS](https://atmos.nmsu.edu/data_and_services/atmospheres_data/MARS/curiosity/rems.html), proizvod MODRDR, sol 150 (6. i 7. januar 2013), preuzeto 10. 12. 2026.
