# Spin-offien tuottoanalyysi

Miten tuotot erosivat, kun ostoa lykättiin? Aineisto kattaa 50 historiallista spin-offia. Vertailin Pythonilla ostopäiviä 1–61 kunkin yhtiön ensimmäiseen kaupankäyntipäivään 20, 40 ja 60 päivän pitoajoilla. Kaikki päivät ovat kaupankäyntipäiviä.

**[Python-notebook](spin_off_analyysi.ipynb) · [Excel-raportti](spin_off_analyysi.xlsx) · [Datan lähteet](data/real_spinoff_sources.csv)**

![Tuottoerojen mediaani ja keskimmäiset 50 % kolmella pitoajalla](spin_off_tuottoerot.png)

## Reflektio

Tässä aineistossa osto päivänä 28 tuotti 60 päivän pidolla paremmin kuin osto päivänä 1 31 yhtiössä 50:stä. Tuottoeron mediaani oli +6,9 prosenttiyksikköä. Päivä 28 valikoitui samasta aineistosta, ja tuottoerot vaihtelivat paljon yhtiöittäin. Näyttö odottamisen hyödystä on siksi alustavaa.

Seuraavaksi testaisin ennalta valittua ostosääntöä uudemmilla spin-offeilla, vertaisin tuottoja markkinaindeksiin ja huomioisin kaupankäyntikulut.
