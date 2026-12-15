# Predviđanje stanja mostova u Džordžiji

Projekat iz predmeta Mašinsko učenje.

**Autori:** Lazar Stojiljković (2422), Gordana Stošić (2438)

## Problem

Binarna klasifikacija: da li most zahteva pažnju (stanje *Fair* ili *Poor*) ili je u dobrom stanju (*Good*), na osnovu starosti, saobraćajnog opterećenja, materijala i tipa konstrukcije i klimatskih uslova. Cilj je određivanje prioriteta inspekcija i održavanja mostova u državi Džordžija (SAD). Ciljna promenljiva je `CAT10 - Bridge Condition`.

Ceo postupak (definicija problema, podela podataka, eksplorativna analiza, priprema, poređenje modela, redukcija dimenzionalnosti, završna evaluacija, interpretacija i diskusija) nalazi se u [`notebook.ipynb`](notebook.ipynb).

## Podaci

- **Izvor:** [2022 National Bridge Inventory Data](https://www.kaggle.com/datasets/cynthiamengyuanli/2022-national-bridge-inventory-data) (Kaggle)
- **Originalni izvor:** [FHWA InfoBridge](https://infobridge.fhwa.dot.gov/) (Federal Highway Administration, National Bridge Inventory)
- **Fajl:** `Last_Year_All_Field_Bridges.csv`, 15.034 objekta i 143 kolone; svi objekti su iz Džordžije
- Mnoge kolone su šifre iz FHWA priručnika *Recording and Coding Guide for the Structure Inventory and Appraisal of the Nation's Bridges*.

CSV fajl nije deo repozitorijuma. Preuzimanje:

1. Na stranici skupa na Kaggle-u izabrati **Download** i raspakovati arhivu.
2. Fajl `Last_Year_All_Field_Bridges.csv` staviti u koreni folder repozitorijuma, pored `notebook.ipynb`.

Alternativno, preko Kaggle CLI (potreban je Kaggle API token):

```bash
kaggle datasets download -d cynthiamengyuanli/2022-national-bridge-inventory-data --unzip
```

## Pokretanje

Potreban je Python 3.12.

Windows:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Linux / macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

U Jupyter-u pokrenuti **Kernel → Restart Kernel and Run All Cells**.

## Ponovljivost

- Verzije paketa su fiksirane u `requirements.txt`.
- Svi slučajni postupci koriste `random_state = 42`; pri poređenju bliskih modela podele se ponavljaju i sa semenima 7 i
  2026.
- Od sekcije 5 svaki proces koristi jednu nit numeričkih biblioteka, a računanje teče u šest paralelnih procesa, pa je
  rezultat isti kao pri sekvencijalnom računanju.
- Teška računanja (podešavanje i poređenje modela u sekcijama 5 i 6) čuvaju rezultate u folderu `rezultati/`, koji je deo
  repozitorijuma. Notebook ih pri pokretanju učitava, pa izvršavanje svih ćelija traje nekoliko minuta. Za ponovno
  računanje svih rezultata treba na početku sekcije 5 postaviti `PONOVO_RACUNAJ = True` (na laptopu sa 8 jezgara traje
  više od 15 sati).
