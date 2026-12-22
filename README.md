# Atendimento a reclamações por segmento

Formulários e fluxos de reclamação desenhados para cada linha de produto.

**Situação:** Em evolução · **Área:** Automação de processos

![Protótipo](tela.png)

## Problema
Um formulário genérico não coletava as informações que cada segmento precisa para analisar a reclamação.

## Solução
- Itens de catálogo por segmento, com perguntas próprias
- Dados do cliente consultados no ERP por widget
- Alçada de aprovação, amostragem de lote e negociação comercial em tarefas
- Termo de acordo de indenização como item dedicado
- Workflow específico por linha

## Como funciona
```mermaid
flowchart LR
  S[Segmento] --> I[Item específico] --> A[Alçada] --> T[Análise e amostragem] --> N[Acordo comercial]
```

## Tecnologias
Catálogo · Variable Sets · Catalog UI Policies · Workflow · Widget · Scripted REST API

## Neste repositório
- `prototipo.html`: protótipo navegável no navegador (baixe e abra)
- `regras.txt`: trecho resumido da técnica

> Projeto desenvolvido na Agro Amazônia. Telas recriadas para portfólio no padrão visual do ConectAA, com dados fictícios; trechos de código, quando há, foram reescritos e resumidos e não são o código de produção.
