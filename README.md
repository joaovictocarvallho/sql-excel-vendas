# Vendas pela Internet – SQL Server + Excel

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-análise-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20andamento-yellow)

Projeto para transformar dados brutos de vendas em informações para análise, praticando ETL e consultas SQL sobre um data warehouse de exemplo.

## O que já foi feito

- View `VENDAS_INTERNET` que une a tabela fato de vendas pela internet (`FactInternetSales`) às dimensões de produto, subcategoria, categoria, cliente e território
- Campos: número e data do pedido, categoria, cliente, país, quantidade, custo e receita
- Filtro para o ano de 2013, para análise no Excel

## Estrutura

```
sql-excel-vendas/
├── PROJETO SQL_EXCEL GRAFICO.sql   # view VENDAS_INTERNET
└── SCRIPT-PROJETO/                 # scripts do projeto
```

## Próximos passos

- Ajustar a concatenação do nome do cliente (incluir espaço entre nome e sobrenome)
- Montar os gráficos no Excel e registrar os principais achados aqui

## Autor

João Victor Carvalho de Souza · [Currículo online](https://joaovictocarvallho.github.io) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-carvalho-de-souza-750ab81b8)
