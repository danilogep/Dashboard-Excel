# 🚔 Dashboard de Monitoramento Operacional - PRF 2025

![Dashboard Preview](./img/dashboard-full.png)

## 📌 Sobre o Projeto
Este projeto consiste no desenvolvimento de um **Dashboard Executivo Interativo** utilizando dados reais da Polícia Rodoviária Federal (PRF). O objetivo foi transformar dados brutos de sinistros de trânsito em informações visuais estratégicas para auxiliar na tomada de decisão e no monitoramento de rodovias.

O projeto simula um cenário real de Business Intelligence, onde foi necessário realizar desde a extração e tratamento dos dados (ETL) até a construção da interface final (Front-end) no Microsoft Excel.

---

## ⚙️ Tecnologias e Habilidades Aplicadas

* **Ferramenta:** Microsoft Excel (Advanced)
* **ETL & Limpeza de Dados:** Tratamento de erros de digitação, formatação de datas e padronização de texto.
* **Modelagem de Dados:** Criação de Tabelas Dinâmicas (Pivot Tables) interligadas.
* **Data Visualization:** Mapas Coropléticos, Gráficos de Tendência e Análise de Pareto.
* **UI/UX Design:** Desenvolvimento de layout "Dark Mode" com foco em contraste e legibilidade.
* **Interatividade:** Segmentação de Dados (Slicers) para filtragem geográfica.

---

## 🚀 Etapas do Desenvolvimento

### 1. Coleta e Tratamento de Dados (ETL)
A base de dados original (`datatran2025.csv`) continha registros brutos com problemas de codificação e formatação.
* **Importação:** Configuração de origem UTF-8 e delimitadores para estruturação correta das colunas.

### 2. Modelagem e Inteligência (Back-end)
Para garantir performance e estabilidade, os cálculos foram separados do visual.
* Criação da aba **"Calculos"** (oculta para o usuário final).
* Utilização da técnica de **Clonagem de Tabelas Dinâmicas**: Criação de tabelas "irmãs" a partir de uma fonte única. Isso garante que o filtro de Estado atue sobre os KPIs, Gráficos e Mapas simultaneamente, sem quebrar as conexões.
* Estruturação dos KPIs: Total de Acidentes, Vítimas Fatais e Feridos.

![Aba de Cálculos](./img/aba-calculos.png)

### 3. Visualização de Dados (Front-end)
O design foi pensado para um ambiente operacional (Dark Mode), utilizando as cores institucionais da PRF (Amarelo e Azul Marinho).

* **KPIs Dinâmicos:** Cartões conectados diretamente às células de cálculo.
* **Análise Geográfica:** Mapa do Brasil (Coroplético) destacando a densidade de acidentes por estado, utilizando uma tabela auxiliar ("ponte") para contornar limitações nativas de gráficos de mapa em tabelas dinâmicas.
* **Top 5 Causas:** Gráfico de barras para identificar os principais motivos de sinistros (Pareto).
* **Evolução Temporal:** Gráfico de linhas para monitoramento da tendência de acidentes ao longo da semana.

### 4. Interatividade
Implementação de um sistema de filtragem geográfica através de **Segmentação de Dados (Slicers)**.
* O usuário pode selecionar qualquer Estado (UF) e o dashboard recalcula instantaneamente todos os indicadores, gráficos e o mapa central.
* Customização de estilo do filtro para remover fundos e bordas, integrando os botões perfeitamente ao layout escuro.

![Interatividade](./img/interatividade.png)

---

## 💡 Resultados Obtidos
O painel permite responder perguntas de negócio em segundos, focando na análise regional:
* *Quais são os estados com maior índice de mortalidade?*
* *Qual a principal causa de acidentes em uma região específica (ex: Paraíba)?*
* *Como os acidentes se distribuem ao longo dos dias da semana naquele estado?*

Este projeto demonstra a capacidade de transformar dados complexos em uma interface limpa, intuitiva e pronta para apresentações executivas.

---

## 📞 Contato

**Danilo Gabriel Evangelista Pereira**
* https://www.linkedin.com/in/danilogep/
* danilo.gep@gmail.com
* https://github.com/danilogep