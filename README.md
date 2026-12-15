# Spin-offien tuottoanalyysi

Miten oston lykkääminen vaikutti tuottoon 50 historiallisessa spin-offissa? Vertailin Pythonilla ostopäiviä 1–61 kunkin yhtiön ensimmäiseen kaupankäyntipäivään 20, 40 ja 60 päivän pitoajoilla. Kaikki päivät ovat kaupankäyntipäiviä.

**[Python-notebook](spin_off_analyysi.ipynb) · [Excel-raportti](spin_off_analyysi.xlsx) · [Datan lähteet](data/real_spinoff_sources.csv)**

![Tuottoerojen mediaani ja keskimmäiset 50 % kolmella pitoajalla](spin_off_tuottoerot.png)

**Tulos.** Päivän 28 osto 60 päivän pitoajalla päihitti päivän 1 oston 31 yhtiössä 50:stä. Tuottoeron mediaani oli +6,9 prosenttiyksikköä. Tuotoissa ei ole markkina- tai kuluoikaisua.

**Aja itse.** Asenna riippuvuudet komennolla `python -m pip install -r requirements.txt`. Käynnistä repon juuressa `jupyter lab` ja aja notebookin koodisolu.
