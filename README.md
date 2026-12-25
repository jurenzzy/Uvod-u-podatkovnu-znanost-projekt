# Uvod-u-podatkovnu-znanost-projekt
Projekt za kolegij Uvod u podatkovnu znanost u kojem odgovaramo na pitanje može li model iz mjerenja senzora gibanja prepoznati po kojoj podlozi kolica voze?

Projekt se temelji na datasetu s natjecanja CareerCon-2019---Help-Navigate-Robots koji se odvijao na Kaggleu.


## Link na dataset
https://www.kaggle.com/competitions/career-con-2019/code?competitionId=13242&sortBy=scoreDescending&excludeNonAccessedDatasources=true

## Glavni rezultat
Odgovor na pitanje projekta je: djelomično.

Projekt ima dvije verzije. Prva je napravljena prema uputama za projekt, a druga prema profesorovim komentarima na prvu.

- Prva verzija (random forest s 30 jednostavnih značajki) na testnom skupu pogađa podlogu za oko 48% nizova mjerenja, uz macro F1 oko 0.39. Stalno pogađanje najčešće podloge daje oko 17%. Taj rezultat je ostao kao referenca.
- Druga verzija (gradient boosting sa 132 vremenske i frekvencijske značajke) razvijana je i provjeravana samo na razvojnom skupu, na sesijama snimanja koje model nije vidio. U istim podjelama macro F1 je porastao s oko 0.42 na oko 0.46, a točnost s oko 49% na oko 53%. Bolja je od prve u svih 30 nasumičnih podjela sesija.
- Model dobro prepoznaje `soft_tiles`, `soft_pvc`, `wood` i `concrete`, a `carpet` i `fine_concrete` uglavnom ne prepoznaje.

Odgovori na tri istraživačka pitanja druge verzije:

1. Orijentacija senzora i identitet sesije jako uljepšavaju rezultat. S orijentacijom i nasumičnom podjelom macro F1 izgleda kao 0.89, a na novim sesijama je samo 0.38.
2. Frekvencijske značajke poboljšavaju rezultat na novim sesijama, ali malo: za 0.02 do 0.04.
3. Razlike između sesija iste podloge u prosjeku su podjednako velike kao razlike između podloga. Zato model u 18 od 58 sesija najčešće odgovara krivom podlogom.

Konačni rezultati, ograničenja i zaključak nalaze se u bilježnici `13_final_results.ipynb`, a tumačenje prve verzije u bilježnici `06_interpretation_and_conclusion.ipynb`.

## Struktura projekta
Prva verzija prati šest faza iz uputa za projekt. Svaka faza ima svoju bilježnicu:

- `01_exploratory_data_analysis.ipynb`: definicija problema, pregled podataka i izdvajanje testnog skupa po sesijama snimanja
- `02_data_preprocessing.ipynb`: priprema podataka, provjera utjecaja orijentacije, skaliranje i odluka o neravnoteži klasa
- `03_feature_engineering.ipynb`: izrada 30 značajki za svaki niz mjerenja i provjera koje grupe značajki pomažu
- `04_modeling.ipynb`: baseline, usporedba četiri vrste modela, težine klasa, podešavanje postavki, ablacija i odabir modela
- `05_evaluation.ipynb`: jedina provjera odabranog modela na testnom skupu, s rezultatima po podlogama i po sesijama
- `06_interpretation_and_conclusion.ipynb`: tumačenje rezultata, odgovori na pitanja iz prve faze, ograničenja i zaključak

Nakon završne evaluacije dodana je još jedna bilježnica, prema prijedlozima profesora:

- `07_additional_checks.ipynb`: ponovljene podjele 80/20 po podlozi, s nasumičnim nizovima i s cijelim sesijama, i usporedba mjera s referentnim vrijednostima

Druga verzija:

- `08_signal_analysis.ipynb`: razvojni skup bez testnih sesija, FFT i spektri pojedinih podloga
- `09_feature_extraction.ipynb`: vremenske i frekvencijske značajke i magnitude iz izvornih podataka
- `10_model_comparison.ipynb`: usporedba skupina značajki i sedam modela u istih deset podjela sesija i podešavanje postavki
- `11_stability.ipynb`: utjecaj inicijalizacije modela i izbora sesija, i podloge s malim brojem sesija
- `12_error_analysis.ipynb`: usporedba uspješnih i neuspješnih sesija, PCA i razlike između sesija i podloga
- `13_final_results.ipynb`: utjecaj orijentacije, konačni rezultati, odgovori na istraživačka pitanja i zaključak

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
- `features_dev_v2.csv`: značajke druge verzije za razvojni skup, iz bilježnice 09
- `predictions_dev_v2.csv`: predviđanja konačnog modela u deset podjela sesija, iz bilježnice 12

## Lokalni setup
Lokalni setup se nalazi u local_setup.ipynb notebooku i opisan je za macOS, linux i windows pa ovisno o tome kolaboratori mogu sebi setupirati lokalno okruženje

## Kako ponoviti rezultate
1. Postaviti lokalno okruženje prema uputama u `local_setup.ipynb`.
2. Pokrenuti bilježnice redom, od `01` do `13`. Svaka bilježnica čita datoteke koje su prethodne spremile u mapu `data`. Bilježnica `10` traje najdulje, jer uči stotine modela.

Svaki korak koji ovisi o slučaju ima zadan `random_state`, pa ponovno pokretanje na istom računalu daje iste brojeve. Na drugom računalu ili s drugim verzijama biblioteka brojevi nekih modela mogu se razlikovati u trećoj decimali. Verzije kojima su dobiveni spremljeni ispisi ispisane su na kraju bilježnice `06_interpretation_and_conclusion.ipynb`.

## Napomena

README.md file je pisan na hrvatskom jeziku, dok je kod napisan i dokumentiran na engleskom. Tijekom razvoja ćemo vjerojatno i README.md prevesti na engleski ili imati original na hrvatskom s prijevodom ispod.
