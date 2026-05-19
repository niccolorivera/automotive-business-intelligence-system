# 🚗 Concessionario Auto – Database, Data Warehouse & Data Mining

Progetto universitario completo di **progettazione database**, **Data Warehouse**, **OLAP** e **Data Mining** sviluppato per la gestione e l’analisi delle vendite di una concessionaria automobilistica.

---

# 📌 Obiettivi del progetto

Il progetto ha lo scopo di:

- progettare un database relazionale completo;
- realizzare il modello concettuale e logico;
- implementare query SQL avanzate;
- costruire un Data Warehouse in schema Snowflake;
- eseguire analisi OLAP tramite Excel;
- applicare tecniche di Data Mining con WEKA;
- analizzare pattern di vendita e segmentazione dati.

---

# 🧩 Tecnologie utilizzate

- MySQL
- phpMyAdmin
- Excel
- WEKA
- SQL
- Modellazione E-R
- Data Warehouse Snowflake Schema

---

# 🗄️ Database Relazionale

Il database rappresenta il sistema gestionale di una concessionaria auto.

## Entità principali

- Cliente
- Dipendente
- Concessionario
- Ordine
- Auto
- Marca
- Pagamento
- Optional

## Funzionalità implementate

- gestione ordini clienti;
- associazione auto-marche;
- gestione pagamenti;
- gestione dipendenti;
- relazione molti-a-molti tra ordini e automobili;
- gestione optional delle vetture.

---

# 📐 Modellazione Database

## ✔ Modello Concettuale

Realizzazione del diagramma E-R completo con:

- entità;
- relazioni;
- cardinalità;
- attributi semplici e composti;
- gerarchie;
- attributi multivalore.

## ✔ Modello Concettuale Ristrutturato

Ristrutturazione del modello tramite:

- eliminazione attributi composti;
- eliminazione attributi multivalore;
- eliminazione gerarchie;
- normalizzazione del database;
- semplificazione relazioni.

## ✔ Modello Logico Relazionale

Traduzione del modello E-R in schema relazionale SQL completo.

---

# 🧠 Query SQL

Sono state sviluppate query SQL per:

- ricerca automobili per caratteristiche;
- conteggio vendite per marca;
- join multiple tra tabelle;
- analisi dati clienti;
- interrogazioni aggregate;
- filtri avanzati.

Esempio:

```sql
SELECT 
    MARCA.nome_marca,
    COUNT(ORDINE_AUTO.id_auto) AS numero_auto_vendute
FROM MARCA
JOIN AUTO ON MARCA.id_marca = AUTO.id_marca
JOIN ORDINE_AUTO ON AUTO.id_auto = ORDINE_AUTO.id_auto
GROUP BY MARCA.nome_marca;
```

---

# ❄️ Data Warehouse

È stato progettato un **Data Warehouse** separato dal database operativo.

## Architettura

Schema utilizzato:

- Snowflake Schema

## Tabella dei fatti

### FATTO_VENDITA_AUTO

Misure:

- importo_vendita
- iva
- quantità
- sconto

## Tabelle dimensionali

- DIM_CLIENTE
- DIM_AUTO
- DIM_MARCA
- DIM_PAGAMENTO
- DIM_CONCESSIONARIO
- DIM_CITTÀ
- DIM_GIORNO
- DIM_MESE
- DIM_ANNO

---

# 📊 Analisi OLAP

Realizzazione di analisi multidimensionali tramite Excel.

## ✔ Slice

Analisi delle vendite filtrate per:

- anno;
- marca;
- città;
- metodo di pagamento.

## ✔ Drill Down

Analisi gerarchica temporale:

- anno → mese → giorno.

## ✔ Tabelle Pivot

Utilizzo di pivot table per:

- totale vendite per marca;
- confronto vendite annuali;
- distribuzione importi;
- aggregazione multidimensionale.

---

# 🤖 Data Mining

Analisi dei dati tramite WEKA.

## ✔ Clustering

Algoritmo utilizzato:

- SimpleKMeans

Obiettivo:

- individuare gruppi di vendita simili;
- segmentare i dati per comportamento e importi.

## ✔ Decision Tree

Algoritmo utilizzato:

- J48

Obiettivo:

- classificazione dati;
- analisi predittiva;
- studio delle relazioni tra variabili.

---

# 📁 Contenuto Repository

```bash
📦 concessionario-auto-project
 ┣ 📂 database
 ┃ ┣ schema_sql.sql
 ┃ ┣ dump_database.sql
 ┃ ┗ query.sql
 ┣ 📂 diagrams
 ┃ ┣ modello_concettuale.png
 ┃ ┣ modello_ristrutturato.png
 ┃ ┣ modello_logico.png
 ┃ ┗ datawarehouse_snowflake.png
 ┣ 📂 excel
 ┃ ┣ VENDITA_AUTO_DW.xlsx
 ┃ ┗ pivot_analysis.xlsx
 ┣ 📂 data_mining
 ┃ ┣ clustering_weka.png
 ┃ ┣ decision_tree_weka.png
 ┃ ┗ analisi_dm.pdf
 ┗ README.md
```

---

# 🎯 Risultati ottenuti

Il progetto ha permesso di:

- progettare un database completo;
- implementare un Data Warehouse efficiente;
- eseguire analisi OLAP multidimensionali;
- applicare tecniche di clustering e classificazione;
- comprendere il workflow completo di Business Intelligence.

---

# 📚 Ambiti trattati

- Database relazionali
- Modellazione E-R
- SQL avanzato
- Data Warehouse
- OLAP
- Business Intelligence
- Data Mining
- Machine Learning base

---

# 👨‍💻 Autore

**Niccolò Rivera**

Progetto accademico universitario sviluppato a scopo didattico.
