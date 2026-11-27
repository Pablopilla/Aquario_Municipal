
# 🌊 Case Analytics: Gestão de Qualidade da Água e Bem-estar Animal no Aquário

Este repositório contém o desenvolvimento de uma análise exploratória e diagnóstica de dados para um aquário moderno. O projeto integra dados de qualidade da água, visitação diária, ocorrências veterinárias e parâmetros operacionais de segurança de múltiplos tanques biológicos.

O principal objetivo é cruzar variáveis ambientais e operacionais para entender os gatilhos de estresse na fauna marinha e otimizar a experiência de visitação sem comprometer o ecossistema biológico.

---

## 📊 Estrutura das Bases de Dados

O projeto utiliza quatro conjuntos de dados principais carregados dinamicamente:

1. **Qualidade da Água (`qualidade_agua.csv`)**: Registros diários (manhã e tarde) de indicadores como Temperatura (°C), Oxigênio Dissolvido (mg/L), pH, Salinidade (ppt), Amônia (mg/L), Turbidez (ntu) e status do sistema de filtragem.
2. **Visitação Diária (`visitacao_diaria.csv`)**: Volume de visitantes, tipo de dia (útil, feriado, fim de semana), temperatura externa, nível de ruído médio (dB), ração consumida (kg) e receita total bruta (BRL).
3. **Tanques e Recintos (`tanques_recintos.json`)**: Metadados de cada recinto, incluindo bioma, volume, capacidade de animais, limites seguros de oxigênio/temperatura/pH e espécies principais.
4. **Ocorrências Veterinárias (`ocorrencias_veterinarias.json`)**: Histórico de incidentes médicos detalhando espécie afetada, sintomas, índice de estresse, gravidade, conduta adotada e condições ambientais no momento exato do registro.

---

## 📈 Principais Análises & Insights Desenvolvidos

* **Termodinâmica vs. Oxigenação**: Demonstração de que o aumento de temperatura está fortemente correlacionado de forma negativa com o oxigênio dissolvido, especialmente crítico no **Tanque de Tubarões (`TQ-01-TUBARAO`)**.
* **Impacto Sonoro da Visitação**: Correlação quase perfeita de **0.99** entre o volume de visitantes no final de semana e a elevação dos níveis de ruído ambiente (dB), o que se provou ser um dos grandes catalisadores de estresse para os animais.
* **Segurança Biológica (Distribuição de Oxigênio)**: Boxplots interativos mapeando a distribuição de oxigênio por tanque e confrontando os resultados com as zonas de segurança ideais ($>= 6.0$ mg/L) e de alerta.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

O projeto foi desenvolvido inteiramente em ambiente **Python 3** utilizando as seguintes bibliotecas de alto desempenho:

* **Manipulação de Dados**: `Pandas` e `NumPy`
* **Visualização Estática**: `Matplotlib` e `Seaborn`
* **Visualização Interativa**: `Plotly` (Express & Graph Objects) para gráficos dinâmicos

---

## 🚀 Como Executar o Projeto

1. **Clonar o Repositório**:
   ```bash
   git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
Instalar as dependências:
Executar o Notebook: Abra o notebook principal no Google Colab ou Jupyter Notebook e execute as células sequencialmente. As bases de dados são consumidas diretamente dos endpoints em nuvem, eliminando a necessidade de downloads manuais.


pip install pandas numpy matplotlib seaborn plotly

# Aquario_Municipal
