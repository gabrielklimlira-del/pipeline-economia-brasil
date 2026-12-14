# Pipeline de Dados Econômicos do Brasil

## 1. Visão geral

Projeto de engenharia de dados desenvolvido no Databricks Free Edition, utilizando a arquitetura Medallion para ingestão, processamento, validação e disponibilização de dados econômicos do Banco Central do Brasil.

O projeto utiliza a taxa Selic como indicador econômico, contemplando o período de janeiro de 2024 a dezembro de 2025.

## 2. Objetivo de negócio

Disponibilizar dados estruturados e confiáveis para acompanhar a evolução da taxa Selic, permitindo responder às seguintes perguntas:

- Como a taxa Selic se comportou ao longo dos meses?
- Como a taxa Selic evoluiu entre os anos analisados?

## 3. Fonte de dados

- Fonte: Banco Central do Brasil (BCB).
- API: Sistema Gerenciador de Séries Temporais (SGS).
- Série: 432 — Meta da taxa Selic.
- Formato: JSON.
- Autenticação: não requerida.
- Período: 01/01/2024 a 31/12/2025.
- Total de registros no período analisado: 731.

Documentação da fonte:
https://dadosabertos.bcb.gov.br/

## 4. Tecnologias utilizadas

- Databricks Free Edition
- Python
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Databricks Bundles
- Databricks CLI
- Git e GitHub
- YAML
- API REST

## 5. Arquitetura

```mermaid
flowchart LR
    A[API Banco Central] --> B[Landing - JSON]
    B --> C[Bronze - Delta]
    C --> D[Silver - Delta]
    D --> E[Gold - Mensal]
    D --> F[Gold - Anual]
```

### Landing

Responsável pela extração parametrizada dos dados da API e armazenamento dos arquivos JSON em um volume do Unity Catalog.

A quantidade de registros recebidos da API é comparada com a quantidade armazenada.

### Bronze

Responsável pela leitura dos arquivos da Landing e persistência dos dados em tabelas Delta, preservando os valores originais.

O notebook utiliza o código da série econômica como parâmetro para determinar a origem e o destino dos dados.

### Silver

Responsável pela transformação, tipagem, validação e consolidação dos registros.

Utiliza um contrato de dados explícito, regras de qualidade e operações MERGE para controlar inserções e atualizações.

### Gold

Responsável pela disponibilização dos dados agregados para análise econômica.

Tabelas disponibilizadas:

- `economia_brasil.gold.selic_mensal`
- `economia_brasil.gold.selic_anual`

As tabelas são reconstruídas com CREATE OR REPLACE e reconciliadas com a camada Silver.

## 6. Organização do Unity Catalog

```text
economia_brasil/
├── bronze/
│   ├── landing (volume)
│   └── sgs_432
├── silver/
│   └── sgs_432
└── gold/
    ├── selic_mensal
    └── selic_anual
```

## 7. Contrato de dados da Silver

| Coluna | Tipo | Descrição |
|---|---|---|
| serie_id | INT | Código da série econômica |
| data | DATE | Data de referência da observação |
| valor | DECIMAL(18,6) | Valor do indicador econômico |
| versao_registro | STRING | Hash SHA-256 do valor da observação |

Todas as colunas possuem restrição NOT NULL.

## 8. Decisões técnicas

### Granularidade

Cada registro representa uma observação de uma série econômica em uma determinada data.

### Chave de negócio

Foi definida uma chave composta pelas colunas `serie_id` e `data`, permitindo identificar unicamente cada observação.

### Versionamento

Como a resposta utilizada da API não disponibiliza um campo de atualização dos registros, foi adotado um hash SHA-256 do valor da observação.

O hash permite identificar alterações no conteúdo, mas não estabelece uma ordem cronológica entre versões.

### Idempotência

A camada Silver utiliza MERGE para inserir novos registros e atualizar registros cujo hash tenha sido alterado.

Uma segunda execução do MERGE sobre os mesmos dados deve afetar zero registros. Essa condição é verificada automaticamente no notebook.

### Escopo dos dados

Todos os registros válidos recebidos da API são preservados.

Não são realizadas exclusões silenciosas. Caso sejam identificadas violações das regras de qualidade, o processamento é interrompido.

## 9. Qualidade dos dados

| Regra | Critério de violação | Ação |
|---|---|---|
| Validade das datas | Data nula após conversão | Interromper o Job |
| Validade dos valores | Valor nulo após conversão numérica | Interromper o Job |
| Unicidade | Repetição da chave composta | Interromper o Job |

Cada regra possui uma contagem de violações e uma validação automatizada.

Também são realizadas verificações de integridade entre as camadas e um teste de idempotência.

## 10. Resultados das validações

| Validação | Resultado |
|---|---|
| Registros recebidos da API | 731 |
| Registros na Landing | 731 |
| Registros na Silver | 731 |
| Datas inválidas | 0 |
| Valores inválidos | 0 |
| Chaves duplicadas | 0 |
| Registros excluídos | 0 |
| Registros afetados no segundo MERGE | 0 |
| Reconciliação Gold mensal | Sucesso |
| Reconciliação Gold anual | Sucesso |

A soma dos valores utilizada para reconciliação foi de 9266,500000, tanto na Silver quanto nas agregações Gold.

Essa soma é utilizada exclusivamente como controle de integridade, não representando uma taxa de juros acumulada.

## 11. Orquestração

O pipeline é orquestrado por um Job definido no arquivo `databricks.yml`, com parâmetros e dependências entre as tarefas.

```mermaid
flowchart LR
    A[Ingestão Landing] --> B[Bronze]
    B --> C[Silver]
    C --> D[Gold]
```

Parâmetros padrão:

| Parâmetro | Valor |
|---|---|
| serie | 432 |
| data_inicio | 01/01/2024 |
| data_fim | 31/12/2025 |

O Job foi validado, implantado e executado com sucesso em ambiente Serverless.

- Data da execução: 14/12/2026.
- Duração: 1 minuto e 25 segundos.
- Tarefas concluídas: 4 de 4.
- Status: Succeeded.

### Evidência da execução

![Execução bem-sucedida do pipeline no Databricks](docs/images/pipeline-execucao.png)

## 12. Estrutura do repositório

```text
pipeline-economia-brasil/
├── 01_ingestao_landing.ipynb
├── 02_bronze.ipynb
├── 03_silver.ipynb
├── 04_gold.ipynb
├── databricks.yml
└── README.md
```

## 13. Como executar

Pré-requisitos:

- Workspace Databricks configurado.
- Unity Catalog com os schemas e volume definidos na arquitetura.
- Databricks CLI configurada e autenticada.
- Acesso à API pública do Banco Central.

Na raiz do projeto, execute:

```bash
databricks bundle validate
databricks bundle deploy
databricks bundle run pipeline_economia_brasil
```

## 14. Limitações e melhorias futuras

- Ampliação do projeto para outros indicadores econômicos.
- Implementação de monitoramento de qualidade ao longo do tempo.
- Agendamento periódico das execuções.
- Construção de dashboards para análise dos indicadores.
- Implementação de histórico de versões das observações.

A implementação atual foi validada para a série 432, correspondente à meta da taxa Selic.
