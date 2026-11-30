# Brazilian-Ecommerce-BI-Analysis
# 🛒 Retail Market Basket Analysis: Ottimizzazione del Cross-Selling & AOV

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-DuckDB-orange?style=for-the-badge&logo=duckdb&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Progress-yellow?style=for-the-badge)

> **Executive Summary:** Analisi end-to-end su oltre **1 milione di transazioni retail** per individuare pattern di acquisto ricorrenti, progettare bundle promozionali ad alto margine e aumentare lo scontrino medio (**AOV**) senza ricorrere a sconti indiscriminati.

---

## 🎯 Il Problema di Business
Nel settore retail ed e-commerce, acquisire nuovi clienti ha un costo elevato (CAC). La leva più rapida per aumentare la redditività è incrementare il valore degli ordini esistenti tramite strategie di **cross-selling** mirate.

**Domanda chiave:** *Quali prodotti vengono acquistati insieme con una frequenza tale da giustificare suggerimenti automatici al checkout, bundle promozionali o un riposizionamento a scaffale?*

---

## 📊 KPI di Partenza (Baseline - Mercato UK)
*Dati estratti e validati tramite SQL dopo la pulizia di resi, rettifiche manuali e voci non-prodotto.*

| Metrica | Valore | Significato di Business |
| :--- | :---: | :--- |
| **Scontrini Analizzati** | `[ES. 36.500]` | Volume totale delle transazioni valide |
| **Fatturato Totale** | `£[ES. 8.900.000]` | Ricavi lordi nel periodo di riferimento |
| **AOV (Scontrino Medio)** | `£[ES. 243,80]` | Valore medio per singolo ordine |
| **UPT (Pezzi Medi)** | `[ES. 12,4]` | Numero medio di articoli per carrello |

---

## 🛠️ Metodologia & Pipeline Tecnica

```text
[Raw CSV (1M+ righe)] ──▶ [SQL / DuckDB: Data Cleaning & KPI] ──▶ [Python: Matrice Transazionale] ──▶ [FP-Growth: Association Rules] ──▶ [Simulazione Impatto Economico]
