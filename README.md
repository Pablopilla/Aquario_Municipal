# 🐠 Desafio Aquário Municipal de SP

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pablopilla/Desafio-Aquario-SP/blob/main/notebooks/Desafio_Aquario_SP.ipynb)
![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?logo=plotly&logoColor=white)

Análise estatística de dados operacionais do **Aquário Municipal de São Paulo**, relacionando **qualidade da água**, **visitação**, **ruído**, **ocorrências veterinárias** e **especificações dos tanques**, com foco em **bem-estar animal** e **otimização da operação**.

Importante: esta é uma simulação didática. Não se trata de auditoria realizada para um aquário real.

---

## 📌 Contexto

Case proposto pelo **Prof. Luyz Chiavini**, com bases de dados públicas no repositório [`ChiaviniK/case-aquario-dados`](https://github.com/ChiaviniK/case-aquario-dados).

O aquário monitora continuamente parâmetros como temperatura, oxigênio dissolvido, pH e amônia em quatro grandes recintos. Ao mesmo tempo, recebe um fluxo variável de visitantes ao longo da semana e em feriados. O desafio é usar estatística descritiva e correlação para responder:

- Os parâmetros da água estão dentro dos limites seguros para as espécies?
- A presença de público afeta o ruído e, por consequência, o estresse dos animais?
- Como a visitação se relaciona com a receita?

## 🗂️ Bases de dados

| Base | Formato | Conteúdo |
|------|---------|----------|
| `qualidade_agua` | CSV | Medições de temperatura, oxigênio dissolvido, pH e amônia por tanque |
| `visitacao_diaria` | CSV | Total de visitantes, nível médio de ruído (dB), tipo de dia e receita total (R$) |
| `tanques_recintos` | JSON | Nome do recinto e faixas seguras de temperatura, oxigênio, pH e limite de amônia |
| `ocorrencias_veterinarias` | JSON | Registros veterinários com índice de estresse (208 registros) |

**Tanques analisados:** `TQ-01-TUBARAO` · `TQ-02-RECIFE` · `TQ-03-PINGUIM` · `TQ-04-AMAZONIA`

## 🔎 Perguntas e resultados

### 1. Temperatura × Oxigênio Dissolvido
- Correlação de **r = −0,79** (forte e negativa).
- Quanto maior a temperatura, menor a solubilidade dos gases na água, o que reduz o oxigênio dissolvido disponível.
- Análise detalhada no tanque dos tubarões, com heatmap de correlação e gráfico de dispersão com regressão linear (OLS) e limites seguros de oxigênio (6,0 a 8,5 mg/L).

### 2. Visitantes × Ruído × Estresse
- Visitantes e ruído: **r = +0,9897**.
- Ruído e índice de estresse (208 registros veterinários): **r = +0,59**.
- Os resultados sustentam medidas de controle acústico, **sem comprovar que o ruído seja a única causa do estresse** (correlação não implica causalidade).
- Gráfico de eixo duplo com média de visitantes e ruído por dia da semana, comparando dias comuns com feriados.

### 3. Visitantes × Receita
- Covariância de aproximadamente **199,43 milhões**, valor que depende das unidades (pessoas × reais) e por isso não é comparável diretamente.
- Correlação de **r = +0,9958**, pois a correlação padroniza a covariância pelo produto dos desvios padrão e fica entre −1 e +1.
- Conclusão: associação linear positiva quase perfeita entre visitação e receita.

### 4. Tanques fora dos limites seguros
A base de qualidade da água foi cruzada com as especificações dos tanques (`merge`), e as faixas seguras, guardadas em dicionários, foram expandidas em colunas de mínimo e máximo. **Todos os quatro tanques** ultrapassaram os limites em pelo menos um parâmetro:

| Tanque | Temperatura | Oxigênio dissolvido | pH | Amônia |
|--------|:-----------:|:-------------------:|:--:|:------:|
| TQ-01-TUBARAO | 59 | 56 | 0 | 114 |
| TQ-02-RECIFE | 80 | 78 | 0 | 256 |
| TQ-03-PINGUIM | 0 | 14 | 0 | 36 |
| TQ-04-AMAZONIA | 9 | 48 | 0 | 110 |

*Valores indicam o número de medições fora da faixa segura.* O **TQ-02-RECIFE** concentra o maior volume de desvios. Um boxplot do oxigênio dissolvido por tanque, com os limites de cada recinto, ilustra a distribuição.

## 🛠️ Tecnologias

- **Python 3**
- **Pandas** e **NumPy** para manipulação e análise
- **Matplotlib** e **Seaborn** para heatmap de correlação
- **Plotly** (Express e Graph Objects) para gráficos interativos
- **Statsmodels** para a linha de tendência OLS
- **Google Colab** como ambiente de execução

## 🧭 Etapas da análise

1. Carga das quatro bases direto do GitHub
2. Análise exploratória (`.info()`, `.describe()`, `.head()`)
3. Correlação e covariância (`.corr()`, `.cov()`)
4. Cruzamento de bases (`pd.merge`) e expansão de faixas seguras
5. Contagem de medições fora dos limites por tanque
6. Visualizações interativas e conclusões por questão

## 📁 Estrutura do repositório

```
Desafio-Aquario-SP/
├── notebooks/
│   └── Desafio_Aquario_SP.ipynb
├── reports/
│   └── relatorio_executivo.pdf
├── requirements.txt
└── README.md
```

## ▶️ Como executar

**No Google Colab (recomendado):** clique no botão **Open in Colab** no topo deste README e execute as células em ordem. As bases são carregadas diretamente da internet, sem precisar baixar nada.

**Localmente:**

```bash
git clone https://github.com/Pablopilla/Desafio-Aquario-SP.git
cd Desafio-Aquario-SP
pip install -r requirements.txt
jupyter notebook notebooks/Desafio_Aquario_SP.ipynb
```

## 👥 Autores

Projeto desenvolvido em equipe.
Alvaro
Diogo
Leandro S1
Marcus M1
Pablo H
Lucilene
Silvana T
Lucas A2

## Créditos
Case e bases de dados: **Prof. Luyz Chiavini** · [`case-aquario-dados`](https://github.com/ChiaviniK/case-aquario-dados)
