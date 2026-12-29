# 🏗️ Especificação Arquitetural — Dragon Play

> **Documento:** Especificação Técnica de Arquitetura de Software  
> **Projeto:** Dragon Play — Plataforma Enterprise de Gestão Operacional, Monitoramento DNS, CRM & Controle Financeiro  
> **Status:** Em Produção · Manutenção Evolutiva Contínua  
> **Confidencialidade:** Documentação de Portfólio sob Freelance NDA (sem exposição de código-fonte proprietário)

[⬅️ Voltar ao README Principal](../README.md) · [🛡️ Segurança & NDA](./SECURITY_AND_NDA.md) · [📄 Licença NDA](../LICENSE-NDA.md)

---

## 📑 Índice

1. [Modelo C4 — Visões Arquiteturais](#1-modelo-c4--vis%C3%B5es-arquiteturais)
2. [Princípios Arquiteturais & Atributos de Qualidade](#2-princ%C3%ADpios-arquiteturais--atributos-de-qualidade)
3. [Architecture Decision Records (ADRs)](#3-architecture-decision-records-adrs)
4. [Design da Camada de Abstração Dual-Database](#4-design-da-camada-de-abstra%C3%A7%C3%A3o-dual-database)
5. [Arquitetura Interna do Motor DNS (`dnsMonitorEngine` & `dnsWorker`)](#5-arquitetura-interna-do-motor-dns-dnsmonitorengine--dnsworker)
6. [Arquitetura de Estado, Contextos & Renderização no Frontend](#6-arquitetura-de-estado-contextos--renderiza%C3%A7%C3%A3o-no-frontend)
7. [Estratégias de Caching, Invalidação & Otimização de I/O](#7-estrat%C3%A9gias-de-caching-invalida%C3%A7%C3%A3o--otimiza%C3%A7%C3%A3o-de-io)
8. [Observabilidade, Disaster Recovery & Plano de Escalabilidade](#8-observabilidade-disaster-recovery--plano-de-escalabilidade)

---

## 1. Modelo C4 — Visões Arquiteturais

A arquitetura do **Dragon Play** é documentada utilizando os três primeiros níveis do **Modelo C4** (*Context, Containers, Components*), proporcionando clareza tanto para stakeholders executivos quanto para engenheiros de software e SREs.

### 1.1 Nível 1 — Diagrama de Contexto do Sistema

O diagrama de contexto ilustra como o **Dragon Play** se posiciona no ecossistema operacional, quem interage com ele e quais sistemas externos são integrados.

```mermaid
flowchart TB
    Admin["Administrador da Operacao\n(Usuario Unico com 2FA TOTP)"]
    AuthApp["Aplicativo Autenticador TOTP\n(Google Authenticator / Authy)"]

    DP["Dragon Play Platform\n(Gestao Operacional, CRM, Financeiro,\nInfraestrutura e Monitoramento DNS)"]

    CF["Cloudflare Turnstile API\n(Protecao Anti-Bot em Producao)"]
    DNSInfra["Endpoints DNS & Servidores Alvo\n(Infraestrutura Monitorada)"]
    CloudDB["Servicos de Persistencia\n(PostgreSQL Cloud / SQLite Local)"]

    Admin -->|"Gerencia clientes, financas, servidores,\napps e acompanha incidentes (HTTPS)"| DP
    Admin -.->|"Gera codigo TOTP de 6 digitos"| AuthApp
    DP -->|"Valida token anti-bot server-side"| CF
    DP -->|"Executa sondagens periodicas\nde disponibilidade e latencia"| DNSInfra
    DP <-->|"Leitura e escrita transacional"| CloudDB
```

### 1.2 Nível 2 — Diagrama de Contêineres

No nível de contêineres, detalhamos as unidades executáveis e armazenamentos de dados que compõem a plataforma em produção.

```mermaid
flowchart LR
    subgraph ClientTier["Navegador do Administrador"]
        SPA["Single-Page Application\n(React 19 + TS 6 + Vite 8\nTailwind v4 + Recharts + Framer Motion)"]
    end

    subgraph EdgeTier["Camada de Borda"]
        RP["Reverse Proxy / HTTPS\n(TLS 1.3 + Forwarded Headers)"]
    end

    subgraph AppTier["Runtime Node.js (Express 5 + TypeScript)"]
        API["API REST & Security Pipeline\n(Helmet, CORS, Rate Limit, JWT, 2FA)"]
        Sched["Background Scheduler\n(node-cron + dnsWorker + dnsMonitorEngine)"]
        DAL["Dual-DB Abstraction Layer\n(Adapter Pattern: pg / better-sqlite3)"]
    end

    subgraph DataTier["Camada de Dados"]
        PG[("PostgreSQL\n(Producao Cloud)")]
        SQL[("SQLite\n(Local / Edge)")]
    end

    SPA -->|"HTTPS / JSON + HttpOnly Cookie"| RP
    RP -->|"HTTP Interno (TRUST_PROXY_HOPS)"| API
    API --> DAL
    Sched -->|"Persiste resultados de sondagem"| DAL
    DAL -->|"Driver pg (Pool)"| PG
    DAL -->|"Driver better-sqlite3"| SQL
```

### 1.3 Nível 3 — Diagrama de Componentes do Backend

O backend segue uma arquitetura em camadas inspirada em **Clean/Modular Architecture**, evitando acoplamento entre transporte HTTP, lógica de domínio e engine de banco de dados.

```mermaid
flowchart TB
    subgraph HTTP["Camada de Transporte HTTP (Express 5)"]
        MW_Sec["Security Middlewares\n(helmet, cors, rate-limit, cookie-parser)"]
        MW_Auth["Auth Guard Middleware\n(JWT Verification + Session Policy)"]
        Ctrl_Auth["Auth & 2FA Controller"]
        Ctrl_CRM["Clients & Calendar Controller"]
        Ctrl_Infra["Servers, Apps & DNS Controller"]
        Ctrl_Fin["Expenses & Analytics Controller"]
        Ctrl_Set["Settings Controller"]
    end

    subgraph Domain["Camada de Servicos de Dominio"]
        Svc_Auth["AuthService\n(bcryptjs + JWT + Turnstile + otplib)"]
        Svc_CRM["ClientLifecycleService\n(Renovacoes + Alocacao + Filtros)"]
        Svc_Fin["FinancialAnalyticsService\n(MRR, Despesas, Margem Liquida)"]
        Svc_DNS["DnsManagementService\n(CRUD + Historico + Metricas)"]
        Svc_Worker["dnsWorker + dnsMonitorEngine\n(node-cron + Axios Probes)"]
    end

    subgraph Infra["Camada de Infraestrutura & Persistencia"]
        Repo["Domain Repositories"]
        Adapter["Dual-Database Query Adapter"]
        Logger["Structured Audit & Security Logger"]
    end

    MW_Sec --> MW_Auth
    MW_Auth --> Ctrl_Auth
    MW_Auth --> Ctrl_CRM
    MW_Auth --> Ctrl_Infra
    MW_Auth --> Ctrl_Fin
    MW_Auth --> Ctrl_Set

    Ctrl_Auth --> Svc_Auth
    Ctrl_CRM --> Svc_CRM
    Ctrl_Infra --> Svc_DNS
    Ctrl_Fin --> Svc_Fin
    Ctrl_Set --> Svc_Auth

    Svc_Auth --> Repo
    Svc_CRM --> Repo
    Svc_Fin --> Repo
    Svc_DNS --> Repo
    Svc_Worker --> Repo

    Repo --> Adapter
    Svc_Auth --> Logger
    Svc_Worker --> Logger
```

---

## 2. Princípios Arquiteturais & Atributos de Qualidade

Todas as decisões de design do **Dragon Play** foram guiadas por um conjunto explícito de atributos de qualidade (*Non-Functional Requirements — NFRs*):

| Atributo de Qualidade | Meta Arquitetural | Mecanismo de Garantia |
| :--- | :--- | :--- |
| **Segurança (Security)** | Proteção absoluta do painel administrativo contra bots, brute-force, XSS, CSRF e vazamento de segredos. | Turnstile obrigatório em produção, JWT `HttpOnly`/`Secure`, 2FA TOTP, `helmet` CSP/HSTS, `cors` estrito, rate-limiting e `TRUST_PROXY_HOPS`. |
| **Confiabilidade (Reliability)** | Monitoramento DNS contínuo sem travar ou degradar a API principal mesmo diante de timeouts externos. | Isolamento de falhas no `dnsMonitorEngine`, timeouts rígidos no Axios, tratamento de exceções por alvo e controle de sobreposição (*overlap guard*). |
| **Portabilidade (Portability)** | Execução idêntica em ambiente local/edge (zero-infra) e em nuvem corporativa (PostgreSQL). | Camada de abstração Dual-Database unificando `better-sqlite3` e `pg` sob uma interface assíncrona única. |
| **Performance (Efficiency)** | Carregamento inicial ultrarrápido e interações fluidas em 60fps mesmo com séries históricas densas. | React 19, Vite 8 (tree-shaking e code splitting), Tailwind CSS v4 (CSS enxuto), consultas SQL indexadas e paginação no histórico DNS. |
| **Manutenibilidade (Maintainability)** | Baixo custo cognitivo para evolução contínua e adição de novos módulos. | TypeScript 6 ponta a ponta, Oxlint com regras estritas, separação clara de domínios e documentação viva. |
| **Integridade de Dados (Integrity)** | Zero inconsistência entre clientes, servidores, despesas e histórico de monitoramento. | Chaves estrangeiras relacionais, transações atômicas em operações compostas e validação rigorosa de entrada no backend. |

### 2.1 Por que um Monólito Modular em vez de Microsserviços?

Em projetos de gestão operacional com escopo bem definido e equipe enxuta/freelance de alta senioridade, a adoção prematura de microsserviços introduz **complexidade acidental severa**: latência de rede entre serviços, transações distribuídas (Sagas), multiplicação de pipelines de deploy e sobrecarga de observabilidade.

O **Monólito Modular** adotado no Dragon Play entrega:
- **Consistência transacional nativa (ACID)** entre módulos correlacionados (ex.: renovar um cliente, atualizar receita do dashboard e registrar evento no calendário na mesma transação).
- **Fronteiras lógicas rígidas** entre domínios (Auth, CRM, DNS, Infra, Financeiro), permitindo que o `dnsWorker` seja extraído para um processo ou serviço independente no futuro com esforço mínimo, caso o volume de alvos cresça exponencialmente.
- **Custo operacional reduzido** em produção (menor consumo de memória, deploy atômico e diagnóstico simplificado).


---

## 3. Architecture Decision Records (ADRs)

Abaixo estão documentadas as **8 decisões arquiteturais estruturantes** que moldaram o ecossistema **Dragon Play**. Cada ADR registra o contexto, a decisão tomada, as alternativas avaliadas e os trade-offs assumidos conscientemente.

---

### ADR-001: Arquitetura Dual-Database (`better-sqlite3` + `pg`)

- **Status:** Aceito e em Produção
- **Contexto:** O sistema precisava suportar tanto operação local/edge de baixo custo e zero configuração quanto operação em produção cloud com alta concorrência, backups gerenciados e integridade empresarial.
- **Decisão:** Implementar uma camada de abstração leve de acesso a dados (*Query Adapter Pattern*) capaz de operar sobre `better-sqlite3` (quando em modo local/edge) e `pg` PostgreSQL (quando `DATABASE_URL` está configurada em produção), expondo uma interface assíncrona única aos repositórios.
- **Alternativas Avaliadas:**
  - *Apenas PostgreSQL:* Aumentaria a fricção para ambientes locais, testes rápidos e deploys enxutos.
  - *ORM Pesado (Prisma / TypeORM):* Introduziria overhead de geração de código, menor controle sobre queries analíticas do dashboard e dificuldades com diferenças finas de performance em modo WAL do SQLite.
- **Consequências:**
  - ✅ Flexibilidade total de hospedagem sem reescrita de domínio.
  - ✅ Queries SQL explícitas, auditáveis e altamente otimizáveis com índices sob medida.
  - ⚠️ Exige disciplina na escrita de SQL compatível com ambos os dialetos e manutenção do tradutor de parâmetros/tipos na camada de adapter.

---

### ADR-002: Frontend em React 19 + TypeScript 6 + Vite 8 + Tailwind CSS v4

- **Status:** Aceito e em Produção
- **Contexto:** O painel administrativo possui 8 módulos ricos em tabelas filtráveis, modais de histórico DNS, gráficos financeiros interativos e formulários de configuração sensíveis. Era essencial entregar alta fluidez visual com baixo tempo de build e forte segurança de tipos.
- **Decisão:** Adotar a stack moderna **React 19**, **TypeScript 6**, **Vite 8**, **Tailwind CSS v4**, **Framer Motion** e **Recharts**.
- **Alternativas Avaliadas:**
  - *Next.js (SSR/App Router):* Desnecessário para um painel administrativo privado atrás de autenticação obrigatória (sem requisitos de SEO público), além de adicionar complexidade de hidratação e acoplamento de deploy.
  - *Angular:* Maior verbosidade e ecossistema menos ágil para micro-interações e visualizações customizadas com Framer Motion/Recharts.
- **Consequências:**
  - ✅ SPA estática facilmente servida com cache agressivo de assets versionados por hash.
  - ✅ Experiência de usuário extremamente responsiva com transições suaves e bundle enxuto.
  - ⚠️ Toda lógica de autorização real deve permanecer estritamente no backend (o frontend apenas reflete o estado autenticado).

---

### ADR-003: Express 5 sobre Node.js como Camada HTTP/API

- **Status:** Aceito e em Produção
- **Contexto:** Era necessária uma camada HTTP madura, previsível e com suporte de primeira classe a middlewares consolidados de segurança (`helmet`, `cors`, `express-rate-limit`).
- **Decisão:** Utilizar **Express 5** com TypeScript estrito, aproveitando o tratamento nativo de rejeições de Promises em rotas `async` introduzido na versão 5.
- **Alternativas Avaliadas:**
  - *Fastify:* Excelente performance bruta, porém menor compatibilidade direta com certos middlewares clássicos sem plugins adaptadores.
  - *NestJS:* Arquitetura orientada a decorators e DI container considerada excessivamente pesada para o escopo e agilidade desejados.
- **Consequências:**
  - ✅ Pipeline de segurança claro, linear e altamente auditável.
  - ✅ Eliminação de wrappers manuais (`asyncHandler`) graças ao suporte nativo a Promises no Express 5.
  - ⚠️ Exige disciplina arquitetural explícita para manter controllers finos e lógica isolada em services.

---

### ADR-004: Worker Assíncrono Embarcado com `node-cron` para Monitoramento DNS

- **Status:** Aceito e em Produção
- **Contexto:** O monitoramento contínuo de disponibilidade e latência de endpoints DNS é um requisito central do Dragon Play. Era necessário executar sondagens periódicas de forma confiável sem encarecer a infraestrutura de produção com brokers externos.
- **Decisão:** Implementar os componentes `dnsWorker` e `dnsMonitorEngine` executando de forma assíncrona no runtime Node.js sob agendamento do `node-cron`, com controle estrito de timeouts via Axios e trava anti-sobreposição (*overlap lock*).
- **Alternativas Avaliadas:**
  - *Fila Externa (BullMQ + Redis):* Introduziria um novo serviço gerenciado (Redis), custo mensal adicional e complexidade de monitoramento para um volume perfeitamente tratável in-process.
  - *Cron Job do Sistema Operacional chamando endpoint HTTP:* Acoplaria a infraestrutura do SO à aplicação e exigiria gerenciamento de tokens internos de máquina.
- **Consequências:**
  - ✅ Deploy único e autossuficiente com zero dependência externa de filas.
  - ✅ Acesso direto aos repositórios de dados com baixa latência.
  - ⚠️ Em um futuro cenário de múltiplas réplicas horizontais do backend, será necessário eleição de líder (*leader election* / *advisory lock* no PostgreSQL) ou extração do worker para um processo dedicado.

---

### ADR-005: Autenticação JWT em Cookies `HttpOnly`/`Secure` + 2FA TOTP Obrigatório

- **Status:** Aceito e em Produção
- **Contexto:** Como painel central de gestão financeira, CRM e infraestrutura, o comprometimento de uma sessão administrativa teria impacto severo. Armazenar JWT em `localStorage` expõe o token a qualquer eventual vetor XSS.
- **Decisão:** Emitir JWTs assinados e transportá-los exclusivamente em cookies `HttpOnly`, `Secure` (em produção) e `SameSite` restritivo, complementados por segundo fator **2FA TOTP** (`otplib` + `qrcode`) configurável no módulo `Settings`.
- **Alternativas Avaliadas:**
  - *JWT em `localStorage` + Header `Authorization: Bearer`:* Rejeitado pelo risco elevado de exfiltração via XSS.
  - *Sessões Server-Side em Redis:* Rejeitado pela dependência de infraestrutura adicional (coerente com ADR-004).
- **Consequências:**
  - ✅ Tokens inacessíveis ao JavaScript do navegador.
  - ✅ Proteção robusta contra reutilização de senhas vazadas graças ao 2FA TOTP.
  - ⚠️ Exige configuração rigorosa de `cors` (`credentials: true` + `APP_ORIGIN` exato) e proteção consistente contra CSRF via política `SameSite`.

---

### ADR-006: Cloudflare Turnstile como Barreira Anti-Bot Obrigatória em Produção

- **Status:** Aceito e em Produção
- **Contexto:** Endpoints públicos de login administrativo são alvos constantes de varreduras automatizadas e ataques distribuídos de *credential stuffing*.
- **Decisão:** Integrar o **Cloudflare Turnstile** no fluxo de autenticação com validação obrigatória *server-side* na API da Cloudflare em ambiente de produção.
- **Alternativas Avaliadas:**
  - *Google reCAPTCHA v2/v3:* Maior atrito para o usuário final (puzzles visuais) e maiores preocupações de privacidade/telemetria.
  - *Apenas Rate Limiting por IP:* Insuficiente contra ataques distribuídos provenientes de botnets com milhares de IPs residenciais.
- **Consequências:**
  - ✅ Bloqueio eficaz de automação maliciosa com experiência quase invisível para o administrador legítimo.
  - ✅ Complementa perfeitamente o `express-rate-limit` (6 tentativas / 15 min).
  - ⚠️ Cria dependência de conectividade de saída da API com o endpoint de verificação da Cloudflare (tratada com timeout seguro e política *fail-closed* em produção).

---

### ADR-007: Adoção do Oxlint para Análise Estática de Alta Velocidade

- **Status:** Aceito e em Produção
- **Contexto:** Durante o ciclo de evolução contínua, manter a higiene do código TypeScript/React sem desacelerar o workflow local e de CI era prioritário.
- **Decisão:** Adotar **Oxlint** (ecossistema Oxc em Rust) como linter principal do projeto.
- **Alternativas Avaliadas:**
  - *ESLint com dezenas de plugins TypeScript:* Tempo de execução significativamente maior e configuração propensa a conflitos de versões.
- **Consequências:**
  - ✅ Feedback em frações de segundo, incentivando execução constante antes de cada commit.
  - ✅ Detecção imediata de código morto, bugs de hooks React, problemas de performance e antipadrões TypeScript.

---

### ADR-008: Modelo de Administrador Único com Onboarding Controlado

- **Status:** Aceito e em Produção
- **Contexto:** A operação do Dragon Play é centralizada sob controle executivo exclusivo, sem necessidade de auto-registro público de usuários.
- **Decisão:** Implementar um fluxo de **onboarding único** que permite a criação segura da conta administrativa principal apenas quando a base de dados ainda não possui administrador registrado, bloqueando permanentemente novas criações após o provisionamento.
- **Alternativas Avaliadas:**
  - *Seed fixo com senha padrão no código:* Rejeitado por representar risco clássico de segurança (credenciais padrão esquecidas em produção).
  - *Sistema multi-tenant RBAC completo:* Complexidade desnecessária para o modelo de negócio atual.
- **Consequências:**
  - ✅ Elimina credenciais hardcoded ou senhas padrão de fábrica.
  - ✅ Reduz drasticamente a superfície de ataque de escalação de privilégios.
  - ⚠️ Evolução futura para múltiplos operadores exigirá criação de uma tabela de papéis/permissões controlada exclusivamente pelo administrador raiz.


---

## 4. Design da Camada de Abstração Dual-Database

A camada de persistência do **Dragon Play** foi projetada para eliminar qualquer dependência direta dos serviços de domínio em relação ao driver de banco de dados. Em vez de duplicar repositórios para SQLite e PostgreSQL, o sistema implementa um **Adapter Unificado de Consultas e Transações**.

### 4.1 Arquitetura da Camada de Dados

```mermaid
flowchart TB
    subgraph Services["Camada de Servicos"]
        S1["ClientsService"]
        S2["DnsService"]
        S3["ExpensesService"]
        S4["AuthService"]
    end

    subgraph DAL["Data Access Layer (Agnostica ao Motor)"]
        R["Repositorios Tipados\n(SQL Padrao ANSI + Parametros)"]
        Interface["Contrato DatabaseClient\n(query, queryOne, execute, transaction)"]
        Translator["Dialect Normalizer\n(? -> $1..$n | Booleans | Timestamps)"]
    end

    subgraph Drivers["Implementacoes Concretas"]
        PGImpl["PostgresAdapter\n(pg.Pool + SSL + Client Transaction)"]
        SQImpl["SqliteAdapter\n(better-sqlite3 + WAL + Foreign Keys)"]
    end

    S1 & S2 & S3 & S4 --> R
    R --> Interface
    Interface --> Translator
    Translator --> PGImpl
    Translator --> SQImpl
```

### 4.2 Contratos e Invariantes do Adapter

1. **Interface Assíncrona Única:** Embora `better-sqlite3` execute operações de forma síncrona em C++, o `SqliteAdapter` encapsula os retornos no mesmo contrato `Promise<T>` do `PostgresAdapter`. Isso assegura que toda a camada de negócio seja escrita uma única vez usando `async/await`.
2. **Tradução Segura de Placeholders:** Os repositórios escrevem consultas usando um padrão único de marcadores parametrizados. Quando o motor ativo é PostgreSQL, o tradutor converte os marcadores posicionais para `$1, $2, ...` respeitando literais de string — **jamais realizando interpolação direta de valores na string SQL**.
3. **Transações Atômicas:** O método `transaction(callback)` encapsula `BEGIN / COMMIT / ROLLBACK` em ambos os motores:
   - No **PostgreSQL**, adquire um `PoolClient` dedicado do pool, executa o bloco transacional e garante a liberação (`client.release()`) no bloco `finally`.
   - No **SQLite**, utiliza transações nativas coordenadas com `busy_timeout` configurado para evitar erros `SQLITE_BUSY` durante picos de escrita concorrente do `dnsWorker`.
4. **Inicialização Determinística de Schema:** No boot da aplicação, o gerenciador de migrações verifica o estado do schema e aplica tabelas e índices ausentes de forma idempotente (`CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS`), garantindo que tanto um ambiente local novo quanto uma instância PostgreSQL recém-provisionada subam prontos para operar.

### 4.3 Estratégia de Indexação Dual-Engine

Para manter tempos de resposta sub-50ms no Dashboard e no `DnsHistoryModal` mesmo após meses de coleta contínua:
- **Índice Composto em Histórico DNS:** `(dns_id, checked_at DESC)` — acelera drasticamente a consulta dos últimos N eventos de um endpoint específico no `DnsHistoryModal` e o cálculo de uptime recente.
- **Índices de Filtragem no CRM:** Índices em `status`, `expiration_date` e `server_id` — otimizam o carregamento do `Calendar`, os alertas de vencimento e o cálculo de ocupação de servidores.
- **Índices Financeiros:** Índice em `expense_date` e `category` para agregações mensais rápidas no módulo `Expenses` e no `Dashboard Overview`.

---

## 5. Arquitetura Interna do Motor DNS (`dnsMonitorEngine` & `dnsWorker`)

O monitoramento de DNS é uma carga de trabalho **I/O-bound e altamente sensível a falhas de rede externas**. Se mal projetado, um worker embarcado pode esgotar descritores de arquivo (*file descriptors*), vazar memória ou degradar a latência da API principal.

### 5.1 Divisão de Responsabilidades

| Componente | Responsabilidade Principal | Garantias Operacionais |
| :--- | :--- | :--- |
| **Agendador (`node-cron`)** | Dispara ticks periódicos conforme o intervalo configurado para a operação. | Expressão cron determinística com timezone padronizado. |
| **Orquestrador (`dnsWorker`)** | Busca os alvos DNS ativos no banco, controla a trava anti-sobreposição (*overlap guard*), distribui o lote com concorrência limitada e invoca a persistência dos resultados. | Garante que um ciclo lento nunca empilhe execuções simultâneas infinitas (*thundering herd*). |
| **Motor de Sondagem (`dnsMonitorEngine`)** | Executa a verificação técnica de cada alvo via Axios, mede a latência com precisão de milissegundos (`performance.now()` / monotonic clock), classifica o estado (`ONLINE`, `DEGRADED`, `OFFLINE`) e extrai metadados de erro. | Isolamento completo de exceções por alvo: a falha ou timeout de um endpoint jamais interrompe a verificação dos demais. |

### 5.2 Fluxo de Execução com Controle de Concorrência

```mermaid
sequenceDiagram
    participant Cron as node-cron
    participant Worker as dnsWorker
    participant Lock as Overlap Guard (In-Memory Flag)
    participant Engine as dnsMonitorEngine
    participant Target as Endpoints DNS Externos
    participant DB as Dual-DB Layer

    Cron->>Worker: Trigger ciclo agendado
    Worker->>Lock: Ciclo anterior ainda em execucao?
    alt Ciclo ja em andamento
        Lock-->>Worker: Sim -> Ignora tick (log warning)
    else Livre para executar
        Lock-->>Worker: Nao -> Adquire trava
        Worker->>DB: Carrega endpoints DNS ativos
        loop Lotes com Concorrencia Limitada
            Worker->>Engine: Sondar endpoint (com timeout rigido)
            Engine->>Target: Requisicao de probe (Axios)
            alt Resposta valida dentro do SLA
                Target-->>Engine: HTTP OK / Latencia baixa
                Engine-->>Worker: Status ONLINE + latencyMs
            else Resposta lenta acima do limiar
                Target-->>Engine: HTTP OK / Latencia elevada
                Engine-->>Worker: Status DEGRADED + latencyMs
            else Timeout / NXDOMAIN / Erro de Rede / 5xx
                Target--xEngine: Erro / Timeout
                Engine-->>Worker: Status OFFLINE + errorCode
            end
        end
        Worker->>DB: Persiste historico & atualiza estado atual
        Worker->>Lock: Libera trava (bloco finally)
    end
```

### 5.3 Análise de Modos de Falha e Efeitos (FMEA)

| Modo de Falha | Causa Raiz Potencial | Impacto Sem Mitigação | Mitigação Arquitetural Implementada |
| :--- | :--- | :--- | :--- |
| **Overlap de Ciclos Cron** | Múltiplos alvos atingem timeout simultaneamente, fazendo o ciclo exceder o intervalo do cron. | Acúmulo exponencial de promises, esgotamento de memória e CPU. | **Overlap Guard** com liberação garantida em bloco `finally`. |
| **Hanging Socket / Slowloris** | Endpoint externo aceita conexão TCP mas nunca envia resposta HTTP. | Worker travado indefinidamente. | **Timeout rígido** no Axios (conexão + leitura) e cancelamento controlado. |
| **Falso Positivo Transitório** | Micro-oscilação momentânea de rede ou jitter de DNS. | Alerta falso no Dashboard e ruído no histórico. | Classificação diferenciada entre `DEGRADED` e `OFFLINE` + registro preciso do motivo/código de erro no histórico. |
| **Crescimento Ilimitado da Tabela de Histórico** | Milhares de checagens acumuladas ao longo de meses. | Degradação progressiva das queries do `DnsHistoryModal`. | Indexação composta `(dns_id, checked_at DESC)`, consultas paginadas e política de retenção/arquivamento de logs antigos. |
| **Bloqueio de Escrita no SQLite** | Worker gravando resultados no mesmo milissegundo em que o admin salva um cliente. | Erro `SQLITE_BUSY`. | Modo **WAL** + `busy_timeout` + gravações concisas e indexadas. |


---

## 6. Arquitetura de Estado, Contextos & Renderização no Frontend

O frontend do **Dragon Play** (React 19 + TypeScript 6 + Vite 8 + Tailwind CSS v4) foi arquitetado para manter **alta responsividade visual (60fps)** mesmo com gráficos analíticos interativos, filtros dinâmicos no CRM e modais com animações complexas.

### 6.1 Separação Clara de Estados

Em vez de concentrar tudo em um único store monolítico que dispara re-renderizações globais desnecessárias, o estado da SPA é segregado em três categorias ortogonais:

| Categoria de Estado | Exemplos no Dragon Play | Estratégia de Gerenciamento |
| :--- | :--- | :--- |
| **Estado de Sessão & Identidade** | Status de autenticação, exigência de onboarding, estado de 2FA ativo, encerramento de sessão. | Contexto dedicado de autenticação sincronizado com a API via cookies `HttpOnly` (sem persistência de tokens em `localStorage`). |
| **Estado de Domínio / Servidor** | Listas de `Clients`, `Servers`, `Apps`, `Expenses`, `DNS Endpoints`, histórico no `DnsHistoryModal` e agregações do `Dashboard`. | Hooks customizados por domínio com estados explícitos de `loading`, `error`, `empty` e invalidação controlada após mutações (CRUD). |
| **Estado Efêmero de UI** | Filtros de tabela, termo de busca, aba ativa, mês selecionado no `Calendar`, abertura de modais e tooltips de gráficos. | Estado local de componente (`useState` / `useReducer`) para isolar re-renderizações ao menor subárvore possível. |

### 6.2 Otimizações de Renderização & Bundle

1. **Memoização Cirúrgica em Dashboards:** Transformações de séries temporais para o **Recharts** (agregações mensais de receita/despesa e curvas de latência DNS) são memoizadas para evitar recálculos em cada interação de UI não relacionada.
2. **Animações GPU-Accelerated (Framer Motion):** Transições de entrada/saída de modais (`DnsHistoryModal`, diálogos de confirmação e wizard de 2FA) operam estritamente sobre propriedades compostas (`transform` e `opacity`), evitando *layout thrashing*.
3. **Code Splitting via Vite 8:** Separação limpa de chunks entre núcleo da aplicação, bibliotecas de visualização (`recharts`), animações (`framer-motion`) e módulos secundários, reduzindo o *Time to Interactive (TTI)*.
4. **Tailwind CSS v4:** Geração sob demanda de utilitários CSS com payload final minúsculo e zero custo de runtime JavaScript para estilização.

---

## 7. Estratégias de Caching, Invalidação & Otimização de I/O

Para garantir uma experiência ágil sem sacrificar a consistência dos dados operacionais e financeiros:

- **Assets Estáticos Imutáveis:** O build do Vite 8 gera hashes criptográficos no nome de cada arquivo JS/CSS, permitindo cabeçalhos `Cache-Control: public, max-age=31536000, immutable` no reverse proxy, enquanto `index.html` utiliza revalidação imediata (`no-cache`) para entregas instantâneas de novas versões.
- **Agregações no Banco de Dados:** Cálculos de KPIs do Dashboard (soma de despesas do mês, contagem de clientes por status, ocupação de servidores) são executados diretamente via funções de agregação SQL (`SUM`, `COUNT`, `GROUP BY`) em vez de carregar tabelas inteiras na memória do Node.js.
- **Paginação & Limite de Janela no Histórico DNS:** O `DnsHistoryModal` requisita janelas delimitadas de histórico, evitando tráfego excessivo de JSON quando um endpoint acumula dezenas de milhares de verificações.
- **Connection Pooling Inteligente (PostgreSQL):** O driver `pg` reutiliza conexões TCP/TLS aquecidas, eliminando o overhead de handshake a cada chamada REST ou ciclo do `dnsWorker`.

---

## 8. Observabilidade, Disaster Recovery & Plano de Escalabilidade

### 8.1 Observabilidade Estruturada

O **Dragon Play** adota práticas pragmáticas de observabilidade adequadas a um sistema operacional crítico em produção:

- **Logging Estruturado:** Eventos de boot (motor de banco ativo: SQLite vs. PostgreSQL, status do `TRUST_PROXY_HOPS`, inicialização do `dnsWorker`), eventos de segurança (falhas de Turnstile, bloqueios de rate-limit, alterações de 2FA) e exceções não tratadas são registrados de forma padronizada, sempre sanitizados contra vazamento de credenciais ou tokens.
- **Healthcheck Operacional:** Endpoint de verificação de saúde validando a responsividade do processo HTTP e a conectividade ativa com o motor de banco de dados configurado.
- **Telemetria de Monitoramento DNS:** O próprio módulo `DNS Monitor` atua como um painel de observabilidade contínua para a infraestrutura externa da operação.

### 8.2 Disaster Recovery (RPO & RTO)

| Cenário de Contingência | Estratégia de Recuperação | Alvo Operacional |
| :--- | :--- | :--- |
| **Falha do Processo Node.js** | Reinício automático gerenciado pelo supervisor de processos / orquestrador da plataforma + retomada automática do `node-cron`. | **RTO < 1 minuto** |
| **Corrupção ou Perda de Dados (PostgreSQL)** | Restauração a partir de snapshots automatizados / Point-in-Time Recovery (PITR) do provedor cloud. | **RPO ≤ 15 min – 24h** (conforme plano cloud) |
| **Backup em Modo Edge (SQLite)** | Cópia consistente online (API de backup do SQLite / checkpoint WAL) armazenada fora do servidor primário. | **RPO ≤ 24 horas** |
| **Perda de Dispositivo 2FA** | Procedimento administrativo controlado via acesso direto ao servidor/banco de produção conforme runbook interno (sem backdoors na API pública). | Recuperação auditada e segura |

### 8.3 Plano de Escalabilidade Horizontal (Evolução Futura)

Embora o **Monólito Modular** com PostgreSQL atenda com ampla folga a operação atual, a arquitetura foi desenhada com um caminho claro de evolução caso o volume cresça em ordens de grandeza:

```mermaid
flowchart LR
    Stage1["Estagio Atual (Producao)\n1 Instancia Node.js + Express 5\n+ dnsWorker Embarcado\n+ PostgreSQL Cloud"]
    Stage2["Estagio 2 (Separacao de Worker)\nN Instancias API Stateless (Load Balanced)\n+ 1 Instancia Dedicada dnsWorker\n+ PostgreSQL com Read Replica"]
    Stage3["Estagio 3 (Alta Escala Distribuida)\nMulti-Region Probes DNS\n+ Fila Distribuida (Redis/BullMQ)\n+ Particionamento Mensal de dns_history"]

    Stage1 -->|"Crescimento de trafego HTTP"| Stage2
    Stage2 -->|"Centenas/Milhares de alvos DNS"| Stage3
```

1. **Estágio 1 → Estágio 2:** Como a autenticação utiliza JWT stateless em cookies e a persistência já usa PostgreSQL via pool, escalar a API horizontalmente exige apenas desativar o agendador `node-cron` nas réplicas HTTP (via flag de ambiente) e manter uma instância dedicada ao `dnsWorker` (ou utilizar *PostgreSQL Advisory Locks* para eleição de líder).
2. **Estágio 2 → Estágio 3:** Caso o volume de séries temporais em `dns_history` atinja dezenas de milhões de registros, o PostgreSQL suporta particionamento declarativo por mês (`PARTITION BY RANGE (checked_at)`) sem exigir alterações nos serviços de domínio.


---

## 9. Arquitetura de Fronteira & Fluxos Críticos de Dados

Esta seção documenta três fluxos ponta a ponta (*end-to-end*) que atravessam múltiplas camadas e módulos do **Dragon Play**, evidenciando como a arquitetura garante consistência transacional, baixa latência e integridade operacional.

### 9.1 Fluxo 1 — Renovação de Assinante com Impacto Multi-Módulo

Quando o administrador renova um assinante no módulo `Clients`, a operação impacta simultaneamente a vigência do cliente, os indicadores de receita do `Dashboard Overview` e a agenda futura do `Calendar`.

```mermaid
sequenceDiagram
    participant Admin as Administrador (Clients UI)
    participant API as Express 5 (Clients Controller)
    participant Auth as Auth Guard (JWT Cookie)
    participant Svc as ClientLifecycleService
    participant DAL as Dual-DB Adapter (Transaction)
    participant DB as PostgreSQL / SQLite

    Admin->>API: PATCH /api/clients/:id/renew (cookie HttpOnly)
    API->>Auth: Valida assinatura JWT e expiracao
    Auth-->>API: Sessao administrativa valida
    API->>Svc: renewClient(clientId, renewalPayload)
    Svc->>DAL: Inicia transacao atomica (BEGIN)
    DAL->>DB: Busca cliente atual e valida integridade
    DB-->>DAL: Registro do cliente + servidor vinculado
    Svc->>Svc: Calcula nova expiration_date (UTC) e atualiza status
    DAL->>DB: UPDATE clients SET expiration_date, status, updated_at
    DAL->>DB: COMMIT
    DAL-->>Svc: Registro atualizado
    Svc-->>API: Payload normalizado (ISO-8601 UTC)
    API-->>Admin: HTTP 200 OK
    Admin->>Admin: Invalida cache local de Clients, Dashboard e Calendar
```

### 9.2 Fluxo 2 — Sondagem DNS Sob Demanda & Inspeção no `DnsHistoryModal`

Além do agendamento automático via `node-cron`, o operador pode disparar uma sondagem imediata após aplicar uma correção de DNS e inspecionar o gráfico atualizado no `DnsHistoryModal`.

```mermaid
sequenceDiagram
    participant Admin as Administrador (DNS Monitor UI)
    participant API as Express 5 (DNS Controller)
    participant Svc as DnsManagementService
    participant Engine as dnsMonitorEngine (Axios)
    participant Target as Endpoint DNS Alvo
    participant DB as Dual-DB Layer

    Admin->>API: POST /api/dns/:id/check-now
    API->>Svc: triggerManualProbe(dnsId)
    Svc->>DB: Carrega configuracao do endpoint
    Svc->>Engine: probeSingleTarget(endpoint, strictTimeout)
    Engine->>Target: Requisicao de verificacao
    Target-->>Engine: Resposta / Latencia medida (ms)
    Engine-->>Svc: ProbeResult (status, latencyMs, diagnosticCode)
    Svc->>DB: INSERT em dns_history + UPDATE em dns_endpoints
    Svc-->>API: Novo estado + registro historico
    API-->>Admin: HTTP 200 OK (atualiza badge e grafico Recharts)
```

### 9.3 Fluxo 3 — Agregação Analítica do Dashboard Overview

Para manter o carregamento inicial da tela principal rápido mesmo com milhares de registros históricos:

1. **Execução Paralela Controlada:** O serviço de analytics dispara as agregações independentes (KPIs financeiros do mês, contagem de clientes por status, ocupação de servidores e resumo de saúde DNS) via `Promise.all` sobre o pool de conexões.
2. **Processamento no Motor SQL:** Somas, contagens e agrupamentos ocorrem diretamente no PostgreSQL/SQLite utilizando os índices definidos, transferindo pela rede apenas os totais agregados em vez de tabelas brutas.
3. **Normalização Tipada:** A resposta final chega ao frontend já estruturada sob interfaces TypeScript 6 estritas, pronta para alimentar diretamente os cards de KPI e os gráficos **Recharts**.

---

## 10. Arquitetura de UI/UX, Design System & Composição React 19

### 10.1 Hierarquia Conceitual de Componentes

A interface do **Dragon Play** segue uma arquitetura modular de componentes que separa claramente **infraestrutura visual**, **componentes de domínio** e **orquestração de página**:

```mermaid
flowchart TB
    Root["App Root\n(AuthProvider + Router + ErrorBoundary)"]
    Guard{"Sessao Valida?"}
    Public["Public Shell\n(Login + Cloudflare Turnstile + Onboarding + 2FA Challenge)"]
    Private["Authenticated App Shell\n(Sidebar + Topbar + Global Alerts + Outlet)"]

    subgraph Pages["Modulos de Dominio (8 Paginas)"]
        P1["Dashboard Overview"]
        P2["Clients (CRM)"]
        P3["DNS Monitor"]
        P4["Servers"]
        P5["Apps"]
        P6["Expenses"]
        P7["Calendar"]
        P8["Settings & 2FA"]
    end

    subgraph Shared["Biblioteca Interna de UI"]
        UI1["DataTable & FilterBar"]
        UI2["KpiCard & StatusBadge"]
        UI3["Recharts Wrappers Responsivos"]
        UI4["Framer Motion Modals\n(ex: DnsHistoryModal, 2FA QR Modal)"]
    end

    Root --> Guard
    Guard -->|"Nao"| Public
    Guard -->|"Sim"| Private
    Private --> Pages
    Pages --> Shared
```

### 10.2 Padrões de Engenharia de Frontend Adotados

- **Error Boundaries Estratégicos:** Falhas inesperadas de renderização em um gráfico ou modal específico são contidas por fronteiras de erro, evitando tela branca (*white screen of death*) em toda a aplicação.
- **Estados Completos de Assincronicidade:** Todo módulo implementa explicitamente os quatro estados visuais: `loading` (skeletons), `error` (mensagem acionável com opção de retry), `empty` (orientação para primeiro cadastro) e `data` (conteúdo principal).
- **Desacoplamento da Camada HTTP:** Componentes React nunca invocam diretamente URLs hardcoded espalhadas pela UI; todas as requisições passam por clientes tipados que configuram `credentials: 'include'` (para envio automático do cookie `HttpOnly`) e tratam centralizadamente respostas `401 Unauthorized` redirecionando para a autenticação.
- **Consistência Visual via Tailwind CSS v4:** Tokens semânticos de cor, espaçamento, tipografia e elevação garantem que todos os 8 módulos pareçam parte de um único produto coeso e maduro.


---

## 11. Planejamento de Capacidade, Dimensionamento & Tuning

Para garantir que o **Dragon Play** opere com folga em produção sob crescimento contínuo da base de assinantes e de endpoints DNS monitorados, foi estabelecido um modelo explícito de dimensionamento.

### 11.1 Projeção de Crescimento da Tabela `dns_history`

A tabela `dns_history` é a principal fonte de crescimento volumétrico do banco de dados devido à natureza contínua do `dnsWorker`:

| Cenário Operacional | Endpoints DNS Ativos | Intervalo de Sondagem | Registros / Dia | Registros / Ano | Estratégia Recomendada |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Operação Compacta** | 10 endpoints | A cada 5 min | ~2.880 | ~1,05 milhão | SQLite WAL ou PostgreSQL padrão com índice composto. |
| **Operação Média (Atual)** | 30 endpoints | A cada 2–5 min | ~8.640 – 21.600 | ~3,1M – 7,8M | PostgreSQL Cloud com índice `(dns_endpoint_id, checked_at DESC)` e política de retenção de 90–180 dias. |
| **Operação Alta Escala** | 150+ endpoints | A cada 1 min | ~216.000 | ~78,8 milhões | PostgreSQL com particionamento mensal (`PARTITION BY RANGE`) + worker dedicado. |

### 11.2 Tuning dos Motores de Banco de Dados

#### PostgreSQL (`pg` em Produção Cloud)
- **Pool de Conexões:** Dimensionado de forma conservadora (`max` adequado ao plano da instância) para evitar exaustão de conexões do PostgreSQL enquanto atende simultaneamente requisições REST do administrador e gravações periódicas do `dnsWorker`.
- **Timeouts Defensivos:** `connectionTimeoutMillis` e `idleTimeoutMillis` configurados para reciclar conexões ociosas e falhar rapidamente em caso de instabilidade de rede entre a API e o banco.
- **SSL/TLS:** Criptografia de transporte habilitada para proteger dados de CRM, despesas e hashes administrativos em trânsito.

#### SQLite (`better-sqlite3` em Modo Local / Edge)
- **`PRAGMA journal_mode = WAL`:** Permite leituras concorrentes enquanto o `dnsWorker` realiza gravações, eliminando bloqueios perceptíveis na interface.
- **`PRAGMA foreign_keys = ON`:** Garante integridade referencial equivalente à do PostgreSQL (no SQLite, chaves estrangeiras vêm desabilitadas por padrão se não ativadas por conexão).
- **`PRAGMA busy_timeout = 5000`:** Evita erros imediatos de contenção (`SQLITE_BUSY`) durante picos momentâneos de escrita simultânea.
- **`PRAGMA synchronous = NORMAL`:** Equilíbrio ideal entre segurança de durabilidade em modo WAL e performance de I/O em disco.

---

## 12. Governança de Migrações & Estratégia de Zero-Downtime Deploy

Em sistemas sob **manutenção evolutiva contínua**, alterações de schema de banco de dados representam o maior risco de indisponibilidade. O **Dragon Play** segue disciplina estrita de evolução de schema:

1. **Padrão *Expand-and-Contract*:** Novas colunas são inicialmente introduzidas como opcionais ou com valores padrão seguros (*expand*), o código da aplicação é atualizado para gravar e ler o novo formato, e somente em uma janela posterior colunas obsoletas são removidas (*contract*).
2. **Migrações Idempotentes e Dual-Dialect:** Toda alteração estrutural é validada tanto em SQLite quanto em PostgreSQL antes do release, garantindo que reinicializações do processo não causem falhas de schema duplicado.
3. **Compatibilidade Retroativa entre SPA e API:** Durante janelas de deploy, uma aba já aberta do navegador do administrador pode temporariamente executar a versão anterior do bundle Vite 8 contra a nova API Express 5; por isso, campos existentes nos contratos JSON nunca têm seus tipos quebrados abruptamente.
4. **Backup Pré-Migração:** Antes de qualquer migração estrutural relevante em produção, um snapshot explícito do banco PostgreSQL é assegurado como ponto de restauração garantido.

---

## 13. Matriz de Riscos Arquiteturais & Evolução Técnica

A tabela abaixo registra os riscos arquiteturais monitorados ativamente durante o ciclo de melhoria contínua:

| ID | Risco Arquitetural | Probabilidade | Impacto | Mitigação Atual / Plano de Evolução |
| :--- | :--- | :---: | :---: | :--- |
| **AR-01** | Indisponibilidade temporária da API de verificação do Cloudflare Turnstile. | Baixa | Alto | Timeout controlado na chamada *server-side* e postura *fail-closed* em produção; monitoramento de status Cloudflare. |
| **AR-02** | Crescimento prolongado de `dns_history` afetando uso de disco em planos menores. | Média | Médio | Política periódica de retenção/limpeza de histórico antigo preservando agregados de uptime. |
| **AR-03** | Necessidade futura de múltiplos operadores com diferentes níveis de acesso. | Média | Médio | Domínio de autenticação isolado em `AuthService`, pronto para evolução futura de modelo *single-admin* para RBAC granular sem refatorar os outros 7 módulos. |
| **AR-04** | Escalabilidade para múltiplas réplicas horizontais do backend com `node-cron` embarcado. | Baixa | Médio | Desacoplamento já existente entre `dnsWorker` e rotas HTTP permite extração para processo worker dedicado ou coordenação via *PostgreSQL Advisory Locks*. |
| **AR-05** | Deriva de comportamento entre SQLite e PostgreSQL em novas features complexas. | Baixa | Alto | Validação obrigatória em ambos os motores no checklist de release e centralização total do acesso a dados no Dual-DB Adapter. |


---

## 14. Catálogo de Padrões de Projeto (*Design Patterns*) Aplicados

A qualidade estrutural do **Dragon Play** decorre da aplicação pragmática de padrões de engenharia consolidados — utilizados apenas onde resolvem problemas reais de acoplamento, resiliência ou manutenção, evitando *over-engineering*.

### 14.1 Adapter Pattern — Abstração Dual-Database

- **Problema Resolvido:** `better-sqlite3` possui API síncrona com placeholders `?` e booleanos inteiros (`0`/`1`), enquanto `pg` (PostgreSQL) possui API assíncrona com pool de conexões, placeholders `$1..$n` e booleanos nativos.
- **Aplicação no Dragon Play:** A camada `DatabaseClient` encapsula ambos os drivers atrás de um contrato único assíncrono (`query`, `queryOne`, `execute`, `transaction`), permitindo que os serviços de negócio desconheçam completamente qual banco está ativo.
- **Benefício:** Troca transparente entre modo local/edge e produção cloud controlada exclusivamente por variável de ambiente (`DATABASE_URL`).

### 14.2 Repository Pattern — Isolamento de Persistência

- **Problema Resolvido:** Consultas SQL espalhadas por controllers Express dificultam auditoria de segurança, testes e otimização de índices.
- **Aplicação no Dragon Play:** Cada domínio (`Clients`, `DNS`, `Servers`, `Apps`, `Expenses`, `Auth`) concentra suas consultas parametrizadas em repositórios dedicados, retornando entidades tipadas em TypeScript 6.
- **Benefício:** Facilita a verificação de 100% de parametrização contra SQL Injection e centraliza o mapeamento de colunas snake_case (SQL) para camelCase (TypeScript).

### 14.3 Chain of Responsibility — Pipeline de Segurança Express 5

- **Problema Resolvido:** Garantir que toda requisição atravesse uma sequência ordenada e intransponível de barreiras de segurança antes de alcançar a lógica de negócio.
- **Aplicação no Dragon Play:** Encadeamento determinístico de middlewares:
  1. `helmet` (CSP, HSTS, cabeçalhos de proteção);
  2. `cors` (validação estrita de `APP_ORIGIN`);
  3. `cookie-parser` & `express.json` (com limite de tamanho de payload);
  4. `express-rate-limit` (6 tentativas/IP/15 min usando `TRUST_PROXY_HOPS`);
  5. Middleware de verificação **Cloudflare Turnstile** nas rotas de entrada;
  6. `AuthGuard` (verificação criptográfica de assinatura e expiração do JWT no cookie `HttpOnly`).
- **Benefício:** Rejeição imediata de tráfego abusivo nas primeiras camadas com custo computacional mínimo.

### 14.4 Guard / Lock Pattern — Prevenção de Overlap no `dnsWorker`

- **Problema Resolvido:** Sob alta latência ou múltiplos timeouts de rede externa, um agendador `node-cron` pode iniciar uma nova rodada antes de a rodada anterior encerrar.
- **Aplicação no Dragon Play:** Trava de execução controlada (*overlap guard*) verificada no início de cada tick do cron e liberada garantidamente em bloco `finally`, combinada a timeouts defensivos no **Axios** dentro do `dnsMonitorEngine`.
- **Benefício:** Estabilidade previsível de memória e sockets abertos no runtime Node.js 24/7.

### 14.5 Two-Phase Enrollment Pattern — Ativação Segura de 2FA TOTP

- **Problema Resolvido:** Risco de trancar o administrador único fora do sistema caso o 2FA seja ativado antes de confirmar que o aplicativo autenticador leu corretamente o segredo.
- **Aplicação no Dragon Play:** Fase 1 gera o segredo TOTP (`otplib`) e exibe o QR Code (`qrcode`); Fase 2 exige a submissão de um código de 6 dígitos válido para efetivar a ativação no banco de dados.
- **Benefício:** Elimina *lockouts* acidentais em produção sem abrir brechas de bypass.

### 14.6 Custom Hooks & Composition Pattern — Frontend React 19

- **Problema Resolvido:** Duplicação de lógica de requisição HTTP, estados de carregamento/erro e controle de modais entre os 8 módulos da SPA.
- **Aplicação no Dragon Play:** Encapsulamento de chamadas de domínio, controle de filtros e gerenciamento de modais animados (`DnsHistoryModal`, diálogos de confirmação) em hooks reutilizáveis e componentes compostos com Tailwind CSS v4.
- **Benefício:** Código de interface limpo, altamente legível e de manutenção ágil.

---

## 15. Runbook Técnico de Operação & Troubleshooting de Engenharia

Este runbook documenta os procedimentos sistemáticos de diagnóstico utilizados durante a operação em produção e manutenção evolutiva do **Dragon Play**.

### 15.1 Diagnóstico de Conectividade & Performance de Banco de Dados

| Sintoma Observado | Causa Provável | Procedimento de Verificação & Resolução |
| :--- | :--- | :--- |
| Erro de conexão ou timeout no startup em produção Cloud | `DATABASE_URL` ausente/incorreta ou política SSL/TLS divergente no provedor PostgreSQL. | Validar injeção da variável de ambiente no painel da infraestrutura, confirmar liberação de firewall/IP e parâmetros TLS do pool `pg`. |
| Aumento de latência na abertura do `DnsHistoryModal` | Crescimento elevado de registros em `dns_history` ou janela de consulta muito extensa. | Verificar plano de execução (`EXPLAIN ANALYZE` no PostgreSQL / `EXPLAIN QUERY PLAN` no SQLite) confirmando uso do índice composto `(dns_endpoint_id, checked_at DESC)` e aplicar política de retenção de histórico antigo. |
| Ocorrência de `SQLITE_BUSY` em ambiente local/edge | Escrita concorrente intensa do `dnsWorker` sem modo WAL ou `busy_timeout` insuficiente. | Confirmar ativação de `PRAGMA journal_mode = WAL` e `PRAGMA busy_timeout` no inicializador do `SqliteAdapter`. |

### 15.2 Diagnóstico de Proxy, CORS & Rate Limiting

| Sintoma Observado | Causa Provável | Procedimento de Verificação & Resolução |
| :--- | :--- | :--- |
| Todos os acessos bloqueados simultaneamente com HTTP `429` | `TRUST_PROXY_HOPS` configurado como `0` atrás de reverse proxy, fazendo todos os clientes compartilharem o IP interno do proxy. | Ajustar `TRUST_PROXY_HOPS` exatamente para o número real de saltos confiáveis (ex.: `1` ou `2`) e validar o IP resolvido nos logs. |
| Navegador bloqueia respostas da API com erro de CORS | Divergência exata entre a URL acessada pelo frontend e a variável `APP_ORIGIN` (ex.: `http` vs. `https`, porta ou barra final). | Alinhar `APP_ORIGIN` exatamente ao esquema + domínio (+ porta, se houver) do frontend de produção. |
| Cookie de sessão não é persistido após login bem-sucedido | Ambiente servido em HTTP puro com flag `Secure` ativa ou configuração incorreta de `SameSite` entre subdomínios distintos. | Garantir terminação HTTPS/TLS válida no reverse proxy e coerência de domínio entre SPA e API. |
| Rejeição constante no login com erro de Turnstile | Descasamento entre `VITE_TURNSTILE_SITE_KEY` (frontend) e `TURNSTILE_SECRET_KEY` (backend), ou domínio não listado no painel Cloudflare Turnstile. | Validar par de chaves no painel Cloudflare e confirmar que o domínio de produção consta na lista de hostnames autorizados do widget. |

### 15.3 Diagnóstico do Motor DNS (`dnsWorker` & `dnsMonitorEngine`)

| Sintoma Observado | Causa Provável | Procedimento de Verificação & Resolução |
| :--- | :--- | :--- |
| Todos os endpoints aparecem repentinamente como `OFFLINE` | Perda temporária de saída de rede ou resolução DNS no host onde o servidor Node.js está hospedado. | Verificar conectividade de saída (*egress*) do host de aplicação antes de assumir queda simultânea de todos os alvos externos. |
| Logs indicam ciclos cron ignorados repetidamente | Quantidade elevada de endpoints atingindo timeout máximo no mesmo lote. | Revisar limiar de timeout do Axios, ajustar concorrência do lote no `dnsWorker` ou desativar endpoints obsoletos (`is_active = false`). |
| Divergência de horário nos gráficos do `DnsHistoryModal` | Diferença entre fuso horário do servidor (UTC) e relógio local do navegador. | Confirmar que a API retorna sempre timestamps ISO-8601 com sufixo `Z` (UTC) e que a formatação local ocorre estritamente no frontend. |

---

## 16. Glossário Arquitetural & Referências Cruzadas

- **Dual-Database Architecture:** Padrão que permite à mesma aplicação alternar transparentemente entre **SQLite (`better-sqlite3`)** e **PostgreSQL (`pg`)** por configuração de ambiente.
- **Overlap Guard:** Mecanismo de trava em memória que impede execuções sobrepostas do `dnsWorker` quando um ciclo `node-cron` excede seu intervalo programado.
- **Fail-Closed:** Princípio de segurança segundo o qual a falha de um componente de verificação (como Cloudflare Turnstile ou configuração ausente em produção) resulta na recusa segura da operação em vez de permitir passagem sem validação.
- **WAL Mode (Write-Ahead Logging):** Modo de journaling do SQLite que habilita leituras concorrentes simultâneas a gravações, elevando drasticamente a performance em cenários com workers de background.
- **Two-Phase Enrollment (2FA):** Estratégia de ativação de TOTP em duas fases garantindo que o usuário comprovou a posse de um código válido antes de tornar o segundo fator obrigatório.

### Navegação Relacionada
- Visão Executiva, Módulos e Roadmap: [README.md](../README.md)
- Modelagem STRIDE, OWASP Top 10 e Playbook de Incidentes: [SECURITY_AND_NDA.md](./SECURITY_AND_NDA.md)
- Termos de Confidencialidade Freelance: [LICENSE-NDA.md](../LICENSE-NDA.md)


---

## 17. Especificação Conceitual de Contratos JSON & Envelopes de API

Para demonstrar o rigor de design de contratos entre o backend **Express 5 + TypeScript 6** e o frontend **React 19**, esta seção apresenta os **esquemas conceituais** dos principais payloads trafegados pela API. *(Todos os campos e valores abaixo são estritamente ilustrativos e sanitizados sob NDA.)*

### 17.1 Contrato Conceitual — Dashboard Analytics Overview

```json
{
  "period": {
    "year": 2026,
    "month": 12,
    "timezone": "UTC"
  },
  "financial": {
    "activeRecurringRevenue": 18450.00,
    "totalPeriodExpenses": 4120.50,
    "netMarginValue": 14329.50,
    "netMarginPercent": 77.67,
    "averageRevenuePerClient": 49.86
  },
  "clients": {
    "totalActive": 370,
    "expiringSoonCount": 18,
    "expiredCount": 9,
    "suspendedCount": 4
  },
  "infrastructure": {
    "serversTotal": 6,
    "serversNearCapacity": 1,
    "averageOccupancyPercent": 68.4,
    "dnsEndpointsTotal": 14,
    "dnsOnline": 13,
    "dnsDegraded": 1,
    "dnsOffline": 0
  },
  "generatedAt": "2026-12-29T15:00:00.000Z"
}
```

### 17.2 Contrato Conceitual — Série Histórica DNS (`DnsHistoryModal`)

```json
{
  "endpoint": {
    "id": 4,
    "label": "Primary Edge Resolver A",
    "hostTarget": "dns-edge-example.invalid",
    "currentStatus": "ONLINE",
    "lastLatencyMs": 42,
    "isActive": true,
    "lastCheckedAt": "2026-12-29T14:58:00.000Z"
  },
  "summary": {
    "windowHours": 24,
    "totalChecks": 288,
    "uptimePercent": 99.65,
    "averageLatencyMs": 47,
    "maxLatencyMs": 312,
    "incidentsCount": 1
  },
  "history": [
    {
      "id": 98412,
      "status": "ONLINE",
      "latencyMs": 42,
      "diagnosticCode": "OK",
      "checkedAt": "2026-12-29T14:58:00.000Z"
    },
    {
      "id": 98411,
      "status": "DEGRADED",
      "latencyMs": 312,
      "diagnosticCode": "HIGH_LATENCY",
      "checkedAt": "2026-12-29T14:53:00.000Z"
    },
    {
      "id": 98410,
      "status": "OFFLINE",
      "latencyMs": 5000,
      "diagnosticCode": "ETIMEDOUT",
      "checkedAt": "2026-12-29T14:48:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "totalItems": 288,
    "hasNextPage": true
  }
}
```

### 17.3 Contrato Conceitual — Envelope Padronizado de Erro

Todas as exceções tratadas no pipeline do **Express 5** convergem para um formato previsível, evitando vazamento de detalhes internos em produção:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Limite de tentativas excedido. Tente novamente em alguns minutos.",
    "statusCode": 429,
    "requestId": "req_01JXYZEXAMPLE",
    "timestamp": "2026-12-29T15:01:12.000Z"
  }
}
```

#### Taxonomia de Códigos de Erro de Domínio

- `AUTH_REQUIRED` (`401`): Cookie JWT ausente, expirado ou com assinatura inválida.
- `AUTH_INVALID_CREDENTIALS` (`401`): Senha divergente no `bcryptjs` (mensagem intencionalmente genérica).
- `AUTH_TURNSTILE_FAILED` (`403`): Falha na validação *server-side* do Cloudflare Turnstile em produção.
- `AUTH_2FA_REQUIRED` (`200` / desafio intermediário): Senha válida, aguardando código TOTP de 6 dígitos (`otplib`).
- `AUTH_2FA_INVALID` (`401`): Código TOTP inválido ou fora da janela permitida.
- `AUTH_ONBOARDING_LOCKED` (`403` / `409`): Tentativa de criar administrador após o provisionamento único.
- `RATE_LIMIT_EXCEEDED` (`429`): Mais de 6 tentativas por IP em 15 minutos.
- `VALIDATION_ERROR` (`400`): Payload inválido ou violação de regra de domínio.
- `RESOURCE_CONFLICT` (`409`): Tentativa de excluir servidor com clientes ativos ou violação de unicidade.
- `INTERNAL_SERVER_ERROR` (`500`): Erro inesperado sanitizado sem stack trace em produção.

---

## 18. Ciclo de Vida do Processo, Graceful Shutdown & Automação

Um serviço de longa duração que executa simultaneamente uma **API HTTP (Express 5)**, um **pool de conexões PostgreSQL (`pg`)** (ou conexão WAL `better-sqlite3`) e um **worker agendado (`node-cron`)** precisa controlar rigidamente tanto sua sequência de inicialização quanto seu encerramento.

### 18.1 Sequência Determinística de Boot (*Startup Sequence*)

```mermaid
flowchart TD
    B1["1. Leitura e Validacao de Variaveis de Ambiente\n(Fail-Fast se JWT_SECRET / APP_ORIGIN / Turnstile ausentes em prod)"]
    B2["2. Selecao do Motor Dual-Database\n(DATABASE_URL -> pg Pool | Local -> better-sqlite3 WAL)"]
    B3["3. Execucao Idempotente de Schema & Indices\n(Tabelas + Indices Compostos + Foreign Keys)"]
    B4["4. Configuracao do Pipeline Express 5\n(TRUST_PROXY_HOPS + Helmet + CORS + Rate Limit + Rotas)"]
    B5["5. Inicio do Listener HTTP\n(Pronto para Healthcheck e Trafego)"]
    B6["6. Registro do Agendador node-cron\n(Inicializacao do dnsWorker com Overlap Guard)"]

    B1 --> B2 --> B3 --> B4 --> B5 --> B6
```

1. **Validação *Fail-Fast* de Ambiente:** Antes de abrir qualquer porta TCP, a aplicação valida que todas as variáveis críticas estão presentes e bem-formadas em produção (incluindo `JWT_SECRET`, `APP_ORIGIN`, `TRUST_PROXY_HOPS` e `TURNSTILE_SECRET_KEY`). Se alguma faltar, o processo encerra imediatamente com erro explícito no log, impedindo subida em estado inseguro.
2. **Inicialização do Banco:** O adapter Dual-Database estabelece conectividade (testando o pool `pg` ou aplicando pragmas WAL no `better-sqlite3`) e garante que o schema e os índices estejam prontos.
3. **Ativação Ordenada:** O servidor HTTP só passa a aceitar requisições após o banco estar validado, e o `dnsWorker` só inicia seu agendamento `node-cron` após a camada de dados estar operacional.

### 18.2 Procedimento de *Graceful Shutdown* (`SIGTERM` / `SIGINT`)

Durante deploys de manutenção evolutiva ou reinicializações planejadas da infraestrutura cloud:

1. **Captura de Sinal:** O processo Node.js intercepta `SIGTERM` e `SIGINT`.
2. **Interrupção de Novos Ciclos DNS:** A tarefa `node-cron` do `dnsWorker` é parada imediatamente para não iniciar novas sondagens durante o desligamento.
3. **Drenagem do Servidor HTTP:** `server.close()` impede novas conexões TCP enquanto aguarda a conclusão limpa das requisições REST em andamento.
4. **Aguardo Controlado de Sondagens Ativas:** Caso um ciclo do `dnsMonitorEngine` esteja em execução, aguarda brevemente sua finalização segura (dentro de um timeout máximo de desligamento) para evitar gravações parciais.
5. **Fechamento Limpo do Banco:** Encerra o pool `pg.end()` (no PostgreSQL) ou fecha a conexão `better-sqlite3` com checkpoint WAL limpo (no SQLite), finalizando o processo com código de saída `0`.

### 18.3 Automação Operacional (Bash / PowerShell)

A rotina de engenharia inclui scripts cross-platform (Bash em servidores Linux e PowerShell em estações Windows) cobrindo:
- **Validação Pré-Deploy:** Execução sequencial de `oxlint`, verificação de tipos TypeScript 6 no frontend e backend e compilação completa do bundle Vite 8.
- **Verificação de Saúde Pós-Deploy:** Checagem automatizada de status HTTP, cabeçalhos de segurança (`CSP`, `HSTS`) e disponibilidade do banco de dados.
- **Rotina de Backup & Integridade:** Extração segura de snapshots (PostgreSQL `pg_dump` / cloud snapshot ou backup WAL-safe do SQLite) com verificação de integridade.


---

## 19. Matriz de Compatibilidade SQL & Consultas Portáveis (Dual-DB)

Um dos desafios técnicos mais sutis de operar **SQLite (`better-sqlite3`)** e **PostgreSQL (`pg`)** sob a mesma base de código TypeScript é evitar recursos proprietários de um motor que quebrem silenciosamente no outro. O **Dragon Play** adota um guia rigoroso de **SQL Portável** na camada de repositórios.

### 19.1 Padrões de Compatibilidade Garantidos pela Camada de Dados

| Operação SQL | Armadilha Comum | Padrão Portável Adotado no Dragon Play |
| :--- | :--- | :--- |
| **Parâmetros Vinculados** | Misturar `?` (SQLite) com `$1` (PostgreSQL) no código de domínio. | Repositórios usam formato único de placeholder; o `PostgresAdapter` traduz deterministicamente para `$1, $2, ...` preservando literais de string. |
| **Paginação & Limite** | Sintaxes proprietárias ou ordenação não determinística causando registros duplicados entre páginas. | Sempre utilizar `ORDER BY <coluna_indexada> DESC, id DESC LIMIT ? OFFSET ?` garantindo ordenação estável em ambos os motores. |
| **Datas & Intervalos Temporais** | Funções específicas (`datetime('now')` vs. `NOW() - INTERVAL '24 hours'`) espalhadas em queries. | Cálculo de fronteiras de janela temporal em UTC no TypeScript (ISO-8601) passado como parâmetro vinculado, tornando a query 100% agnóstica ao motor. |
| **Booleanos em Filtros** | Comparar `= true` no SQLite antigo ou `= 1` no PostgreSQL (erro de tipo `integer = boolean`). | Normalização explícita na camada de adapter convertendo parâmetros e colunas booleanas de acordo com o driver ativo. |
| **Inserção com Retorno de ID** | `lastInsertRowid` no `better-sqlite3` vs. `RETURNING id` no `pg`. | Contrato unificado `insertAndReturnId` / `execute` encapsulando o retorno do identificador gerado sem expor detalhes do driver ao serviço. |
| **Busca Textual Case-Insensitive** | `ILIKE` existe no PostgreSQL, mas não no SQLite; `LIKE` no SQLite tem comportamento distinto para Unicode. | Padronização via `LOWER(coluna) LIKE LOWER(?)` em filtros textuais de CRM, servidores e despesas, mantendo comportamento idêntico em ambos os motores. |
| **Agregações com Tabela Vazia** | `SUM(amount)` retorna `NULL` quando não há despesas no período, quebrando cálculos aritméticos se não tratado. | Uso sistemático de `COALESCE(SUM(amount), 0)` em todas as queries financeiras do `Dashboard Overview` e `Expenses`. |
| **Chaves Estrangeiras & Deleções** | SQLite ignora `FOREIGN KEY` por padrão se o pragma não for ativado por conexão. | Execução mandatória de `PRAGMA foreign_keys = ON` no boot do `SqliteAdapter`, equiparando rigorosamente a integridade referencial à do PostgreSQL. |

### 19.2 Disciplina de Performance para Queries Analíticas

1. **Zero `SELECT *` em Endpoints de Listagem/Dashboard:** Todas as consultas especificam explicitamente as colunas necessárias, reduzindo tráfego de rede, consumo de memória e prevenindo exposição acidental de colunas sensíveis (como hashes ou segredos TOTP).
2. **Eliminação de Queries N+1:** O carregamento de clientes com seus respectivos servidores e aplicativos utiliza `LEFT JOIN` explícito em uma única ida ao banco de dados, e o cálculo de ocupação de servidores utiliza `GROUP BY` agregado em vez de um `COUNT(*)` por servidor em loop.
3. **Verificação Cruzada de Plano de Execução:** Toda nova query crítica (especialmente sobre `dns_history` e `clients`) tem seu plano de execução validado para confirmar uso de índices (*Index Scan*) em vez de varreduras completas (*Full Table Scan*).

---

## 20. Checklist de Revisão Arquitetural (*Architecture Review Board*)

Antes de incorporar novas funcionalidades ou refatorações relevantes durante o ciclo de **manutenção evolutiva contínua** do **Dragon Play**, cada mudança é avaliada contra este checklist arquitetural:

### 20.1 Fronteiras & Coesão
- [ ] A nova funcionalidade respeita a separação **Controller (HTTP) → Service (Domínio) → Repository (Dados) → Dual-DB Adapter**?
- [ ] O código de domínio permanece 100% agnóstico à escolha entre `better-sqlite3` e `pg`?
- [ ] Os contratos de entrada e saída estão estritamente tipados em **TypeScript 6** sem uso indevido de `any`?

### 20.2 Persistência & Integridade
- [ ] Todas as consultas SQL utilizam parâmetros vinculados (zero interpolação de strings)?
- [ ] Migrações de schema seguem o padrão idempotente e *expand-and-contract* (compatíveis com Zero-Downtime Deploy)?
- [ ] Novos filtros frequentes possuem índices correspondentes em ambos os dialetos SQL?
- [ ] Operações que alteram múltiplas entidades estão encapsuladas em transação atômica (`BEGIN / COMMIT / ROLLBACK`)?

### 20.3 Confiabilidade & Background Workers
- [ ] Qualquer chamada de rede externa (Axios) possui timeout rígido e tratamento isolado de exceções?
- [ ] Tarefas agendadas via `node-cron` possuem proteção contra sobreposição (*overlap guard*) e liberam recursos em bloco `finally`?
- [ ] O procedimento de *Graceful Shutdown* (`SIGTERM` / `SIGINT`) interrompe limpo qualquer novo recurso assíncrono adicionado?

### 20.4 Frontend & Experiência do Usuário
- [ ] O módulo trata explicitamente os quatro estados de UI: `loading`, `error`, `empty` e `data`?
- [ ] Componentes pesados (gráficos **Recharts**, tabelas longas e modais **Framer Motion**) evitam re-renderizações desnecessárias?
- [ ] O build **Vite 8 + Tailwind CSS v4** e a análise estática **Oxlint** concluem com zero erros e sem vazar variáveis privadas no bundle?


---

## 21. Organização Modular Conceitual & Fronteiras de Dependência

Para manter a disciplina de **Monólito Modular** ao longo do ciclo contínuo de evolução, o código-fonte do **Dragon Play** segue uma separação estrita de diretórios e fronteiras de importação entre camadas. *(A árvore abaixo é uma representação conceitual da arquitetura de módulos, preservando integralmente o sigilo contratual.)*

### 21.1 Topologia Conceitual de Camadas

```text
dragon-play-platform/
├── frontend/                          # SPA React 19 + TypeScript 6 + Vite 8 + Tailwind CSS v4
│   ├── src/
│   │   ├── app/                       # Shell autenticado, rotas, ErrorBoundary e AuthProvider
│   │   ├── components/
│   │   │   ├── ui/                    # Primitivas visuais, badges, tabelas, botões e skeletons
│   │   │   ├── charts/                # Wrappers responsivos do Recharts (Financeiro & DNS)
│   │   │   └── modals/                # Modais Framer Motion (DnsHistoryModal, 2FA QR, CRUDs)
│   │   ├── modules/
│   │   │   ├── dashboard/             # Dashboard Overview & Analytics
│   │   │   ├── clients/               # CRM de Assinantes, filtros e renovação rápida
│   │   │   ├── dns-monitor/           # Inventário DNS, sondagem manual e DnsHistoryModal
│   │   │   ├── servers/               # Gestão de Servidores & barras de ocupação
│   │   │   ├── apps/                  # Catálogo de Aplicativos & versões
│   │   │   ├── expenses/              # Despesas operacionais & categorização
│   │   │   ├── calendar/              # Calendário operacional de vencimentos
│   │   │   └── settings/              # Onboarding, 2FA TOTP (QR Code) e sessão
│   │   ├── services/                  # Cliente HTTP tipado (cookies HttpOnly + interceptors)
│   │   └── types/                     # Contratos TypeScript 6 de domínio e respostas da API
│   └── dist/                          # Artefatos estáticos compilados pelo Vite 8 (pasta pública)
│
├── backend/                           # API Node.js + Express 5 + TypeScript 6
│   ├── src/
│   │   ├── config/                    # Validação fail-fast de env (TRUST_PROXY_HOPS, APP_ORIGIN)
│   │   ├── middlewares/               # Helmet (CSP/HSTS), CORS, Rate Limit, Auth JWT, Turnstile
│   │   ├── database/
│   │   │   ├── adapter/               # Dual-Database Abstraction (SqliteAdapter & PostgresAdapter)
│   │   │   ├── migrations/            # Schema idempotente e índices compostos (Dual-Dialect)
│   │   │   └── repositories/          # Consultas SQL 100% parametrizadas por domínio
│   │   ├── services/                  # Regras de negócio (Auth/2FA, CRM, Financeiro, Infra, DNS)
│   │   ├── workers/
│   │   │   ├── dnsWorker.ts           # Orquestrador node-cron + overlap guard
│   │   │   └── dnsMonitorEngine.ts    # Motor de sondagem Axios, latência e classificação
│   │   ├── routes/                    # Roteadores REST semânticos por módulo
│   │   └── utils/                     # Logging sanitizado, datas UTC e tratamento de erros
│   └── scripts/                       # Automação operacional (Bash / PowerShell)
│
└── storage/                           # Fora do diretório público (SQLite WAL local / backups)
```

### 21.2 Regras de Dependência entre Camadas (*Dependency Rules*)

Para evitar dependências circulares e erosão arquitetural durante a manutenção evolutiva, aplicam-se quatro regras estritas de importação:

1. **Rotas & Controllers** podem depender apenas de **Middlewares** e **Services** — nunca executam SQL diretamente nem importam drivers (`pg` / `better-sqlite3`).
2. **Services de Domínio** podem depender de **Repositories**, **Utils** e outros **Services** — permanecem 100% agnósticos a detalhes de transporte HTTP (`req`/`res`) e ao dialeto SQL subjacente.
3. **Repositories** dependem exclusivamente da interface **Dual-DB Adapter** — nunca instanciam conexões diretas com SQLite ou PostgreSQL.
4. **Workers Assíncronos (`dnsWorker` / `dnsMonitorEngine`)** reutilizam os mesmos **Repositories** e **Services** de domínio, garantindo consistência total entre sondagens automáticas (`node-cron`) e sondagens manuais disparadas pelo painel.

### 21.3 Resumo de Prontidão Arquitetural

| Pilar | Estado Atual | Evidência Arquitetural |
| :--- | :---: | :--- |
| **Desacoplamento de Banco** | ✅ Consolidado | Dual-Database transparente (`better-sqlite3` ↔ `pg`) |
| **Resiliência de Background** | ✅ Consolidado | `dnsWorker` + `dnsMonitorEngine` com *overlap guard* e timeouts Axios |
| **Segurança Transversal** | ✅ Consolidado | Pipeline Express 5 com `helmet`, `cors`, `rate-limit`, Turnstile, JWT `HttpOnly` e 2FA TOTP |
| **Modernidade da Stack** | ✅ Consolidado | React 19, TypeScript 6, Express 5, Vite 8, Tailwind CSS v4, Oxlint |
| **Evolução Sustentável** | ✅ Ativo | ADRs documentados, checklist de revisão arquitetural e migrações *expand-and-contract* |
