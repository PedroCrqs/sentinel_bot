# sentinel_bot

**Plataforma Orientada a Eventos de Inteligência de Mercado Imobiliário — Ingestão WhatsApp, NLP Determinístico Local (spaCy + Ontologia RJ), Matching em Grafo Neo4j 5.26, RabbitMQ e Sincronização de Inventário Próprio.**

[🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### Visão Geral

O **sentinel_bot** é o motor de inteligência comercial e cruzamento automático de oportunidades do ecossistema imobiliário **Majesto** (Rio de Janeiro).

No mercado imobiliário de alto volume, centenas de mensagens não estruturadas de compradores (*demandas*) e vendedores (*ofertas*) circulam diariamente em grupos de corretores no WhatsApp, carregadas de jargões regionais, abreviações e ruído. O `sentinel_bot` monitora continuamente esses grupos, filtra duplicidades e corretores internos na borda, extrai mais de 30 atributos estruturados via **NLP determinístico local** (sem custo de APIs de LLM), projeta todo o mercado em um **grafo de conhecimento no Neo4j**, cruza demandas contra ofertas de parceiros e contra a carteira própria sincronizada do PostgreSQL, e entrega alertas qualificados em tempo real via WhatsApp.

---

### Papel no Ecossistema Majesto

O `sentinel_bot` opera integrado ao mesmo banco **PostgreSQL 16** do `imoveis-database`, consumindo `public.imoveis` como fonte única de verdade (*ground truth*) para imóveis próprios sem jamais alterar o schema do sistema de origem:

- **`imoveis-database`:** Fornece `public.imoveis` (`bairros`, `condominios`, `proprietarios`), consumido por uma **Camada Anticorrupção** (`inventory_adapter.py`) e sincronizado de forma incremental via hash **SHA-256** (`inventory_sync_worker.py`). Imóveis próprios são sempre identificados exclusivamente como `"Majesto (Imóvel Próprio)"` (`system:majesto`).
- **`wpp-scheduler` & `site-de-parcerias`:** Enquanto o `wpp-scheduler` realiza a divulgação ativa (*outbound*) e o `site-de-parcerias` serve a vitrine B2B, o `sentinel_bot` fecha o ciclo *inbound*, capturando demandas ativas do mercado e priorizando o encontro entre compradores externos e o estoque disponível da Majesto.

---

### Arquitetura e Fluxo de Dados

A versão `2.0` consolidou uma **Arquitetura Orientada a Eventos (EDA)** composta por **4 serviços desacoplados** (2 em Node.js e 2 em Python), conectados por **RabbitMQ**, **PostgreSQL** e **Neo4j**, mais um radar analítico em **Streamlit**:

```mermaid
flowchart LR
    WPP_IN["Grupos WhatsApp de Corretores"] --> COL["sentinel-collector (Node.js + whatsapp-web.js)"]
    COL -->|"raw_messages + ad_hash (90d)"| PG[("PostgreSQL 16")]
    COL -->|"AMQP raw_messages"| RMQ{{"RabbitMQ (Filas Duráveis)"}}
    RMQ -->|"prefetch=1"| ENG["sentinel-engine (Python: spaCy + Regras + Neo4j)"]
    PG -->|"public.imoveis (Read-Only ACL)"| SYNC["sentinel-inventory-sync (Python: SHA-256 Diff)"]
    SYNC -->|"MERGE self-offer:id"| NEO[("Neo4j 5.26 (Grafo de Conhecimento)")]
    ENG <-->|"Projeção + Matching Cypher v2"| NEO
    ENG -->|"opportunities (JSONB)"| PG
    ENG -->|"AMQP opportunities_queue"| RMQ
    RMQ -->|"Claim Atômico PENDING→SENDING"| EGR["sentinel-egress (Node.js + whatsapp-web.js)"]
    EGR -->|"Imóvel Próprio (Sem Limite)"| DM["DM Prioritária Majesto"]
    EGR -->|"Parcerias (Limite Horário)"| GRP["Grupo de Oportunidades"]
    NEO -.->|"Consulta Visual"| ST["Radar Streamlit (app.py)"]
```

#### Estrutura do Repositório

```text
sentinel_bot/
├── ecosystem.config.js                 # Manifesto PM2 dos 4 serviços desacoplados
├── docker-compose.neo4j.yml            # Container Neo4j 5.26.0-community com volume persistente
├── app.py                              # Radar visual de oportunidades em Streamlit sobre Neo4j
├── docs/                               # Contratos de sincronização de inventário e roadmap EDA
├── infra/neo4j/                        # 5 constraints de unicidade e scripts de higiene do grafo
├── migrations/                         # 4 migrações SQL aditivas e não-destrutivas (001–004)
├── wpp-collector/                      # Serviço Node.js de ingestão, dedup MD5 90d e resolução @lid
├── wpp-egress/                         # Serviço Node.js de claim atômico, roteamento e rate limiting
└── intel-engine/
    ├── engine.py                       # Consumidor RabbitMQ + daemon de limpeza (ciclo 6h)
    ├── classifier.py / classifier_rules.py # Classificador determinístico (buying / selling / useless)
    ├── normalizer.py                   # Extrator imobiliário (~1.065 linhas, 30+ atributos)
    ├── data/entities.json              # Ontologia imobiliária do Rio de Janeiro
    ├── graphs/neo4j_client.py          # Projeção em grafo + motor de matching/scoring Cypher v2
    ├── database.py                     # Pool psycopg2 e persistência de oportunidades
    ├── inventory_adapter.py            # Camada Anticorrupção sobre public.imoveis
    ├── inventory_sync.py / _worker.py  # Motor de snapshot/diff SHA-256 e worker periódico (300s)
    ├── cleaner.py / backfill_history.py / purge_user.py # Ciclo de vida, backfill 90d e expurgo
    └── tests/                          # Suíte unittest com 9 arquivos e 96 testes
```

#### 1. Ingestão e Deduplicação na Borda (`wpp-collector`)

- Escuta exclusivamente conversas de grupo (`chat.isGroup`) e filtra mensagens de corretores internos já na entrada (`BLOCKED_IDS` e filtro de identidade/nome interno), impedindo ruído de auto-ingestão.
- Calcula `ad_hash = MD5(normalizeText(body))` (normalização Unicode `NFD`, remoção de emojis, pontuação e espaçamento) verificado contra um cache deslizante de **90 dias** pré-carregado do PostgreSQL.
- Resolve identidades `@lid` em **4 estágios** (`@c.us` → `contact.number` → `getContactLidAndPhone` → extração regex de telefones/links `wa.me/` no corpo do texto com fallback DDD 21).
- Persiste o evento em `public.raw_messages` (`ON CONFLICT (message_id) DO NOTHING`) e publica `{ message_id }` na fila durável `raw_messages`.

#### 2. Classificação e Extração NLP Determinística (`intel-engine`)

- **Classificador (`classifier.py` + `classifier_rules.py`):** Combina `spaCy` (`pt_core_news_lg`) com pontuação ponderada por fronteira de palavra (`\b`), descartando imediatamente mensagens curtas, locações, leilões, praças fora de atuação (ex.: Goiânia, Balneário Camboriú, Salvador, Niterói/São Gonçalo) e catálogos multi-imóvel (`>= 3` preços distintos). Um higienizador de *copywriting* remove frases publicitárias (`"para quem busca"`, `"sua busca acabou"`) antes de avaliar intenção de compra.
- **Ontologia Imobiliária do Rio de Janeiro (`data/entities.json`):** Reúne 5 tipologias, 67 bairros, 57 aliases canônicos, 210 mapeamentos de sub-bairros/condomínios para bairros-pai, 2 zonas (`ZONA SUDOESTE` e `ZONA SUL`), 249 condomínios, 121 aliases condominiais, 7 macrogrupos condominiais (`BLUE`, `ABM`, `CIDADE JARDIM`, `BARRA BONITA`, `PONTAL OCEANICO`, `VILLAS DA BARRA`, `AROAZES`), 85 ruas mapeadas para bairros e 34 ruas mapeadas para os Postos 2–6 de Copacabana.
- **Extração de 30+ Atributos (`normalizer.py`):** Interpreta preços em múltiplos formatos (`R$`, `800k`, `800 mil`, `1.8M`, descontos `"de X por Y"` priorizando o valor final e ignorando linhas de condomínio/IPTU/foro/laudêmio), faixas de quartos (incluindo plantas revertidas), área mínima/máxima, vagas, condomínio obrigatório vs. preferencial (`condominium_required`), posição solar (`MANHA`/`TARDE`/`PASSANTE`), frente mar, proximidade da praia, restrições físicas (`fundos`, andar alto, andar máximo, Postos de Copacabana) e requisitos explícitos (`Airbnb`, vista mar, permuta).
- **Isolamento de Contexto e Zonas:** Mascara pontos de referência (`Pedra da Gávea`, `Lagoa de Marapendi`), distâncias (`"10 min da Barra"`) e imóveis oferecidos em permuta para impedir contaminação geográfica. Demandas para uma região específica nunca vazam para zonas opostas (ex.: `RECREIO` jamais cruza com `BARRA` ou `JOÁ`); imóveis da carteira própria confiam em `public.bairros` como verdade territorial.

#### 3. Modelo de Grafo e Motor de Matching Cypher v2 (`graphs/neo4j_client.py`)

```cypher
(p:Pessoa {person_id})-[:ENVIOU]->(m:Mensagem {id})
(p)-[:CRIOU]->(d:Demanda {demand_id})-[:BUSCA_EM]->(b:Bairro {nome})
(m)-[:EXPRESSA]->(d)
(p)-[:PUBLICOU]->(o:Oferta {offer_id})-[:REFERE_SE_A]->(i:Imovel {id})-[:LOCALIZADO_EM]->(b)
(m)-[:ORIGINA]->(o)
```

O grafo mantém 5 constraints de unicidade (`Pessoa`, `Mensagem`, `Demanda`, `Oferta`, `Imovel`) e evita a criação de nós `DESCONHECIDO`. A consulta `match_opportunities()` avalia **11 restrições eliminatórias (*hard constraints*)** diretamente em Cypher:

1. Demanda e Oferta ativas, `comprador.person_id <> vendedor.person_id` e `Bairro` canônico compartilhado.
2. **Janela Obrigatória de Preço:** `d.price * 0.70 <= o.price <= d.price`.
3. **Quartos:** `i.quartos >= d.bedrooms` e teto `d.max_bedrooms` (ou `d.bedrooms + 1`).
4. **Tipologia:** Compatibilidade direta (`GARDEN` compatível com `APARTAMENTO`).
5. **Condomínio Obrigatório:** Exigido quando `d.condominium_required = true`.
6. **Vagas de Garagem:** Exigidas quando `d.parking_spots > 0`.
7. **Metragem:** Mínimo estrito (`area_strict_min`), teto (`area_max`) ou tolerância de `>= 85%`.
8. **Frente Mar:** Obrigatório quando `d.seafront = true`.
9. **Incidência Solar:** Compatibilidade direcional (`PASSANTE` satisfaz `MANHA` e `TARDE`).
10. **Restrições Físicas & Copacabana:** `forbid_fundos`, `forbid_high_floor`, `max_floor` e interseção de Postos.
11. **Requisitos Explícitos:** `require_airbnb`, `require_sea_view` (atendido por vista mar ou frente mar) e `require_permuta`.

**Governança de Qualidade vs. Prioridade Comercial (`rule_version = 'v2'`):**

- **`quality_score` (até 110 pontos intrínsecos):** Localização (`15`) + Preço (`20`) + Quartos (`15`) + Tipologia (`15`) + Metragem (`10`) + Frente Mar (`10`) + Condomínio (`10` exato / `5` genérico) + Vagas (`5`) + Sol (`5`) + Perto da Praia (`5`). Tanto imóveis próprios quanto ofertas de terceiros precisam superar **`quality_score > 50`** em `engine.py` para qualificar.
- **`score_final` (Ordenação Comercial):** Ofertas da carteira própria (`self-offer:*` / `system:majesto`) qualificadas recebem um bônus comercial de **`+35` pontos**, garantindo precedência na ordenação e roteamento prioritário.

#### 4. Sincronização de Inventário por Snapshot/Diff (`inventory_sync_worker.py`)

Executando periodicamente (padrão `300s`), lê `public.imoveis` via `inventory_adapter.py`, converte `Decimal` → `float`, mapeia status (`Disponível` → `ACTIVE`; `Vendido`/`Alugado`/`Retirado de Venda` → `INACTIVE`), calcula um **fingerprint SHA-256** determinístico sobre 11 campos relevantes e compara com a tabela `inventory_sync_state` (de propriedade do Sentinel), classificando cada imóvel em `NEW`, `CHANGED`, `UNCHANGED`, `REAPPEARED` ou `MISSING`. Apenas deltas são projetados no Neo4j, enriquecidos por NLP sobre a descrição comercial; imóveis removidos desativam `Oferta.status = 'INACTIVE'` preservando o nó histórico `Imovel`.

#### 5. Despacho Seguro e Controle de Fluxo (`wpp-egress`)

Consome `opportunities_queue` (`prefetch(1)`) e executa um **claim atômico** no PostgreSQL (`UPDATE opportunities SET dispatch_status = 'SENDING' WHERE opportunity_id = $1 AND dispatch_status = 'PENDING' RETURNING match_details`), eliminando envios duplicados em retentativas. A identificação de imóvel próprio é **à prova de falsificação** (baseada em `is_self`, prefixo `self-offer:` e `system:majesto`, nunca em nome de exibição do WhatsApp):

- **Imóvel Próprio Majesto:** Roteado imediatamente para DM prioritária sem limite horário, exibindo exclusivamente `"Majesto (Imóvel Próprio)"`.
- **Parcerias de Terceiros:** Roteado para o grupo de oportunidades com *rate limiter* de janela deslizante (padrão `10/h`, pausando em fatias de até `15s` para não estourar timeouts AMQP) e intervalo anti-ban de `2s`. Falhas revertem `SENDING` → `PENDING` e devolvem à fila via `NACK`.

---

### Stack Tecnológica

| Camada | Tecnologia | Versão | Papel no Projeto |
| :--- | :--- | :--- | :--- |
| **Ingestão & Egress** | Node.js + `whatsapp-web.js` | Tarball `38eb45b` + `amqplib` `2.0.1` + `pg` `8.22.0` | Escuta de grupos, resolução `@lid`, deduplicação e envio roteado. |
| **Motor NLP** | Python + `spaCy` (`pt_core_news_lg`) | `spacy 3.8.11` / modelo `3.8.0` | Classificação de intenção e extração determinística de entidades. |
| **Grafo de Conhecimento** | Neo4j Community + driver `neo4j` | `neo4j:5.26.0` / driver `6.2.0` | Projeção relacional em grafo e matching/scoring em Cypher. |
| **Mensageria** | RabbitMQ + `pika` | `rabbitmq:3-management` / `pika 1.4.2` | Desacoplamento assíncrono com filas duráveis e `prefetch=1`. |
| **Banco Relacional** | PostgreSQL + `psycopg2-binary` | PostgreSQL 16 / `2.9.12` | Buffer de mensagens, oportunidades JSONB, sync state e leitura de `imoveis`. |
| **Validação & Resiliência** | `pydantic` & `tenacity` | `2.12.5` / `9.1.4` | Validação de contratos e políticas de retentativa. |
| **Radar Visual** | `streamlit` + `pandas` + `altair` | `1.59.2` / `3.0.3` / `6.2.2` | Inspeção interativa de matches diretamente sobre o Neo4j. |
| **Orquestração** | PM2 + Docker | `ecosystem.config.js` | Supervisão dos 4 processos independentes e container Neo4j. |

---

### Ambiente de Produção e Operação

- **Topologia PM2 (4 Processos Independentes):** `sentinel-collector`, `sentinel-engine`, `sentinel-egress` e `sentinel-inventory-sync` operam com `autorestart: true`, `max_restarts: 15` e `restart_delay: 5000`, desacoplando sessões Chromium dos workers Python.
- **Semântica de Entrega e *Poison Messages*:** `engine.py` garante ordenação estrita de efeitos antes do `ACK` (`grafo → PostgreSQL → RabbitMQ → status PROCESSED → ACK`), trata reentregas idempotentes de mensagens já `PROCESSED` sem efeitos colaterais e protege a fila descartando *poison messages* (`NACK(requeue=False)`) caso falhem novamente com `method.redelivered = True`.
- **Resiliência WhatsApp/Chromium & Broker:** Usa `/usr/bin/chromium` de sistema com `protocolTimeout=300s`, `webVersionCache: { type: "none" }`, limpeza de locks órfãos (`SingletonLock`/`SingletonSocket`/`SingletonCookie`), listener `pageerror`, watchdog pós-autenticação (`AUTH_READY_TIMEOUT_MS=120s`), reconexão exponencial no RabbitMQ (`5s`→`30s`) e isolamento de falhas no sync (erro no PostgreSQL aborta antes de classificar `MISSING`; erro no Neo4j aborta antes de avançar `inventory_sync_state`).
- **Retenção Automática (Daemon 6h em `cleaner.py`):** Expira ofertas de terceiros após **90 dias**, demandas e oportunidades SQL após **15 dias** e remove nós órfãos (`Imovel`/`Pessoa`) em ambos os bancos — com proteção explícita que jamais remove nós `source='inventory'`, `self-offer:*` ou `system:majesto`.

---

### Decisões de Engenharia e Trade-offs

1. **Travessia em Grafo (Neo4j) vs. Varredura `O(N×M)` em Memória:** Substituir loops cartesianos em Python sobre arquivos JSONL por travessia indexada (`Demanda → Bairro ← Imovel ← Oferta`) eliminou crescimento quadrático de memória e concentrou filtros + scoring em uma única consulta Cypher declarativa.
2. **NLP Determinístico Local vs. APIs de LLM Externas:** Optar por `spaCy` + ontologia local (`entities.json`) + regras garantiu custo zero por token, latência previsível sub-segundo e reprodutibilidade testável em suíte unitária. O trade-off assumido é a curadoria contínua de condomínios e padrões linguísticos na ontologia.
3. **Snapshot/Diff SHA-256 + ACL vs. Triggers CDC no Banco Externo:** Formalizado em `docs/inventory-change-contract.md`. Como `public.auditoria_imoveis` registra apenas parte das colunas e o Sentinel não é dono de `public.imoveis`, um worker com tabela própria de estado (`inventory_sync_state`) garante consistência eventual sem acoplar ou modificar o banco do `imoveis-database`.
4. **RabbitMQ EDA vs. Polling em PostgreSQL:** Eliminou varreduras periódicas de banco e permitiu controle fino de backpressure (`prefetch_count=1`) com persistência de mensagens.
5. **Separação de `quality_score` e Bônus Comercial (`+35`):** Exigir `quality_score > 50` antes de somar o bônus da carteira própria impediu que imóveis próprios pouco aderentes inundassem a DM prioritária apenas pelo peso comercial.
6. **Migrações SQL Aditivas (`001`–`004`):** Relaxar FKs de forma incremental (`matched_imovel_id`, `seller_message_id`) preservou dados legados e unificou ofertas externas e ofertas sintéticas próprias (`self-<id>`) na mesma tabela `opportunities`.

---

### Estratégia de Testes

O motor Python (`intel-engine/tests/`) conta com uma suíte estruturada em `unittest` com **96 métodos de teste distribuídos em 9 arquivos** (95 testes unitários/de contrato com *fakes* determinísticos + 1 teste de integração opt-in contra Neo4j real):

| Arquivo de Teste | Casos | Escopo Verificado |
| :--- | :---: | :--- |
| `test_matcher.py` | 24 | Identidades canônicas do grafo, idempotência, múltiplos bairros, piso de 70% no preço, constraints v2 em Cypher, `quality_score`, `rule_version="v2"` e bloqueio de nós `DESCONHECIDO`. |
| `test_inventory_sync.py` | 17 | Determinismo do SHA-256 e `Decimal`, transições de diff (`NEW`/`CHANGED`/`UNCHANGED`/`REAPPEARED`/`MISSING`), rebuild completo, isolamento de falhas PG/Neo4j e ciclo de vida do worker. |
| `test_normalizer_extraction.py` | 15 | Multiplicadores de preço (`k`/`mil`/`M`), descontos `"de X por Y"`, desambiguação metros vs. milhões, condomínios/grupos, telefones/`@lid`, faixas de quartos, Postos de Copacabana, permuta e restrições físicas. |
| `test_classifier.py` | 9 | Fronteiras de palavra (`\b`), rejeição de leilões, cidades fora de área e catálogos multi-imóvel, precedência de vendas explícitas e limpeza de *copywriting*. |
| `test_engine_delivery.py` | 8 | Semântica `ACK`/`NACK`, requeue em falha de grafo/DB/publish, idempotência em reentrega `PROCESSED`, ordenação de efeitos e rejeição de imóvel próprio com `quality_score` baixo. |
| `test_inventory_adapter.py` | 8 | Mapeamento da Camada Anticorrupção sobre `public.imoveis`, conversão `Decimal`→`float`, normalização de status e validação de campos obrigatórios. |
| `test_opportunities_contract.py` | 8 | Idempotência das migrações SQL, deduplicação `ON CONFLICT`, serialização JSONB, `matched_imovel_id` nulo vs. FK inteira e contrato de leitura do egress. |
| `test_runtime_config.py` | 6 | Prioridade de `DATABASE_URL`, validação de `INVENTORY_SYNC_*` e URL AMQP, e mensagens de erro sem vazamento de segredos. |
| `test_neo4j_integration.py` | 1 | Teste opt-in (`RUN_NEO4J_INTEGRATION=1`) validando constraint de unicidade `Pessoa.person_id` em instância real do Neo4j com limpeza automática. |

*Nota de cobertura:* Os serviços Node.js (`wpp-collector` e `wpp-egress`) ainda não possuem testes unitários automatizados em JavaScript.

---

### Fases de Evolução

| Fase | Versões / Período | Marco Técnico |
| :--- | :--- | :--- |
| **Fase 1 — Protótipo & Pipeline JSONL** | `v1.0` – `v1.6` (Jan – Mar 2026) | Monitoramento WhatsApp gravando `.jsonl`, NLP inicial com `spaCy`, matcher em memória `O(N×M)`, sub-bairros e deduplicação via `ad_hash` normalizado. |
| **Fase 2 — Prioridade de Inventário & PM2** | `v1.7` – `v1.7.1` (Jul 2026) | Arquitetura em 3 processos PM2 (`collector`, `engine`, `egress`), leitura da base própria em SQLite, DM prioritária e correção de compatibilidade `_serialized` do WhatsApp Web. |
| **Fase 3 — Re-Arquitetura EDA + Grafo** | `v2.0.0` (Ago – Nov 2026) | Substituição de JSONL e polling por PostgreSQL + RabbitMQ + Neo4j 5.26, 4º worker `sentinel-inventory-sync` (SHA-256), claim atômico no egress, proteção contra *poison messages*, cleaner 6h e hardening Chromium/RabbitMQ. |
| **Fase 4 — Calibração de Precisão NLP & Matching v2** | `v2.0.0` (Atual) | Separação `quality_score` vs. bônus comercial, 11 *hard constraints* em Cypher, 7 macrogrupos condominiais, Postos 2–6 de Copacabana, filtros de leilão/fora de praça/catálogos e expansão da suíte para 96 testes. |

---

### Licença

Copyright (c) 2024-2026 Pedro Cerqueira ([PedroCrqs](https://github.com/PedroCrqs)). Todos os direitos reservados (*All Rights Reserved*).

Este repositório é público exclusivamente para fins de portfólio e avaliação técnica. Nenhuma licença é concedida para copiar, modificar, redistribuir ou utilizar este software sem autorização prévia por escrito. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🇺🇸 English

### Overview

**sentinel_bot** is the real-time market intelligence and automated opportunity-matching engine of the **Majesto** real estate ecosystem in Rio de Janeiro.

In active brokerage networks, hundreds of unstructured buyer demands and seller listings flow daily through WhatsApp broker groups—filled with local jargon, abbreviations, and duplicate noise. `sentinel_bot` continuously monitors these groups, deduplicates listings and filters internal brokers at the edge, extracts 30+ structured real-estate attributes via **deterministic local NLP** (zero external LLM API cost), projects the market into a **Neo4j 5.26 knowledge graph**, matches inbound demands against both partner listings and Majesto's synchronized proprietary inventory, and delivers qualified alerts in real time over WhatsApp.

---

### Role in the Majesto Ecosystem

`sentinel_bot` integrates with the same **PostgreSQL 16** database owned by `imoveis-database`, reading `public.imoveis` strictly as the ground truth for proprietary inventory without altering upstream schemas:

- **`imoveis-database`:** Supplies `public.imoveis` (joined with `bairros`, `condominios`, `proprietarios`), read through an **Anti-Corruption Layer** (`inventory_adapter.py`) and synchronized incrementally via **SHA-256** snapshot diffing (`inventory_sync_worker.py`). Own-inventory listings are always branded strictly as `"Majesto (Imóvel Próprio)"` (`system:majesto`).
- **`wpp-scheduler` & `site-de-parcerias`:** While `wpp-scheduler` handles outbound scheduled broadcasts and `site-de-parcerias` provides the B2B web catalog, `sentinel_bot` closes the inbound intelligence loop—capturing live market demand and prioritizing matches against Majesto's available inventory.

---

### Architecture & Data Flow

Version `2.0` established an **Event-Driven Architecture (EDA)** composed of **4 decoupled services** (2 in Node.js, 2 in Python) wired through **RabbitMQ**, **PostgreSQL**, and **Neo4j**, complemented by a **Streamlit** match radar:

```mermaid
flowchart LR
    WPP_IN["Broker WhatsApp Groups"] --> COL["sentinel-collector (Node.js + whatsapp-web.js)"]
    COL -->|"raw_messages + ad_hash (90d)"| PG[("PostgreSQL 16")]
    COL -->|"AMQP raw_messages"| RMQ{{"RabbitMQ (Durable Queues)"}}
    RMQ -->|"prefetch=1"| ENG["sentinel-engine (Python: spaCy + Rules + Neo4j)"]
    PG -->|"public.imoveis (Read-Only ACL)"| SYNC["sentinel-inventory-sync (Python: SHA-256 Diff)"]
    SYNC -->|"MERGE self-offer:id"| NEO[("Neo4j 5.26 (Knowledge Graph)")]
    ENG <-->|"Projection + Cypher v2 Matching"| NEO
    ENG -->|"opportunities (JSONB)"| PG
    ENG -->|"AMQP opportunities_queue"| RMQ
    RMQ -->|"Atomic Claim PENDING→SENDING"| EGR["sentinel-egress (Node.js + whatsapp-web.js)"]
    EGR -->|"Own Inventory (Unthrottled)"| DM["Majesto Priority DM"]
    EGR -->|"Partnerships (Hourly Limit)"| GRP["Opportunities Group"]
    NEO -.->|"Visual Inspection"| ST["Streamlit Radar (app.py)"]
```

#### Repository Structure

```text
sentinel_bot/
├── ecosystem.config.js                 # PM2 manifest for 4 decoupled processes
├── docker-compose.neo4j.yml            # Neo4j 5.26.0-community container with persistent volume
├── app.py                              # Streamlit visual match radar querying Neo4j directly
├── docs/                               # Inventory sync contract & EDA roadmap
├── infra/neo4j/                        # 5 uniqueness constraints & legacy graph cleanup scripts
├── migrations/                         # 4 additive, non-destructive SQL migrations (001–004)
├── wpp-collector/                      # Node.js ingestion, 90d MD5 dedup & @lid phone resolution
├── wpp-egress/                         # Node.js atomic claim, dual routing & hourly rate limiting
└── intel-engine/
    ├── engine.py                       # RabbitMQ consumer + 6h retention cleaner daemon thread
    ├── classifier.py / classifier_rules.py # Deterministic intent classifier (buying / selling / useless)
    ├── normalizer.py                   # Real-estate entity extractor (~1,065 LOC, 30+ attributes)
    ├── data/entities.json              # Rio de Janeiro real-estate ontology
    ├── graphs/neo4j_client.py          # Graph projection + Cypher v2 matching & scoring engine
    ├── database.py                     # psycopg2 pool & opportunity persistence
    ├── inventory_adapter.py            # Anti-Corruption Layer over public.imoveis
    ├── inventory_sync.py / _worker.py  # SHA-256 snapshot/diff engine & 300s periodic worker
    ├── cleaner.py / backfill_history.py / purge_user.py # TTL retention, 90d backfill & user purge
    └── tests/                          # unittest suite: 9 files, 96 test methods
```

#### 1. Edge Ingestion & Deduplication (`wpp-collector`)

- Listens exclusively to group chats (`chat.isGroup`) and filters internal broker messages at the ingestion boundary (`BLOCKED_IDS` and internal broker ID/pushname filtering) to prevent self-ingestion loops.
- Computes `ad_hash = MD5(normalizeText(body))` (Unicode `NFD` accent stripping, emoji/punctuation removal) checked against a **90-day sliding window** preloaded from PostgreSQL at startup.
- Resolves WhatsApp `@lid` identities via a **4-stage pipeline** (`@c.us` strip → `contact.number` → `getContactLidAndPhone` → regex phone/`wa.me/` extraction with DDD 21 default).
- Persists events to `public.raw_messages` (`ON CONFLICT (message_id) DO NOTHING`) and publishes `{ message_id }` to the durable `raw_messages` queue.

#### 2. Deterministic Local NLP & Rio Ontology (`intel-engine`)

- **Intent Classifier (`classifier.py` + `classifier_rules.py`):** Pairs `spaCy` (`pt_core_news_lg`) with word-boundary (`\b`) weighted rules, discarding short noise, rentals, auctions, out-of-area cities (Goiânia, Balneário Camboriú, Salvador, Niterói/São Gonçalo), and multi-listing catalog broadcasts (`>= 3` distinct prices). A copywriting scrubber removes marketing boilerplate (`"para quem busca"`, `"sua busca acabou"`) prior to evaluating buying intent.
- **Rio de Janeiro Real-Estate Ontology (`data/entities.json`):** Encodes 5 property types, 67 neighborhoods, 57 canonical aliases, 210 sub-neighborhood/condo-to-parent mappings, 2 zones (`ZONA SUDOESTE` and `ZONA SUL`), 249 condominiums, 121 condo aliases, 7 umbrella condominium groups (`BLUE`, `ABM`, `CIDADE JARDIM`, `BARRA BONITA`, `PONTAL OCEANICO`, `VILLAS DA BARRA`, `AROAZES`), 85 street-to-neighborhood mappings, and 34 Copacabana street-to-Posto (Posto 2–6) mappings.
- **30+ Extracted Attributes (`normalizer.py`):** Parses multi-format BRL prices (`R$`, `800k`, `800 mil`, `1.8M`, `"de X por Y"` discounts preferring the final price while ignoring HOA/IPTU/foro/laudêmio lines), bedroom ranges (including reverted floorplans), strict/ceiling areas, parking spots, mandatory vs. preferred condominium (`condominium_required`), sun orientation (`MANHA`/`TARDE`/`PASSANTE`), seafront/near-beach flags, physical constraints (`fundos`, high floor, max floor, Copacabana Postos), and explicit requirements (`Airbnb`, sea view, permuta trade-ins).
- **Context Masking & Zone Isolation:** Masks landmarks (`Pedra da Gávea`, `Lagoa de Marapendi`), transit distances (`"10 min da Barra"`), and trade-in assets so secondary location mentions never contaminate primary extraction. Zone isolation ensures a primary zone demand (e.g., `RECREIO`) never leaks into opposing zones (`BARRA`/`JOÁ`), while proprietary inventory trusts `public.bairros` as geographic ground truth.

#### 3. Graph Knowledge Model & Cypher v2 Matching (`graphs/neo4j_client.py`)

```cypher
(p:Pessoa {person_id})-[:ENVIOU]->(m:Mensagem {id})
(p)-[:CRIOU]->(d:Demanda {demand_id})-[:BUSCA_EM]->(b:Bairro {nome})
(m)-[:EXPRESSA]->(d)
(p)-[:PUBLICOU]->(o:Oferta {offer_id})-[:REFERE_SE_A]->(i:Imovel {id})-[:LOCALIZADO_EM]->(b)
(m)-[:ORIGINA]->(o)
```

Five uniqueness constraints govern `Pessoa`, `Mensagem`, `Demanda`, `Oferta`, and `Imovel`, with `DESCONHECIDO` graph nodes eliminated. `match_opportunities()` enforces **11 hard constraints** directly in Cypher:

1. Active demand & offer, `comprador.person_id <> vendedor.person_id`, and shared canonical `Bairro`.
2. **Mandatory Price Window:** `d.price * 0.70 <= o.price <= d.price`.
3. **Bedrooms:** `i.quartos >= d.bedrooms` bounded above by `d.max_bedrooms` (or `d.bedrooms + 1`).
4. **Property Type:** Direct type compatibility (`GARDEN` compatible with `APARTAMENTO`).
5. **Mandatory Condominium:** Enforced when `d.condominium_required = true`.
6. **Parking Spots:** Enforced when `d.parking_spots > 0`.
7. **Area Bounds:** Strict minimum (`area_strict_min`), ceiling (`area_max`), or `>= 85%` tolerance.
8. **Seafront:** Required when `d.seafront = true`.
9. **Sun Orientation:** Compatible directional sun (`PASSANTE` satisfies both `MANHA` and `TARDE`).
10. **Physical Exclusions & Copacabana:** `forbid_fundos`, `forbid_high_floor`, `max_floor`, and Copacabana Posto intersection.
11. **Explicit Requirements:** `require_airbnb`, `require_sea_view` (satisfied by sea view or seafront), and `require_permuta`.

**Quality Governance vs. Commercial Priority (`rule_version = 'v2'`):**

- **`quality_score` (up to 110 intrinsic points):** Location (`15`) + Price (`20`) + Bedrooms (`15`) + Type (`15`) + Area (`10`) + Seafront (`10`) + Condominium (`10` exact / `5` generic) + Parking (`5`) + Sun (`5`) + Near Beach (`5`). Both own-inventory and partner offers must pass **`quality_score > 50`** in `engine.py`.
- **`score_final` (Commercial Ranking):** Qualified proprietary listings (`self-offer:*` / `system:majesto`) receive a **`+35` commercial priority bonus** for ranking and priority DM dispatch.

#### 4. Snapshot/Diff Inventory Sync (`inventory_sync_worker.py`)

Running periodically (default `300s`), the worker reads `public.imoveis` via `inventory_adapter.py`, normalizes `Decimal` → `float` and status transitions (`Disponível` → `ACTIVE`; `Vendido`/`Alugado`/`Retirado de Venda` → `INACTIVE`), computes a deterministic **SHA-256 fingerprint** across 11 projection-relevant fields, and diffs against Sentinel-owned `inventory_sync_state` (`NEW`, `CHANGED`, `UNCHANGED`, `REAPPEARED`, `MISSING`). Only deltas project to Neo4j (enriched with NLP attributes from `Descricao`), while missing listings deactivate `Oferta.status = 'INACTIVE'` without deleting historical `Imovel` nodes.

#### 5. Reliable Egress & Spoof-Proof Routing (`wpp-egress`)

Consumes `opportunities_queue` (`prefetch(1)`) and executes an **atomic claim** in PostgreSQL (`UPDATE opportunities SET dispatch_status = 'SENDING' WHERE opportunity_id = $1 AND dispatch_status = 'PENDING' RETURNING match_details`), preventing duplicate notifications across restarts or redeliveries. Own-inventory detection is **spoof-proof**—checking canonical identifiers (`is_self`, `self-offer:*`, `system:majesto`) rather than WhatsApp pushnames:

- **Majesto Own Inventory:** Dispatched immediately to a private priority DM with no hourly cap, always branded as `"Majesto (Imóvel Próprio)"`.
- **Third-Party Partnerships:** Dispatched to the partner group under a sliding-window hourly rate limiter (default `10/h`, sleeping in `<= 15s` slices to avoid AMQP consumer timeouts) plus a `2s` anti-ban delay. Failures roll `SENDING` back to `PENDING` and requeue via `NACK`.

---

### Tech Stack

| Layer | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| **Ingestion & Egress** | Node.js + `whatsapp-web.js` | Tarball `38eb45b` + `amqplib` `2.0.1` + `pg` `8.22.0` | Group ingestion, `@lid` resolution, deduplication, and routed delivery. |
| **NLP Engine** | Python + `spaCy` (`pt_core_news_lg`) | `spacy 3.8.11` / model `3.8.0` | Deterministic intent classification and entity extraction. |
| **Graph Database** | Neo4j Community + `neo4j` driver | `neo4j:5.26.0` / driver `6.2.0` | Graph knowledge projection and Cypher multi-criteria matching. |
| **Message Broker** | RabbitMQ + `pika` | `rabbitmq:3-management` / `pika 1.4.2` | Event-driven decoupling with durable queues and `prefetch=1`. |
| **Relational DB** | PostgreSQL + `psycopg2-binary` | PostgreSQL 16 / `2.9.12` | Message buffer, JSONB opportunities, sync state, and `imoveis` reads. |
| **Validation & Retry** | `pydantic` & `tenacity` | `2.12.5` / `9.1.4` | Schema contracts and retry policies. |
| **Visual Radar** | `streamlit` + `pandas` + `altair` | `1.59.2` / `3.0.3` / `6.2.2` | Interactive Neo4j match inspection interface. |
| **Orchestration** | PM2 + Docker | `ecosystem.config.js` | Supervision of 4 independent services and the Neo4j container. |

---

### Production Environment & Operational Design

- **PM2 Process Topology (4 Independent Workers):** `sentinel-collector`, `sentinel-engine`, `sentinel-egress`, and `sentinel-inventory-sync` run with `autorestart: true`, `max_restarts: 15`, and `restart_delay: 5000`, isolating Chromium browser workers from Python compute processes.
- **Delivery Semantics & Poison Messages:** `engine.py` enforces strict side-effect ordering prior to `ACK` (`graph → PostgreSQL → RabbitMQ → status PROCESSED → ACK`), handles idempotent redeliveries of already-`PROCESSED` messages as no-ops, and guards queues against infinite loops by dead-lettering poison messages (`NACK(requeue=False)`) when `method.redelivered = True` fails again.
- **WhatsApp/Chromium & Broker Resilience:** Uses system `/usr/bin/chromium` with `protocolTimeout=300s`, `webVersionCache: { type: "none" }`, stale lock cleanup (`SingletonLock`/`SingletonSocket`/`SingletonCookie`), `pageerror` interception, post-auth `ready` watchdog (`AUTH_READY_TIMEOUT_MS=120s`), exponential RabbitMQ reconnect (`5s`→`30s`), and strict failure isolation in inventory sync (PostgreSQL read failures abort before `MISSING` classification; Neo4j errors abort before advancing `inventory_sync_state`).
- **Automated Retention (6h Daemon in `cleaner.py`):** Purges partner offers older than **90 days**, buyer demands and SQL opportunities older than **15 days**, and orphan `Imovel`/`Pessoa` nodes across PostgreSQL and Neo4j—strictly protecting `source='inventory'`, `self-offer:*`, and `system:majesto`.

---

### Engineering Choices & Trade-offs

1. **Neo4j Graph Traversal vs. In-Memory `O(N×M)` Python Scans:** Replacing Cartesian Python loops over JSONL files with indexed neighborhood traversal (`Demanda → Bairro ← Imovel ← Oferta`) removed quadratic memory growth and consolidated filtering and scoring into a single declarative Cypher query.
2. **Deterministic Local NLP vs. External LLM APIs:** Choosing `spaCy` + local ontology (`entities.json`) + regex rules provides zero per-token cost, predictable sub-second latency, and deterministic unit-testable extraction—at the trade-off of ongoing ontology curation as new developments emerge.
3. **SHA-256 Snapshot/Diff + ACL vs. Upstream CDC Triggers:** Formalized in `docs/inventory-change-contract.md`. Because `public.auditoria_imoveis` tracks only a subset of columns and Sentinel does not own `public.imoveis`, a Sentinel-owned `inventory_sync_state` diff worker achieves eventual consistency without mutating the upstream database.
4. **RabbitMQ EDA vs. PostgreSQL Polling:** Eliminated polling load on PostgreSQL and enabled fair backpressure (`prefetch_count=1`) with durable delivery.
5. **Decoupling `quality_score` from the `+35` Commercial Bonus:** Gating both partner and own-inventory matches on `quality_score > 50` before applying the `+35` commercial bonus prevents low-relevance proprietary listings from flooding the priority DM.
6. **Additive, Non-Destructive SQL Migrations (`001`–`004`):** Incrementally relaxing FKs (`matched_imovel_id`, `seller_message_id`) preserved historical rows while unifying third-party offers and synthetic own-inventory offers (`self-<id>`) in one `opportunities` table.

---

### Testing Strategy

The Python intelligence engine (`intel-engine/tests/`) maintains a `unittest` suite of **96 test methods across 9 files** (95 deterministic unit/contract tests using fakes + 1 opt-in live Neo4j integration test):

| Test File | Cases | Covered Scope |
| :--- | :---: | :--- |
| `test_matcher.py` | 24 | Canonical graph identities, idempotency, multi-neighborhood preservation, 70% price floor, v2 Cypher constraints, `quality_score`, `rule_version="v2"`, and `DESCONHECIDO` node prevention. |
| `test_inventory_sync.py` | 17 | SHA-256 fingerprint determinism & `Decimal` handling, snapshot diff states (`NEW`/`CHANGED`/`UNCHANGED`/`REAPPEARED`/`MISSING`), full rebuild, PG/Neo4j failure isolation, and worker lifecycle. |
| `test_normalizer_extraction.py` | 15 | Price multipliers (`k`/`mil`/`M`), `"de X por Y"` discounts, meter-vs-million disambiguation, condo groups, BR phone/`@lid` parsing, bedroom ranges, Copacabana Postos, permuta masking, and physical constraints. |
| `test_classifier.py` | 9 | Word-boundary matching (`\b`), auction/out-of-area/multi-listing catalog rejection, explicit sale precedence, and marketing copywriting scrubbing. |
| `test_engine_delivery.py` | 8 | RabbitMQ `ACK`/`NACK` semantics, failure requeue, idempotent `PROCESSED` redelivery, strict effect ordering, and low-`quality_score` own-inventory rejection. |
| `test_inventory_adapter.py` | 8 | Anti-Corruption Layer mapping of `public.imoveis`, `Decimal`→`float` conversion, status normalization, and required-field validation. |
| `test_opportunities_contract.py` | 8 | Additive SQL migration idempotency, `ON CONFLICT` deduplication, JSONB serialization, nullable vs. FK `matched_imovel_id`, and egress query contract. |
| `test_runtime_config.py` | 6 | `DATABASE_URL` precedence, `INVENTORY_SYNC_*` and AMQP URL validation, and secret-safe error messages. |
| `test_neo4j_integration.py` | 1 | Opt-in (`RUN_NEO4J_INTEGRATION=1`) live Neo4j uniqueness constraint enforcement on `Pessoa.person_id` with automatic cleanup. |

*Coverage note:* Automated JavaScript unit tests for the Node.js services (`wpp-collector` and `wpp-egress`) are not yet implemented.

---

### Project Evolution & Phases

| Phase | Versions / Period | Technical Milestone |
| :--- | :--- | :--- |
| **Phase 1 — Prototype & JSONL Pipeline** | `v1.0` – `v1.6` (Jan – Mar 2026) | WhatsApp monitoring writing `.jsonl`, initial `spaCy` NLP, in-memory `O(N×M)` matcher, sub-neighborhood matching, and normalized `ad_hash` deduplication. |
| **Phase 2 — Own-Inventory Priority & PM2** | `v1.7` – `v1.7.1` (Jul 2026) | 3-process PM2 split (`collector`, `engine`, `egress`), SQLite own-inventory adapter, private priority DM routing, and WhatsApp Web `_serialized` compatibility fix. |
| **Phase 3 — EDA + Graph Re-Architecture** | `v2.0.0` (Aug – Nov 2026) | Replaced JSONL and polling with PostgreSQL + RabbitMQ + Neo4j 5.26, added 4th worker `sentinel-inventory-sync` (SHA-256), atomic egress claims, poison-message guards, 6h cleaner daemon, and Chromium/RabbitMQ resilience. |
| **Phase 4 — NLP Precision & Matching v2 Calibration** | `v2.0.0` (Current) | `quality_score` vs. commercial bonus separation, 11 hard Cypher constraints, 7 umbrella condominium groups, Copacabana Posto 2–6 mapping, auction/out-of-area/catalog filters, and expanded 96-test suite. |

---

### License

Copyright (c) 2024-2026 Pedro Cerqueira ([PedroCrqs](https://github.com/PedroCrqs)). All Rights Reserved.

This repository is publicly visible solely for portfolio and technical evaluation purposes. No license is granted to copy, modify, redistribute, or use this software without prior written permission. See [LICENSE](LICENSE) for details.
