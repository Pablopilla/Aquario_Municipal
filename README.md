# 🦈 Auditoria Operacional | Aquário Municipal de São Paulo

> Diagnóstico de qualidade da água e bem-estar animal com **Python, Pandas e Estatística Aplicada**.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## 📌 Sobre o projeto

Case de análise de dados desenvolvido em equipe para a **Divisão de Biomonitoramento e Inteligência de Dados** do Aquário Municipal de São Paulo (cenário fictício de estudo).

**Objetivo:** identificar riscos à qualidade da água e ao bem-estar animal e propor intervenções que conciliem **segurança biológica** e **sustentabilidade financeira**.

O projeto analisa quatro bases de dados (qualidade da água, visitação diária, cadastro técnico dos recintos e ocorrências veterinárias) e entrega um **relatório executivo** com diagnóstico, respostas técnicas e plano de ação para a diretoria.

---

## 🔎 Principais resultados

| Evidência | Resultado | Direcionamento |
|---|---|---|
| Oxigenação inadequada | 4 de 4 recintos; **196 de 1.440** medições (13,61%) abaixo do mínimo | Intervenção ambiental prioritária |
| Temperatura fora da faixa | 3 de 4 recintos | Revisar termorregulação |
| Visitantes × ruído / receita | r = +0,9897 / +0,9958 | Gerir a concentração de público |
| Ruído × estresse animal | r = +0,59 | Atenuar exposição acústica |
| Temperatura × oxigênio | r = −0,79 (geral) / −0,93 (tubarões) | Monitoramento térmico integrado |

**Destaques:**
- 🌡️ Quanto maior a temperatura, menor o oxigênio dissolvido (menor solubilidade e maior demanda metabólica).
- 🐠 O recinto **Recife** teve a maior taxa de medições abaixo do mínimo (21,67%), seguido por **Tubarão** (15,56%), **Amazônia** (13,33%) e **Pinguim** (3,89%).
- 👥 Finais de semana concentram mais de 4.100 visitantes/dia, com ruído de ~74 dB, contra ~49–52 dB nos dias úteis.
- ⚠️ Correlação não implica causalidade: a análise é observacional e não atribui falhas a equipamentos sem inspeção.

---

## 📊 Visualizações

| Matriz de correlação (Tubarões) | Temperatura × Oxigênio (Tubarões) |
|:---:|:---:|
| ![Matriz de correlação](images/fig1_matriz_correlacao.png) | ![Temperatura x Oxigênio](images/fig2_temperatura_oxigenio.png) |

| Visitantes × Ruído por dia da semana | Oxigênio dissolvido por recinto |
|:---:|:---:|
| ![Visitantes e ruído](images/fig3_visitantes_ruido.png) | ![Boxplot de oxigênio](images/fig4_boxplot_oxigenio.png) |

---

## 🗂️ Dados

As bases são carregadas diretamente do repositório público do professor orientador:

| Base | Formato | Conteúdo |
|---|---|---|
| `qualidade_agua.csv` | CSV | 1.440 medições (4 recintos, 180 dias, 2 turnos): temperatura, oxigênio, pH, salinidade, amônia e turbidez |
| `visitacao_diaria.csv` | CSV | Visitantes, nível de ruído e receita por dia |
| `tanques_recintos.json` | JSON | Cadastro técnico e faixas seguras de cada recinto |
| `ocorrencias_veterinarias.json` | JSON | Ocorrências veterinárias e índice de estresse (208 registros) |

Fonte: [ChiaviniK/case-aquario-dados](https://github.com/ChiaviniK/case-aquario-dados)

---

## 🧪 Metodologia

1. **Carga e inspeção** das quatro bases (`info()`, `describe()`).
2. **Estatística descritiva** por variável e por recinto.
3. **Correlação de Pearson e covariância** entre variáveis numéricas.
4. **Análise por recinto**, comparando as medições com as faixas seguras do cadastro técnico (média geral não serve como limite universal, pois os biomas são distintos).
5. **Visualização** com Seaborn, Matplotlib e Plotly (heatmap, dispersão com regressão OLS, eixo duplo e boxplot).
6. **Recomendações** com plano de ação, cronograma e indicadores.

---

## ✅ Recomendações à diretoria

1. **Controle térmico:** inspeção de chillers e circulação, manutenção preventiva e alertas por recinto.
2. **Gestão de visitação e ruído:** agendamento por horário, limite de ocupação simultânea, incentivo a dias úteis e avaliação de isolamento acústico.
3. **Oxigenação automatizada:** sensores calibrados, alarmes e aeração preventiva com contingência.

O relatório completo traz responsáveis, cronograma (0–90 dias) e indicadores de acompanhamento.

---

## 🚀 Como executar

**Opção 1: Google Colab (recomendado)**

1. Abra o notebook no Colab.
2. Execute as células em ordem.

**Opção 2: Localmente**

```bash
# Clonar o repositório
git clone https://github.com/Pablopilla/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO

# Instalar as dependências
pip install pandas numpy matplotlib seaborn plotly statsmodels

# Executar o script ou abrir o notebook
python case_aquario.py
```

> 💡 O `statsmodels` é necessário para a linha de regressão (`trendline='ols'`) do Plotly.

---

## 📁 Estrutura do repositório

```
├── README.md
├── case_aquario.py                          # Código da análise (exportado do Colab)
├── Relatorio_Executivo_Aquario_Municipal.pdf # Relatório executivo completo
└── images/                                  # Figuras usadas neste README
```

---

## ⚠️ Limitações

- Análise observacional: não confirma falha de equipamento, duração dos desvios nem turnos críticos.
- Uma medição abaixo do limite biológico não é, necessariamente, um outlier estatístico.
- A conformidade de pH e a temperatura dos demais recintos foram validadas conforme as anotações do cadastro técnico.

---

## 👥 Equipe

Projeto desenvolvido em grupo no módulo **Ciência de Dados com Python, Pandas e Estatística Aplicada**.

| Integrante |
|---|
| Alvaro |
| Diogo |
| Leandro S1 |
| Marcus M1 |
| **Pablo H** |
| Lucilene |
| Silvana T |
| Lucas A2 |

**Orientador:** Prof. Luyz Chiavini

---

## 📬 Contato

**Pablo H.** | [LinkedIn](https://linkedin.com/in/pablohpp) | [GitHub](https://github.com/Pablopilla)
