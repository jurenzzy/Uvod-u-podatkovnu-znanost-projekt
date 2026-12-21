# Uvod-u-podatkovnu-znanost-projekt
Projekt za kolegij Uvod u podatkovnu znanost u kojem odgovaramo na pitanje može li model iz mjerenja senzora gibanja prepoznati po kojoj podlozi kolica voze?

Projekt se temelji na datasetu s natjecanja CareerCon-2019---Help-Navigate-Robots koji se odvijao na Kaggleu.


## Link na dataset
https://www.kaggle.com/competitions/career-con-2019/code?competitionId=13242&sortBy=scoreDescending&excludeNonAccessedDatasources=true

## Glavni rezultat
Odgovor na pitanje projekta je: djelomično.

- Odabrani model je random forest s 30 jednostavnih značajki izračunatih iz mjerenja kutne brzine i linearnog ubrzanja.
- Na testnom skupu, koji čini 14 sesija snimanja koje model nikad nije vidio, model pogađa podlogu za oko 48% nizova mjerenja. Stalno pogađanje najčešće podloge daje oko 17%.
- Model najbolje prepoznaje podloge `wood` i `soft_pvc`, a podloge `carpet` i `fine_concrete` ne prepoznaje uopće.
- Najvažnija pouka projekta je o načinu provjere modela. Isti tip modela izgledao je točan u 85% slučajeva kad je dobio orijentaciju i kad su podaci podijeljeni nasumično, u 60% slučajeva s nasumičnom podjelom bez orijentacije, a u 48% slučajeva na novim sesijama snimanja. Samo zadnji broj govori što model stvarno može.

Tumačenje rezultata, ograničenja i zaključak nalaze se u bilježnici `06_interpretation_and_conclusion.ipynb`.

## Struktura projekta
Projekt prati šest faza iz uputa za projekt. Svaka faza ima svoju bilježnicu:

- `01_exploratory_data_analysis.ipynb`: definicija problema, pregled podataka i izdvajanje testnog skupa po sesijama snimanja
- `02_data_preprocessing.ipynb`: priprema podataka, provjera utjecaja orijentacije, skaliranje i odluka o neravnoteži klasa
- `03_feature_engineering.ipynb`: izrada 30 značajki za svaki niz mjerenja i provjera koje grupe značajki pomažu
- `04_modeling.ipynb`: baseline, usporedba četiri vrste modela, težine klasa, podešavanje postavki, ablacija i odabir modela
- `05_evaluation.ipynb`: jedina provjera odabranog modela na testnom skupu, s rezultatima po podlogama i po sesijama
- `06_interpretation_and_conclusion.ipynb`: tumačenje rezultata, odgovori na pitanja iz prve faze, ograničenja i zaključak

Nakon završne evaluacije dodana je još jedna bilježnica, prema prijedlozima profesora:

- `07_additional_checks.ipynb`: ponovljene podjele 80/20 po podlozi, s nasumičnim nizovima i s cijelim sesijama, i usporedba mjera s referentnim vrijednostima

Ostalo u repozitoriju:

- `data`: podaci s natjecanja i datoteke koje bilježnice spremaju jedna za drugu
- `explanation_by_hand`: naša pisana objašnjenja postupka i odluka, za kolege i profesore
- `local_setup.ipynb`: upute za postavljanje lokalnog okruženja
- `requirements.txt`: popis potrebnih biblioteka

## Podaci
U mapi `data` nalaze se:

- `X_train.csv` i `y_train.csv`: mjerenja i podloge s natjecanja. Iz njih nastaju naš dio za učenje i naš testni skup.
- `X_test.csv`: testna datoteka natjecanja. Nema podloge, pa je u projektu ne koristimo.
- `test_sessions.csv`: popis sesija snimanja koje čine naš testni skup, nastao u fazi 1
- `X_train_prepared.csv`, `y_train_prepared.csv`, `X_test_prepared.csv` i `y_test_prepared.csv`: pripremljeni podaci iz faze 2
- `features_train.csv` i `features_test.csv`: značajke iz faze 3

## Lokalni setup
Lokalni setup se nalazi u local_setup.ipynb notebooku i opisan je za macOS, linux i windows pa ovisno o tome kolaboratori mogu sebi setupirati lokalno okruženje

## Kako ponoviti rezultate
1. Postaviti lokalno okruženje prema uputama u `local_setup.ipynb`.
2. Pokrenuti bilježnice redom, od `01` do `07`. Svaka bilježnica čita datoteke koje su prethodne spremile u mapu `data`.

Svaki korak koji ovisi o slučaju ima zadan `random_state`, pa ponovno pokretanje na istom računalu daje iste brojeve. Na drugom računalu ili s drugim verzijama biblioteka brojevi random foresta mogu se razlikovati u trećoj decimali. Verzije kojima su dobiveni spremljeni ispisi ispisane su na kraju bilježnice `06_interpretation_and_conclusion.ipynb`.

## Napomena

README.md file je pisan na hrvatskom jeziku, dok je kod napisan i dokumentiran na engleskom. Tijekom razvoja ćemo vjerojatno i README.md prevesti na engleski ili imati original na hrvatskom s prijevodom ispod.
