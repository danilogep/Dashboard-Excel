# Excel — controle de qualidade e análise de sinistros

Planilha para conferir se a carga de dados fecha antes de interpretar um dashboard. O painel original foi preservado; um novo arquivo complementar separa entrada, cálculos, apresentação e rastreabilidade.

[Baixar o controle de qualidade](outputs/01a245a6-1868-7141-a6b8-1574541332f5/Controle-Qualidade-Datatran.xlsx) · [Dashboard original](Dashboard-Excel.xlsx)

![Painel real da planilha com filtros e reconciliação](outputs/01a245a6-1868-7141-a6b8-1574541332f5/controle-qualidade.png)

## O que foi implementado

- Filtros por UF e intervalo de meses, com validação e bloqueio de resultados quando o intervalo é inválido.
- SUMIFS calculados na aba Calculos; a aba Painel referencia diretamente esses resultados.
- Gráfico nativo de linha e indicadores de ocorrências, vítimas e preenchimento de BR/coordenadas.
- Reconciliação de linhas recebidas, aceitas e rejeitadas; conferência da soma dos agregados.
- Aba Fonte com arquivo, cobertura e SHA-256. Abas Base e Calculos editáveis e conferíveis.
- Pipeline Python determinístico com nove testes, CSV agregado para conferência e CI.

## Recorte e validação

Dados abertos da PRF, janeiro–agosto de 2025: 47.192 ocorrências, 3.974 óbitos, 54.163 pessoas feridas. Todas as linhas passaram pela validação; 110 não informam BR e permanecem nos totais. O filtro PB reconcilia 1.354 ocorrências. Fórmulas, estilo, impressão e filtros foram verificados no arquivo exportado; imagens são renderizações da planilha real. Não foi alegado teste de atualização do arquivo no Excel desktop.

```powershell
python -m pip install pytest
python -m pytest -q
python scripts/build_dataset.py
```

O script gera `data/qualidade.json` e `data/base-mensal-uf.csv`. Para atualizar a planilha, confira a carga, substitua os agregados da aba Base e atualize os números de origem, hash e cobertura na aba Fonte. O modelo aceita até 394 linhas agregadas (Base, linhas 7–400), um ano e meses 1–8; novos períodos exigem ajustar limites de validação e gráfico. Não há atualização automática nem conector Power Query neste arquivo complementar.

## Arquitetura e limites

CSV original → validação Python → agregação mensal por UF → Base → Calculos → Painel. A reconciliação global não muda com filtros, enquanto os indicadores mudam. Razões com denominador zero mostram `n.a.`. Mortes por 100 sinistros não representa risco por exposição ao tráfego. Dados históricos, sem vínculo institucional, clientes ou resultados comerciais atribuídos.

O arquivo `Dashboard-Excel.xlsx` mantém suas tabelas dinâmicas, segmentações e gráficos originais. O novo controle é complementar e usa fórmulas e gráfico nativo; não reescreve nem afirma atualizar o modelo original.

Fonte: [dados abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf).
