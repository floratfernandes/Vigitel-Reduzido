# Tabagismo nas capitais brasileiras (2006–2024): tendência e associação com doenças crônicas e consumo abusivo de álcool segundo o Vigitel

MVP do módulo de **Análise de Dados e Boas Práticas** (pós-graduação em Análise de Dados, PUC-Rio): análise exploratória e pré-processamento, sem treinamento de modelos.

## Pergunta do trabalho

- **H1:** a proporção de fumantes entre adultos das capitais e do DF aumentou ou diminuiu entre 2006 e 2024?
- **H2:** ser fumante está associado a maior prevalência de hipertensão, diabetes e obesidade, inclusive dentro de faixas de idade?
- **H3:** o consumo abusivo de álcool é mais frequente entre fumantes?

## Conteúdo

| Arquivo | Descrição |
|---|---|
| `MVP_Vigitel_Reduzido.ipynb` | Notebook com todo o relatório (problema, dados, análise exploratória, decisões D1–D4, conclusões e checklist) |
| `vigitel_reduzido.csv` | Base reduzida (833.217 linhas e 24 colunas) usada pelo notebook, em repositório separado: https://github.com/floratfernandes/Vigitel-Reduzido |
|`orientacoes-vigitel-2006-2024.pdf` | Orientações do ministério da saúde sobre a utilização dos dados das pesquisas |
|`dicionario-vigitel-2006-2024.xlsxp` | Dicionário completo da pesquisa vigitel. Os códigos da cidade estão contidos nessa tabela|


## Como reproduzir

1. Abra o notebook no Google Colab (as bibliotecas usadas, pandas, numpy e matplotlib, já vêm instaladas).
2. Execute todas as células na ordem (Ambiente de execução > Executar tudo).

O notebook lê a base diretamente da URL do GitHub, sem arquivos locais nem credenciais:

```
https://raw.githubusercontent.com/floratfernandes/Vigitel-Reduzido/main/vigitel_reduzido.csv
```

Testado com Python 3.13, pandas 2.2.3, numpy 2.2 e matplotlib 3.10.

## Dados

- **Fonte:** Ministério da Saúde, SVSA/DAENT, [Vigitel](https://svs.aids.gov.br/daent/cgdnt/vigitel/), base harmonizada 2006–2024 com o fator de ponderação `pesorake2025` (sem a edição de 2022, que não existe). Obtida em 03/12/2026.
- **Recorte:** das 486 colunas do arquivo original, foram selecionadas 24 medidas em todas as edições. As colunas com dados pessoais do arquivo original (como telefone e CEP) não fazem parte da base publicada.
- **Ponderação:** todas as prevalências usam `pesorake2025`, calculadas dentro de cada edição, conforme as orientações do Ministério.
- O dicionário das variáveis está na seção 2.2 do notebook.

## Observações

- Os resultados são **associações** em dados autorreferidos e transversais; não indicam causa e não incluem intervalos de confiança.
- A etapa que gera a base reduzida a partir do arquivo original está documentada no notebook e fica desativada (`GERAR_BASE_REDUZIDA = False`), pois depende de arquivos locais.
