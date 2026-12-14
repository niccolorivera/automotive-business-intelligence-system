# Business intelligence per un concessionario auto

Dal modello E-R al database MySQL, al data warehouse e al data mining per analizzare le vendite di una concessionaria.

## Contesto

Progetto per il corso di Elementi di Database e Data Mining, A.A. 2025/2026.

## Cosa è stato fatto

- Diagramma E-R, ristrutturazione e modello relazionale.
- Database in MySQL con clienti, dipendenti, concessionari, ordini, pagamenti, auto, marche e optional.
- Interrogazioni con join su più tabelle: numero di auto vendute per marca e clienti che hanno acquistato auto nere.
- Data warehouse con schema snowflake. La tabella dei fatti è `VENDITA_AUTO`, con l'importo come misura; le dimensioni riguardano cliente, auto e marca, pagamento e tempo (data, giorno, mese, anno).
- Analisi OLAP del fatturato con tabelle pivot in Excel: slice sull'anno, con le vendite suddivise per marca, e drill down dall'anno al mese, per metodo di pagamento.
- Data mining con WEKA su 300 istanze: clustering K-Means e previsione del metodo di pagamento a partire da importo e marca.

## Tecnologie

MySQL, phpMyAdmin, Excel, WEKA.

## Risultati

Per K-Means sono stati scelti 3 cluster con il metodo del gomito.

Previsione del metodo di pagamento, con 10-fold cross validation:

| Algoritmo | Accuracy | F-measure |
|---|---|---|
| J48 | 71,67% | 0,717 |
| Naive Bayes | 70,00% | 0,699 |

Le regole dell'albero J48 usano solo l'importo.

---

Il codice è privato. Scheda del progetto: https://niccolorivera.github.io/progetti/bi-automotive
