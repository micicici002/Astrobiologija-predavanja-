# Predavanja 07: Šta definiše živi sistem

Razlika između definicije života, uslova nastanjivosti i dokaza da život postoji.

## Šta se tražilo

**Pisani rad** (`astrobiologija.docx`), na osnovu lekcije *Life and its Requirements*:
- uporediti četiri pristupa definisanju života i izabrati najkorisniji za eksperiment na drugoj planeti;
- objasniti šta su Viking eksperimenti tražili na Marsu i zašto jedan signal nije bio dovoljan;
- opisati uslove za život i obrazložiti dva ograničavajuća parametra;
- objasniti kako dva planetarna faktora utiču na nastanjivost;
- analizirati jednu ilustraciju iz lekcije.

**IT deo** (notebook):
- napisati funkciju koja procenjuje nastanjivost sintetičkog okruženja;
- testirati je na više scenarija, prikazati rezultate i ispitati uticaj strožeg praga aktivnosti vode;
- protumačiti šta rezultat znači, a šta ne dokazuje.

## Fajlovi

| Fajl | Opis |
|---|---|
| `astrobiologija.docx` | odgovori na četiri pitanja i analiza ilustracije |
| `Astrobiologija_IT_SamostalniRad_2026_11_20.ipynb` | IT deo: model nastanjivosti |

## Teme pisanog rada

1. Definicije života i njihovi problemi
2. Viking eksperimenti na Marsu
3. Granice poznatog života: temperatura i zračenje
4. Nastanjivost kao planetarno svojstvo: Mesec i magnetno polje
5. Analiza ilustracije „Definition of cellular life“

## Notebook

Funkcija `proceni_nastanjivost` svrstava sintetičko okruženje u jednu od tri kategorije: *potencijalno pogodno*, *nepogodno* ili *nedovoljno podataka*. Kriterijumi su temperatura (−15 do 122 °C), aktivnost vode (najmanje 0,60), tečna voda, energija i ugljenik.

**Rezultat:** od 9 scenarija, 4 su potencijalno pogodna, 4 nepogodna, a za 1 nema dovoljno podataka. Kada se prag aktivnosti vode podigne na 0,80, tri scenarija prelaze iz pogodnih u nepogodne. Zaključak je najosetljiviji za slana i suva okruženja.

**Pokretanje:** potrebni su `pandas` i `matplotlib`. Dodatni fajlovi nisu potrebni.

## Glavni izvor

B. Quarles, [Life and its Requirements](https://saturnaxis.github.io/Astrobio/Chapter_04/Life_Requirements.html), ASTR3800: Astrobiology
