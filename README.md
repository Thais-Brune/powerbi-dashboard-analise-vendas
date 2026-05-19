# powerbi-dashboard-analise-vendas

Este projeto foi desenvolvido como parte do desafio prático da DIO utilizando Power BI.

O objetivo foi replicar páginas do relatório disponibilizado no curso e criar uma terceira página personalizada com novos visuais e análises, aplicando conceitos de visualização de dados, organização de dashboards e construção de relatórios interativos no Power BI.

Objetivos do Projeto
Objetivo Geral

Desenvolver um relatório interativo no Power BI com foco em análise de vendas, lucro e desempenho por país e segmento.

## Objetivos Específicos
Replicar páginas do relatório original;
Criar uma terceira página personalizada;
Trabalhar com mapas e gráficos interativos;
Organizar os visuais de forma clara;
Aplicar boas práticas de visualização;
Publicar e compartilhar o relatório.
Tecnologias Utilizadas
Power BI Desktop
Power Query
DAX
GitHub
Microsoft PowerPoint

Desenvolvimento do Projeto
1. Importação dos Dados

Os dados foram importados para o Power BI utilizando o arquivo disponibilizado no GitHub do curso.

Etapas realizadas
Abrir o Power BI Desktop;
Selecionar:
Obter Dados → Excel;
Importar a base:
financials.xlsx;
Realizar tratamento dos dados no Power Query.

2. Tratamento dos Dados

Foram realizados ajustes como:

Correção de tipos de dados;
Renomeação de colunas;
Remoção de valores nulos;
Padronização de categorias.

3. Criação das Páginas do Relatório
Página 1

Replicação da primeira página apresentada no curso.

Conteúdo
KPIs de vendas;
Segmentações;
Gráficos de desempenho;
Indicadores financeiros.

Página 2

Replicação da segunda página do relatório.

Conteúdo
Análise temporal;
Comparativos;
Visualizações por produto e segmento.

Página 3 - Página Personalizada

A terceira página foi criada de forma personalizada conforme solicitado no desafio.

Visuais Criados
Visual Mapa 1
Objetivo

Apresentar:

Soma de Sales;
Soma de Units Sold;
Distribuição por país.
Configuração
Campo	Utilização
Country	Localização
Sales	Soma
Units Sold	Soma
Visual Mapa 2
Objetivo

Apresentar:

Soma de Profit por país.
Configuração
Campo	Utilização
Country	Localização
Profit	Soma
Visual de Pizza
Objetivo

Exibir o lucro por segmento.

Configuração
Campo	Utilização
Segment	Categoria
Profit	Soma
Organização dos Visuais

Foram aplicadas boas práticas de design e disposição dos elementos:

Alinhamento dos gráficos;
Padronização de cores;
Títulos claros;
Organização visual limpa;
Melhor distribuição dos espaços.
Dicas de Ferramenta (Tooltips)

Os gráficos foram configurados com informações adicionais ao passar o mouse:

País;
Lucro;
Total de vendas;
Quantidade vendida;
Segmento.
Publicação do Relatório

O relatório foi publicado no Power BI Service para compartilhamento online.

Compartilhamento no PowerPoint

O relatório foi exportado e compartilhado como suplemento no PowerPoint.

Medidas DAX Utilizadas
Total de Vendas
Total Sales = SUM(financials[Sales])
Total de Lucro
Total Profit = SUM(financials[Profit])
Total de Unidades Vendidas
Total Units Sold = SUM(financials[Units Sold])
Boas Práticas Aplicadas
Organização visual dos dashboards;
Uso correto de mapas;
Criação de medidas DAX;
Utilização de tooltips;
Padronização visual;
Separação de páginas por contexto.
Aprendizados Obtidos

Durante o desenvolvimento deste projeto foi possível aprender:

Criação de dashboards no Power BI;
Construção de mapas interativos;
Uso de gráficos de pizza;
Criação de medidas DAX;
Publicação de relatórios;
Organização de visuais;
Boas práticas em Business Intelligence.
Capturas de Tela


Conclusão

O projeto permitiu aplicar conceitos fundamentais de Power BI na criação de dashboards interativos e organizados.

Além da replicação das páginas do curso, foi possível desenvolver uma página personalizada com mapas e gráficos adicionais, fortalecendo habilidades em visualização de dados e Business Intelligence.

Projeto desenvolvido em Power BI com foco na criação de dashboards interativos para análise de vendas, lucro e desempenho por país e segmento. O relatório contém páginas replicadas do curso e uma página personalizada com mapas e gráficos adicionais, aplicando boas práticas de visualização, DAX e organização de dashboards.
