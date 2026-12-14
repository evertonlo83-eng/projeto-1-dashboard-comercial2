# Projeto 1 — Dashboard Comercial em Power BI

Dashboard comercial de uma distribuidora fictícia, construído em Power BI
para acompanhar faturamento, margem e meta por região, canal e produto.

## A base

- 2.000 vendas de janeiro a novembro de 2026
- Faturamento total: R$ 671.606,21
- Abas: Vendas (data, região, canal, produto, categoria, vendedor,
  quantidade, preço, custo e margem) e Metas (meta mensal de faturamento)

## O que o dashboard mostra

- **Visão Geral:** faturamento, margem %, ticket médio e % da meta
- Faturamento por mês, com meta como linha de referência
- Faturamento por região e por canal
- Top 5 produtos por faturamento
- Filtros por região, canal e categoria

## Medidas DAX

- Faturamento = SUM(Vendas[Valor Total (R$)])
- Margem Total = SUM(Vendas[Margem (R$)])
- Margem % = DIVIDE([Margem Total], [Faturamento])
- Ticket Médio = DIVIDE([Faturamento], SUM(Vendas[Quantidade]))
- Meta = SUM(Metas[Meta de Faturamento (R$)])
- % da Meta = DIVIDE([Faturamento], [Meta])

## Resultados (confirmados no dashboard em 11/12/2026)

- Faturamento: R$ 671.606,21
- Margem %: 40,83%
- Ticket Médio: R$ 9,64
- % da Meta: 54,03% (meta total: R$ 1.243.024,63)

## Conclusões de negócio

1. O Sudeste lidera o faturamento, com mais de R$ 300 mil (mais de 44% do total), seguido por Sul e Nordeste — Norte e Centro-Oeste vendem bem menos, então meta e esforço comercial precisam ser calibrados por região.
2. O Atacado concentra 58% do faturamento (R$ 392,2 mil) e o E-commerce só 12,09% — há dependência de um canal só e espaço para crescer o digital. E mesmo com margem saudável de 40,83%, a meta só foi atingida em 54,03%, então o gargalo é volume, não margem.

## Top 5 produtos por faturamento

| Produto | Faturamento (R$) |
|---|---:|
| Arroz Tipo 1 5kg | 100.247,40 |
| Café Torrado 500g | 96.786,90 |
| Shampoo 350ml | 74.574,50 |
| Papel Higiênico 12 rolos | 66.970,80 |
| Sabão em Pó 1kg | 63.429,30 |
| **Total Top 5** | **402.008,90 (59,86% do faturamento)** |

## Como abrir

Baixe o arquivo `Projeto-1-Dashboard-Comercial.pbix` e abra no
Power BI Desktop (gratuito). A base está em `base-vendas-projeto-1.xlsx`.

## Próximos passos

- Página de Detalhe: ranking de produtos, evolução mensal e tabela por região/vendedor
- Meta x realizado por região e revisão visual
- Publicação do dashboard e post no LinkedIn
