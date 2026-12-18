# Predavanja 08: Biohemija života na Zemlji

Koliko je biohemija zemaljskog života posledica opštih fizičko-hemijskih zakona, a koliko istorije Zemlje?

## Šta se tražilo

| Zahtev | Gde je urađeno |
|---|---|
| Beleške sa čitanja: tri ključna koncepta, jedna nejasnoća i jedno pitanje | `Biohemija života.docx` |
| Kratko izlaganje o izabranoj temi (ugljenik i kompleksnost) | `Ugljenik_i_kompleksnost.pptx` |
| Tabela o osam molekula u uzorcima asteroida Bennu: funkcija, detekcija i mogući abiotički nastanak | `Biohemija života.docx` |
| Odgovori na pitanja o RNK, hiralnosti i budućim merenjima | `Biohemija života.docx` |
| Računarska analiza najmanje 8–10 molekula: deskriptori, 2D strukture, grafikon i tumačenje | `astrobiologija_predavanja.ipynb` |
| Zaključak od 150–200 reči: da li su složeni organski molekuli i enantiomerni višak biosignatura | `Biohemija života.docx` |

## Fajlovi

| Fajl | Opis |
|---|---|
| `Biohemija života.docx` | beleške, tabela o asteroidu Bennu, diskusija i individualni zaključak |
| `Ugljenik_i_kompleksnost.pptx` | prezentacija: ugljenik i pitanje da li silicijum može da ga zameni |
| `astrobiologija_predavanja.ipynb` | računarska analiza 12 molekula |

## Notebook

Za 12 molekula iz četiri klase (aminokiseline, nukleobaze, šećeri, nukleotidi) preuzimaju se CID i SMILES iz baze PubChem. Zatim se u RDKit-u računaju molekulska masa, LogP, TPSA, donori i akceptori vodoničnih veza, rotirajuće veze i hiralni centri.

**Rezultat:**
- Nukleotidi se jasno izdvajaju po masi i polarnosti.
- Aminokiseline i nukleobaze se preklapaju po masi i TPSA, pa jedan deskriptor nije dovoljan.
- Deskriptori sami ne mogu da dokažu biološku funkciju ni poreklo molekula.

**Pokretanje:** potrebni su `rdkit`, `pandas`, `matplotlib`, `requests` i internet. Notebook pravi fajlove `molekuli_pubchem.csv`, `deskriptori.csv` i `mw_tpsa.png`. Ako PubChem nije dostupan, koriste se rezervni SMILES zapisi, ali njih nema za AMP i ATP.

## Glavni izvori

- [NASA: Asteroid Bennu Sample Reveals Mix of Life's Ingredients](https://www.nasa.gov/news-release/nasas-asteroid-bennu-sample-reveals-mix-of-lifes-ingredients/)
- [OpenStax Biology 2e: Carbon](https://openstax.org/books/biology-2e/pages/2-3-carbon)
- [PubChem](https://pubchem.ncbi.nlm.nih.gov/) i [RDKit](https://www.rdkit.org/docs/)
