# 🏦 Análise de Churn Bancário | Bank Customer Churn Analysis

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-Notebook%20P%C3%BAblico-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/wagnerssouza/analise-de-churn-bancario-bank-churn-pt-en)
[![SQL BigQuery](https://img.shields.io/badge/SQL-Google%20BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)]()
[![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Matplotlib%20%7C%20Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![R](https://img.shields.io/badge/R-ggplot2-276DC3?style=for-the-badge&logo=r&logoColor=white)]()

**Autor / Author:** Wagner Silva de Souza | *WIAS — Soluções em Tecnologia e IA*  
**Certificação de Referência:** Google Data Analytics Professional Certificate

---

## 📌 Sobre o Projeto | About this Project

### 🇧🇷 PT-BR
Este projeto representa o estudo prático de ponta a ponta desenvolvido para consolidar a **Certificação Profissional em Análise de Dados do Google** e inaugurar minha trilha documentada de transição de carreira (40+) para Ciência de Dados. Unindo mais de 25 anos de experiência em serviços e atendimento ao público à análise de dados voltada para resultados, o repositório foi estruturado para entregar **valor executivo de negócio** e servir como **guia didático passo a passo** para quem está aprendendo.

* **Objetivo de Negócio:** Identificar os fatores demográficos, comportamentais e financeiros ligados ao encerramento de contas (*churn*) e quantificar o **Saldo Total em Risco**.
* **Base de Dados:** 10.000 clientes bancários europeus (França, Alemanha e Espanha), previamente higienizados, anonimizados e segmentados em SQL (Google BigQuery).

### 🇺🇸 Technical EN
This end-to-end case study was developed to consolidate the **Google Data Analytics Professional Certificate** and launch my documented 40+ career transition into Data Science. Combining 25+ years of experience in operations and customer service with business-driven analytics, this repository is designed to deliver **executive business value** while serving as a **step-by-step learning guide**.

* **Business Objective:** Identify the demographic, behavioral, and financial drivers behind account closures (*churn*) and quantify the **Total Balance at Risk**.
* **Dataset:** 10,000 European banking customers (France, Germany, and Spain), previously cleaned, anonymized, and segmented using SQL (Google BigQuery).

---

## 📊 Resumo Executivo | Executive Summary (KPIs)

| Métrica / Metric | Resultado / Result | Destaque / Key Takeaway |
| :--- | :---: | :--- |
| **Clientes Analisados / Customers** | `10.000` | Base íntegra (0 nulos, 0 duplicatas) / Clean dataset |
| **Taxa Geral de Churn / Overall Churn Rate** | **`20,38%`** | 2.038 contas encerradas / 2,038 churned accounts |
| **Saldo Total em Risco / Total Balance at Risk** | **`$ 185,68M`** | Capital perdido com evasões / Capital lost to churn |
| **Região Crítica / Critical Region** | **`Germany (32,44%)`** | Concentra 52,8% do saldo perdido (`$ 97,97M`) |
| **Ponto Ideal de Retenção / Retention Sweet Spot** | **`2 Produtos (7,60%)`** | Menor taxa de evasão / Lowest churn rate |
| **Alerta Pós-Atendimento / Post-Complaint Risk** | **`99,5% Churn`** | 2.034 de 2.044 clientes que reclamaram saíram |

---

## 🗂️ Estrutura do Repositório | Repository Structure

```text
analise-churn-bancario-wias/
├── README.md                    # Documentação executiva bilíngue (PT-BR / EN)
├── 01_sql_bigquery/             # Queries de limpeza, anonimização (LGPD) e Curva de Pareto (.sql)
├── 02_python_kaggle/            # Notebook sincronizado com o Kaggle (.ipynb) e scripts (.py)
├── 03_r_ggplot2/                # Script de visualização complementar em R (.R)
└── 04_graficos_wias/            # Gráficos executivos em alta resolução (.png) — Padrão WIAS
```

---

## 📈 Visualizações Executivas | Executive Visuals (Padrão WIAS)

> 🔗 **Acesse o notebook interativo completo e comentado no Kaggle:**  
> [Analise de Churn Bancario | Bank Churn (PT/EN) — Kaggle](https://www.kaggle.com/code/wagnerssouza/analise-de-churn-bancario-bank-churn-pt-en)

### 1. Evasão por País e Gênero | Churn by Country & Gender
*Alemanha lidera a evasão bancária, com pico de 37,6% no público feminino.*  
![Churn por País e Gênero](04_graficos_wias/grafico_01_churn_pais_genero.png)

### 2. Evasão e Saldo em Risco por Faixa Etária | Churn & Balance at Risk by Age Group
*A evasão dispara a partir dos 40 anos e atinge 56% na faixa de 50 a 59 anos.*  
![Churn por Faixa Etária](04_graficos_wias/grafico_02_churn_faixa_etaria.png)

### 3. Retenção por Quantidade de Produtos | Retention by Number of Products
*2 produtos representam o ponto ideal de retenção (7,6%), enquanto 3 e 4 produtos colapsam acima de 82%.*  
![Churn por Quantidade de Produtos](04_graficos_wias/grafico_03_churn_produtos.png)

### 4. Mapa de Calor Financeiro | Financial Risk Heatmap
*Alemanha (40–59 anos) concentra $ 63,4M em risco — 34,15% de todo o prejuízo do banco.*  
![Mapa de Calor Financeiro](04_graficos_wias/grafico_04_heatmap_saldo_risco.png)

---

## 🎯 Recomendações Executivas | Actionable Recommendations

### 🇧🇷 Plano de Ação (PT-BR)
1. **Força-Tarefa na Alemanha (40–59 anos | Saldo > $100k):** Priorizar atendimento consultivo proativo para o segmento que concentra **$ 63,4M** em risco (34,15% do prejuízo total), com atenção especial ao público feminino e clientes inativos.
2. **Estratégia Inteligente de Cross-Sell (1 → 2 Produtos):** Incentivar a migração de clientes com 1 produto ($ 129,67M em risco) para o ponto ideal de **2 produtos** (churn de 7,6%). Paralelamente, pausar ofertas agressivas de 3º e 4º produtos até auditar atritos e tarifas (evasão acima de 82%).
3. **Protocolo "Zero Atrito" Pós-Reclamação:** Criar gatilho imediato de retenção (SLA < 24h) para clientes que registram reclamações, já que 99,5% encerram a conta após esse evento.

### 🇺🇸 Action Plan (Technical EN)
1. **Germany Retention Task Force (Ages 40–59 | Balance > $100k):** Deploy proactive relationship management for the segment representing **$ 63.4M** at risk (34.15% of total loss), focusing on female and inactive customers.
2. **Smart Cross-Sell Strategy (1 → 2 Products):** Drive campaigns to move single-product customers ($ 129.67M at risk) into the **2-product sweet spot** (7.6% churn), while auditing 3+ product bundles for pricing friction or overselling (82%+ churn).
3. **Zero-Friction Post-Complaint Protocol:** Implement an immediate retention trigger (< 24h SLA) for any customer filing a complaint, addressing the 99.5% post-complaint churn rate.

---

> ⚖️ **Nota de Compliance e Ética Comercial (PT-BR):**  
> A recomendação de *Cross-Sell* (migração de 1 para 2 produtos) refere-se exclusivamente à **oferta consultiva e opcional** de produtos complementares com transparência de custos — prática distinta e oposta à **venda casada** (proibida no Brasil pelo Art. 39, I do CDC/Banco Central e regulada na Europa pelas diretrizes da EBA/ESMA). Inclusive, o colapso de evasão observado em clientes com 3 ou 4 produtos (82% a 100%) serve de alerta para auditar possíveis práticas de *overselling* ou pacotes com atrito comercial.
>
> ⚖️ **Compliance & Ethical Cross-Selling Note (Technical EN):**  
> The *Cross-Sell* recommendation (moving from 1 to 2 products) strictly refers to **consultative, opt-in offers** with full fee transparency—distinct from illegal *tying* practices (prohibited under Brazil's Consumer Protection Code / Central Bank rules and regulated in Europe under EBA/ESMA cross-selling guidelines). Notably, the 82%–100% churn spike among 3–4 product holders highlights the need to audit for potential *overselling* or commercial friction.

---

## 📖 Glossário Rápido | Quick Technical Glossary
* **Churn Rate (Taxa de Evasão):** Percentual de clientes que encerraram o relacionamento com o banco.
* **Balance at Risk (Saldo em Risco):** Soma do saldo em conta dos clientes que saíram — mede o impacto financeiro real.
* **Cross-Sell (Venda Cruzada):** Estratégia consultiva e opcional de oferecer produtos complementares ao cliente atual para aumentar o vínculo e a retenção.

---

## 🤝 Contato | Let's Connect

* **Website:** [wias.com.br](https://wias.com.br)
* **Kaggle:** [kaggle.com/wagnerssouza](https://www.kaggle.com/wagnerssouza)
* **GitHub:** [github.com/WagnerSSouzaDC](https://github.com/WagnerSSouzaDC)
* **LinkedIn:** Wagner Silva de Souza
