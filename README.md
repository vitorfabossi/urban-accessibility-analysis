# Rota Prioritária · Acessibilidade urbana em São Paulo

Onde concentrar vistorias de acessibilidade quando a ausência de rampas é comum em toda a cidade? O projeto cruza infraestrutura de calçadas, renda e proximidade de escolas e unidades básicas de saúde nos 96 distritos de São Paulo.

## O que a análise encontrou

Apenas a ausência de rampas marcaria 16.657 setores. Desses, **2.531** ficaram entre os 10% de maior prioridade pelo índice composto. O recorte reduz a lista de locais a investigar e explicita os critérios de escolha.

| Distrito | Setores com índice | Parcela no décimo superior da cidade |
| --- | ---: | ---: |
| Brasilândia | 507 | 38,66% |
| Cidade Ademar | 539 | 31,17% |

Em Brasilândia, são 196 de 507 setores avaliados. O denominador é o total avaliado no próprio distrito. Consulte o [ranking dos 96 distritos](dados/ranking.csv).

## Como o índice funciona

1. O [notebook](analise.ipynb) integra as bases pelo setor censitário e trata valores suprimidos como ausentes. Dos 26.352 setores iniciais, 26.154 receberam índice.
2. Coordenadas projetadas e uma árvore de busca espacial permitem contar destinos em um raio de 1 km do centro de cada setor.
3. O índice combina posições percentuais de renda invertida (40%), barreiras urbanas (40%) e concentração de destinos (20%). O ranking mede a fração de setores de cada distrito que atingem o percentil 90 municipal.
4. A equipe usa correlação de Spearman, teste de Mann–Whitney e variação dos pesos para examinar associações e sensibilidade.

## Reprodução

Use Python 3.12 em ambiente isolado. Na raiz do projeto, execute os comandos abaixo e rode o notebook em ordem.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab analise.ipynb
```

Compare a coluna `pct_setores_top10` da tabela `ranking` com o CSV de referência, usando o nome do distrito como chave. As proporções coincidiram nos 96 distritos na reprodução local.

## Fontes e limites

O notebook documenta os links do Censo 2022 do IBGE, da SEDUC-SP e do GeoSampa. Os arquivos de equipamentos preservam apenas as coordenadas e, para saúde, o tipo de unidade.

A renda aproxima vulnerabilidade socioeconômica. Ela não estima a prevalência de deficiência. Distâncias em linha reta ignoram a rede viária, os pesos são escolhas analíticas e as associações territoriais não demonstram causalidade. O ranking orienta vistorias e não oferece navegação acessível em tempo real.

## Créditos

FIAP · Global Solution 2 · Grupo 2 · F., G. e V. Trabalho coletivo. Esta edição reúne o notebook da equipe, as bases da entrega final e o ranking de referência.
