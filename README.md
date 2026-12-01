# 🏦 Análise de Churn Bancário | Bank Customer Churn Analysis

**Autor / Author:** Wagner Silva de Souza | *WIAS — Soluções em Tecnologia e IA*  
**Certificação de Referência:** Google Data Analytics Professional Certificate  
**Notebook Público no Kaggle:** [Acessar Análise Completa (PT/EN)](https://www.kaggle.com/code/wagnerssouza/analise-de-churn-bancario-bank-churn-pt-en)

---

## 📌 Sobre o Projeto | About this Project

**[PT-BR]**  
Este repositório apresenta o estudo prático de ponta a ponta desenvolvido para consolidar a **Certificação Profissional em Análise de Dados do Google** e inaugurar minha trilha documentada de transição de carreira (40+) para Ciência de Dados. Unindo mais de 25 anos de experiência em serviços e atendimento ao público à análise de dados voltada para resultados, o projeto entrega visão executiva de negócio e serve como guia didático passo a passo.

* **Objetivo de Negócio:** Identificar os fatores demográficos, comportamentais e financeiros ligados ao encerramento de contas (*churn*) e quantificar o **Saldo Total em Risco**.
* **Base de Dados:** 10.000 clientes bancários europeus (França, Alemanha e Espanha), higienizados e segmentados em SQL (Google BigQuery).

**[EN — Technical]**  
This repository presents an end-to-end case study developed to consolidate the **Google Data Analytics Professional Certificate** and launch my documented 40+ career transition into Data Science. Combining 25+ years of operations and customer service experience with business-driven analytics, it delivers executive insights alongside step-by-step documentation.

* **Business Objective:** Identify the demographic, behavioral, and financial drivers behind account closures (*churn*) and quantify the **Total Balance at Risk**.
* **Dataset:** 10,000 European banking customers (France, Germany, and Spain), cleaned and segmented using SQL (Google BigQuery).

---

## 📊 Resumo Executivo | Executive Summary (KPIs)

| Métrica / Metric | Resultado / Result | Destaque / Key Takeaway |
| :--- | :---: | :--- |
| **Clientes Analisados / Customers** | 10.000 | Base íntegra (0 nulos, 0 duplicatas) / Clean dataset |
| **Taxa Geral de Churn / Overall Churn Rate** | **20,38%** | 2.038 contas encerradas / 2,038 churned accounts |
| **Saldo Total em Risco / Total Balance at Risk** | **$ 185,68M** | Capital perdido com evasões / Capital lost to churn |
| **Região Crítica / Critical Region** | **Germany (32,44%)** | Concentra 52,8% do saldo perdido ($ 97,97M) |
| **Ponto Ideal de Retenção / Retention Sweet Spot** | **2 Produtos (7,60%)** | Menor taxa de evasão / Lowest churn rate |
| **Alerta Pós-Atendimento / Post-Complaint Risk** | **99,5% Churn** | 2.034 de 2.044 clientes que reclamaram saíram |

---

## 📈 Visualizações Executivas (Padrão Visual WIAS)

### 1. Churn por País e Gênero
![Churn por País e Gênero](grafico_01_churn_pais_genero.png)

### 2. Churn e Saldo em Risco por Faixa Etária
![Churn por Faixa Etária](grafico_02_churn_faixa_etaria.png)

### 3. Efeito da Quantidade de Produtos Contratados
![Churn por Produtos](grafico_03_churn_produtos.png)

### 4. Mapa de Calor Financeiro (País × Faixa Etária)
![Mapa de Calor Financeiro](grafico_04_heatmap_saldo_risco.png)

---

## 🎯 Recomendações Executivas | Actionable Recommendations

**[PT-BR]**
1. **Força-Tarefa na Alemanha (40–59 anos | Saldo > $100k):** Priorizar atendimento consultivo proativo para o segmento que concentra **$ 63,4M** em risco (34,15% do prejuízo total).
2. **Estratégia Inteligente de Cross-Sell (1 → 2 Produtos):** Incentivar a migração de clientes com 1 produto para o ponto ideal de **2 produtos** (7,6% de churn), auditando pacotes com 3 ou 4 produtos (evasão acima de 82%).
3. **Protocolo "Zero Atrito" Pós-Reclamação:** Criar gatilho imediato de retenção (SLA < 24h) para clientes que registram reclamações (99,5% de churn pós-evento).

**[EN — Technical]**
1. **Germany Retention Task Force (Ages 40–59 | Balance > $100k):** Deploy proactive relationship management for the segment representing **$ 63.4M** at risk (34.15% of total loss).
2. **Smart Cross-Sell Strategy (1 → 2 Products):** Drive opt-in campaigns to move single-product customers into the **2-product sweet spot** (7.6% churn), while auditing 3+ product bundles (82%+ churn).
3. **Zero-Friction Post-Complaint Protocol:** Implement an immediate retention trigger (< 24h SLA) for any customer filing a complaint (99.5% post-complaint churn).

> ⚖️ **Nota de Compliance e Ética Comercial (PT-BR):**  
> A recomendação de *Cross-Sell* refere-se exclusivamente à **oferta consultiva e opcional** de produtos complementares com transparência de custos — prática distinta e oposta à **venda casada** (proibida no Brasil pelo Art. 39, I do CDC/Banco Central e regulada na Europa pelas diretrizes da EBA/ESMA).
>
> ⚖️ **Compliance & Ethical Cross-Selling Note (EN):**  
> The *Cross-Sell* recommendation strictly refers to **consultative, opt-in offers** with full fee transparency—distinct from illegal *tying* practices (prohibited under Brazil's Consumer Protection Code / Central Bank rules and regulated in Europe under EBA/ESMA guidelines).

---

## 🛠️ Stack Utilizada
* **SQL (Google BigQuery):** Limpeza, anonimização (LGPD), segmentação e Curva de Pareto (*Window Functions*).
* **Python (Pandas, Matplotlib, Seaborn):** Análise exploratória e visualização executiva.
* **R (ggplot2):** Validação estatística e prototipação visual.

---

### 🤝 Contato | Let's Connect
* **Website:** [wias.com.br](https://wias.com.br)
* **Kaggle:** [kaggle.com/wagnerssouza](https://www.kaggle.com/wagnerssouza)
* **LinkedIn:** Wagner Silva de Souza
