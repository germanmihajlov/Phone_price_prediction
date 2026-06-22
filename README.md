# Mobile Phone Price Analysis and Prediction

U ovom projektu sam analizirao podatke o mobilnim telefonima iz Cellphone.csv i pokušao da pronađem koje specifikacije najviše utiču na cenu uređaja. Nakon analize podataka, napravio sam model mašinskog učenja koji predviđa cenu telefona na osnovu njegovih karakteristika.

# Korišćene tehnologije

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

# Šta je urađeno

# 1. Učitavanje i pregled podataka

Podaci su učitani iz CSV fajla i pregledani pomoću funkcija kao što su:

- `head()`
- `info()`
- `describe()`

Takođe sam pronašao telefone sa najnižom i najvišom cenom u datasetu.

# 2. Čišćenje podataka

Za analizu sam zadržao samo kolone koje sadrže tehničke specifikacije telefona i cenu.

Uklonjeni su:
- nepotrebni atributi
- duplikati

Provereno je i da li postoje nedostajuće vrednosti.

# 3. Analiza podataka

Izračunata je korelacija između svih karakteristika i cene telefona.

Korišćene su:
- Heatmap vizualizacija korelacija
- Pairplot za pregled odnosa između promenljivih
- Scatter plot grafici za svaku specifikaciju u odnosu na cenu

Na osnovu analize može se videti da RAM i PPI imaju jaku povezanost sa cenom telefona, dok težina uređaja ima veoma mali uticaj.

# 4. Predikcija cene

Za predikciju je korišćen Linear Regression model.

Koraci:
- Podela podataka na trening i test skup
- Treniranje modela
- Predikcija cena na test skupu
- Evaluacija rezultata

# Rezultati

Model je ostvario:

- R² Score: 0.90
- Mean Absolute Error: približno 150

To znači da model može prilično precizno da predvidi cenu telefona na osnovu njegovih specifikacija.

# Zaključak

Rezultati pokazuju ds tehničke karakteristike telefona veoma dobro objašnjavaju njegovu cenu u okviru OVOG dataseta. Linear Regression model je uspešno naučio vezu između specifikacija uređaja i njegove tržišne vrednosti i postiže dobru preciznost pri predviđanju cena.
