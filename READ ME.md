Excelente\! O material original sobre a Uber é um ótimo ponto de partida. Farei a adaptação para uma empresa do **setor financeiro (banco digital/fintech)**, que possui desafios de dados igualmente complexos, porém com naturezas distintas (risco, regulação, transações financeiras em vez de logística).

Manterei o mesmo nível de detalhamento, a estrutura dos três exercícios e adicionarei exemplos reais e específicos do setor financeiro, como o processamento de transações via Pix, análise de crédito e prevenção à lavagem de dinheiro (PLD/AML).

-----

# Exercício 1 — Autoavaliação de Maturidade Organizacional (DMBOK)

**Estudo de caso (público): Banco Digital Exemplo S.A.**

## Objetivo

Permitir que os participantes avaliem o nível de maturidade de gestão de dados em suas organizações.

## Instruções

Para cada domínio do DMBOK, avalie a organização numa escala de **1 a 5** (*1 = Inexistente/Ad hoc* … *5 = Otimizado*). Em seguida, gere um **gráfico radar** mostrando o perfil de maturidade.

## Domínios (DMBOK)

**Governança, Arquitetura, Modelagem, Armazenamento, Segurança, Integração, Documentos, Master Data, DW/BI, Metadados, Qualidade**

-----

## Avaliação estimada (Banco Digital Exemplo)

> **Aviso**: pontuações estimadas com base em práticas de mercado para bancos digitais e fintechs líderes (ex: Nubank, Inter, JP Morgan Tech). Não é um “score oficial” de uma empresa específica.

| Domínio | Nota (1–5) | Justificativa resumida (Setor Financeiro) |
|---|:--:|---|
| Governança | **5** | Forte cultura de risco, conformidade regulatória (BACEN, CVM) e privacidade (LGPD, Sigilo Bancário) são mandatórias. |
| Arquitetura | **4** | Arquitetura híbrida: *lakehouse* para analytics e ML, mas com forte dependência de sistemas transacionais (core bancário) legados. |
| Modelagem | **4** | Modelagem relacional madura em sistemas core (transações, contabilidade); padronização em andamento no ambiente analítico. |
| Armazenamento | **4** | Uso combinado de bancos de dados OLTP (para core) e *data lakehouse* (para visão 360, risco, marketing). |
| Segurança | **5** | Prioridade máxima. Controles de acesso granulares (RBAC/ABAC), criptografia ponta a ponta, tokenização (PCI-DSS), prevenção a fraudes. |
| Integração | **4** | Ingestão mista: CDC de sistemas legados (clientes, contas) e streaming em tempo real para eventos (Pix, cartões, logs de app). |
| Documentos | **3** | Gestão formal de contratos e documentos digitalizados (propostas, extratos), mas com desafios de integração com dados estruturados. |
| Master Data | **4** | Programa de MDM robusto para **Cliente (KYC)** e **Produto**, essencial para risco, CRM e relatórios regulatórios. "Visão Única do Cliente" é um objetivo central. |
| DW/BI | **5** | Plataformas de BI consolidadas para relatórios regulatórios e de negócio; autoatendimento (self-service) em franca expansão. |
| Metadados | **4** | Catálogo de dados implementado para apoiar governança e conformidade, com linhagem de dados para relatórios críticos (ex: Basiléia). |
| Qualidade | **4** | Framework de Qualidade de Dados focado em domínios críticos (cliente, crédito, transacional) para garantir precisão em modelos e relatórios. |

-----

## Gráfico radar (descrição)

O gráfico radar para um banco digital refletiria pontos fortes e quase máximos em **Governança, Segurança e DW/BI**, que são a base da confiança e da operação no setor financeiro. Domínios como **Arquitetura, Integração e MDM** apareceriam como muito maduros (nota 4), indicando um trabalho avançado, mas com a complexidade de integrar sistemas novos e legados. A área de **Documentos** seria o ponto com menor maturidade, representando o desafio contínuo de extrair valor de dados não estruturados.

-----

# Exercício 2 — Mapeamento do Ciclo de Vida dos Dados (DMBOK)

**Estudo de caso (público): Banco Digital Exemplo S.A.**

## Objetivo

Aplicar o conceito de **ciclo de vida dos dados** do DMBOK a um cenário real, descrevendo **atividades, tecnologias, desafios, KPIs e melhorias** em cada fase.

## Cenário

Um banco digital coleta e usa dados de **clientes**, **produtos (contas, cartões, investimentos)**, **transações financeiras** e **interações**. Há também dados de **risco/conformidade** e **metadados**.

### Escopo de dados (exemplos)

  - **Clientes:** dados cadastrais (KYC), documentos, biometria facial, perfil de investidor (suitability), consentimentos.
  - **Produtos:** contas, saldos, limites de cartão, apólices de seguro, carteira de investimentos.
  - **Transações:** PIX, TED/DOC, pagamentos de boletos, compras no cartão (online/físico), investimentos/resgates.
  - **Interações:** logs de app/website, atendimentos via chat/voz, engajamento em campanhas de marketing.
  - **Risco & Conformidade:** score de crédito, alertas de fraude, dados para PLD (Prevenção à Lavagem de Dinheiro), histórico de endividamento (SCR).
  - **Metadados:** esquemas de APIs, linhagem de relatórios regulatórios, donos, classificação de sensibilidade (sigilo bancário).

-----

## Visão geral do fluxo

```mermaid
flowchart LR
  A[Coleta] --> B[Armazenamento]
  B --> C[Processamento]
  C --> D[Uso/Consumo]
  D --> E[Retenção & Descarte/Anonimização]
  classDef ctrl fill:#f4f4f4,stroke:#999,color:#333;
  X((Controles Transversais:\nGovernança, Qualidade, Segurança/Privacidade, Metadados, Arquitetura)):::ctrl
  A -.-> X
  B -.-> X
  C -.-> X
  D -.-> X
  E -.-> X
```

> Fases: **Coleta → Armazenamento → Processamento → Uso/Consumo → Retenção & Descarte/Anonimização**.
> Controles transversais DMBOK: **Governança, Qualidade, Segurança/Privacidade, Metadados, Arquitetura**.

-----

## 1\) Coleta

**Objetivo:** adquirir dados com validação rigorosa (KYC), segurança e consentimento explícito.

**Atividades**

  - Onboarding digital: captura de documentos e biometria via SDKs mobile.
  - APIs de transações: recebimento de eventos de Pix, autorizações de cartão (via adquirentes), ordens de investimento.
  - **Gestão de consentimento (LGPD)**: granularidade por finalidade (ofertas, compartilhamento com parceiros).
  - Validação de identidade em bureaus de crédito e fontes públicas (KYC/AML).

**Tecnologias (exemplos)**

  - **Streaming/Filas:** Kafka (padrão para eventos financeiros) · **CDC:** Debezium para core bancário.
  - **APIs:** REST/gRPC, APIs de Open Finance · **Observabilidade:** OpenTelemetry.
  - **Esquemas/Contratos:** Avro/Protobuf + *schema registry*.

**Qualidade & Governança**

  - *Data contracts* para eventos críticos (ex: `pix.transaction.received`).
  - Catálogo de campos com **classificação de sigilo bancário**, **finalidade** e **prazo de retenção regulatório**.

**KPIs sugeridos**

  - Taxa de aprovação automática no onboarding (KYC); latência p99 de processamento de Pix; % de transações com `schemaId` válido.

**Riscos/Desafios & Mitigações**

  - **Fraude no cadastro:** validação multi-fator (biometria, checagem de documentos, geolocalização).
  - **Dados sensíveis expostos:** *privacy by design* (não coletar dados desnecessários, tokenizar na entrada).

**Melhorias recomendadas**

  - Plataforma de **Open Finance** para ingestão segura de dados de outras instituições com consentimento do cliente.

-----

## 2\) Armazenamento

**Objetivo:** persistir dados com segurança, conformidade (PCI-DSS) e performance.

**Atividades**

  - *Landing* de dados brutos em *data lake*; estruturação em camadas bronze/silver/gold (*lakehouse*).
  - **Criptografia em repouso e em trânsito** (mandatório); segregação de ambientes (PROD/DEV).
  - **Tokenização** de dados de cartão de crédito (PAN) para conformidade com PCI-DSS.

**Tecnologias (exemplos)**

  - **Data Lake/Lakehouse:** Apache Hudi/Delta Lake sobre S3/GCS.
  - **Bancos OLTP:** PostgreSQL/Oracle/SQL Server para o core bancário.
  - **Catálogo:** Hive/Glue + portal de metadados (ex: Amundsen, DataHub).

**Qualidade & Governança**

  - Controle de acesso **baseado em papéis (RBAC)** por função (ex: Analista de Crédito, Agente de Atendimento).
  - Checagens automáticas de **consistência** (débito/crédito) e **integridade** referencial.

**KPIs sugeridos**

  - Custo de armazenamento por cliente ativo; SLA de disponibilidade dos sistemas críticos; tempo de recuperação de desastres (RTO/RPO).

**Riscos/Desafios & Mitigações**

  - **Vazamento de dados:** Criptografia forte, mascaramento de dados em ambientes não-produtivos, auditorias de acesso.
  - **Corrupção de dados transacionais:** uso de tabelas com *write-ahead log* e formatos transacionais (Hudi/Delta).

**Melhorias recomendadas**

  - Implementação de **Data Mesh**, com domínios de dados (ex: Clientes, Cartões, Crédito) gerenciando seus próprios produtos de dados.

-----

## 3\) Processamento

**Objetivo:** transformar dados brutos em insights para risco, CRM e relatórios.

**Atividades**

  - ETL/ELT para construir a **Visão 360 do Cliente**, consolidando dados de múltiplos produtos.
  - **Engenharia de features** para modelos de crédito, fraude e propensão a churn.
  - Processamento em tempo real para **detecção de anomalias/fraudes** em transações.
  - Geração de relatórios batch para o **Banco Central (BACEN)**.

**Tecnologias (exemplos)**

  - **Engines:** Spark/Flink · **Orquestração:** Airflow.
  - **Realtime analytics:** Flink SQL, Pinot/Druid para monitoramento de transações.
  - **Feature Store:** Feast/Tecton para consistência online/offline.

**Qualidade & Governança**

  - Testes de qualidade de dados (ex: Great Expectations) aplicados em pipelines críticos.
  - **Linhagem de dados** ponta a ponta, essencial para auditoria de relatórios regulatórios.

**KPIs sugeridos**

  - Latência fim-a-fim (transação → feature de fraude disponível); % de sucesso dos jobs de relatórios regulatórios; custo de processamento por cliente.

**Riscos/Desafios & Mitigações**

  - **Modelos de risco desatualizados:** monitoramento de *drift* de modelo e retreino automático.
  - **Inconsistência de dados entre sistemas:** MDM forte e criação de fontes de verdade (tabelas "gold").

**Melhorias recomendadas**

  - Plataforma de **dados sintéticos** para acelerar o desenvolvimento de modelos sem expor dados de clientes.

-----

## 4\) Uso / Consumo

**Objetivo:** Democratizar o acesso aos dados para decisões de negócio, personalização e conformidade.

**Atividades**

  - *Dashboards* para monitoramento de risco de crédito, funil de aquisição e saúde financeira do negócio.
  - **Modelos de Machine Learning** em produção: aprovação de crédito, recomendação de produtos, detecção de fraude, alertas de PLD.
  - APIs de dados para consumo interno (ex: app exibindo extrato consolidado).

**Tecnologias (exemplos)**

  - **BI:** Looker/Tableau/Power BI · **Serving:** APIs REST/gRPC, Redis.
  - **Experimentação:** plataforma de testes A/B para ofertas e UX do app.

**Qualidade & Governança**

  - Selo **"Certificado"** para conjuntos de dados usados em relatórios regulatórios.
  - **Glossário de negócios** e camada semântica (dbt, LookML) para garantir consistência nas métricas.
  - Revisões periódicas de acesso (Access Reviews).

**KPIs sugeridos**

  - Adoção de dashboards (usuários ativos); Acurácia dos modelos de fraude (AUC/Recall); *time-to-market* para novos produtos de dados.

**Riscos/Desafios & Mitigações**

  - **Decisões baseadas em dados incorretos:** processo de certificação de dados e donos de métricas bem definidos.
  - **Uso indevido de dados sensíveis:** políticas de mascaramento e controle de acesso em nível de coluna/linha.

**Melhorias recomendadas**

  - **Marketplace de Dados Interno**, onde times podem descobrir e consumir produtos de dados de outros domínios via APIs.

-----

## 5\) Retenção & Descarte (inclui Anonimização)

**Objetivo:** Cumprir com os prazos de retenção regulatórios e atender aos direitos dos titulares (LGPD).

**Atividades**

  - Políticas de retenção baseadas nas exigências do **BACEN (mínimo 5 a 10 anos)** e da Receita Federal.
  - Pipelines para exclusão de dados de marketing após revogação de consentimento, respeitando a retenção legal dos dados transacionais.
  - Processo de **anonimização** para criação de datasets para análise histórica e estudos de mercado.

**Tecnologias (exemplos)**

  - **Orquestração de privacidade:** jobs agendados em Airflow para aplicar políticas de retenção.
  - **Anonimização:** técnicas como k-anonimato e privacidade diferencial.

**Qualidade & Governança**

  - **Log de auditoria** de todas as atividades de descarte e anonimização.
  - Catálogo de dados com os **prazos de retenção** e a **base legal** para cada tipo de dado.

**KPIs sugeridos**

  - Tempo médio para atender solicitações de titulares (LGPD); % de datasets com política de retenção definida e aplicada.

**Riscos/Desafios & Mitigações**

  - **Conflito entre LGPD (direito à exclusão) e BACEN (dever de guarda):** documentação jurídica clara que define quais dados podem e não podem ser excluídos.
  - **Re-identificação em dados anonimizados:** uso de técnicas robustas e avaliação de risco de privacidade.

**Melhorias recomendadas**

  - Automação da classificação de dados e aplicação de políticas de retenção via *tags* no catálogo de metadados.

-----

## Controles transversais (DMBOK)

  - **Governança:** comitê de dados com representantes de Risco, Compliance, Negócios e Tecnologia.
  - **Qualidade:** SLOs para dados críticos, como "saldo de conta corrente deve ter no máximo 1 segundo de atraso".
  - **Segurança/Privacidade:** *Chief Information Security Officer* (CISO) e *Data Protection Officer* (DPO) com papéis bem definidos.
  - **Arquitetura:** Padrões para "secure by design" e "privacy by design" em todos os novos projetos.

-----

# Exercício 3 — Modelagem Dimensional Prática (DMBOK)

**Cenário:** Análise de transações de cartão de crédito para um banco digital.

> **Entrega:** identificar **fatos** e **dimensões**, desenhar o **diagrama estrela**, especificar **atributos/métricas**, e escrever **DDL** das tabelas principais.

-----

## 1\) Requisitos analíticos

  - Análises de gastos por **período** (dia/mês), **região** (cidade/país da compra), **categoria do estabelecimento** (MCC - Merchant Category Code) e **perfil do cliente**.
  - Indicadores principais: **valor total gasto**, **quantidade de transações**, **valor de cashback**, **taxa de intercâmbio**, **transações negadas** e **identificação de fraude**.

-----

## 2\) Definição do grão (grain)

  - **Fato Principal — `fct_transaction`**: **1 linha por transação de cartão autorizada**.
  - *Opcional*: uma segunda tabela fato para transações negadas (`fct_authorization_attempt`).

-----

## 3\) Dimensões (conformes)

### 3.1 `dim_date` (calendário)

*Idêntica ao exemplo anterior, pois é universal.*

### 3.2 `dim_customer` (SCD2)

Cliente dono do cartão. Chave `customer_sk`.
Atributos: `customer_nk`, `segmento_cliente` (ex: Varejo, Alta Renda), `faixa_etaria`, `cidade`, `estado`, `data_abertura_conta`, **SCD2:** `effective_from`, `effective_to`, `is_current`.

### 3.3 `dim_card` (SCD1)

O cartão específico usado na transação. Chave `card_sk`.
Atributos: `card_nk` (hash do número do cartão), `card_type` (Crédito, Débito, Múltiplo), `card_brand` (Visa, Master, Elo), `card_level` (Gold, Platinum, Black), `status` (Ativo, Bloqueado).

### 3.4 `dim_merchant` (conforme)

Estabelecimento onde a compra foi realizada. Chave `merchant_sk`.
Atributos: `merchant_name`, `mcc_code` (Merchant Category Code), `mcc_description` (ex: Restaurantes, Supermercados, Cias Aéreas), `online_flag`.

### 3.5 `dim_location` (papéis múltiplos)

Localização da transação.
Atributos: `country`, `state`, `city`.

### 3.6 Dimensão degenerada (DD)

`transaction_id`, `authorization_code` (ficam na tabela fato).

-----

## 4\) Métricas do fato `fct_transaction`

  - **`transaction_amount_brl`** (valor da transação em Reais).
  - **`interchange_fee_amount`** (taxa de intercâmbio recebida).
  - **`cashback_amount`** (valor de cashback gerado).
  - **`is_fraudulent_flag`** (1 se a transação foi classificada como fraude, 0 caso contrário).
  - **`transactions_cnt`** (sempre = 1).

-----

## 5\) Diagrama estrela (Mermaid)

```mermaid
erDiagram
  DIM_DATE      ||--o{ FCT_TRANSACTION : transaction_date
  DIM_CUSTOMER  ||--o{ FCT_TRANSACTION : customer
  DIM_CARD      ||--o{ FCT_TRANSACTION : card
  DIM_MERCHANT  ||--o{ FCT_TRANSACTION : merchant
  DIM_LOCATION  ||--o{ FCT_TRANSACTION : location

  DIM_DATE {
    int date_sk PK
    date date
    int year
    int month
    int day
  }

  DIM_CUSTOMER {
    long customer_sk PK
    string customer_nk
    string segmento_cliente
    string cidade
    date effective_from
    date effective_to
    boolean is_current
  }

  DIM_CARD {
    long card_sk PK
    string card_nk
    string card_type
    string card_brand
    string status
  }

  DIM_MERCHANT {
    int merchant_sk PK
    string merchant_name
    string mcc_code
    string mcc_description
  }

  DIM_LOCATION {
    int location_sk PK
    string country
    string city
  }

  FCT_TRANSACTION {
    long transaction_sk PK
    int transaction_date_sk FK
    long customer_sk FK
    long card_sk FK
    int merchant_sk FK
    int location_sk FK
    string transaction_id
    string authorization_code
    decimal transaction_amount_brl
    decimal interchange_fee_amount
    decimal cashback_amount
    int is_fraudulent_flag
    int transactions_cnt
  }
```

-----

## 6\) DDL das tabelas principais (PostgreSQL)

```sql
CREATE SCHEMA IF NOT EXISTS dw;

-- Dimensão Cliente (SCD2)
CREATE TABLE IF NOT EXISTS dw.dim_customer (
  customer_sk       bigserial PRIMARY KEY,
  customer_nk       text NOT NULL,
  segmento_cliente  text,
  cidade            text,
  estado            text,
  data_abertura_conta date,
  effective_from    date NOT NULL,
  effective_to      date NOT NULL,
  is_current        boolean NOT NULL DEFAULT true
);
CREATE INDEX IF NOT EXISTS idx_dim_customer_nk ON dw.dim_customer(customer_nk, is_current);

-- Dimensão Cartão
CREATE TABLE IF NOT EXISTS dw.dim_card (
  card_sk           bigserial PRIMARY KEY,
  card_nk           text NOT NULL, -- hash do número do cartão
  card_type         text, -- Crédito, Débito
  card_brand        text, -- Visa, Master
  card_level        text, -- Gold, Platinum
  status            text
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_dim_card_nk ON dw.dim_card(card_nk);

-- Dimensão Estabelecimento (Merchant)
CREATE TABLE IF NOT EXISTS dw.dim_merchant (
  merchant_sk       serial PRIMARY KEY,
  merchant_name     text,
  mcc_code          text,
  mcc_description   text,
  online_flag       boolean
);

-- Fato Transação
CREATE TABLE IF NOT EXISTS dw.fct_transaction (
  transaction_sk          bigserial PRIMARY KEY,
  -- Foreign Keys
  transaction_date_sk     int NOT NULL REFERENCES dw.dim_date(date_sk),
  customer_sk             bigint NOT NULL REFERENCES dw.dim_customer(customer_sk),
  card_sk                 bigint NOT NULL REFERENCES dw.dim_card(card_sk),
  merchant_sk             int NOT NULL REFERENCES dw.dim_merchant(merchant_sk),
  location_sk             int NOT NULL REFERENCES dw.dim_location(location_sk),
  -- Degenerate Dimensions
  transaction_id          text NOT NULL,
  authorization_code      text,
  -- Métricas
  transaction_amount_brl  numeric(18,2) NOT NULL,
  interchange_fee_amount  numeric(18,4),
  cashback_amount         numeric(18,2) DEFAULT 0,
  is_fraudulent_flag      int NOT NULL DEFAULT 0, -- 0 ou 1
  transactions_cnt        int NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX IF NOT EXISTS uq_fct_transaction_id ON dw.fct_transaction(transaction_id);
CREATE INDEX IF NOT EXISTS idx_fct_transaction_date ON dw.fct_transaction(transaction_date_sk);
```

-----

## 7\) Exemplos de consultas

```sql
-- Gasto total por categoria de estabelecimento (MCC) no último mês
SELECT
  m.mcc_description,
  SUM(f.transaction_amount_brl) AS total_spent
FROM dw.fct_transaction f
JOIN dw.dim_merchant m ON m.merchant_sk = f.merchant_sk
JOIN dw.dim_date d ON d.date_sk = f.transaction_date_sk
WHERE d.date >= date_trunc('month', current_date - interval '1 month')
  AND d.date <  date_trunc('month', current_date)
GROUP BY 1
ORDER BY 2 DESC;

-- Análise de fraude por segmento de cliente
SELECT
  c.segmento_cliente,
  COUNT(f.transactions_cnt) as total_transactions,
  SUM(f.is_fraudulent_flag) as fraudulent_transactions,
  (SUM(f.is_fraudulent_flag) * 100.0 / COUNT(f.transactions_cnt)) as fraud_rate_pct
FROM dw.fct_transaction f
JOIN dw.dim_customer c ON c.customer_sk = f.customer_sk AND c.is_current = true
GROUP BY 1
ORDER BY 4 DESC;
```