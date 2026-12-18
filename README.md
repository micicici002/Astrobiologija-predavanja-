# Uvod u astrobiologiju: zadaci i rešenja

Rešenja samostalnih radova i računarskih vežbi iz predmeta **Uvod u astrobiologiju** (IT usmerenje), školska 2026/27. godina.

**Autor:** Milica Ranđelović

## Sadržaj

| Predavanje | Tema | Šta je unutra |
|---|---|---|
| 07 | [Šta definiše živi sistem](<Šta definiše živi sistem (predavanja 07)/README.md>) | pisani odgovori i model nastanjivosti |
| 08 | [Biohemija života na Zemlji](<Biohemija života na zemlji (predavanja08)/README.md>) | pisani odgovori, prezentacija i analiza molekula u RDKit-u |
| 09 | [Rani život i evolucija biosfere](<Rani život i evolucija biosfere (predavanja 09)/README.md>) | tri notebooka: biosfera, fotohemija ozona, detekcija biosignatura |
| 10 | [Komparativna planetarna astrobiologija](<Komparativna planetarna astrobiologija (predavanja 10)/README.md>) | tri notebooka: Mars, ledeni svetovi, dizajn misije |

Svaki folder ima svoj README sa kratkim objašnjenjem zahteva zadatka, spiskom fajlova i glavnim rezultatima.

## Pokretanje

Notebookovi su sačuvani sa rezultatima, pa se mogu čitati direktno na GitHubu, bez pokretanja.

Za pokretanje je potreban Python 3 i sledeći paketi:

```bash
pip install notebook numpy scipy pandas matplotlib requests rdkit
jupyter notebook
```

Zatim otvoriti notebook i izabrati **Restart & Run All**. `rdkit` je potreban samo za predavanja 08.

Ulazni fajlovi moraju biti u istom folderu kao notebook koji ih koristi. U Google Colabu ih treba otpremiti u *Files*.

| Notebook | Šta mu treba |
|---|---|
| 08 / `astrobiologija_predavanja.ipynb` | internet (PubChem) |
| 09 / `02_Atmospheric_Photochemistry.ipynb` | internet (GitHub repozitorijum Kumar i Cooke) |
| 09 / `03_Exoplanet_Biosignatures_za_predaju_konacno.ipynb` | `ozone_summary.csv`, `psg_trn.txt`, `psg_rad.txt`, `psg_rad_prazno.txt` |
| 10 / `01_Mars_Habitability_resen_v2.ipynb` | REMS fajlovi `.TAB` i `.xml` |

Ostali notebookovi rade bez dodatnih fajlova i interneta.

## Napomena

Većina modela je nastavna i koristi sintetičke ili ilustrativne parametre. Rezultati nisu procene verovatnoće života na drugim svetovima. Spiskovi literature nalaze se u samim radovima.
