<div align="center">

# 🐉 Dragon Play — Plataforma Enterprise de Gestão Operacional, Monitoramento DNS, CRM & Controle Financeiro

**Arquitetura Full-Stack de Alta Confiabilidade · Dual-Database (SQLite Edge & PostgreSQL Cloud) · Monitoramento DNS Assíncrono · Hardening de Segurança Enterprise**

[![Status](https://img.shields.io/badge/Status-100%25%20Em%20Produ%C3%A7%C3%A3o%20%7C%20Evolu%C3%A7%C3%A3o%20Cont%C3%ADnua-00C853?style=for-the-badge&logo=statuspage&logoColor=white)](./README.md#15-hist%C3%B3rico-de-evolu%C3%A7%C3%A3o-cont%C3%ADnua--roadmap-ativo)
[![Contrato](https://img.shields.io/badge/Modalidade-Freelance%20Full--Stack%20(NDA)-6A1B9A?style=for-the-badge&logo=shield&logoColor=white)](./LICENSE-NDA.md)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](./README.md#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](./README.md#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](./README.md#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia)
[![Databases](https://img.shields.io/badge/Dual--DB-PostgreSQL%20%26%20SQLite-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](./README.md#5-arquitetura-dual-database-sqlite-edge-vs-postgresql-cloud)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](./README.md#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia)
[![Security](https://img.shields.io/badge/Security-Turnstile%20%7C%20JWT%20%7C%202FA%20TOTP-D32F2F?style=for-the-badge&logo=cloudflare&logoColor=white)](./docs/SECURITY_AND_NDA.md)

[Arquitetura Detalhada](./docs/ARCHITECTURE.md) · [Segurança & NDA](./docs/SECURITY_AND_NDA.md) · [Aviso Legal](./LICENSE-NDA.md)

</div>

---

> [!IMPORTANT]
> **AVISO DE CONFIDENCIALIDADE E CONTRATO FREELANCE (NDA)**  
> O ecossistema **Dragon Play** foi concebido, arquitetado e desenvolvido sob contrato de **Engenharia Full-Stack Freelance**, estando protegido por **Acordo de Sigilo e Confidencialidade (NDA)**.  
> Este repositório contém **exclusivamente documentação técnica, arquitetural e de segurança** elaborada para fins de portfólio profissional. **Nenhum código-fonte proprietário, credencial, segredo, chave de API, domínio real ou dado de cliente é exposto.**  
> **Status Atual:** **100% Concluído, Entregue e Operando em Produção**, com **ciclo contínuo de melhorias, otimizações de performance, hardening de segurança e evolução arquitetural** (manutenção evolutiva ativa). Consulte [LICENSE-NDA.md](./LICENSE-NDA.md) para os termos completos.

---

## 📑 Sumário Navegável

1. [Resumo Executivo & Proposta de Valor](#1-resumo-executivo--proposta-de-valor)
2. [Contexto de Negócio, Desafios Operacionais & Objetivos](#2-contexto-de-neg%C3%B3cio-desafios-operacionais--objetivos)
3. [Visão Geral da Arquitetura do Ecossistema](#3-vis%C3%A3o-geral-da-arquitetura-do-ecossistema)
4. [Stack Tecnológica & Matriz de Decisões de Engenharia](#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia)
5. [Arquitetura Dual-Database (SQLite Edge vs. PostgreSQL Cloud)](#5-arquitetura-dual-database-sqlite-edge-vs-postgresql-cloud)
6. [Deep-Dive nos 8 Módulos Funcionais](#6-deep-dive-nos-8-m%C3%B3dulos-funcionais)
7. [Motor de Monitoramento Inteligente de DNS](#7-motor-de-monitoramento-inteligente-de-dns)
8. [Modelagem Conceitual de Dados & Integridade Referencial](#8-modelagem-conceitual-de-dados--integridade-referencial)
9. [Arquitetura de Segurança, Autenticação & Hardening](#9-arquitetura-de-seguran%C3%A7a-autentica%C3%A7%C3%A3o--hardening)
10. [Contratos Conceituais de API & Protocolos de Comunicação](#10-contratos-conceituais-de-api--protocolos-de-comunica%C3%A7%C3%A3o)
11. [Engenharia de Performance, UI/UX & Acessibilidade](#11-engenharia-de-performance-uiux--acessibilidade)
12. [Estratégia de Qualidade, Testes & Governança de Código](#12-estrat%C3%A9gia-de-qualidade-testes--governan%C3%A7a-de-c%C3%B3digo)
13. [Topologia de Deploy, Ambiente de Produção & Operação](#13-topologia-de-deploy-ambiente-de-produ%C3%A7%C3%A3o--opera%C3%A7%C3%A3o)
14. [Estudos de Caso: Desafios de Engenharia & Soluções](#14-estudos-de-caso-desafios-de-engenharia--solu%C3%A7%C3%B5es)
15. [Histórico de Evolução Contínua & Roadmap Ativo](#15-hist%C3%B3rico-de-evolu%C3%A7%C3%A3o-cont%C3%ADnua-changelog-v100--v260)
16. [Roadmap Ativo de Manutenção Evolutiva](#16-roadmap-ativo-de-manuten%C3%A7%C3%A3o-evolutiva)
17. [Especificação de Métricas Operacionais & Regras de Negócio (BI)](#17-especifica%C3%A7%C3%A3o-de-m%C3%A9tricas-operacionais--regras-de-neg%C3%B3cio-bi)
18. [Contratos de Dados & Invariantes de Validação por Módulo](#18-contratos-de-dados--invariantes-de-valida%C3%A7%C3%A3o-por-m%C3%B3dulo)
19. [Arquitetura de Interface & Experiência Visual por Módulo](#19-arquitetura-de-interface--experi%C3%AAncia-visual-por-m%C3%B3dulo)
20. [Matriz de Competências de Engenharia Demonstradas](#20-matriz-de-compet%C3%AAncias-de-engenharia-demonstradas)
21. [Especificação Conceitual de Contratos REST & Payloads](#21-especifica%C3%A7%C3%A3o-conceitual-de-contratos-rest--payloads)
22. [Automação, Scripts Operacionais & Fluxo de Entrega](#22-automa%C3%A7%C3%A3o-scripts-operacionais--fluxo-de-entrega)
23. [Guia de Operação Diária & Fluxos de Trabalho do Operador](#23-guia-de-opera%C3%A7%C3%A3o-di%C3%A1ria--fluxos-de-trabalho-do-operador)
24. [Perguntas Frequentes Técnicas (FAQ)](#24-perguntas-frequentes-t%C3%A9cnicas-faq-para-recrutadores--tech-leads)
25. [Organização Modular Conceitual do Ecossistema](#25-organiza%C3%A7%C3%A3o-modular-conceitual-do-ecossistema)
26. [Resumo Executivo das Decisões Arquiteturais (ADRs)](#26-resumo-executivo-das-decis%C3%B5es-arquiteturais-adrs)
27. [Referência de Estados de Domínio & Códigos Diagnósticos DNS](#27-refer%C3%AAncia-de-estados-de-dom%C3%ADnio--c%C3%B3digos-diagn%C3%B3sticos-dns)
28. [Análise Comparativa de Arquitetura & Trade-offs](#28-an%C3%A1lise-comparativa-de-arquitetura--trade-offs-de-engenharia)
29. [Matriz de Resiliência, Recuperação & Dimensionamento](#29-matriz-de-resili%C3%AAncia-recupera%C3%A7%C3%A3o--dimensionamento)
30. [Padrões de Engenharia, Convenções de Código & DX](#30-padr%C3%B5es-de-engenharia-conven%C3%A7%C3%B5es-de-c%C3%B3digo--developer-experience-dx)
31. [Arquitetura de Integrações Cross-Module & Fluxo de Dados](#31-arquitetura-de-integra%C3%A7%C3%B5es-cross-module--fluxo-de-dados)
32. [Engenharia de Visualização de Dados (Recharts & Framer Motion)](#32-engenharia-de-visualiza%C3%A7%C3%A3o-de-dados-recharts--framer-motion)
33. [Detalhamento dos Subfluxos de Autenticação, Sessão & Onboarding](#33-detalhamento-dos-subfluxos-de-autentica%C3%A7%C3%A3o-sess%C3%A3o--onboarding)
34. [Qualidade de Dados, Padronização Temporal & Manutenção de Banco](#34-qualidade-de-dados-padroniza%C3%A7%C3%A3o-temporal--manuten%C3%A7%C3%A3o-de-banco)
35. [Guia de Avaliação Técnica para Recrutadores & Engineering Managers](#35-guia-de-avalia%C3%A7%C3%A3o-t%C3%A9cnica-para-recrutadores--engineering-managers)
36. [Glossário Técnico & de Domínio do Ecossistema](#36-gloss%C3%A1rio-t%C3%A9cnico--de-dom%C3%ADnio-do-ecossistema)
37. [Requisitos Não-Funcionais (NFRs) & Metas de Engenharia](#37-requisitos-n%C3%A3o-funcionais-nfrs--metas-de-engenharia)
38. [Guia de Boas Práticas de Monitoramento DNS & Infraestrutura](#38-guia-de-boas-pr%C3%A1ticas-de-monitoramento-dns--infraestrutura)
39. [Checklist Completo de Entrega & Prontidão de Produção](#39-checklist-completo-de-entrega--prontid%C3%A3o-de-produ%C3%A7%C3%A3o)
40. [Regime de Manutenção Evolutiva Contínua](#40-regime-de-manuten%C3%A7%C3%A3o-evolutiva-cont%C3%ADnua)
41. [Catálogo de Cenários de Borda (Edge Cases Resolvidos)](#41-cat%C3%A1logo-de-cen%C3%A1rios-de-borda-edge-cases-resolvidos-em-produ%C3%A7%C3%A3o)
42. [Guia de Limiares Operacionais, Alertas & Ações Recomendadas](#42-guia-de-limiares-operacionais-alertas--a%C3%A7%C3%B5es-recomendadas)
43. [Prontidão para Escala & Evolução Arquitetural (v2.6.0 → v3.0+)](#43-prontid%C3%A3o-para-escala--evolu%C3%A7%C3%A3o-arquitetural-v260--v30)
44. [Apêndice Técnico — Ciclo de Vida do Assinante & Índices](#44-ap%C3%AAndice-t%C3%A9cnico--ciclo-de-vida-do-assinante--refer%C3%AAncia-de-%C3%ADndices)
45. [Mapa Completo da Documentação Técnica](#45-mapa-completo-da-documenta%C3%A7%C3%A3o-t%C3%A9cnica)
46. [Perfil do Engenheiro Full-Stack (Freelance) & Contato](#46-perfil-do-engenheiro-full-stack-freelance--contato)

---

## 1. Resumo Executivo & Proposta de Valor

O **Dragon Play (Dragon Play Dashboard & Ecosystem)** é uma plataforma web corporativa (*Mission-Critical Operations Platform*) projetada para centralizar, automatizar e proteger toda a operação de um ecossistema de serviços digitais por assinatura e infraestrutura distribuída.

Antes da implantação da plataforma, a gestão operacional encontrava-se fragmentada entre planilhas manuais, verificações ad-hoc de disponibilidade de domínios/DNS, controles financeiros desconectados e registros dispersos de servidores e aplicativos clientes. Essa fragmentação gerava **riscos de indisponibilidade silenciosa**, **perda de receita por renovações não acompanhadas** e **baixa visibilidade sobre a margem líquida real da operação**.

A solução entregue consolida **oito domínios operacionais críticos** em um painel único, responsivo e altamente seguro:

| Pilar Operacional | Capacidade Entregue | Impacto de Engenharia & Negócio |
| :--- | :--- | :--- |
| **Visibilidade Executiva** | Dashboard em tempo real com KPIs de receita, custos, margem líquida, assinantes ativos e saúde de DNS. | Decisões baseadas em dados consolidados sem latência de conciliação manual. |
| **CRM & Ciclo de Vida** | Gestão ponta a ponta de clientes, planos, renovações, alocações em servidores e histórico de eventos. | Redução drástica de churn involuntário e controle preciso de vencimentos. |
| **Observabilidade DNS** | Motor assíncrono (`dnsMonitorEngine` + `dnsWorker`) com sondagem agendada, medição de latência e `DnsHistoryModal`. | Detecção proativa de quedas e degradações de DNS antes do impacto em massa. |
| **Gestão de Infraestrutura** | Inventário de servidores (`Servers`) e catálogo de aplicativos (`Apps`) com rastreamento de capacidade e versões. | Balanceamento consciente de carga operacional e padronização de distribuição. |
| **Controle Financeiro** | Módulo de despesas (`Expenses`), calendário de vencimentos (`Calendar`) e conciliação com receita recorrente. | Previsibilidade de fluxo de caixa e rastreabilidade completa de custos fixos e variáveis. |
| **Portabilidade de Dados** | Arquitetura **Dual-Database** transparente entre `better-sqlite3` (local/edge) e `pg` PostgreSQL (produção cloud). | Desenvolvimento ultrarrápido com zero fricção e escalabilidade robusta em nuvem. |
| **Segurança Enterprise** | Cloudflare Turnstile, JWT em cookies `HttpOnly`/`Secure`, 2FA TOTP (`otplib`), `helmet`, `cors` estrito e rate-limiting. | Postura defensiva *defense-in-depth* resistente a automação maliciosa e sequestro de sessão. |

### Indicadores-Chave da Entrega

- **Ciclo de Vida:** 100% concluído, homologado, implantado em produção e atualmente em regime de **manutenção evolutiva contínua** (melhorias de performance, hardening de segurança e novas capacidades operacionais).
- **Cobertura Funcional:** 8 módulos integrados operando sobre uma única fonte de verdade (*Single Source of Truth*).
- **Tipagem Ponta a Ponta:** 100% TypeScript no Frontend (React 19 + TypeScript 6) e no Backend (Node.js + Express 5 + TypeScript), reduzindo drasticamente defeitos em tempo de execução.
- **Zero Dependência de Terceiros para Monitoramento DNS:** Motor próprio executado via workers agendados (`node-cron`), eliminando custos recorrentes de ferramentas externas de uptime e integrando os incidentes diretamente ao CRM e ao Dashboard.

---

## 2. Contexto de Negócio, Desafios Operacionais & Objetivos

### 2.1 Diagnóstico do Cenário Anterior

Operações baseadas em assinaturas recorrentes acopladas a infraestrutura de servidores e múltiplos domínios DNS enfrentam uma interseção complexa entre **engenharia de confiabilidade (SRE)** e **gestão comercial/financeira (RevOps)**. No estágio inicial do projeto, foram mapeadas seis dores estruturais:

1. **Cegueira de Disponibilidade DNS:** Quedas ou bloqueios em registros DNS utilizados pelos aplicativos clientes só eram percebidos quando usuários finais abriam chamados de suporte, elevando o *Mean Time to Detect (MTTD)*.
2. **Desalinhamento entre Assinantes e Capacidade de Servidores:** Sem vinculação relacional entre clientes e servidores, havia risco de sobrecarga em nós específicos enquanto outros permaneciam subutilizados.
3. **Vazamento de Receita por Vencimentos Não Monitorados:** A ausência de um calendário operacional centralizado dificultava a antecipação de renovações e cobranças.
4. **Cálculo Impreciso de Lucratividade:** Despesas operacionais (infraestrutura, licenças, renovações de domínios, custos de suporte) não eram cruzadas automaticamente com a receita recorrente mensal (MRR).
5. **Superfície de Ataque Exposta em Painéis Administrativos:** Painéis web administrativos frequentemente sofrem tentativas automatizadas de *brute-force*, *credential stuffing* e abuso de bots; exigia-se blindagem desde o primeiro dia (*Security by Design*).
6. **Necessidade de Portabilidade de Ambiente:** O sistema precisava rodar tanto em ambientes leves/locais com zero configuração de infraestrutura (SQLite) quanto em produção cloud de alta confiabilidade (PostgreSQL), sem duplicação de código de negócio.

### 2.2 Objetivos Estratégicos da Engenharia

A arquitetura do **Dragon Play** foi desenhada em torno de cinco objetivos mensuráveis:

- **Objetivo 1 — Unificação Operacional:** Eliminar planilhas e ferramentas paralelas, centralizando CRM, Infraestrutura, Apps, Financeiro, Calendário e Monitoramento DNS em uma interface coesa de baixa fricção cognitiva.
- **Objetivo 2 — Detecção Proativa de Incidentes DNS:** Implementar um motor autônomo capaz de verificar continuamente a saúde e a latência de cada endpoint DNS cadastrado, registrando histórico granular para análise de causa raiz.
- **Objetivo 3 — Segurança em Múltiplas Camadas (Defense in Depth):** Garantir que o acesso ao painel administrativo exija validação humana anti-bot (Cloudflare Turnstile), credenciais fortemente protegidas (`bcryptjs`), segundo fator criptográfico (2FA TOTP), proteção contra abuso de taxa e isolamento rigoroso de cabeçalhos e cookies.
- **Objetivo 4 — Experiência de Usuário de Nível Consumer-Grade:** Entregar uma interface rápida, com animações fluidas (Framer Motion), visualizações analíticas ricas (Recharts) e responsividade plena, mantendo o bundle otimizado via Vite 8 e Tailwind CSS v4.
- **Objetivo 5 — Evolução Sustentável:** Estruturar o código em camadas desacopladas com linting ultrarrápido (Oxlint) e abstração de persistência, permitindo evoluções contínuas em produção sem regressões.

---

## 3. Visão Geral da Arquitetura do Ecossistema

O **Dragon Play** adota uma arquitetura **Modular Monolith Full-Stack com Workers Assíncronos Embarcados**, otimizada para simplicidade operacional, baixíssima latência de comunicação interna e alta coesão entre os domínios de negócio.

### 3.1 Diagrama de Macro-Arquitetura

```mermaid
flowchart TB
    subgraph External["Perimetro Externo & Seguranca de Borda"]
        Admin["Administrador Autenticado\n(Navegador Web)"]
        CF["Cloudflare Turnstile\n(Validacao Anti-Bot)"]
        Proxy["Reverse Proxy / TLS Termination\n(TRUST_PROXY_HOPS Configurado)"]
        Targets["Endpoints DNS & Servidores Monitorados\n(Infraestrutura Externa)"]
    end

    subgraph Frontend["Camada de Apresentacao (SPA - React 19 + Vite 8)"]
        UI["UI Shell & Navegacao\n(Tailwind CSS v4 + Lucide + Framer Motion)"]
        Charts["Analytics & Data Viz\n(Recharts)"]
        Modals["Modais Especializados\n(DnsHistoryModal, 2FA Setup, CRUDs)"]
        ApiClient["Camada HTTP Client\n(Cookies HttpOnly + Credenciais)"]
    end

    subgraph Backend["Camada de Aplicacao (Node.js + Express 5 + TypeScript)"]
        SecMW["Pipeline de Seguranca\n(Helmet CSP/HSTS + CORS + Rate Limit + Auth JWT)"]
        Routes["Roteadores de Dominio\n(Auth, Clients, DNS, Servers, Apps, Expenses, Calendar, Settings)"]
        Services["Servicos de Negocio & Validacao\n(Regras CRM, Financeiro, 2FA TOTP, Turnstile Verify)"]
        subgraph AsyncEngine["Subsistema Assincrono"]
            Cron["Agendador node-cron"]
            Worker["dnsWorker\n(Orquestracao de Lotes)"]
            Engine["dnsMonitorEngine\n(Sondagem, Latencia & Classificacao)"]
        end
        DBLayer["Camada de Abstracao Dual-Database\n(Query Adapter + Dialect Normalizer)"]
    end

    subgraph Persistence["Camada de Persistencia"]
        PG[("PostgreSQL\n(Producao Cloud - driver pg)")]
        SQLite[("SQLite\n(Local / Edge - better-sqlite3)")]
    end

    Admin -->|"HTTPS / TLS 1.3"| Proxy
    Admin <-->|"Desafio Invisivel / Interativo"| CF
    Proxy -->|"X-Forwarded-For Confiavel"| UI
    UI --> Charts
    UI --> Modals
    UI --> ApiClient
    ApiClient -->|"REST JSON + Cookie HttpOnly"| SecMW
    SecMW --> Routes
    Routes --> Services
    Services -->|"Verificacao Server-Side"| CF
    Services --> DBLayer

    Cron --> Worker
    Worker --> Engine
    Engine -->|"Sondagem HTTP/DNS via Axios"| Targets
    Engine -->|"Persistencia de Metricas & Incidentes"| DBLayer

    DBLayer -->|"DATABASE_URL presente"| PG
    DBLayer -->|"Modo Local / Edge"| SQLite
```

### 3.2 Separação de Responsabilidades por Camada

| Camada | Responsabilidade Primária | Isolamento e Fronteiras |
| :--- | :--- | :--- |
| **Perímetro & Borda** | Terminação TLS, controle de cabeçalhos de proxy (`TRUST_PROXY_HOPS`) e validação anti-bot (Cloudflare Turnstile). | Impede que tráfego malicioso ou automatizado atinja rotas sensíveis de autenticação. |
| **Apresentação (SPA)** | Renderização reativa dos 8 módulos, gráficos interativos, feedback otimista e fluxo de onboarding/2FA. | Não armazena tokens JWT em `localStorage`; consome API via cookies `HttpOnly`. |
| **Pipeline de Segurança (Express 5)** | Aplicação mandatória de `helmet`, `cors` restrito a `APP_ORIGIN`, `express-rate-limit` e verificação JWT. | Atua como barreira transversal antes de qualquer controlador de domínio. |
| **Domínio & Serviços** | Regras de negócio de CRM, alocação de servidores, cálculos financeiros, geração/validação TOTP e agregação de métricas. | Totalmente agnóstica ao dialeto SQL subjacente. |
| **Motor Assíncrono DNS** | Execução periódica via `node-cron` coordenando `dnsWorker` e `dnsMonitorEngine` sem bloquear o *event loop* HTTP. | Desacoplado das requisições síncronas do usuário; grava resultados diretamente na camada de persistência. |
| **Abstração Dual-Database** | Normalização de sintaxe, parâmetros posicionais, tipos booleanos/timestamps e transações entre SQLite e PostgreSQL. | Permite trocar o banco de dados apenas por configuração de ambiente. |

> [!TIP]
> Para uma exploração aprofundada do **Modelo C4 (Níveis 1, 2 e 3)**, dos **8 Architecture Decision Records (ADRs)** e da análise de modos de falha do worker assíncrono, consulte [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).


---

## 4. Stack Tecnológica & Matriz de Decisões de Engenharia

Cada tecnologia presente no **Dragon Play** foi selecionada com base em critérios objetivos de **maturidade, performance, segurança, ergonomia de desenvolvimento e sustentabilidade de longo prazo**.

### 4.1 Linguagens de Programação & Automação

| Linguagem | Escopo no Ecossistema | Papel Estratégico |
| :--- | :--- | :--- |
| **TypeScript 6** | Frontend (SPA) & Backend (API + Workers) | Tipagem estática estrita ponta a ponta, contratos compartilhados de domínio, refatoração segura e prevenção de bugs de tipo em tempo de compilação. |
| **SQL (PostgreSQL & SQLite)** | Camada de Persistência & Migrações | Modelagem relacional normalizada, integridade referencial via chaves estrangeiras, índices compostos para séries temporais de DNS e agregações financeiras. |
| **HTML5 & CSS3** | Estrutura Semântica & Design System | Acessibilidade semântica, layout responsivo avançado e base moderna potencializada pelo motor do Tailwind CSS v4. |
| **Bash / PowerShell** | Automação, Deploy & Manutenção | Rotinas de build, verificação de saúde, backup automatizado, gestão de ambientes e scripts operacionais cross-platform. |

### 4.2 Frontend — Engenharia de Interface & Visualização

| Tecnologia | Função no Projeto | Por que foi Escolhida | Alternativas Descartadas & Motivo |
| :--- | :--- | :--- | :--- |
| **React 19** | Biblioteca de UI & Composição | Renderização otimizada, ecossistema maduro, suporte moderno a transições de estado e previsibilidade em dashboards complexos. | Vue / Svelte (menor ecossistema de libs corporativas de gráficos e UI compatíveis com a stack do contratante). |
| **TypeScript 6** | Linguagem Principal | Elimina erros silenciosos em payloads de API, garante autocomplete preciso em props de componentes e contratos de estado. | JavaScript puro (inviável para manter confiabilidade em 8 módulos interdependentes). |
| **Vite 8** | Build Tool & Dev Server | HMR instantâneo, empacotamento de produção ultrarrápido com Rollup/Rolldown, *tree-shaking* agressivo e *code splitting* nativo. | Webpack / CRA (tempos de build muito superiores e configuração legada excessiva). |
| **Tailwind CSS v4** | Estilização & Design System | Motor de compilação nativo ultrarrápido, zero CSS morto em produção, consistência visual rigorosa e produtividade excepcional. | CSS-in-JS / Styled Components (overhead de runtime em listas grandes e gráficos interativos). |
| **Framer Motion** | Micro-interações & Transições | Animações aceleradas por GPU, transições fluidas entre modais (`DnsHistoryModal`, 2FA) e feedback tátil que eleva a percepção de qualidade. | CSS keyframes manuais (difícil manutenção em estados de entrada/saída e layout animations). |
| **Recharts** | Visualização de Dados & BI | Gráficos declarativos em SVG altamente customizáveis para receita, despesas, margem e latência DNS histórica. | Chart.js (menos idiomático para composição declarativa e tooltips customizados em React). |
| **Lucide React** | Iconografia | Conjunto consistente, leve (*tree-shakeable*) e nítido em telas de alta densidade (Retina/HiDPI). | FontAwesome (bundle mais pesado e menor flexibilidade de stroke/tamanho via JSX). |
| **Oxlint** | Linting & Análise Estática | Escrito em Rust, executa verificações de qualidade em milissegundos, mantendo o ciclo de feedback instantâneo. | ESLint legado pesado (latência perceptível em bases TypeScript em crescimento). |

### 4.3 Backend — API, Orquestração & Persistência

| Tecnologia | Função no Projeto | Por que foi Escolhida | Alternativas Descartadas & Motivo |
| :--- | :--- | :--- | :--- |
| **Node.js + Express 5** | Runtime & Framework HTTP | Suporte nativo aprimorado a *async/await* no Express 5, pipeline de middlewares transparente e altíssima performance em I/O assíncrono. | NestJS (overhead estrutural desnecessário para um monólito modular enxuto); Fastify (ecossistema de middlewares de segurança exige adaptações extras). |
| **better-sqlite3** | Persistência Local / Edge | Driver síncrono de altíssima velocidade em C++ para SQLite, ideal para ambientes locais, testes integrados e deploys edge autônomos. | `sqlite3` assíncrono legado (performance inferior e API baseada em callbacks). |
| **pg (node-postgres)** | Persistência Cloud (Produção) | Driver oficial de referência para PostgreSQL em Node.js, com *connection pooling* nativo, queries parametrizadas e estabilidade comprovada. | ORMs pesados como TypeORM/Prisma (abstraem demais o controle fino necessário para o Dual-Database e queries analíticas). |
| **node-cron** | Agendamento de Workers | Agendamento confiável em sintaxe cron diretamente no runtime Node.js para orquestrar o `dnsWorker` sem infraestrutura externa de filas. | BullMQ + Redis (adicionaria custo e ponto extra de falha operacional para o volume atual). |
| **Axios** | Cliente HTTP para Sondagens | Controle granular de timeouts, interceptors, medição precisa de tempo de resposta e tratamento uniforme de códigos de erro HTTP/rede no `dnsMonitorEngine`. | `fetch` nativo sem wrapper (menos ergonômico para timeouts complexos e inspeção detalhada de erros de rede). |

### 4.4 Segurança & Hardening

| Tecnologia | Função no Projeto | Papel na Defesa em Profundidade |
| :--- | :--- | :--- |
| **Cloudflare Turnstile** | Proteção Anti-Bot | Barreira obrigatória em produção no fluxo de autenticação, bloqueando scripts automatizados sem degradar a UX com CAPTCHAs invasivos. |
| **JWT + Cookies `HttpOnly`/`Secure`** | Gestão de Sessão | Tokens assinados criptograficamente transmitidos apenas via cookies protegidos contra leitura por scripts (mitigação de XSS). |
| **bcryptjs** | Hashing de Senhas | Derivação lenta e resistente a GPU/ASIC com *salt* único por senha, neutralizando tabelas arco-íris e *brute-force* offline. |
| **otplib + qrcode** | Autenticação 2FA (TOTP) | Implementação aderente à RFC 6238 com provisionamento simplificado via QR Code no módulo `Settings`. |
| **helmet** | Cabeçalhos de Segurança HTTP | Aplicação automática de **CSP (Content Security Policy)**, **HSTS**, `X-Content-Type-Options`, `X-Frame-Options` e proteção contra MIME sniffing. |
| **cors** | Isolamento de Origem | Restrição estrita por lista branca baseada na variável `APP_ORIGIN`, impedindo requisições cross-origin não autorizadas com credenciais. |
| **express-rate-limit** | Controle de Taxa | Limitação severa de **6 tentativas por IP a cada 15 minutos** em endpoints sensíveis, operando sobre o IP real resolvido via `TRUST_PROXY_HOPS`. |

---

## 5. Arquitetura Dual-Database (SQLite Edge vs. PostgreSQL Cloud)

Um dos diferenciais de engenharia mais relevantes do **Dragon Play** é sua **Arquitetura Dual-Database**, que permite à mesma base de código TypeScript operar perfeitamente sobre **SQLite (`better-sqlite3`)** ou **PostgreSQL (`pg`)**, alternando de forma totalmente transparente conforme a configuração do ambiente.

### 5.1 Fluxo de Seleção e Adaptação de Dialeto

```mermaid
flowchart LR
    Service["Servicos de Dominio\n(Clients, DNS, Servers, Expenses, Auth)"]
    Repo["Repositorios Tipados\n(SQL Portavel + Parametros)"]
    Adapter["Dual-DB Adapter Layer\n(Normalizacao de Placeholders, Tipos e Transacoes)"]

    Check{"DATABASE_URL\nConfigurada?"}

    PGDriver["Driver pg\n(Connection Pool + SSL/TLS)"]
    SQLiteDriver["Driver better-sqlite3\n(WAL Mode + Foreign Keys ON)"]

    PG[("PostgreSQL Cloud\n(Producao Escalavel)")]
    SQLite[("SQLite Local / Edge\n(Zero-Config / Baixa Latencia)")]

    Service --> Repo
    Repo --> Adapter
    Adapter --> Check
    Check -->|"Sim (Producao Cloud)"| PGDriver
    Check -->|"Nao (Local / Edge)"| SQLiteDriver
    PGDriver --> PG
    SQLiteDriver --> SQLite
```

### 5.2 Matriz de Normalização entre Dialetos

Para evitar divergências sutis entre SQLite e PostgreSQL, a camada de abstração resolve sistematicamente seis diferenças fundamentais de dialeto:

| Dimensão Técnica | Comportamento no SQLite (`better-sqlite3`) | Comportamento no PostgreSQL (`pg`) | Estratégia de Unificação no Dragon Play |
| :--- | :--- | :--- | :--- |
| **Placeholders de Parâmetros** | Posicional `?` | Numerado `$1, $2, ...` | Tradutor automático na camada de adapter converte placeholders de forma segura antes da execução, preservando 100% de parametrização contra SQL Injection. |
| **Chaves Primárias Auto-Incrementais** | `INTEGER PRIMARY KEY AUTOINCREMENT` | `SERIAL` / `GENERATED ALWAYS AS IDENTITY` | Scripts de schema/migração normalizados por dialeto com contratos de retorno unificados para IDs recém-inseridos (`RETURNING id` / `lastInsertRowid`). |
| **Tipos Booleanos** | Armazenados como `INTEGER` (`0` / `1`) | Tipo nativo `BOOLEAN` (`true` / `false`) | Normalização explícita na borda do repositório garantindo que a camada de serviço sempre manipule `boolean` estrito em TypeScript. |
| **Timestamps & Datas** | ISO-8601 em `TEXT` (UTC) | `TIMESTAMPTZ` (UTC) | Padronização estrita em **UTC ISO-8601** na API e conversão de fuso horário delegada exclusivamente à camada de apresentação (Frontend). |
| **Concorrência & Locking** | Modo **WAL (*Write-Ahead Logging*)** + `busy_timeout` + `PRAGMA foreign_keys = ON` | MVCC nativo + Pool de conexões gerenciado | Configuração automática de pragmas no boot do SQLite e ajuste de pool/timeouts no boot do PostgreSQL. |
| **Execução Síncrona vs. Assíncrona** | `better-sqlite3` é síncrono | `pg` é assíncrono (`Promise`) | A interface da camada de dados expõe **exclusivamente contratos `async/Promise`**, mantendo todos os serviços idênticos independentemente do motor ativo. |

### 5.3 Benefícios Práticos da Abordagem

1. **Onboarding Instantâneo de Desenvolvimento:** Um engenheiro pode clonar e executar o ambiente completo localmente sem precisar subir contêineres Docker ou provisionar instâncias PostgreSQL.
2. **Paridade Comportamental em Produção:** Em nuvem, o PostgreSQL oferece backups point-in-time (PITR), alta concorrência de escrita (crucial quando o `dnsWorker` registra dezenas de checagens simultâneas enquanto o administrador opera o CRM) e durabilidade corporativa.
3. **Resiliência de Deploy:** Possibilita implantações em VPS compactas ou ambientes isolados (*edge*) com custo mínimo usando SQLite em modo WAL, migrando para PostgreSQL gerenciado sem reescrever uma única linha de regra de negócio.


---

## 6. Deep-Dive nos 8 Módulos Funcionais

O **Dragon Play** organiza toda a operação em **oito módulos altamente coesos**, compartilhando identidade visual, padrões de interação, validações e a mesma base de dados transacional.

---

### 6.1 Dashboard Overview & Analytics

O módulo inicial funciona como a **torre de controle executiva** da operação, consolidando métricas financeiras, operacionais e de confiabilidade de infraestrutura em uma única visão sem necessidade de navegação profunda.

- **KPIs Financeiros em Tempo Real:** Receita bruta do período, total de despesas operacionais, lucro/margem líquida calculada automaticamente e projeção de renovações próximas.
- **Saúde da Base de Assinantes:** Contagem de clientes ativos, vencendo em breve, vencidos/inadimplentes e taxa de retenção operacional.
- **Visualizações Interativas (Recharts):** Gráficos responsivos de evolução financeira (receita vs. despesas), distribuição de assinantes por servidor e tendência de disponibilidade/latência DNS.
- **Central de Alertas Proativos:** Destaque imediato para endpoints DNS em estado degradado ou offline, além de vencimentos críticos do dia integrados ao módulo `Calendar`.

---

### 6.2 Gestão de Clientes & CRM (`Clients`)

O coração comercial da plataforma, responsável pelo **ciclo de vida completo dos assinantes**.

- **Cadastro & Vínculo Relacional:** Cada cliente é associado ao seu respectivo plano, data de ativação, data de vencimento, valor recorrente, status operacional, aplicativo utilizado (`Apps`) e servidor alocado (`Servers`).
- **Fluxo Rápido de Renovação:** Ações otimizadas para renovação de assinatura com recálculo automático da próxima data de vencimento e reflexo imediato nos KPIs do Dashboard e no Calendário.
- **Busca & Filtragem Avançada:** Filtros combinados por status (ativo, prestes a vencer, expirado, suspenso), servidor atribuído, faixa de vencimento e busca textual instantânea.
- **Rastreabilidade Operacional:** Histórico de alterações, observações técnicas e visibilidade clara de quais assinantes seriam impactados em caso de manutenção em um servidor específico.

---

### 6.3 Monitoramento Inteligente de DNS (`DNS Monitor` + `DnsHistoryModal`)

Um dos módulos mais estratégicos do ecossistema, combinando **automação de backend** com **diagnóstico visual rico no frontend**.

- **Inventário de Endpoints DNS:** Cadastro de domínios/hosts monitorados com status atual (`Online`, `Degradado/Lento`, `Offline`), última latência medida (ms), código de resposta e timestamp da última verificação.
- **Monitoramento Contínuo em Background:** Alimentado automaticamente pelo `dnsWorker` e pelo `dnsMonitorEngine` via `node-cron`, eliminando verificações manuais.
- **`DnsHistoryModal` (Inspeção Profunda):** Modal dedicado com animações fluidas (Framer Motion) que exibe a linha do tempo detalhada de cada endpoint DNS — histórico completo de checagens, variação de latência em gráfico Recharts, registro exato de quedas, duração de incidentes e retorno à normalidade.
- **Sondagem Sob Demanda:** Possibilidade de disparar verificações manuais imediatas pelo painel após aplicar correções de DNS ou migrações de infraestrutura.

---

### 6.4 Gestão de Servidores & Infraestrutura (`Servers`)

Controle centralizado dos nós que sustentam a operação.

- **Inventário & Capacidade:** Registro de cada servidor com nome operacional, região/provedor, capacidade máxima suportada, custo associado e status operacional (ativo, manutenção, saturado, inativo).
- **Alocação de Assinantes em Tempo Real:** Cálculo dinâmico de ocupação cruzando a capacidade configurada com o número de clientes ativos vinculados no módulo `Clients`, exibindo barras de utilização e alertas de saturação.
- **Prevenção de Gargalos:** Permite ao administrador direcionar novos clientes para servidores com folga operacional, preservando a qualidade do serviço entregue ao usuário final.

---

### 6.5 Catálogo de Aplicativos (`Apps`)

Centraliza a governança técnica dos aplicativos clientes distribuídos aos assinantes.

- **Controle de Versões & Distribuição:** Cadastro de aplicativos por plataforma/dispositivo, versão atual recomendada, códigos de download/distribuição e status de disponibilidade.
- **Padronização de Suporte:** Reduz erros operacionais durante o atendimento ao cliente, mantendo links, configurações de DNS recomendadas e notas de versão em uma única fonte confiável.
- **Vínculo com o Ecossistema:** Facilita o mapeamento de quais versões de aplicativos estão em uso ativo pela base de assinantes.

---

### 6.6 Gestão Financeira e Despesas (`Expenses`)

Garante disciplina financeira e clareza sobre a rentabilidade real do negócio.

- **Lançamento & Categorização:** Controle de despesas fixas e variáveis (servidores, renovação de domínios, licenças, marketing, ferramentas, suporte) com categorização estruturada e periodicidade.
- **Fluxo de Caixa & Margem Líquida:** Integração direta com a receita consolidada dos assinantes ativos, permitindo visualizar exatamente o impacto de cada categoria de custo sobre o resultado mensal.
- **Análise Temporal:** Comparativos mensais que evidenciam sazonalidades, picos de custo de infraestrutura e oportunidades de otimização.

---

### 6.7 Calendário Operacional e de Renovações (`Calendar`)

Transforma datas dispersas em um **plano de ação diário visual**.

- **Visão Temporal Consolidada:** Exibe em formato de calendário interativo todos os vencimentos de assinantes (`Clients`), vencimentos de despesas recorrentes (`Expenses`) e marcos operacionais críticos.
- **Priorização Visual:** Código de cores claro diferenciando eventos futuros, compromissos do dia e itens em atraso, permitindo ação preventiva antes que o cliente perca o acesso.
- **Ação Contextual:** Acesso rápido aos detalhes do evento diretamente a partir da célula do calendário, reduzindo o número de cliques na rotina diária.

---

### 6.8 Configurações, Segurança e 2FA (`Settings`)

Centro de governança de segurança e identidade da plataforma.

- **Onboarding de Administrador Único:** Fluxo seguro de configuração inicial da conta administrativa raiz, com bloqueio definitivo contra novos cadastros após o provisionamento.
- **Gestão de 2FA TOTP (`otplib` + `qrcode`):** Interface guiada para geração de chave secreta TOTP, renderização segura de QR Code compatível com Google Authenticator / Authy / 1Password e confirmação obrigatória por código de 6 dígitos antes da ativação definitiva.
- **Políticas de Sessão & Credenciais:** Troca segura de senha (exigindo verificação da senha atual via `bcryptjs`), visualização do estado de segurança da conta e encerramento seguro de sessão com limpeza do cookie `HttpOnly`.

### 6.9 Matriz de Interdependência entre Módulos

| Módulo | Consome Dados de | Fornece Dados para |
| :--- | :--- | :--- |
| **Dashboard Overview** | `Clients`, `DNS Monitor`, `Servers`, `Expenses`, `Calendar` | Visão Executiva / Tomada de Decisão |
| **Clients (CRM)** | `Servers`, `Apps` | `Dashboard`, `Calendar`, `Servers` (ocupação) |
| **DNS Monitor** | `dnsWorker` / `dnsMonitorEngine` | `Dashboard` (alertas), `DnsHistoryModal` |
| **Servers** | `Clients` (contagem de alocados) | `Clients`, `Dashboard` |
| **Apps** | Configurações Internas | `Clients` (referência de app) |
| **Expenses** | Categorias Financeiras | `Dashboard` (margem líquida), `Calendar` |
| **Calendar** | `Clients` (vencimentos), `Expenses` (contas) | `Dashboard` (agenda crítica) |
| **Settings** | `AuthService` (2FA / Sessão) | Toda a plataforma (política de acesso) |


---

## 7. Motor de Monitoramento Inteligente de DNS

O subsistema de monitoramento de DNS (`dnsMonitorEngine` + `dnsWorker`) é um dos pilares técnicos de maior valor agregado do **Dragon Play**. Ele transforma a operação de **reativa** (aguardar reclamações de assinantes) para **proativa** (detectar degradações de latência e quedas em segundos).

### 7.1 Ciclo de Vida de Estados de um Endpoint DNS

```mermaid
stateDiagram-v2
    [*] --> PENDING: Endpoint DNS Cadastrado
    PENDING --> ONLINE: Sondagem OK + Latencia <= Limiar
    PENDING --> DEGRADED: Sondagem OK + Latencia > Limiar
    PENDING --> OFFLINE: Timeout / Erro DNS / HTTP 5xx

    ONLINE --> DEGRADED: Aumento de Latencia Detectado
    ONLINE --> OFFLINE: Falha de Resolucao ou Conexao

    DEGRADED --> ONLINE: Latencia Normalizada
    DEGRADED --> OFFLINE: Perda Total de Conectividade

    OFFLINE --> ONLINE: Recuperacao Total (Incidente Encerrado)
    OFFLINE --> DEGRADED: Recuperacao Parcial (Alta Latencia)
```

### 7.2 Fluxo Ponta a Ponta (Worker → Banco → `DnsHistoryModal`)

```mermaid
sequenceDiagram
    participant Cron as Agendador (node-cron)
    participant Worker as dnsWorker
    participant Engine as dnsMonitorEngine (Axios)
    participant DNS as Endpoint DNS Alvo
    participant DB as Dual-Database (PG / SQLite)
    participant UI as Frontend (DNS Monitor / DnsHistoryModal)

    Cron->>Worker: Dispara janela de monitoramento
    Worker->>DB: Consulta lista de endpoints ativos
    Worker->>Engine: Executa sondagem controlada (com timeout)
    Engine->>DNS: Probe de disponibilidade e latencia
    DNS-->>Engine: Resposta / Erro + tempo decorrido (ms)
    Engine-->>Worker: Resultado estruturado (status, latencyMs, details)
    Worker->>DB: Grava registro em dns_history e atualiza dns_endpoints

    Note over UI,DB: Consulta interativa pelo Administrador
    UI->>DB: GET /api/dns/:id/history (via Express 5)
    DB-->>UI: Serie temporal de latencia + eventos de queda
    UI->>UI: Renderiza grafico Recharts no DnsHistoryModal
```

### 7.3 Características de Engenharia do Motor

- **Medição Precisa de Latência:** Utiliza relógio monotônico de alta resolução para evitar distorções causadas por ajustes de NTP do sistema operacional.
- **Proteção contra Sobreposição (*Overlap Guard*):** Caso uma janela de sondagem demore mais do que o esperado devido a múltiplos timeouts externos, o `dnsWorker` impede o disparo concorrente de uma nova rodada sobre a anterior, preservando CPU, memória e conexões do banco.
- **Isolamento de Falhas por Alvo:** A indisponibilidade severa ou resposta malformada de um domínio nunca derruba o processo do worker nem impede o monitoramento dos demais registros.
- **Diagnóstico Acionável no `DnsHistoryModal`:** Cada ponto do histórico armazena status, latência em milissegundos, código/motivo de falha e timestamp UTC, permitindo ao administrador diferenciar imediatamente um pico transitório de latência de uma queda sustentada.

---

## 8. Modelagem Conceitual de Dados & Integridade Referencial

O modelo relacional do **Dragon Play** foi normalizado para evitar redundância de dados críticos (como capacidade de servidores ou dados financeiros) e garantir integridade referencial consistente tanto em **PostgreSQL** quanto em **SQLite** (com `PRAGMA foreign_keys = ON`).

### 8.1 Diagrama Entidade-Relacionamento (Conceitual)

```mermaid
erDiagram
    ADMIN_USER {
        uuid_or_int id PK
        string username UK
        string password_hash
        boolean totp_enabled
        string totp_secret_enc
        timestamp created_at
        timestamp updated_at
    }

    SERVERS {
        int id PK
        string name
        string provider_region
        int max_capacity
        string status
        decimal monthly_cost
        timestamp created_at
    }

    APPS {
        int id PK
        string name
        string platform
        string version
        string distribution_code
        string status
        timestamp updated_at
    }

    CLIENTS {
        int id PK
        string display_name
        string plan_name
        decimal plan_value
        string status
        date start_date
        date expiration_date
        int server_id FK
        int app_id FK
        timestamp updated_at
    }

    DNS_ENDPOINTS {
        int id PK
        string label
        string host_target
        string current_status
        int last_latency_ms
        boolean is_active
        timestamp last_checked_at
    }

    DNS_HISTORY {
        bigint id PK
        int dns_endpoint_id FK
        string status
        int latency_ms
        string diagnostic_code
        timestamp checked_at
    }

    EXPENSES {
        int id PK
        string title
        string category
        decimal amount
        date due_date
        boolean is_recurring
        string payment_status
        timestamp created_at
    }

    SERVERS ||--o{ CLIENTS : "aloca"
    APPS ||--o{ CLIENTS : "utilizado_por"
    DNS_ENDPOINTS ||--o{ DNS_HISTORY : "registra"
```

### 8.2 Dicionário Conceitual das Entidades

| Entidade Conceitual | Propósito no Domínio | Regras de Integridade & Índices-Chave |
| :--- | :--- | :--- |
| **`ADMIN_USER`** | Armazena a identidade única do administrador raiz, hash `bcryptjs` e configuração de 2FA TOTP. | Restrição de unicidade + trava de aplicação impedindo criação de múltiplos administradores após o onboarding. |
| **`SERVERS`** | Inventário de nós de infraestrutura e limite operacional de capacidade. | `max_capacity > 0`; exclusão protegida quando existem clientes ativos alocados. |
| **`APPS`** | Catálogo centralizado de aplicativos clientes e versões homologadas. | Controle de status (`active`, `deprecated`) para orientar migrações de versão. |
| **`CLIENTS`** | Registro central do CRM de assinantes, plano, valor e vencimento. | Índices em `expiration_date`, `status` e `server_id` para consultas rápidas de renovação, calendário e ocupação. |
| **`DNS_ENDPOINTS`** | Cadastro dos domínios/hosts monitorados continuamente. | Flag `is_active` permite pausar o monitoramento de um endpoint em manutenção sem perder seu histórico. |
| **`DNS_HISTORY`** | Série temporal imutável de sondagens executadas pelo `dnsMonitorEngine`. | Índice composto `(dns_endpoint_id, checked_at DESC)` garantindo leitura instantânea no `DnsHistoryModal`. |
| **`EXPENSES`** | Controle de custos operacionais fixos e variáveis. | Índice em `due_date` e `category` para conciliação mensal no Dashboard e exibição no `Calendar`. |


---

## 9. Arquitetura de Segurança, Autenticação & Hardening

A segurança do **Dragon Play** não foi adicionada como uma camada cosmética ao final do projeto — ela foi concebida como **requisito arquitetural primário** (*Security by Design*). Por se tratar de um painel administrativo central contendo CRM de assinantes, indicadores financeiros e controle de servidores/DNS, foi implementada uma arquitetura de **Defesa em Profundidade (Defense in Depth)**.

### 9.1 Fluxo Completo de Autenticação (Turnstile + Rate Limit + bcryptjs + 2FA TOTP + Cookie JWT)

```mermaid
sequenceDiagram
    participant Admin as Administrador (SPA)
    participant CF as Cloudflare Turnstile
    participant API as Express 5 Security Pipeline
    participant DB as Dual-Database (PG / SQLite)

    Admin->>CF: Carrega widget anti-bot na tela de login
    CF-->>Admin: Emite token efemero de uso unico
    Admin->>API: POST /api/auth/login (credenciais + turnstileToken)

    API->>API: 1. Verifica express-rate-limit (6 req / IP / 15 min via TRUST_PROXY_HOPS)
    API->>CF: 2. Valida turnstileToken server-side (obrigatorio em producao)
    CF-->>API: Resultado da verificacao humana

    alt Turnstile invalido ou limite excedido
        API-->>Admin: HTTP 403 / 429 (Bloqueio imediato)
    else Verificacao aprovada
        API->>DB: 3. Busca registro do administrador unico
        DB-->>API: Hash bcryptjs + status 2FA TOTP
        API->>API: 4. Compara senha via bcryptjs (tempo constante)
        alt 2FA TOTP habilitado
            API-->>Admin: Solicita codigo TOTP de 6 digitos
            Admin->>API: POST /api/auth/verify-2fa (codigo TOTP)
            API->>API: 5. Valida codigo via otplib (RFC 6238)
        end
        API-->>Admin: Set-Cookie: session (JWT assinado, HttpOnly, Secure, SameSite)
    end
```

### 9.2 Resumo dos Controles de Hardening em Produção

| Camada de Proteção | Controle Implementado | Benefício Direto |
| :--- | :--- | :--- |
| **Anti-Bot de Borda** | **Cloudflare Turnstile** obrigatório em produção com verificação *server-side* (*fail-closed*). | Neutraliza bots de login e ataques automatizados distribuídos. |
| **Controle de Taxa** | **`express-rate-limit`** (6 tentativas por IP a cada 15 minutos) + **`TRUST_PROXY_HOPS`** calibrado. | Impede *brute-force* e bloqueia falsificação de `X-Forwarded-For`. |
| **Identidade & 2FA** | Onboarding de administrador único + **`bcryptjs`** + **2FA TOTP (`otplib` + `qrcode`)**. | Proteção forte contra credenciais vazadas e *Account Takeover*. |
| **Sessão Segura** | **JWT assinado** armazenado exclusivamente em cookies **`HttpOnly` / `Secure`**. | Imune à leitura de tokens via JavaScript em cenários de XSS. |
| **Cabeçalhos & Origem** | **`helmet`** (CSP, HSTS, anti-clickjacking) + **`cors`** estrito via `APP_ORIGIN`. | Bloqueia injeção de scripts externos, *SSL stripping* e requisições cross-origin indevidas. |
| **Isolamento de Segredos** | Variáveis sensíveis e arquivos de banco mantidos estritamente fora do diretório público. | Elimina exposição acidental de `.env`, chaves privadas ou arquivos SQLite. |

> [!NOTE]
> Para a **Modelagem de Ameaças STRIDE completa**, **Matriz de Mitigação OWASP Top 10**, detalhes de `TRUST_PROXY_HOPS` e **Playbook de Resposta a Incidentes**, consulte [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md).

---

## 10. Contratos Conceituais de API & Protocolos de Comunicação

A API REST do **Dragon Play** segue convenções consistentes de nomenclatura, códigos HTTP semânticos, validação estrita de entrada e envelopes padronizados de resposta. *(Nota: os contratos abaixo são conceituais e documentam a arquitetura de domínios sem expor rotas internas sensíveis ou código proprietário.)*

### 10.1 Mapa Conceitual de Domínios da API

| Domínio REST | Operações Principais | Autenticação | Observações de Engenharia |
| :--- | :--- | :---: | :--- |
| **Auth & Onboarding** | Verificação de bootstrap, onboarding único, login (com Turnstile), desafio 2FA, logout, status da sessão. | Pública (protegida por Rate Limit + Turnstile) / Privada | Emissão e revogação limpa de cookies `HttpOnly`/`Secure`. |
| **Dashboard Analytics** | KPIs consolidados, resumo financeiro mensal, saúde agregada de DNS, métricas de ocupação. | 🔒 JWT + 2FA | Agregações executadas via SQL otimizado para latência mínima. |
| **Clients (CRM)** | Listagem filtrada, criação, edição, renovação rápida, alteração de status, exclusão segura. | 🔒 JWT + 2FA | Recalcula vencimentos e mantém integridade referencial com `Servers` e `Apps`. |
| **DNS Monitor** | CRUD de endpoints monitorados, ativação/pausa, sondagem sob demanda, consulta paginada de histórico (`DnsHistoryModal`). | 🔒 JWT + 2FA | Leitura otimizada sobre índice composto `(dns_endpoint_id, checked_at DESC)`. |
| **Servers** | CRUD de servidores, cálculo em tempo real de capacidade alocada vs. disponível. | 🔒 JWT + 2FA | Proteção contra exclusão de servidor com assinantes ativos vinculados. |
| **Apps** | CRUD do catálogo de aplicativos, controle de versão e códigos de distribuição. | 🔒 JWT + 2FA | Padroniza metadados consumidos pelo módulo de CRM e suporte. |
| **Expenses** | CRUD de despesas fixas/variáveis, categorização, marcação de pagamento e resumo mensal. | 🔒 JWT + 2FA | Integra-se automaticamente aos cálculos de margem líquida e ao `Calendar`. |
| **Calendar** | Consulta por intervalo de datas consolidando vencimentos de assinantes e contas a pagar. | 🔒 JWT + 2FA | Query unificada de eventos temporais em formato UTC ISO-8601. |
| **Settings & 2FA** | Geração de segredo TOTP + QR Code, confirmação/ativação de 2FA, desativação autenticada, troca de senha. | 🔒 JWT + 2FA | Exige revalidação de credenciais ou código TOTP ativo em ações destrutivas/sensíveis. |

### 10.2 Convenções de Protocolo & Envelopes

- **Formato de Transporte:** `application/json; charset=utf-8` com validação estrita de tipos no backend.
- **Padronização Temporal:** Todas as datas e timestamps trafegam em **ISO-8601 UTC** para eliminar bugs de fuso horário entre servidores cloud e navegadores de administradores.
- **Semântica HTTP Rigorosa:**
  - `200 OK` / `201 Created` / `204 No Content` para operações bem-sucedidas.
  - `400 Bad Request` para falhas de validação de schema/regra de negócio (com mensagens claras para a UI).
  - `401 Unauthorized` para sessão ausente ou expirada.
  - `403 Forbidden` para falha de Cloudflare Turnstile, tentativa de re-onboarding ou origem não autorizada.
  - `409 Conflict` para violações de unicidade ou integridade referencial (ex.: servidor em uso).
  - `429 Too Many Requests` quando o limite de 6 tentativas em 15 minutos é atingido.
  - `500 Internal Server Error` com payload sanitizado em produção (zero exposição de stack trace ou erro cru de SQL).


---

## 11. Engenharia de Performance, UI/UX & Acessibilidade

Um painel operacional utilizado diariamente por horas precisa ser **rápido, previsível e visualmente confortável**. A engenharia de frontend do **Dragon Play** combina o estado da arte do ecossistema React com práticas rigorosas de otimização de renderização e empacotamento.

### 11.1 Pipeline de Build & Otimização com Vite 8 + Tailwind CSS v4

A migração e consolidação sobre **Vite 8** e **Tailwind CSS v4** trouxe ganhos mensuráveis tanto na velocidade de entrega quanto na experiência do usuário final em produção:

| Vetor de Otimização | Estratégia Implementada | Resultado Prático |
| :--- | :--- | :--- |
| **Empacotamento & Tree-Shaking** | Vite 8 remove automaticamente módulos e ícones não utilizados (`lucide-react`, utilitários) no build de produção. | Bundle JavaScript significativamente reduzido e download rápido mesmo em conexões móveis. |
| **Code Splitting Granular** | Separação inteligente de chunks entre runtime React, biblioteca de gráficos (`recharts`), motor de animações (`framer-motion`) e módulos de rota. | Melhor aproveitamento de cache do navegador entre deploys evolutivos (vendor chunks estáveis). |
| **Motor CSS Tailwind v4** | Compilação nativa de alta velocidade gerando apenas as classes efetivamente referenciadas na interface. | Folha de estilos final minúscula, eliminando *render-blocking CSS* excessivo. |
| **Cache Imutável de Assets** | Todos os bundles JS/CSS gerados possuem hash de conteúdo no nome do arquivo, permitindo cache agressivo no reverse proxy/CDN. | Retornos subsequentes ao painel carregam quase instantaneamente. |

### 11.2 Performance de Renderização em React 19

Dashboards corporativos frequentemente sofrem de lentidão quando tabelas longas de CRM e gráficos SVG re-renderizam a cada tecla digitada em um filtro. Para evitar isso, o **Dragon Play** aplica:

1. **Isolamento de Estado por Subárvore:** Filtros locais, termos de busca e estados de modais (`DnsHistoryModal`, formulários de edição) ficam confinados aos seus respectivos componentes, evitando re-renderizações desnecessárias no layout global ou na barra lateral.
2. **Memoização de Transformações de Dados:** Séries temporais de receita, despesas e latência DNS enviadas ao **Recharts** passam por transformações memoizadas, recomputadas apenas quando os dados subjacentes efetivamente mudam.
3. **Animações Aceleradas por GPU (Framer Motion):** Todas as transições de entrada/saída de modais, cards de KPI e drawers operam exclusivamente em propriedades de composição (`transform`, `opacity`), evitando recálculo de layout (*reflow*) e mantendo fluidez de 60fps.
4. **Feedback Visual Imediato:** Estados explícitos de carregamento (*skeletons* e indicadores sutis), estados vazios informativos (*empty states*) e notificações claras de sucesso ou erro de validação mantêm o operador sempre informado sobre o estado real da operação.

### 11.3 Princípios de UI/UX & Acessibilidade Operacional

- **Hierarquia Visual Baseada em Ação:** Informações críticas (quedas de DNS, assinaturas vencendo hoje, servidores próximos da capacidade máxima) recebem destaque semântico imediato por cor, contraste e iconografia consistente (`lucide-react`).
- **Navegação Orientada à Produtividade:** Fluxos frequentes — como renovar um assinante em `Clients`, inspecionar o histórico de latência no `DnsHistoryModal` ou lançar uma despesa recorrente em `Expenses` — foram projetados para exigir o mínimo de cliques e deslocamento visual.
- **Responsividade Plena:** Layout adaptável desde monitores widescreen de mesa operacional até tablets e smartphones, permitindo que o administrador verifique um alerta de DNS ou renove um cliente mesmo em mobilidade.
- **Acessibilidade Semântica:** Uso de elementos HTML5 semânticos (`main`, `nav`, `header`, `button`, `table`), rótulos claros em campos de formulário, foco visível para navegação por teclado e contraste adequado em badges de status.

---

## 12. Estratégia de Qualidade, Testes & Governança de Código

A confiabilidade de um sistema em produção sob regime de **evolução contínua** depende de guardrails automatizados que previnam regressões antes que qualquer alteração chegue ao ambiente produtivo.

### 12.1 Pilares de Governança de Código

```mermaid
flowchart LR
    Code["Desenvolvimento\n(TypeScript 6 Estrito)"]
    Lint["Analise Estatica\n(Oxlint em Rust)"]
    TypeCheck["Verificacao de Tipos\n(tsc --noEmit FE + BE)"]
    DualTest["Validacao Dual-DB\n(SQLite Local + PG Staging)"]
    SecAudit["Auditoria de Seguranca\n(Dependencias + Headers + Auth)"]
    Prod["Deploy em Producao\n(Manutencao Evolutiva)"]

    Code --> Lint --> TypeCheck --> DualTest --> SecAudit --> Prod
```

### 12.2 Camadas de Verificação & Qualidade

| Camada | Ferramenta / Prática | O que Garante no Dragon Play |
| :--- | :--- | :--- |
| **Tipagem Estática Estrita** | **TypeScript 6** (Frontend & Backend) | Garante coerência de contratos entre payloads da API, repositórios de banco e componentes React 19, bloqueando `undefined` silenciosos e incompatibilidades de schema. |
| **Linting Ultrarrápido** | **Oxlint** | Detecta instantaneamente variáveis não utilizadas, dependências incorretas em hooks do React, código inatingível e antipadrões de segurança/performance. |
| **Verificação Dual-Database** | Validação cruzada em `better-sqlite3` e `pg` | Assegura que toda nova query, índice ou migração execute de forma idêntica em ambos os dialetos SQL, sem regressões de placeholders ou tipos booleanos/datas. |
| **Testes de Fluxos Críticos** | Validação ponta a ponta de Auth, CRM, DNS e Financeiro | Verifica que regras de negócio sensíveis — bloqueio de re-onboarding, validação Turnstile/2FA, cálculo de margem líquida, renovação de cliente e captura de histórico DNS — operem com 100% de precisão. |
| **Validação de Build de Produção** | Compilação limpa `vite build` + build TypeScript backend | Garante ausência de erros de resolução de módulos, assets quebrados ou vazamento de variáveis privadas no bundle do cliente. |
| **Higiene de Dependências** | Revisão periódica e `npm audit` | Reduz exposição a CVEs conhecidas em pacotes transitivos durante o ciclo contínuo de melhorias. |

### 12.3 Checklist de Qualidade Antes de Cada Release

- [ ] Zero erros ou warnings críticos no **Oxlint** e no compilador **TypeScript 6**.
- [ ] Migrações e queries testadas em **SQLite (modo WAL)** e **PostgreSQL**.
- [ ] Fluxo completo de login (**Rate Limit + Cloudflare Turnstile + `bcryptjs` + 2FA TOTP**) validado.
- [ ] Comportamento do `dnsWorker` e renderização do `DnsHistoryModal` verificados sem vazamento de memória ou timeouts pendentes.
- [ ] Cabeçalhos de segurança (`helmet` CSP/HSTS) e política de `cors` (`APP_ORIGIN`) confirmados no ambiente alvo.
- [ ] Verificação de responsividade e ausência de erros no console do navegador em todos os 8 módulos.


---

## 13. Topologia de Deploy, Ambiente de Produção & Operação

O **Dragon Play** foi arquitetado para suportar duas topologias oficiais de implantação utilizando exatamente o mesmo código-fonte: **Topologia Cloud Enterprise (PostgreSQL)** — utilizada em produção principal — e **Topologia Compacta / Edge (SQLite WAL)** — ideal para ambientes locais, homologação ágil ou instâncias isoladas.

### 13.1 Diagrama de Topologia de Produção

```mermaid
flowchart LR
    Internet["Internet Publica\n(Administrador)"]
    CF["Cloudflare Edge & Turnstile\n(Protecao Anti-Bot / TLS)"]
    RP["Reverse Proxy\n(Terminacao TLS 1.3 + HSTS\n+ Encaminhamento de IP Real)"]

    subgraph AppHost["Host de Aplicacao (Node.js Runtime)"]
        Static["Assets Compilados\n(Vite 8 SPA - Pasta Publica Isolada)"]
        Express["Express 5 API\n(TRUST_PROXY_HOPS + Helmet + CORS + Rate Limit)"]
        Worker["dnsWorker + dnsMonitorEngine\n(node-cron + Axios)"]
        Env["Variaveis de Ambiente & Segredos\n(Fora do Diretorio Publico)"]
    end

    subgraph DataLayer["Camada de Dados Gerenciada"]
        PG[("PostgreSQL Cloud\n(TLS + Pool pg + Backups PITR)")]
    end

    Internet -->|"HTTPS"| CF
    CF -->|"HTTPS"| RP
    RP -->|"Assets Estaticos / API"| Static
    RP -->|"X-Forwarded-For Confiavel"| Express
    Env -.->|"Injecao em Memoria"| Express
    Express <-->|"pg Pool (TLS)"| PG
    Worker <-->|"Persistencia de Probes"| PG
```

### 13.2 Matriz de Variáveis de Ambiente (Conceitual — Sem Valores Reais)

Nenhuma credencial ou segredo é armazenado em repositório Git ou no diretório público da aplicação. A configuração de produção é controlada estritamente via variáveis de ambiente injetadas no processo Node.js:

| Variável | Escopo | Obrigatória em Produção? | Papel na Arquitetura |
| :--- | :--- | :---: | :--- |
| `NODE_ENV` | Backend | ✅ Sim (`production`) | Ativa modo *fail-closed* do Turnstile, cookies `Secure`, HSTS e sanitização de erros. |
| `PORT` | Backend | ✅ Sim | Porta interna de escuta do servidor Express 5 atrás do reverse proxy. |
| `DATABASE_URL` | Backend | ✅ Cloud (Opcional Edge) | Quando definida, ativa automaticamente o driver `pg` (PostgreSQL); quando ausente, utiliza `better-sqlite3` local. |
| `JWT_SECRET` | Backend | ✅ Sim | Chave criptográfica de alta entropia para assinatura e validação dos cookies JWT `HttpOnly`. |
| `APP_ORIGIN` | Backend | ✅ Sim | Origem exata autorizada pelo middleware `cors` com credenciais habilitadas. |
| `TRUST_PROXY_HOPS` | Backend | ✅ Sim | Número exato de saltos de proxy confiáveis para extração segura do IP real no `express-rate-limit`. |
| `TURNSTILE_SECRET_KEY` | Backend | ✅ Sim | Chave secreta usada na verificação *server-side* do Cloudflare Turnstile. |
| `VITE_TURNSTILE_SITE_KEY` | Frontend (Pública) | ✅ Sim | Chave pública de site para renderização do widget Turnstile na tela de login. |

### 13.3 Rotinas Operacionais de Produção

- **Zero-Downtime & Rollback Seguro:** Builds versionados e migrações idempotentes (*expand-and-contract*) permitem atualizar a plataforma em produção sem perda de dados e com retorno rápido em caso de anomalia.
- **Healthchecks Automatizados:** Monitoramento contínuo de saúde do processo Node.js e conectividade com o banco de dados, permitindo reinício automático pelo orquestrador em caso de falha inesperada.
- **Backups & Retenção:** Snapshots periódicos automatizados do PostgreSQL em nuvem (ou cópias consistentes em modo WAL no SQLite) armazenados fora do volume primário da aplicação.

---

## 14. Estudos de Caso: Desafios Reais de Engenharia & Soluções

A construção e evolução contínua do **Dragon Play** exigiu a resolução de desafios concretos de engenharia de software, sistemas distribuídos, banco de dados e segurança. Abaixo estão seis estudos de caso reais abstraídos de forma segura sob o NDA:

---

### Estudo de Caso 1 — Eliminação de Divergências entre SQLite (`better-sqlite3`) e PostgreSQL (`pg`)

- **Problema:** Durante o desenvolvimento paralelo (local com SQLite e produção cloud com PostgreSQL), pequenas diferenças entre os dois bancos — placeholders `?` vs. `$1`, booleanos `0/1` vs. `true/false`, timestamps em texto vs. `TIMESTAMPTZ` e execução síncrona vs. assíncrona — ameaçavam gerar bugs sutis que só apareceriam em produção.
- **Solução Aplicada:** Foi projetada uma camada de abstração **Dual-Database Adapter** expondo exclusivamente uma interface assíncrona tipada (`Promise`), com tradução determinística de placeholders parametrizados, normalização explícita de booleanos/datas UTC ISO-8601 na borda dos repositórios e ativação automática de `PRAGMA journal_mode = WAL` + `PRAGMA foreign_keys = ON` no SQLite.
- **Resultado:** 100% das regras de negócio dos 8 módulos passaram a executar de forma idêntica em ambos os motores, zerando bugs exclusivos de dialeto em produção.

---

### Estudo de Caso 2 — Prevenção de Travamentos e Efeito Cascata no `dnsWorker`

- **Problema:** Quando múltiplos domínios monitorados sofriam instabilidade simultânea ou *timeouts* silenciosos de rede, um agendador `node-cron` ingênuo poderia disparar novos ciclos antes do término do ciclo anterior, acumulando sockets abertos e degradando a API HTTP principal.
- **Solução Aplicada:** O `dnsWorker` foi estruturado com uma trava anti-sobreposição (*overlap guard*) liberada obrigatoriamente em bloco `finally`, concorrência controlada por lote e timeouts rígidos no **Axios** dentro do `dnsMonitorEngine`, isolando completamente exceções por alvo.
- **Resultado:** Mesmo durante instabilidades severas de rede externa, a API principal mantém latência estável e o histórico de quedas é registrado com precisão no `DnsHistoryModal`.

---

### Estudo de Caso 3 — Blindagem do Rate-Limiter contra Spoofing de `X-Forwarded-For`

- **Problema:** Atrás de um reverse proxy em produção, configurar incorretamente a confiança de proxy no Express gera dois extremos perigosos: com `trust proxy = false`, todos os usuários compartilham o IP do proxy e se bloqueiam mutuamente; com `trust proxy = true`, qualquer atacante pode forjar cabeçalhos `X-Forwarded-For` aleatórios e burlar o limite de 6 tentativas a cada 15 minutos.
- **Solução Aplicada:** Parametrização explícita via **`TRUST_PROXY_HOPS`** alinhada exatamente à topologia real de produção, combinada à obrigatoriedade *server-side* do **Cloudflare Turnstile** antes da verificação `bcryptjs`.
- **Resultado:** Identificação exata do IP real do cliente, resistência comprovada contra *header spoofing* e eliminação de consumo indevido de CPU em tentativas de força bruta.

---

### Estudo de Caso 4 — Fluxo de Ativação 2FA TOTP à Prova de *Lockout* Acidental

- **Problema:** Em painéis de administrador único, ativar o 2FA TOTP imediatamente ao gerar o QR Code cria um risco grave: se o administrador fechar a janela sem escanear corretamente o código no aplicativo autenticador, ele fica trancado fora do próprio sistema em produção.
- **Solução Aplicada:** Implementação de um fluxo de ativação em **duas etapas (Two-Phase Enrollment)** no módulo `Settings`: o servidor gera o segredo temporário (`otplib`) e o QR Code (`qrcode`), mas a obrigatoriedade do 2FA só é efetivamente ativada no banco de dados após o administrador submeter e validar com sucesso um código TOTP de 6 dígitos gerado pelo seu dispositivo.
- **Resultado:** Zero ocorrências de *lockout* acidental no onboarding de segurança, mantendo proteção criptográfica total da conta administrativa.

---

### Estudo de Caso 5 — Performance de Séries Temporais no `DnsHistoryModal` & Dashboard

- **Problema:** Com o `dnsWorker` executando continuamente em produção, a tabela `dns_history` cresce linearmente todos os dias. Consultas sem indexação adequada ou payloads não paginados poderiam tornar a abertura do `DnsHistoryModal` e os gráficos **Recharts** progressivamente mais lentos.
- **Solução Aplicada:** Criação de índice composto dedicado `(dns_endpoint_id, checked_at DESC)` em ambos os bancos, paginação/limitação de janela temporal na API e memoização das séries de dados entregues ao Recharts dentro do modal animado com Framer Motion.
- **Resultado:** Abertura instantânea do `DnsHistoryModal` com renderização suave em 60fps mesmo sobre meses de histórico acumulado.

---

### Estudo de Caso 6 — Modernização Contínua para React 19, TypeScript 6, Express 5, Vite 8 & Tailwind v4

- **Problema:** Manter um sistema em produção sobre versões legadas de ferramentas acumula dívida técnica, lentidão de build e exposição gradual a vulnerabilidades de dependências.
- **Solução Aplicada:** Como parte do contrato de manutenção evolutiva contínua, a base foi modernizada de forma controlada para **React 19**, **TypeScript 6**, **Express 5**, **Vite 8**, **Tailwind CSS v4** e **Oxlint**, validando regressões a cada etapa sem interrupção operacional.
- **Resultado:** Redução expressiva no tempo de build e linting (milissegundos com Oxlint), tratamento nativo de erros assíncronos no Express 5 e base tecnológica preparada para anos de evolução segura.


---

## 15. Histórico de Evolução Contínua (Changelog v1.0.0 → v2.6.0)

O **Dragon Play** não é um projeto estático de "entregue e esquecido". Ele está **100% concluído e em produção**, passando por um **ciclo contínuo de evolução arquitetural, otimização de performance e hardening de segurança**. Abaixo está a linha do tempo consolidada das principais versões entregues:

| Versão | Marco / Foco da Release | Principais Entregas & Melhorias |
| :--- | :--- | :--- |
| **`v1.0.0`** | **Lançamento Inicial (MVP em Produção)** | Entrega do núcleo operacional: autenticação administrativa com `bcryptjs` + JWT, módulo inicial de `Clients` (CRM), `Servers`, `Dashboard Overview` e persistência base em SQLite. |
| **`v1.2.0`** | **Expansão Financeira & Agenda** | Lançamento dos módulos `Expenses` (fluxo de caixa e categorização de custos) e `Calendar` (visão temporal integrada de vencimentos de clientes e despesas). |
| **`v1.4.0`** | **Catálogo de Apps & Refinamento de CRM** | Inclusão do módulo `Apps` (versionamento e distribuição), vínculo relacional cliente ↔ servidor ↔ app, fluxo de renovação rápida e filtros avançados no CRM. |
| **`v1.6.0`** | **Motor de Monitoramento Inteligente de DNS** | Implementação completa do `dnsMonitorEngine`, `dnsWorker` agendado via `node-cron` + **Axios**, persistência de séries temporais e interface interativa do `DNS Monitor`. |
| **`v1.8.0`** | **Inspeção Histórica (`DnsHistoryModal`) & BI** | Criação do **`DnsHistoryModal`** com animações **Framer Motion** e gráficos **Recharts** de latência/quedas; ampliação dos KPIs de margem líquida e ocupação no Dashboard. |
| **`v2.0.0`** | **Arquitetura Dual-Database (PostgreSQL Cloud)** | Introdução da camada de abstração **Dual-Database** unificando `better-sqlite3` (local/edge em modo WAL) e `pg` (**PostgreSQL** em produção cloud) com migrações idempotentes e índices compostos. |
| **`v2.2.0`** | **Hardening Enterprise: 2FA TOTP & Cookies `HttpOnly`** | Migração integral de sessão para cookies **`HttpOnly` / `Secure`**, implementação de **2FA TOTP (`otplib` + `qrcode`)** com ativação em duas etapas no módulo `Settings` e bloqueio permanente pós-onboarding do administrador único. |
| **`v2.4.0`** | **Blindagem de Borda: Cloudflare Turnstile & Proxy Hardening** | Integração obrigatória do **Cloudflare Turnstile** (*server-side fail-closed* em produção), `express-rate-limit` (6 tentativas/IP/15 min), parametrização estrita de **`TRUST_PROXY_HOPS`**, **`helmet` (CSP/HSTS)** e **`cors` restrito por `APP_ORIGIN`**. |
| **`v2.5.0`** | **Resiliência do `dnsWorker` & Performance SQL** | Adição de trava anti-sobreposição (*overlap guard*), timeouts defensivos no Axios, paginação otimizada no `DnsHistoryModal` e isolamento rigoroso de segredos fora do diretório público. |
| **`v2.6.0`** | **Modernização Completa da Stack (Atual em Produção)** | Atualização completa para **React 19**, **TypeScript 6**, **Express 5**, **Vite 8**, **Tailwind CSS v4** e **Oxlint**, elevando a velocidade de build, análise estática e estabilidade em produção. |

---

## 16. Roadmap Ativo de Manutenção Evolutiva

O ecossistema permanece em **ciclo ativo de melhoria contínua**, priorizando confiabilidade, observabilidade e produtividade operacional:

### 🟢 Curto Prazo (Em Andamento / Próximas Iterações)
- [ ] **Notificações Proativas Externas (Webhooks / Alerting):** Envio automático de alertas imediatos quando um endpoint DNS transita para `OFFLINE` ou quando um servidor ultrapassa 85% de ocupação.
- [ ] **Exportação Avançada de Relatórios:** Geração de relatórios financeiros mensais e relatórios de SLA/Uptime DNS em formatos portáveis para auditoria interna.
- [ ] **Política Automatizada de Retenção de `dns_history`:** Rotina agendada opcional de agregação/arquivamento de registros muito antigos para manter o banco enxuto ao longo dos anos.

### 🔵 Médio Prazo (Evolução Operacional)
- [ ] **Auditoria Avançada de Atividades (*Audit Log UI*):** Visualização dedicada no módulo `Settings` das ações administrativas críticas, logins recentes e alterações de configuração.
- [ ] **Sondagem DNS Multi-Critério:** Suporte expandido a verificações combinadas (resolução DNS + latência HTTP + validação de certificado TLS de domínios monitorados).
- [ ] **Métricas Preditivas de Receita (Forecasting):** Projeção automatizada de receita recorrente para os próximos 30/60/90 dias baseada no histórico de renovações do CRM.

### 🟣 Longo Prazo (Escalabilidade Enterprise)
- [ ] **Suporte Opcional a Multi-Operador (RBAC):** Evolução opcional do modelo de administrador único para operadores auxiliares com permissões granulares (ex.: apenas suporte/CRM sem acesso ao módulo financeiro ou `Settings`).
- [ ] **Worker DNS Distribuído / Multi-Região:** Extração opcional do `dnsWorker` para sondagens a partir de múltiplas regiões geográficas, detectando bloqueios regionais de DNS.


---

## 17. Especificação de Métricas Operacionais & Regras de Negócio (BI)

O valor estratégico do **Dragon Play** não reside apenas em armazenar registros, mas em transformar dados brutos de assinantes, servidores, despesas e sondagens DNS em **indicadores executivos confiáveis e padronizados**. Esta seção documenta as definições conceituais das métricas calculadas pela plataforma.

### 17.1 Indicadores Financeiros & Comerciais

| Indicador (KPI) | Módulo Principal | Definição Conceitual & Regra de Cálculo | Frequência de Atualização |
| :--- | :--- | :--- | :--- |
| **Receita Bruta Ativa (MRR Operacional)** | `Dashboard` / `Clients` | Somatório do valor de plano de todos os assinantes com status `ATIVO` e vigência corrente dentro do período de apuração. | Tempo real (sob consulta SQL agregada) |
| **Despesas Totais do Período** | `Dashboard` / `Expenses` | Somatório de todas as despesas fixas e variáveis com data de competência/vencimento no mês selecionado, segmentável por categoria e status de pagamento. | Tempo real |
| **Margem Líquida Operacional** | `Dashboard` | Diferença direta entre Receita Bruta Ativa e Despesas Totais do Período, acompanhada do percentual de lucratividade líquida: `(Receita - Despesas) / Receita × 100`. | Tempo real |
| **Taxa de Renovação & Risco de Churn** | `Dashboard` / `Calendar` | Proporção de clientes com vencimento na janela crítica (próximos 3 a 7 dias) e contagem de assinaturas expiradas aguardando ação comercial. | Tempo real |
| **Ticket Médio por Assinante (ARPU)** | `Dashboard` / `Clients` | Razão entre a Receita Bruta Ativa e o número total de assinantes ativos, auxiliando na avaliação de planos e pacotes. | Tempo real |
| **Custo por Assinante (Infra)** | `Dashboard` / `Servers` | Relação entre o custo mensal consolidado dos servidores ativos (`Servers`) e a base de clientes alocados, evidenciando eficiência de infraestrutura. | Tempo real |

### 17.2 Indicadores de Infraestrutura & Confiabilidade (SRE)

| Indicador Técnico | Módulo Principal | Definição Conceitual & Limiar Operacional | Ação Recomendada no Painel |
| :--- | :--- | :--- | :--- |
| **Uptime de Endpoint DNS (%)** | `DNS Monitor` / `DnsHistoryModal` | Percentual de sondagens classificadas como `ONLINE` ou `DEGRADED` (acessíveis) sobre o total de sondagens executadas na janela analisada em `dns_history`. | Investigar endpoints abaixo de 99,5% e revisar provedor DNS. |
| **Latência Média & Picos (ms)** | `DNS Monitor` / `DnsHistoryModal` | Tempo médio de resposta das sondagens registradas pelo `dnsMonitorEngine` via Axios, com destaque visual para picos acima do limiar de degradação. | Avaliar rotas de rede, TTL ou sobrecarga no host de destino. |
| **Duração de Incidente (MTTR)** | `DnsHistoryModal` | Intervalo temporal entre a primeira sondagem consecutiva `OFFLINE` e a primeira sondagem subsequente de retorno ao estado `ONLINE`. | Utilizar o histórico para cobrança de SLA junto a fornecedores. |
| **Taxa de Ocupação de Servidor (%)** | `Servers` / `Dashboard` | `(Clientes Ativos Alocados no Servidor / Capacidade Máxima Configurada) × 100`. | Acima de 80%: alerta preventivo; acima de 95%: redirecionar novos cadastros para outro nó. |

### 17.3 Regras de Transição de Status de Assinantes (`Clients`)

Para evitar ambiguidade operacional no CRM e no `Calendar`, o ciclo de vida de cada cliente segue regras determinísticas baseadas na data atual em UTC:

1. **Ativo (`ACTIVE`):** Assinante com `expiration_date` futura além da janela de alerta preventivo.
2. **Vencendo em Breve (`EXPIRING_SOON`):** Assinante ativo cuja `expiration_date` encontra-se dentro da janela configurada de atenção imediata (ex.: hoje até os próximos dias), destacado automaticamente no `Calendar` e no `Dashboard Overview`.
3. **Expirado (`EXPIRED`):** Assinante cuja `expiration_date` já ultrapassou a data corrente sem renovação registrada.
4. **Suspenso / Inativo (`SUSPENDED` / `INACTIVE`):** Assinante pausado administrativamente, preservando histórico e vínculo opcional para eventual reativação sem perda de rastreabilidade.

---

## 18. Contratos de Dados & Invariantes de Validação por Módulo

Cada módulo do **Dragon Play** aplica validação dupla: **validação preventiva de UX** no frontend (React 19 + TypeScript 6) e **validação autoritativa de integridade** no backend (Express 5), garantindo que nenhuma requisição manipulada viole as regras do domínio.

### 18.1 Módulo `Clients` (CRM)

- **Campos Conceituais:** Identificador, nome/apelido operacional, plano contratado, valor monetário (`>= 0`), data de início, data de vencimento (`>= data de início`), status operacional, referência opcional/obrigatória de `server_id`, referência de `app_id` e observações internas.
- **Invariantes Garantidas:**
  - Não permite vincular um cliente a um `server_id` ou `app_id` inexistente (integridade referencial SQL).
  - Valores monetários são validados como números finitos não negativos.
  - A ação de renovação avança a `expiration_date` de forma determinística a partir da data de vencimento vigente (ou da data atual, caso já expirado), mantendo consistência absoluta com o `Calendar`.

### 18.2 Módulo `DNS Monitor` & `DnsHistoryModal`

- **Campos Conceituais:** Rótulo amigável (`label`), destino monitorado (`host_target`), flag `is_active`, status atual (`PENDING`, `ONLINE`, `DEGRADED`, `OFFLINE`), última latência (`last_latency_ms`) e timestamp da última sondagem (`last_checked_at`).
- **Invariantes Garantidas:**
  - O destino monitorado passa por sanitização rigorosa, rejeitando esquemas inválidos ou entradas malformadas.
  - O histórico gravado em `dns_history` é tratado como trilha **append-only** (registros de sondagem não são editados manualmente, preservando a confiabilidade da linha do tempo no `DnsHistoryModal`).
  - A desativação (`is_active = false`) interrompe novas sondagens pelo `dnsWorker` sem destruir o histórico anterior.

### 18.3 Módulo `Servers` (Infraestrutura)

- **Campos Conceituais:** Nome do servidor, provedor/região, capacidade máxima (`max_capacity`), custo mensal estimado, status operacional e observações técnicas.
- **Invariantes Garantidas:**
  - `max_capacity` deve ser um inteiro estritamente positivo (`> 0`).
  - Exclusão protegida: o backend impede a remoção abrupta de um servidor que ainda possua assinantes ativos alocados, evitando registros órfãos no CRM.

### 18.4 Módulo `Apps` (Catálogo de Aplicativos)

- **Campos Conceituais:** Nome do aplicativo, plataforma alvo, versão homologada, código/instrução de distribuição e status de ciclo de vida.
- **Invariantes Garantidas:**
  - Padronização de versões e status garantindo que o suporte operacional consulte sempre a distribuição homologada.
  - Integridade preservada quando referenciado por registros de clientes.

### 18.5 Módulo `Expenses` (Financeiro)

- **Campos Conceituais:** Título/descrição da despesa, categoria financeira, valor (`> 0`), data de vencimento/competência, indicador de recorrência (`is_recurring`) e status de pagamento (`PENDING`, `PAID`, `OVERDUE`).
- **Invariantes Garantidas:**
  - Categorias normalizadas para permitir agrupamento confiável nos gráficos **Recharts** do Dashboard.
  - Toda despesa com data de vencimento reflete automaticamente no módulo `Calendar`.

### 18.6 Módulo `Calendar` (Agenda Operacional)

- **Composição de Eventos:** Não duplica dados em tabelas separadas sujeitas a dessincronização; projeta uma visão temporal unificada consultando diretamente `expiration_date` de `Clients` e `due_date` de `Expenses` para o intervalo de datas solicitado.
- **Invariantes Garantidas:**
  - Qualquer renovação de cliente ou baixa de despesa reflete instantaneamente no calendário sem necessidade de rotinas manuais de sincronização.

### 18.7 Módulo `Settings` (Segurança & Identidade)

- **Fluxos Protegidos:**
  - **Onboarding Inicial:** Disponível apenas enquanto não houver administrador cadastrado na tabela `ADMIN_USER`; bloqueado permanentemente após o primeiro registro.
  - **Ativação 2FA TOTP:** Gera segredo via `otplib` e QR Code via `qrcode` em memória; persiste `totp_enabled = true` **somente** após confirmação bem-sucedida de um token de 6 dígitos válido.
  - **Alteração de Senha / Desativação de 2FA:** Exige validação da senha atual via `bcryptjs` (e do código TOTP ativo quando aplicável), reforçando a proteção contra acesso físico indevido a uma sessão aberta.


---

## 19. Arquitetura de Interface & Experiência Visual por Módulo

Esta seção descreve a organização visual, os padrões de interação e os componentes-chave implementados com **React 19**, **Tailwind CSS v4**, **Framer Motion**, **Recharts** e **Lucide React** em cada tela do ecossistema **Dragon Play**.

### 19.1 Telas de Acesso, Onboarding & 2FA

- **Tela de Onboarding Inicial (Administrador Único):**
  - Exibida automaticamente apenas na primeira execução quando a base de dados ainda não possui administrador registrado.
  - Formulário guiado com feedback em tempo real de força de senha, proteção contra submissão duplicada e redirecionamento seguro após o provisionamento irreversível da conta raiz.
- **Tela de Login Blindada:**
  - Layout limpo e focado, integrando o widget do **Cloudflare Turnstile** antes da habilitação do envio.
  - Tratamento claro de estados de erro (credenciais inválidas, desafio Turnstile expirado ou bloqueio temporário `429 Too Many Requests` do `express-rate-limit`).
- **Desafio 2FA TOTP:**
  - Transição fluida via **Framer Motion** solicitando o código numérico de 6 dígitos gerado pelo aplicativo autenticador (`otplib`) quando o segundo fator está ativo, sem recarregar a página.

### 19.2 Shell Operacional & Navegação Global

- **Sidebar & Navegação Adaptativa:** Acesso instantâneo aos 8 módulos com ícones nítidos (`lucide-react`), destaque do módulo ativo e comportamento responsivo (menu colapsável/drawer em telas menores).
- **Topbar de Contexto & Status:** Indicador de saúde operacional, acesso rápido às configurações de segurança e ação segura de logout com encerramento do cookie `HttpOnly`.
- **Feedback Global Consistente:** Sistema unificado de notificações (*toasts*), diálogos de confirmação para ações destrutivas e estados de carregamento suaves (*skeletons*).

### 19.3 Detalhamento Visual dos 8 Módulos

| Módulo | Elementos Visuais Principais | Interações-Chave & UX |
| :--- | :--- | :--- |
| **1. Dashboard Overview** | Grid de KPI Cards (Receita, Despesas, Margem Líquida, Assinantes Ativos), gráficos **Recharts** (barras/linhas/área responsivos) e painel de alertas DNS + vencimentos críticos. | Filtragem por período, tooltips ricos ao passar o mouse nos gráficos e navegação direta para itens críticos. |
| **2. Clients (CRM)** | Tabela responsiva de assinantes com badges de status coloridos, barra de busca instantânea, filtros combinados (status, servidor, vencimento) e barra de ações rápidas. | Ação de renovação em poucos cliques, modal de criação/edição com seleção de servidor/app e feedback imediato de impacto no vencimento. |
| **3. DNS Monitor** | Cards/linhas de status em tempo real (`ONLINE`, `DEGRADED`, `OFFLINE`), indicador de última latência (ms), timestamp da última checagem e botão de abertura do **`DnsHistoryModal`**. | Sondagem manual sob demanda, ativação/pausa rápida de endpoint e análise detalhada de latência/quedas no gráfico **Recharts** dentro do `DnsHistoryModal` animado com **Framer Motion**. |
| **4. Servers** | Cartões/tabela de infraestrutura exibindo provedor, status operacional, custo mensal e **barra de progresso dinâmica de ocupação** (`alocados / capacidade máxima`). | Alertas visuais automáticos para nós próximos da saturação e bloqueio informativo ao tentar remover servidor com clientes ativos. |
| **5. Apps** | Catálogo organizado por plataforma com badges de versão homologada, códigos de distribuição copiáveis com 1 clique e status de ciclo de vida. | Criação/edição ágil de versões e consulta rápida para padronização do suporte operacional. |
| **6. Expenses** | Resumo de custos fixos vs. variáveis, tabela filtrável por categoria/mês/status de pagamento e indicadores de impacto sobre a margem líquida. | Marcação rápida como paga/pendente, cadastro de despesas recorrentes e conciliação imediata com o Dashboard. |
| **7. Calendar** | Grade mensal interativa com marcações visuais distintas para vencimentos de assinantes (`Clients`) e contas a pagar (`Expenses`), além de painel lateral/modal de detalhes do dia. | Navegação fluida entre meses, destaque visual do dia corrente e visualização imediata de itens em atraso ou vencendo hoje. |
| **8. Settings** | Painel de governança de segurança com status do 2FA TOTP, wizard de ativação com **QR Code (`qrcode`)** em memória, confirmação de código de 6 dígitos e formulário de troca de senha. | Fluxo guiado à prova de *lockout* com validação obrigatória de token TOTP antes de concluir a ativação. |

---

## 20. Matriz de Competências de Engenharia Demonstradas

Para recrutadores técnicos, *Engineering Managers* e clientes buscando profissionais de **Engenharia Full-Stack Sênior**, a tabela abaixo sintetiza as competências práticas aplicadas de ponta a ponta na construção e evolução do **Dragon Play**:

| Área de Competência | Práticas & Tecnologias Comprovadas neste Projeto |
| :--- | :--- |
| **Arquitetura de Software** | Monólito Modular limpo, Modelo C4, 8 ADRs documentados, separação estrita de camadas (HTTP / Serviços / Repositórios / Adapter), abstração Dual-Database. |
| **Engenharia Frontend Sênior** | **React 19**, **TypeScript 6**, **Vite 8**, **Tailwind CSS v4**, **Framer Motion** (GPU-accelerated), **Recharts** (BI & séries temporais), **Oxlint**, acessibilidade e performance de renderização. |
| **Engenharia Backend & APIs** | **Node.js**, **Express 5**, TypeScript estrito, REST semântico, validação de domínio, transações ACID, workers assíncronos em background (`node-cron`, `dnsWorker`, `dnsMonitorEngine`, Axios). |
| **Engenharia de Dados & SQL** | Modelagem relacional normalizada, integridade referencial, índices compostos para séries temporais, operação simultânea em **PostgreSQL (`pg`)** e **SQLite (`better-sqlite3` em modo WAL)**, migrações idempotentes. |
| **Segurança da Informação (AppSec)** | **Cloudflare Turnstile** (*server-side fail-closed*), **JWT em cookies `HttpOnly`/`Secure`**, **`bcryptjs`**, **2FA TOTP (`otplib` + `qrcode`)**, **`helmet` (CSP/HSTS)**, **`cors` (`APP_ORIGIN`)**, **`express-rate-limit`**, **`TRUST_PROXY_HOPS`**, STRIDE & OWASP Top 10/ASVS. |
| **Confiabilidade & Operação (SRE)** | Monitoramento proativo de DNS, *overlap guard*, isolamento de timeouts, FMEA, runbooks de troubleshooting, estratégia de backups, RPO/RTO e evolução contínua sem downtime. |
| **Entrega Freelance & Negócio** | Tradução de dores operacionais reais em 8 módulos integrados, entrega 100% em produção, conformidade rigorosa com NDA e manutenção evolutiva de longo prazo. |


---

## 21. Especificação Conceitual de Contratos REST & Payloads

Para demonstrar o padrão de clareza, previsibilidade e tipagem estrita aplicado na comunicação entre o frontend (**React 19 + TypeScript 6**) e o backend (**Node.js + Express 5**), abaixo estão documentados exemplos conceituais de contratos JSON de domínios centrais da plataforma. *(Todos os dados abaixo são estritamente fictícios e sanitizados sob NDA.)*

### 21.1 Autenticação, Turnstile & Fluxo 2FA

#### Submissão de Login (Cliente → API)
```json
{
  "username": "admin-example",
  "password": "<redacted-user-input>",
  "turnstileToken": "<ephemeral-cloudflare-turnstile-token>"
}
```

#### Resposta Intermediária Quando 2FA TOTP Está Ativo (API → Cliente)
```json
{
  "status": "2FA_REQUIRED",
  "challengeExpiresInSeconds": 180,
  "message": "Informe o codigo de 6 digitos do seu aplicativo autenticador."
}
```

#### Validação do Segundo Fator (Cliente → API)
```json
{
  "totpCode": "482910"
}
```

> [!TIP]
> Após a validação bem-sucedida, o servidor **não retorna o token JWT no corpo JSON** — ele emite o token exclusivamente via cabeçalho `Set-Cookie` com as flags `HttpOnly`, `Secure` e `SameSite` restritivo.

### 21.2 Gestão de Clientes / CRM (`Clients`)

#### Objeto Conceitual de Assinante
```json
{
  "id": 1042,
  "displayName": "Assinante Exemplo 01",
  "planName": "Plano Trimestral Pro",
  "planValue": 149.90,
  "status": "ACTIVE",
  "startDate": "2026-10-01",
  "expirationDate": "2027-01-01",
  "server": {
    "id": 2,
    "name": "Node-Cluster-BR-02"
  },
  "app": {
    "id": 5,
    "name": "Client App TV",
    "version": "4.2.1"
  },
  "updatedAt": "2026-12-15T18:22:10.000Z"
}
```

### 21.3 Gestão de Servidores (`Servers`) & Ocupação Dinâmica

```json
{
  "id": 2,
  "name": "Node-Cluster-BR-02",
  "providerRegion": "South America (Edge)",
  "maxCapacity": 150,
  "allocatedClients": 114,
  "occupancyPercent": 76.0,
  "monthlyCost": 420.00,
  "status": "OPERATIONAL",
  "createdAt": "2025-03-10T12:00:00.000Z"
}
```

### 21.4 Calendário Operacional (`Calendar`)

```json
{
  "range": {
    "from": "2026-12-01",
    "to": "2026-12-31"
  },
  "events": [
    {
      "date": "2026-12-29",
      "type": "CLIENT_EXPIRATION",
      "referenceId": 1042,
      "title": "Renovacao: Assinante Exemplo 01",
      "amount": 149.90,
      "urgency": "TODAY"
    },
    {
      "date": "2026-12-30",
      "type": "EXPENSE_DUE",
      "referenceId": 88,
      "title": "Renovacao Servidor Node-Cluster-BR-02",
      "category": "INFRASTRUCTURE",
      "amount": 420.00,
      "urgency": "UPCOMING"
    }
  ]
}
```

---

## 22. Automação, Scripts Operacionais & Fluxo de Entrega

O **Dragon Play** utiliza automação leve em **Bash** (servidores Linux de produção) e **PowerShell** (estações de desenvolvimento Windows) para garantir builds reproduzíveis, validação estática rápida e operações seguras de banco de dados.

### 22.1 Pipeline Conceitual de Desenvolvimento & Release

```mermaid
flowchart LR
    Dev["1. Desenvolvimento Local\n(Vite 8 HMR + SQLite WAL)"]
    Ox["2. Linting Instantaneo\n(Oxlint)"]
    TSC["3. Type-Check Estrito\n(TypeScript 6 FE + BE)"]
    Build["4. Build de Producao\n(Vite 8 + Bundle Node.js)"]
    Verify["5. Validacao Dual-DB & Auth\n(SQLite + PostgreSQL)"]
    Deploy["6. Deploy em Producao\n(Graceful Shutdown + Healthcheck)"]

    Dev --> Ox --> TSC --> Build --> Verify --> Deploy
```

### 22.2 Responsabilidades dos Scripts de Automação

| Categoria de Automação | Ambiente | O que Executa |
| :--- | :--- | :--- |
| **Qualidade & Linting** | Local / CI | Dispara **Oxlint** e verificação de tipos **TypeScript 6** em ambos os projetos (Frontend e Backend), bloqueando builds com erros de contrato ou antipadrões. |
| **Build Unificado** | Local / CI / Prod | Compila o frontend **React 19 + Tailwind CSS v4** via **Vite 8** para a pasta pública isolada e transpila o servidor **Express 5** com árvore limpa de dependências. |
| **Provisionamento & Migração** | Edge / Cloud | Executa a inicialização idempotente de tabelas e índices compostos respeitando o motor ativo (`better-sqlite3` ou `pg`). |
| **Backup & Verificação** | Produção | Realiza extração periódica consistente do banco de dados e valida conectividade/saúde da instância após deploys evolutivos. |
| **Auditoria de Segurança** | Manutenção Contínua | Verifica vulnerabilidades em pacotes (`npm audit`), valida cabeçalhos `CSP`/`HSTS` e confirma conformidade das variáveis de ambiente de produção. |


---

## 23. Guia de Operação Diária & Fluxos de Trabalho do Operador

Para ilustrar como os 8 módulos do **Dragon Play** trabalham juntos no dia a dia real de produção, esta seção descreve os **cinco fluxos operacionais críticos** suportados pela plataforma.

### 23.1 Fluxo 1 — Rotina Matinal de Triagem Operacional (Dashboard + DNS Monitor + Calendar)

1. **Acesso Seguro:** O administrador realiza login atravessando o desafio invisível do **Cloudflare Turnstile**, autentica com sua senha protegida por `bcryptjs` e informa o código de 6 dígitos do **2FA TOTP** (`otplib`).
2. **Leitura Executiva no Dashboard Overview:** Em menos de 10 segundos, o operador verifica:
   - Saúde agregada de todos os endpoints DNS (`Online` vs. `Degradado` vs. `Offline`);
   - Margem líquida corrente do mês (Receita Bruta Ativa menos Despesas);
   - Quantidade de assinantes vencendo hoje ou nos próximos dias.
3. **Investigação Proativa de DNS:** Caso algum endpoint apresente alerta de degradação ou queda recente, o operador abre o **`DnsHistoryModal`**, analisa o gráfico **Recharts** de latência e os códigos de erro registrados pelo `dnsMonitorEngine` durante a madrugada, e dispara uma sondagem manual sob demanda após atuar na infraestrutura.
4. **Priorização no Calendário:** No módulo `Calendar`, visualiza todos os vencimentos do dia (tanto renovações de clientes quanto despesas operacionais a vencer) e organiza a fila de atendimento comercial.

### 23.2 Fluxo 2 — Onboarding & Renovação de Assinantes (`Clients` + `Servers` + `Apps`)

1. **Verificação de Capacidade:** Antes de cadastrar um novo cliente, o operador consulta a taxa de ocupação dos nós em `Servers`, selecionando um servidor com folga operacional segura.
2. **Cadastro Integrado:** No módulo `Clients`, registra o assinante vinculando plano, valor, data de vencimento, servidor escolhido e aplicativo homologado do catálogo `Apps`.
3. **Renovação em Poucos Cliques:** Quando um assinante renova, a ação rápida de renovação recalcula automaticamente a nova `expiration_date`, atualiza o status para `ACTIVE` e reflete instantaneamente nos KPIs financeiros do Dashboard e nas marcações do `Calendar`.

### 23.3 Fluxo 3 — Gestão de Saturação & Manutenção de Servidores (`Servers` + `Clients`)

1. **Detecção de Gargalo:** A barra de ocupação do módulo `Servers` sinaliza visualmente quando um nó se aproxima do limite `max_capacity`.
2. **Balanceamento Seguro:** Utilizando os filtros avançados do módulo `Clients` por servidor, o operador identifica os assinantes alocados naquele nó e realiza a realocação controlada para um servidor com maior capacidade disponível.
3. **Proteção de Integridade:** Caso um servidor antigo precise ser desativado, o backend valida automaticamente que nenhum cliente ativo permanece vinculado a ele antes de permitir a remoção definitiva.

### 23.4 Fluxo 4 — Fechamento & Conciliação Financeira Mensal (`Expenses` + `Dashboard`)

1. **Registro de Custos:** Todas as despesas operacionais (infraestrutura de servidores, domínios, licenças, suporte e ferramentas) são lançadas e categorizadas em `Expenses`, marcando itens recorrentes e status de pagamento (`PENDING` / `PAID`).
2. **Visão Real de Lucratividade:** O `Dashboard Overview` cruza automaticamente o total de despesas do mês com a receita dos assinantes ativos, exibindo a **margem líquida real** em gráficos comparativos **Recharts**.
3. **Previsibilidade de Caixa:** Despesas recorrentes futuras aparecem antecipadamente no `Calendar`, evitando atrasos em contas críticas de infraestrutura.

### 23.5 Fluxo 5 — Governança de Segurança & Higiene de Conta (`Settings`)

1. **Gestão de 2FA TOTP:** O administrador pode revisar o estado do segundo fator, realizar o pareamento seguro via QR Code (`qrcode`) com confirmação obrigatória de 6 dígitos (*two-phase enrollment*) ou reconfigurar o dispositivo autenticador após revalidação segura.
2. **Rotação Periódica de Senha:** A troca de credencial exige verificação da senha atual via `bcryptjs`, garantindo governança contínua da conta administrativa raiz.

---

## 24. Perguntas Frequentes Técnicas (FAQ para Recrutadores & Tech Leads)

### 1. Por que este repositório contém apenas documentação e não o código-fonte?
O **Dragon Play** foi desenvolvido sob contrato de **Engenharia Full-Stack Freelance** protegido por **Acordo de Confidencialidade (NDA)**. Respeitar rigorosamente a propriedade intelectual e o sigilo do contratante é um princípio inegociável de ética profissional. Toda a arquitetura, stack real, decisões de engenharia (ADRs), modelagem STRIDE/OWASP e estudos de caso foram documentados em profundidade sem expor código proprietário, credenciais ou dados reais.

### 2. O projeto ainda está em desenvolvimento ou já foi entregue?
O projeto está **100% concluído, entregue e operando em produção**. Além da entrega inicial completa dos 8 módulos, ele segue em regime de **manutenção evolutiva contínua** (atualizações de stack como React 19, TypeScript 6, Express 5, Vite 8 e Tailwind CSS v4, melhorias de performance e hardening contínuo de segurança).

### 3. Por que implementar uma Arquitetura Dual-Database (SQLite + PostgreSQL) em vez de usar apenas PostgreSQL ou um ORM pesado?
A arquitetura Dual-Database (`better-sqlite3` + `pg`) entrega o melhor dos dois mundos: **zero fricção em ambientes locais, testes e deploys edge** com SQLite em modo WAL, e **robustez corporativa com pooling e backups PITR** em produção cloud com PostgreSQL. Evitar ORMs pesados permitiu controle cirúrgico sobre índices compostos, agregações financeiras SQL e comportamento previsível em ambos os dialetos sem overhead desnecessário.

### 4. Como o motor de monitoramento DNS (`dnsWorker` + `dnsMonitorEngine`) evita derrubar ou travar a API principal?
O motor foi projetado com quatro salvaguardas principais: (a) execução assíncrona desacoplada do fluxo HTTP; (b) **trava anti-sobreposição (*overlap guard*)** impedindo ciclos `node-cron` empilhados; (c) **timeouts rígidos no Axios** e isolamento de exceções por alvo; e (d) gravações indexadas em `dns_history` com modo WAL no SQLite e pool gerenciado no PostgreSQL.

### 5. Por que `node-cron` in-process em vez de BullMQ + Redis?
Para o volume operacional atual, um worker embarcado bem isolado elimina custos recorrentes de infraestrutura gerenciada (Redis), reduz pontos de falha e simplifica o deploy. Ao mesmo tempo, o `dnsWorker` é arquiteturalmente desacoplado das rotas HTTP, permitindo extração limpa para um processo dedicado ou fila distribuída caso a escala futura exija.

### 6. Por que usar cookies `HttpOnly` em vez de armazenar o JWT no `localStorage`?
Tokens armazenados em `localStorage` são trivialmente legíveis por qualquer script JavaScript em caso de vulnerabilidade XSS. Ao transportar o JWT assinado exclusivamente em cookies **`HttpOnly` + `Secure` + `SameSite` restritivo**, combinados a **CSP via `helmet`** e **`cors` restrito a `APP_ORIGIN`**, o risco de exfiltração de sessão é drasticamente reduzido.

### 7. Qual a importância real da variável `TRUST_PROXY_HOPS` no Express 5?
Atrás de reverse proxies ou CDNs, uma configuração ingênua (`trust proxy = true`) permite que atacantes forjem o cabeçalho `X-Forwarded-For` e burlem o `express-rate-limit` (6 tentativas/15 min). Configurar **`TRUST_PROXY_HOPS`** com o número exato de proxies confiáveis assegura que apenas o IP real do cliente seja considerado na contabilização de taxa.

### 8. Por que combinar Cloudflare Turnstile + `express-rate-limit` + `bcryptjs` + 2FA TOTP?
Cada controle neutraliza um vetor diferente dentro da estratégia de **Defesa em Profundidade**: o **Turnstile** barra bots distribuídos antes de consumir recursos; o **rate-limit** freia força bruta direcionada; o **`bcryptjs`** protege contra quebra offline de hashes; e o **2FA TOTP (`otplib`)** impede o acesso mesmo que a senha administrativa seja comprometida.

### 9. Como o projeto garante performance no `DnsHistoryModal` com meses de histórico DNS?
A combinação de **índice composto `(dns_endpoint_id, checked_at DESC)`**, consultas paginadas/limitadas por janela temporal na API e **memoização das séries entregues ao Recharts** dentro do modal animado por GPU (**Framer Motion**) garante abertura rápida e interação suave em 60fps.

### 10. Como um recrutador ou liderança técnica pode aprofundar a avaliação deste trabalho?
Estou totalmente disponível para conduzir uma **sessão técnica de System Design / Walkthrough Arquitetural**, detalhando decisões de banco de dados, segurança, performance React/Node e estratégias de testes com total transparência técnica e absoluto respeito ao NDA.


---

## 25. Organização Modular Conceitual do Ecossistema

A organização estrutural do **Dragon Play** reflete a filosofia de **Monólito Modular Full-Stack**, com fronteiras nítidas entre apresentação, API de domínio, persistência Dual-Database e workers assíncronos. *(Representação conceitual sanitizada sob NDA.)*

```text
dragon-play/
├── frontend/                     # SPA React 19 + TypeScript 6 + Vite 8 + Tailwind CSS v4
│   ├── src/
│   │   ├── app/                  # Shell principal, AuthProvider, rotas e ErrorBoundary
│   │   ├── components/           # Design System interno, Recharts wrappers e Framer Motion modals
│   │   ├── modules/
│   │   │   ├── dashboard/        # 1. Dashboard Overview & Analytics
│   │   │   ├── clients/          # 2. CRM de Assinantes & Renovações
│   │   │   ├── dns-monitor/      # 3. Monitoramento DNS & DnsHistoryModal
│   │   │   ├── servers/          # 4. Servidores & Ocupação
│   │   │   ├── apps/             # 5. Catálogo de Aplicativos
│   │   │   ├── expenses/         # 6. Finanças & Despesas
│   │   │   ├── calendar/         # 7. Calendário Operacional
│   │   │   └── settings/         # 8. Segurança, Onboarding & 2FA TOTP
│   │   └── services/             # Cliente HTTP tipado com suporte nativo a cookies HttpOnly
│   └── dist/                     # Build estático otimizado (pasta pública isolada)
│
├── backend/                      # API Node.js + Express 5 + TypeScript 6
│   └── src/
│       ├── config/               # Validação fail-fast de ambiente (TRUST_PROXY_HOPS, APP_ORIGIN)
│       ├── middlewares/          # Helmet, CORS, Rate Limit (6/15min), Turnstile, Auth JWT
│       ├── database/             # Dual-DB Adapter (better-sqlite3 WAL + pg Pool) & Repositórios
│       ├── services/             # Regras de negócio desacopladas de HTTP e dialeto SQL
│       ├── workers/              # node-cron + dnsWorker + dnsMonitorEngine (Axios)
│       └── routes/               # Endpoints REST dos 8 domínios
│
└── storage/                      # Diretório privado fora da raiz pública (SQLite local / backups)
```

---

## 26. Resumo Executivo das Decisões Arquiteturais (ADRs)

Todas as escolhas tecnológicas relevantes do **Dragon Play** foram documentadas como **Architecture Decision Records (ADRs)** formais em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md). A tabela abaixo oferece uma visão consolidada rápida para avaliação técnica:

| ADR | Decisão Arquitetural | Motivação Principal | Trade-off Consciente |
| :--- | :--- | :--- | :--- |
| **ADR-001** | **Dual-Database (`better-sqlite3` + `pg`)** | Zero fricção local/edge + escala e durabilidade PostgreSQL em produção cloud. | Disciplina de SQL portável e manutenção do adapter de dialeto. |
| **ADR-002** | **React 19 + TS 6 + Vite 8 + Tailwind v4** | SPA ultrarrápida, tipagem estrita e alta produtividade em 8 módulos visuais ricos. | Autorização real sempre reforçada no backend Express 5. |
| **ADR-003** | **Express 5 sobre Node.js** | Pipeline linear de middlewares de segurança e suporte nativo a *async/await*. | Disciplina explícita de separação Controller → Service → Repository. |
| **ADR-004** | **`node-cron` + `dnsWorker` Embarcado** | Monitoramento DNS autônomo sem custo/complexidade de Redis/BullMQ. | Escala multi-réplica futura exigirá worker dedicado ou *advisory lock*. |
| **ADR-005** | **JWT em Cookies `HttpOnly`/`Secure` + 2FA TOTP** | Mitigação robusta contra roubo de sessão via XSS e credenciais vazadas. | Exige configuração rigorosa de `cors` (`APP_ORIGIN`) e `SameSite`. |
| **ADR-006** | **Cloudflare Turnstile Obrigatório em Prod** | Bloqueio eficaz de bots distribuídos com ótima UX e postura *fail-closed*. | Dependência controlada do endpoint de verificação Cloudflare. |
| **ADR-007** | **Oxlint (Rust) para Análise Estática** | Linting em milissegundos acelerando o ciclo de evolução contínua. | Complementado por `tsc --noEmit` para checagem profunda de tipos. |
| **ADR-008** | **Administrador Único + Onboarding Controlado** | Elimina senhas padrão hardcoded e reduz drasticamente a superfície de ataque. | Suporte futuro a múltiplos operadores exigirá camada RBAC controlada pelo admin raiz. |

---

## 27. Referência de Estados de Domínio & Códigos Diagnósticos DNS

A padronização rigorosa de estados e códigos diagnósticos garante consistência entre banco de dados, API, gráficos **Recharts** e badges visuais do **Tailwind CSS v4**.

### 27.1 Estados Operacionais por Módulo

| Módulo | Estados Padronizados | Significado Operacional |
| :--- | :--- | :--- |
| **`Clients`** | `ACTIVE`, `EXPIRING_SOON`, `EXPIRED`, `SUSPENDED` | Controla visibilidade de receita ativa, alertas do `Calendar` e prioridade de renovação. |
| **`DNS Monitor`** | `PENDING`, `ONLINE`, `DEGRADED`, `OFFLINE` | Reflete o resultado mais recente do `dnsMonitorEngine` e colore a linha do tempo no `DnsHistoryModal`. |
| **`Servers`** | `OPERATIONAL`, `NEAR_CAPACITY`, `MAINTENANCE`, `INACTIVE` | Orienta alocação de novos assinantes e sinaliza necessidade de balanceamento. |
| **`Apps`** | `ACTIVE`, `LEGACY`, `DEPRECATED` | Indica ao suporte qual versão/distribuição deve ser recomendada aos clientes. |
| **`Expenses`** | `PENDING`, `PAID`, `OVERDUE` | Alimenta o fluxo de caixa real e alertas de vencimento no `Calendar`. |

### 27.2 Códigos Diagnósticos do `dnsMonitorEngine`

Quando o `dnsMonitorEngine` executa uma sondagem via **Axios**, falhas de baixo nível são traduzidas em códigos diagnósticos padronizados e seguros para exibição no **`DnsHistoryModal`**:

| Código Diagnóstico | Classificação de Estado | Causa Técnica Mapeada |
| :--- | :---: | :--- |
| `OK` | 🟢 `ONLINE` | Resposta válida recebida dentro do limiar de latência saudável. |
| `HIGH_LATENCY` | 🟡 `DEGRADED` | Resposta recebida com sucesso, porém acima do limiar de tempo configurado. |
| `ETIMEDOUT` | 🔴 `OFFLINE` | Tempo limite rígido do Axios excedido sem resposta do destino. |
| `ENOTFOUND` | 🔴 `OFFLINE` | Falha na resolução DNS do hostname monitorado (NXDOMAIN / registro ausente). |
| `ECONNREFUSED` | 🔴 `OFFLINE` | Conexão TCP recusada pelo servidor de destino na porta esperada. |
| `ECONNRESET` | 🔴 `OFFLINE` | Conexão encerrada abruptamente pelo host remoto durante a sondagem. |
| `TLS_ERROR` | 🔴 `OFFLINE` | Falha na negociação TLS/SSL ou certificado inválido/expirado no destino. |
| `HTTP_5XX` | 🔴 `OFFLINE` | Servidor de destino respondeu com erro interno (`500`–`599`). |
| `HTTP_4XX` | 🟡 `DEGRADED` / 🔴 `OFFLINE` | Erro de cliente/bloqueio inesperado conforme política configurada para o endpoint. |


---

## 28. Análise Comparativa de Arquitetura & Trade-offs de Engenharia

Engenharia sênior não consiste em escolher tecnologias por moda, mas em **avaliar trade-offs concretos** frente ao contexto real de negócio, orçamento, prazo e risco operacional. A matriz abaixo sintetiza os principais dilemas arquiteturais enfrentados no **Dragon Play** e o raciocínio por trás de cada decisão.

### 28.1 Monólito Modular vs. Microsserviços

| Critério Avaliado | Monólito Modular (Escolhido) | Microsserviços Distribuídos |
| :--- | :--- | :--- |
| **Consistência Transacional** | Transações ACID nativas entre CRM, Financeiro e Calendário. | Exige Sagas, consistência eventual e compensação complexa. |
| **Latência Interna** | Chamadas em memória (nanossegundos). | Serialização JSON + rede HTTP/gRPC entre serviços. |
| **Custo de Infraestrutura** | Baixo — 1 instância Node.js + 1 banco PostgreSQL (ou SQLite). | Alto — múltiplos serviços, API Gateway, service discovery, broker. |
| **Velocidade de Evolução Freelance** | Altíssima — refatoração atômica com TypeScript 6 ponta a ponta. | Lenta — coordenação de versões e contratos entre múltiplos repositórios. |
| **Caminho de Escala Futura** | Excelente — fronteiras limpas permitem extrair `dnsWorker` quando necessário. | Já distribuído desde o dia 1, porém com sobrecarga imediata. |

### 28.2 Dual-Database Adapter vs. ORM Pesado

| Critério Avaliado | Dual-DB Adapter + SQL Parametrizado (Escolhido) | ORM Pesado (Prisma / TypeORM) |
| :--- | :--- | :--- |
| **Controle de Performance SQL** | Total — índices compostos e `GROUP BY` analíticos otimizados manualmente. | Indireto — queries geradas podem produzir `JOIN`s ou subqueries ineficientes. |
| **Suporte Dual SQLite + PostgreSQL** | Nativo na mesma build sem regenerar clientes por provedor. | Frequentemente exige múltiplos schemas ou regeneração de client no build. |
| **Overhead de Runtime & Build** | Mínimo — drivers oficiais leves (`better-sqlite3` e `pg`). | Maior peso de binários/engine e tempo extra de geração no CI/CD. |
| **Segurança contra SQL Injection** | 100% garantida via parâmetros vinculados padronizados. | 100% garantida na API do ORM. |

### 28.3 `node-cron` Embarcado vs. Fila Externa (Redis + BullMQ)

| Critério Avaliado | `node-cron` + `dnsWorker` Embarcado (Escolhido) | Redis + BullMQ |
| :--- | :--- | :--- |
| **Dependências de Infraestrutura** | Zero serviços extras. | Exige instância Redis gerenciada com persistência e monitoramento. |
| **Confiabilidade para Volume Atual** | Plena — garantida por *overlap guard* + timeouts rígidos Axios. | Excelente, porém superdimensionada para dezenas de endpoints DNS. |
| **Custo Mensal em Produção** | Nulo (incluso no runtime da API). | Custo recorrente adicional de cache/broker gerenciado. |

### 28.4 Cookies `HttpOnly` JWT vs. `localStorage` JWT

| Critério Avaliado | JWT em Cookie `HttpOnly` + `Secure` (Escolhido) | JWT em `localStorage` + Bearer Header |
| :--- | :--- | :--- |
| **Resistência a XSS** | Altíssima — JavaScript não consegue ler o cookie de sessão. | Baixa — qualquer script injetado lê e exfiltra o token instantaneamente. |
| **Expiração & Limpeza** | Gerenciada nativamente pelo navegador + cabeçalho `Set-Cookie`. | Depende integralmente de lógica manual em código cliente. |
| **Proteção CSRF** | Mitigada por `SameSite` restritivo + `cors` estrito via `APP_ORIGIN`. | Menos suscetível a CSRF clássico, porém vulnerável a XSS. |

---

## 29. Matriz de Resiliência, Recuperação & Dimensionamento

### 29.1 Comportamento Garantido Diante de Falhas Reais

| Cenário de Falha | Impacto Potencial | Comportamento Garantido no Dragon Play |
| :--- | :--- | :--- |
| **Queda de um Endpoint DNS Monitorado** | Indisponibilidade silenciosa afetando assinantes. | `dnsMonitorEngine` detecta o erro/timeout, marca `OFFLINE`, grava evento em `dns_history` e destaca alerta imediato no Dashboard e no `DnsHistoryModal`. |
| **Múltiplos Alvos DNS Lentos Simultaneamente** | Saturação de memória/sockets no agendador. | Timeouts rígidos do Axios encerram sondagens travadas e o *overlap guard* do `dnsWorker` impede empilhamento de ciclos `node-cron`. |
| **Ataque de Força Bruta ou Botnet no Login** | Degradação de CPU (`bcryptjs`) ou tentativa de invasão. | **Cloudflare Turnstile** + **`express-rate-limit` (6/IP/15 min)** com **`TRUST_PROXY_HOPS`** descartam o ataque antes de acessar o banco ou o `bcryptjs`. |
| **Variável de Ambiente Crítica Ausente no Deploy** | Subida insegura sem `JWT_SECRET`, `APP_ORIGIN` ou Turnstile. | Validação *fail-fast* no boot interrompe a inicialização imediatamente com diagnóstico claro no log do servidor. |
| **Reinicialização Planejada (Deploy Evolutivo)** | Corte abrupto de requisições ou escrita parcial no banco. | *Graceful Shutdown* (`SIGTERM`/`SIGINT`) para o `node-cron`, drena conexões HTTP ativas e fecha limpo o pool `pg` ou SQLite WAL. |
| **Tentativa de Excluir Servidor em Uso** | Clientes órfãos sem servidor válido no CRM. | Integridade referencial SQL e validação de domínio bloqueiam a operação retornando HTTP `409 Conflict` com mensagem clara. |

### 29.2 Guia de Dimensionamento de Ambiente

| Perfil de Implantação | Banco de Dados | Recursos Recomendados | Caso de Uso Ideal |
| :--- | :--- | :--- | :--- |
| **Local / Desenvolvimento** | SQLite (`better-sqlite3` WAL) | 1 vCPU · 512 MB RAM | Desenvolvimento ágil, testes locais e demonstrações isoladas sem setup externo. |
| **Edge / VPS Compacta** | SQLite (`better-sqlite3` WAL) | 1–2 vCPU · 1 GB RAM | Operações enxutas de baixo custo com backup automatizado WAL-safe. |
| **Produção Cloud (Atual)** | **PostgreSQL (`pg` + TLS)** | 2 vCPU · 2 GB RAM + PG Gerenciado | Operação 24/7 com alta concorrência, backups PITR, Cloudflare Turnstile e evolução contínua. |

---

## 30. Padrões de Engenharia, Convenções de Código & Developer Experience (DX)

A longevidade de um sistema sob manutenção evolutiva depende da disciplina diária de escrita de código:

1. **TypeScript 6 Estrito Ponta a Ponta:** Uso rigoroso de interfaces explícitas para modelos de domínio, payloads de entrada, respostas de API e props de componentes React 19 — eliminando ambiguidade entre frontend e backend.
2. **Análise Estática Instantânea com Oxlint:** O linter em Rust valida toda a base em milissegundos, mantendo a disciplina de código limpo, prevenção de vazamentos em hooks React e detecção precoce de bugs sutis.
3. **Versionamento Semântico (SemVer):** Cada entrega evolutiva (da `v1.0.0` até a `v2.6.0` atual) segue versionamento claro diferenciando correções/hardening (*patch*), novos módulos/capacidades (*minor*) e marcos estruturais (*major*, como a introdução da arquitetura Dual-Database na `v2.0.0`).
4. **Documentação Viva & Orientada a Decisões:** Mudanças arquiteturais significativas são acompanhadas de atualização nos ADRs, diagramas Mermaid e checklists de segurança, evitando perda de contexto técnico ao longo do tempo.
5. **Higiene Rigorosa de Repositório:** Separação absoluta entre código-fonte, arquivos compilados, storage local e variáveis de ambiente — garantindo zero vazamento de segredos em histórico Git ou artefatos de build.


---

## 31. Arquitetura de Integrações Cross-Module & Fluxo de Dados

Um dos maiores diferenciais do **Dragon Play** frente a planilhas ou ferramentas isoladas é que **nenhum módulo funciona como um silo desconectado**. Uma única ação operacional em um módulo propaga efeitos consistentes e imediatos por todo o ecossistema graças à fonte única de verdade (*Single Source of Truth*) na camada Dual-Database.

### 31.1 Grafo de Fluxo de Dados entre os 8 Módulos

```mermaid
flowchart LR
    M_Auth["8. Settings & Auth\n(Admin Unico + 2FA TOTP)"]
    M_Servers["4. Servers\n(Capacidade & Custos)"]
    M_Apps["5. Apps\n(Versoes & Distribuicao)"]
    M_Clients["2. Clients / CRM\n(Assinantes & Vencimentos)"]
    M_Expenses["6. Expenses\n(Custos Fixos & Variaveis)"]
    M_Calendar["7. Calendar\n(Agenda Consolidada)"]
    M_DNS["3. DNS Monitor\n(+ DnsHistoryModal)"]
    M_Worker["dnsWorker + dnsMonitorEngine\n(node-cron + Axios)"]
    M_Dash["1. Dashboard Overview\n(KPIs, Recharts & Alertas)"]

    M_Auth -.->|"Protege 100% das rotas"| M_Dash
    M_Servers -->|"Alocacao & limite"| M_Clients
    M_Apps -->|"App homologado"| M_Clients
    M_Clients -->|"Ocupacao real"| M_Servers
    M_Clients -->|"Vencimentos"| M_Calendar
    M_Clients -->|"Receita Bruta Ativa"| M_Dash
    M_Expenses -->|"Contas a pagar"| M_Calendar
    M_Expenses -->|"Total de custos"| M_Dash
    M_Worker -->|"Latencia & quedas"| M_DNS
    M_DNS -->|"Saude & alertas DNS"| M_Dash
    M_Calendar -->|"Alertas do dia"| M_Dash
```

### 31.2 Detalhamento das 6 Integrações Cross-Module

#### 1. `Clients` ↔ `Servers` (Alocação Bidirecional & Proteção de Capacidade)
- Ao cadastrar ou editar um assinante em `Clients`, o operador escolhe um servidor disponível do inventário de `Servers`.
- O módulo `Servers` recalcula em tempo real a quantidade de assinantes ativos alocados sobre `max_capacity`, atualizando o percentual de ocupação e destacando nós próximos da saturação.
- A camada de integridade impede a exclusão de um servidor enquanto houver assinantes ativos vinculados, evitando referências quebradas.

#### 2. `Clients` ↔ `Apps` (Padronização de Suporte & Distribuição)
- Cada assinante referencia o aplicativo cliente utilizado a partir do catálogo centralizado em `Apps`.
- Quando uma versão antiga de aplicativo entra em estado `DEPRECATED`, o operador identifica rapidamente quais clientes utilizam aquele app para orientar a atualização.

#### 3. `Clients` → `Calendar` (Projeção Automática de Renovações)
- O `Calendar` consulta diretamente as datas de vencimento (`expiration_date`) da tabela de clientes sem duplicar registros.
- Ao executar uma renovação rápida em `Clients`, o evento é deslocado imediatamente para a nova data futura no `Calendar` e o cliente deixa a lista de vencimentos críticos do dia.

#### 4. `Expenses` → `Calendar` (Previsibilidade de Contas a Pagar)
- Todas as despesas com data de vencimento (`due_date`) aparecem automaticamente na grade mensal do `Calendar` com distinção visual clara frente às renovações de assinantes.
- Despesas marcadas como pagas (`PAID`) atualizam instantaneamente seu indicador visual tanto em `Expenses` quanto no `Calendar`.

#### 5. `Clients` + `Expenses` → `Dashboard Overview` (Conciliação de Margem Líquida)
- O Dashboard consolida a Receita Bruta Ativa oriunda de `Clients` contra os custos registrados em `Expenses`, exibindo em tempo real a **Margem Líquida Real** em valor absoluto e percentual nos KPIs e nos gráficos **Recharts**.

#### 6. `dnsWorker` → `DNS Monitor` → `DnsHistoryModal` → `Dashboard Overview`
- O `dnsWorker` grava cada resultado do `dnsMonitorEngine` na base Dual-Database.
- O módulo `DNS Monitor` reflete imediatamente o novo status e latência; o **`DnsHistoryModal`** plota a curva temporal completa de latência e quedas; e o **`Dashboard Overview`** eleva qualquer endpoint `DEGRADED` ou `OFFLINE` para a central de alertas executivos.

---

## 32. Engenharia de Visualização de Dados (Recharts & Framer Motion)

A visualização de dados no **Dragon Play** foi projetada para comunicar tendências financeiras e anomalias de infraestrutura em segundos, evitando poluição visual e mantendo fluidez de renderização em dispositivos desktop e móveis.

### 32.1 Catálogo de Visualizações Analíticas Implementadas

| Visualização | Módulo | Biblioteca | Objetivo Analítico |
| :--- | :--- | :--- | :--- |
| **Evolução Receita vs. Despesas** | `Dashboard Overview` | **Recharts** | Compara mês a mês a receita recorrente frente aos custos operacionais, evidenciando expansão ou compressão da margem líquida. |
| **Distribuição de Despesas por Categoria** | `Dashboard` / `Expenses` | **Recharts** | Identifica rapidamente quais categorias (infraestrutura, domínios, licenças, suporte) representam o maior peso no fluxo de caixa. |
| **Ocupação de Servidores** | `Dashboard` / `Servers` | **Recharts** + Tailwind v4 | Mostra a carga relativa entre nós de infraestrutura para orientar balanceamento proativo de novos assinantes. |
| **Curva Histórica de Latência DNS (ms)** | **`DnsHistoryModal`** | **Recharts** + **Framer Motion** | Exibe a variação de latência em milissegundos ao longo das sondagens do `dnsMonitorEngine`, destacando visualmente picos de degradação e janelas de queda (`OFFLINE`). |

### 32.2 Práticas Técnicas de Data Visualization

1. **Responsividade Real (`ResponsiveContainer`):** Todos os gráficos Recharts adaptam largura e proporção automaticamente ao viewport sem cortar rótulos de eixo ou legendas.
2. **Tooltips Customizados & Formatados:** Valores financeiros utilizam formatação monetária padronizada (`Intl.NumberFormat`), latências exibem unidade explícita (`ms`) e timestamps UTC recebidos da API são formatados no fuso horário legível do operador.
3. **Semântica Visual Consistente:** A paleta semântica é rigorosamente uniforme em toda a plataforma:
   - 🟢 **Verde:** Operacional / `ONLINE` / `ACTIVE` / Receita / Pago;
   - 🟡 **Âmbar/Amarelo:** Atenção / `DEGRADED` / `EXPIRING_SOON` / Alta Ocupação;
   - 🔴 **Vermelho:** Crítico / `OFFLINE` / `EXPIRED` / `OVERDUE` / Despesa em Atraso.
4. **Coreografia Suave com Framer Motion:** A abertura do `DnsHistoryModal`, a transição entre abas do painel e o aparecimento dos cards de KPI utilizam curvas de *spring/easing* curtas e aceleradas por GPU (`transform`/`opacity`), elevando a percepção de responsividade sem atrasar o trabalho diário do operador.


---

## 33. Detalhamento dos Subfluxos de Autenticação, Sessão & Onboarding

Pela criticidade de proteger toda a operação financeira, comercial e de infraestrutura do **Dragon Play**, o subsistema de identidade foi dividido em **quatro subfluxos determinísticos**, cada um com invariantes de segurança próprias.

### 33.1 Subfluxo A — Bootstrap & Onboarding de Administrador Único

1. **Detecção Automática no Primeiro Acesso:** Ao carregar a SPA React 19, o cliente consulta o endpoint de status de bootstrap. O backend verifica na tabela `ADMIN_USER` se existe algum administrador provisionado.
2. **Provisionamento Único:** Quando a tabela está vazia, o sistema apresenta exclusivamente a tela de **Onboarding Inicial**, permitindo definir o identificador e a senha forte da conta raiz.
3. **Derivação & Travamento Permanente:** O backend gera o hash irreversível via **`bcryptjs`**, persiste o administrador único e **trava definitivamente** o fluxo de onboarding. Qualquer requisição futura à rota de setup inicial é rejeitada imediatamente com erro de autorização (`403`/`409`).
4. **Eliminação de Credenciais Padrão:** Como consequência, o sistema jamais possui senhas padrão de fábrica embarcadas no código ou em scripts de banco.

### 33.2 Subfluxo B — Login Blindado (Rate Limit + Cloudflare Turnstile + `bcryptjs`)

1. **Desafio Anti-Bot no Frontend:** Antes de enviar o formulário de login, o widget do **Cloudflare Turnstile** valida sinais do navegador e produz um token efêmero de uso único.
2. **Barreira de Taxa (`express-rate-limit`):** Ao receber `POST /api/auth/login`, o Express 5 extrai o IP real respeitando **`TRUST_PROXY_HOPS`** e verifica o teto de **6 tentativas por IP a cada 15 minutos**.
3. **Verificação *Server-Side* do Turnstile:** Em produção (`NODE_ENV=production`), o backend valida obrigatoriamente o token na API oficial da Cloudflare usando `TURNSTILE_SECRET_KEY`. Falhas ou ausências resultam em bloqueio imediato (*fail-closed*).
4. **Validação Criptográfica de Credenciais:** Somente após superar Rate Limit e Turnstile o servidor consulta o banco Dual-Database e compara a senha via **`bcryptjs`** em tempo constante.

### 33.3 Subfluxo C — Ativação e Verificação de 2FA TOTP (`otplib` + `qrcode`)

1. **Ativação em Duas Etapas (*Two-Phase Enrollment*) em `Settings`:**
   - **Fase 1 (Geração):** O administrador autenticado solicita ativação do 2FA; o backend gera um segredo TOTP compatível com a **RFC 6238** (`otplib`) e produz o QR Code (`qrcode`) como Data URI em memória (sem gravar arquivos em disco).
   - **Fase 2 (Confirmação):** O administrador escaneia o QR Code no aplicativo autenticador e submete o código atual de 6 dígitos. Apenas após a validação criptográfica bem-sucedida o backend ativa `totp_enabled = true`.
2. **Desafio no Login:** Com o 2FA ativo, a validação da senha conduz à tela de desafio TOTP com transição suave via **Framer Motion**; somente após a validação do código de 6 dígitos o cookie de sessão definitivo é emitido.

### 33.4 Subfluxo D — Sessão via Cookie `HttpOnly`/`Secure` & Encerramento Limpo

- **Emissão Segura:** O JWT assinado com `JWT_SECRET` é entregue exclusivamente via cabeçalho `Set-Cookie` com flags `HttpOnly`, `Secure` (produção) e `SameSite` restritivo.
- **Proteção Global de Rotas:** Todas as rotas dos 8 módulos passam pelo middleware `AuthGuard`, que valida assinatura, algoritmo permitido e expiração do JWT em cada chamada.
- **Logout Determinístico:** Ao clicar em sair, o backend instrui o navegador a expirar e remover o cookie `HttpOnly` e a SPA limpa imediatamente todo o estado em memória.

---

## 34. Qualidade de Dados, Padronização Temporal & Manutenção de Banco

Manter um sistema operacional confiável ao longo de anos de uso em produção exige disciplina rigorosa sobre **datas, valores monetários, migrações e crescimento histórico**.

### 34.1 Padronização Temporal UTC vs. Fuso Local

Erros de fuso horário são uma fonte clássica de bugs em sistemas de assinaturas e calendários (ex.: um cliente aparecer vencendo "ontem" ou "amanhã" dependendo do servidor cloud). O **Dragon Play** resolve isso na raiz:

1. **Armazenamento & Transporte 100% UTC:** Todos os timestamps de `dns_history`, auditoria e atualizações são persistidos e trafegados na API em formato **ISO-8601 UTC**.
2. **Datas Civis de Vencimento:** Datas puras de vencimento (`expiration_date` em `Clients` e `due_date` em `Expenses`) são tratadas sem deslocamento indevido de fuso, garantindo que o dia exibido no **`Calendar`** seja idêntico em qualquer navegador.
3. **Formatação Exclusiva no Frontend:** A conversão de timestamps para exibição humana no **`DnsHistoryModal`** e nos tooltips do **Recharts** ocorre estritamente na camada React 19.

### 34.2 Manutenção Preventiva do Dual-Database

| Rotina de Manutenção | PostgreSQL (`pg` Cloud) | SQLite (`better-sqlite3` Edge) | Frequência Sugerida |
| :--- | :--- | :--- | :--- |
| **Backups & Snapshots** | Snapshots automatizados / PITR gerenciado em nuvem. | Backup consistente compatível com modo WAL fora do volume primário. | Diária |
| **Verificação de Integridade** | Monitoramento de métricas de disco, conexões e saúde do cluster. | Execução periódica de `PRAGMA integrity_check`. | Semanal / Mensal |
| **Retenção de `dns_history`** | Limpeza controlada de séries muito antigas preservando métricas recentes. | Limpeza controlada seguida de checkpoint WAL / `VACUUM` planejado. | Trimestral / Conforme volume |
| **Validação de Índices** | Inspeção periódica de planos de execução em `dns_history` e `clients`. | Confirmação de uso de índices compostos em queries de listagem. | A cada release estrutural |


---

## 35. Guia de Avaliação Técnica para Recrutadores & *Engineering Managers*

Como o **Dragon Play** está protegido por **NDA Freelance**, esta documentação foi estruturada para permitir uma **avaliação técnica profunda e objetiva** em poucos minutos, direcionada ao perfil de engenharia desejado.

### 35.1 Roteiro de Leitura por Perfil Avaliado

#### Para Avaliação de **Engenheiro Full-Stack Sênior (TypeScript / React / Node)**
1. Comece pela [Visão Geral da Arquitetura](#3-vis%C3%A3o-geral-da-arquitetura-do-ecossistema) e pela [Matriz de Stack Tecnológica](#4-stack-tecnol%C3%B3gica--matriz-de-decis%C3%B5es-de-engenharia) neste `README.md`.
2. Explore os [8 Módulos Funcionais](#6-deep-dive-nos-8-m%C3%B3dulos-funcionais) e as [Integrações Cross-Module](#31-arquitetura-de-integra%C3%A7%C3%B5es-cross-module--fluxo-de-dados).
3. Revise os [6 Estudos de Caso de Engenharia](#14-estudos-de-caso-desafios-reais-de-engenharia--solu%C3%A7%C3%B5es) para observar resolução prática de problemas reais em produção.

#### Para Avaliação de **Backend, Arquitetura de Software & Banco de Dados**
1. Leia a [Arquitetura Dual-Database](#5-arquitetura-dual-database-sqlite-edge-vs-postgresql-cloud) e o [Motor de Monitoramento DNS](#7-motor-de-monitoramento-inteligente-de-dns).
2. Aprofunde-se em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md), com foco no **Modelo C4**, nos **8 ADRs**, na **Análise FMEA do `dnsWorker`** e na **Matriz de Compatibilidade SQL Portável**.

#### Para Avaliação de **Segurança da Informação (AppSec) & Hardening**
1. Revise o resumo de [Segurança, Autenticação & Hardening](#9-arquitetura-de-seguran%C3%A7a-autentica%C3%A7%C3%A3o--hardening).
2. Consulte [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) para inspecionar a **Modelagem STRIDE**, a **Matriz OWASP Top 10 & ASVS**, os **8 Cenários Simulados de Ataque** e o **Playbook de Resposta a Incidentes**.

#### Para Avaliação de **Frontend Sênior & Engenharia de UI/UX**
1. Analise a [Engenharia de Performance, UI/UX & Acessibilidade](#11-engenharia-de-performance-uiux--acessibilidade).
2. Consulte a [Arquitetura de Interface por Módulo](#19-arquitetura-de-interface--experi%C3%AAncia-visual-por-m%C3%B3dulo) e a [Engenharia de Visualização de Dados (Recharts & Framer Motion)](#32-engenharia-de-visualiza%C3%A7%C3%A3o-de-dados-recharts--framer-motion).

### 35.2 Tópicos Recomendados para Entrevista de *System Design*

Durante uma entrevista técnica ou reunião comercial, podemos explorar ao vivo qualquer um dos tópicos abaixo baseados na experiência prática deste projeto:

- **Design de Camada Dual-Database:** Como abstrair `better-sqlite3` (síncrono, WAL, `?`) e `pg` PostgreSQL (assíncrono, pool, `$1`) mantendo 100% de SQL parametrizado e zero duplicação de lógica de negócio.
- **Confiabilidade de Workers Embarcados em Node.js:** Como projetar `dnsWorker` + `dnsMonitorEngine` com `node-cron` e Axios evitando *event-loop starvation*, *overlap* de ciclos e vazamento de sockets.
- **Defesa em Profundidade em Painéis Administrativos:** Como encadear `TRUST_PROXY_HOPS`, `express-rate-limit` (6/15min), Cloudflare Turnstile (*fail-closed*), `bcryptjs`, 2FA TOTP (`otplib`/`qrcode`), cookies `HttpOnly`/`Secure`, `helmet` (CSP/HSTS) e `cors` (`APP_ORIGIN`).
- **Otimização de Dashboards Analíticos em React 19:** Como combinar Vite 8, Tailwind CSS v4, Recharts e Framer Motion com séries temporais de histórico DNS (`DnsHistoryModal`) mantendo 60fps e bundle enxuto.
- **Evolução Contínua sem Downtime:** Como conduzir migrações *expand-and-contract* e modernizações completas de stack (v1.0.0 → v2.6.0) com um sistema crítico ativo em produção.

---

## 36. Glossário Técnico & de Domínio do Ecossistema

Abaixo está o glossário consolidado dos termos arquiteturais, operacionais e de segurança utilizados em toda a documentação do **Dragon Play**:

### Arquitetura & Persistência
- **ADR (Architecture Decision Record):** Registro formal documentando o contexto, a decisão, as alternativas avaliadas e os trade-offs de uma escolha arquitetural relevante.
- **Dual-Database Architecture:** Padrão de abstração de persistência do Dragon Play que suporta **SQLite (`better-sqlite3`)** em ambientes locais/edge e **PostgreSQL (`pg`)** em produção cloud sob a mesma base de código.
- **Expand-and-Contract:** Estratégia de migração de banco de dados em etapas que garante compatibilidade retroativa durante deploys sem interrupção (*zero-downtime*).
- **Índice Composto:** Índice SQL sobre múltiplas colunas — como `(dns_endpoint_id, checked_at DESC)` em `dns_history` — otimizando consultas ordenadas por data para um registro específico.
- **Monólito Modular:** Estilo arquitetural que mantém fronteiras lógicas rígidas entre domínios dentro de um único artefato implantável, unindo consistência ACID e baixo custo operacional.
- **WAL (Write-Ahead Logging):** Modo de journaling do SQLite que habilita leituras concorrentes simultâneas a escritas do `dnsWorker`.

### Monitoramento DNS & Operação
- **`dnsMonitorEngine`:** Componente responsável pela execução técnica da sondagem via Axios, medição de latência de alta precisão e classificação de estado (`ONLINE`, `DEGRADED`, `OFFLINE`).
- **`dnsWorker`:** Orquestrador agendado via `node-cron` que gerencia a fila de endpoints DNS ativos, aplica o *overlap guard* e persiste o histórico.
- **`DnsHistoryModal`:** Modal interativo animado com **Framer Motion** que apresenta gráficos **Recharts** de latência e a trilha completa de incidentes de um endpoint DNS.
- **FMEA (Failure Mode and Effects Analysis):** Metodologia sistemática para mapear modos de falha potenciais (como timeouts ou overlap de cron) e suas mitigações preventivas.
- **Overlap Guard:** Trava de controle em memória que impede o disparo de um novo ciclo `node-cron` enquanto o ciclo anterior ainda não foi concluído.

### Segurança & NDA
- **2FA TOTP (`otplib` + `qrcode`):** Segundo fator baseado em senhas temporárias de 6 dígitos (RFC 6238) provisionado via QR Code em memória no módulo `Settings`.
- **Cloudflare Turnstile:** Proteção anti-bot inteligente obrigatória em produção no Dragon Play, validada *server-side* com postura *fail-closed*.
- **Defense in Depth:** Estratégia de múltiplas barreiras independentes de segurança para que a falha hipotética de uma camada não comprometa o sistema.
- **HttpOnly / Secure Cookie:** Flags que tornam o cookie JWT inacessível ao JavaScript (`document.cookie`) e restringem seu tráfego exclusivamente a HTTPS.
- **NDA (Non-Disclosure Agreement):** Contrato de sigilo que protege integralmente o código-fonte proprietário, credenciais, infraestrutura e dados reais do contratante.
- **`TRUST_PROXY_HOPS`:** Configuração numérica explícita no Express 5 que define exatamente quantos reverse proxies confiáveis precedem a aplicação, bloqueando spoofing de `X-Forwarded-For`.


---

## 37. Requisitos Não-Funcionais (NFRs) & Metas de Engenharia

Além das funcionalidades visíveis nos 8 módulos, a maturidade do **Dragon Play** em produção é sustentada por um conjunto explícito de **Requisitos Não-Funcionais (NFRs)** verificados continuamente ao longo do ciclo evolutivo.

### 37.1 Performance & Eficiência de Runtime

1. **Latência de API REST:**
   - Operações de leitura paginada e agregações do `Dashboard Overview` são otimizadas com índices SQL dedicados (`dns_history`, `clients`, `expenses`) para responder com baixíssima latência em produção.
   - Consultas analíticas agregam diretamente no motor de banco (`COALESCE(SUM(...), 0)`, `COUNT`, `GROUP BY`) em vez de transferir grandes volumes de linhas para a memória do Node.js.

2. **Eficiência de Frontend (SPA React 19 + Vite 8):**
   - Empacotamento com *tree-shaking* agressivo e *code splitting* por chunks de vendor e domínio.
   - Folha de estilos compilada pelo **Tailwind CSS v4** contendo apenas utilitários efetivamente utilizados.
   - Animações **Framer Motion** restritas a propriedades aceleradas por GPU (`transform`, `opacity`), mantendo 60fps mesmo ao abrir o **`DnsHistoryModal`** com gráficos **Recharts**.

3. **Consumo Previsível do `dnsWorker`:**
   - Concorrência controlada por lote e timeouts rígidos no **Axios** garantem pegada de memória e uso de sockets estáveis em operação ininterrupta 24/7.

### 37.2 Confiabilidade, Integridade & Disponibilidade

1. **Atomicidade Transacional:**
   - Operações sensíveis utilizam transações ACID unificadas pela camada **Dual-Database**, assegurando consistência idêntica em **PostgreSQL (`pg`)** e **SQLite (`better-sqlite3`)**.

2. **Integridade Referencial Estrita:**
   - Chaves estrangeiras ativas em ambos os bancos (`PRAGMA foreign_keys = ON` no SQLite e constraints nativas no PostgreSQL) impedem referências órfãs entre `Clients`, `Servers`, `Apps` e `DNS_HISTORY`.

3. **Isolamento de Falhas Externas:**
   - Quedas ou lentidão extrema em endpoints DNS monitorados nunca derrubam o processo Express 5 nem bloqueiam a interface administrativa.

4. **Encerramento Seguro (*Graceful Shutdown*):**
   - Sinais `SIGTERM`/`SIGINT` interrompem novos ciclos do `node-cron`, drenam requisições HTTP em andamento e encerram limpo o pool `pg` ou conexão SQLite WAL.

### 37.3 Segurança, Privacidade & Conformidade NDA

1. **Proteção Multifator & Anti-Bot:**
   - **Cloudflare Turnstile** obrigatório em produção (*fail-closed*), **`express-rate-limit`** (6 tentativas/IP/15 min) com **`TRUST_PROXY_HOPS`** calibrado, **`bcryptjs`** e **2FA TOTP (`otplib` + `qrcode`)**.

2. **Blindagem de Sessão & Cabeçalhos:**
   - Tokens JWT exclusivamente em cookies **`HttpOnly` / `Secure` / `SameSite`**; cabeçalhos **`helmet` (CSP/HSTS)**; **`cors`** restrito a **`APP_ORIGIN`**; segredos fora do diretório público.

3. **Privacidade & Sigilo Contratual:**
   - Minimização de dados no CRM alinhada à LGPD e **conformidade 100% *Zero-Leak*** nesta documentação de portfólio sob Freelance NDA.

### 37.4 Portabilidade & Manutenibilidade

1. **Alternância Transparente de Banco:**
   - A presença ou ausência de `DATABASE_URL` seleciona automaticamente entre **PostgreSQL Cloud** e **SQLite Edge** sem recompilar ou alterar código de negócio.

2. **Tipagem & Linting de Alta Velocidade:**
   - **TypeScript 6** estrito ponta a ponta aliado ao **Oxlint** (Rust) garantindo ciclos curtos de refatoração segura durante a manutenção evolutiva.

---

## 38. Guia de Boas Práticas de Monitoramento DNS & Infraestrutura

A eficácia do módulo **`DNS Monitor`**, do **`DnsHistoryModal`** e do inventário **`Servers`** depende também da calibragem operacional correta. Abaixo estão as boas práticas consolidadas na operação do **Dragon Play**:

### 38.1 Calibração do Motor `dnsWorker` & `dnsMonitorEngine`

- **Intervalo de Sondagem Equilibrado (`node-cron`):**
  - Intervalos muito curtos (ex.: poucos segundos) aumentam o ruído de falsos positivos e aceleram o crescimento de `dns_history` sem ganho real de diagnóstico.
  - Intervalos calibrados (ex.: 1 a 5 minutos conforme criticidade do endpoint) oferecem excelente equilíbrio entre baixo **MTTD (*Mean Time to Detect*)** e eficiência de banco de dados.

- **Limiar de Degradação vs. Queda:**
  - Separar explicitamente `DEGRADED` (`HIGH_LATENCY`) de `OFFLINE` (`ETIMEDOUT`, `ENOTFOUND`, `HTTP_5XX`) permite identificar degradações progressivas de rota antes de uma interrupção total.

- **Pausa Controlada Durante Manutenções:**
  - Antes de realizar manutenções programadas em um servidor ou migração de zona DNS, utilizar a flag `is_active = false` no endpoint correspondente evita poluir o histórico de SLA no **`DnsHistoryModal`** com falsos incidentes.

### 38.2 Interpretação Prática do `DnsHistoryModal`

1. **Picos Isolados de Latência:** Um único ponto amarelo (`DEGRADED`) seguido de retorno imediato a `ONLINE` normalmente indica jitter transitório de rede e não exige intervenção emergencial.
2. **Tendência Crescente Contínua:** Uma curva de latência subindo gradualmente no gráfico **Recharts** ao longo de horas costuma sinalizar saturação de servidor ou degradação de rota internacional — momento ideal para revisar a ocupação em **`Servers`**.
3. **Sequência Consecutiva de `OFFLINE`:** Dois ou mais registros consecutivos `OFFLINE` acompanhados de `ENOTFOUND` ou `ETIMEDOUT` indicam incidente real exigindo ação imediata e verificação do código diagnóstico registrado.

### 38.3 Governança de Capacidade em `Servers` & `Apps`

- **Margem de Segurança Operacional:** Manter a ocupação média dos servidores abaixo de **80% da capacidade máxima (`max_capacity`)** preserva margem de manobra para absorver picos de tráfego ou migrações emergenciais caso outro nó entre em manutenção.
- **Ciclo de Vida de Aplicativos (`Apps`):** Marcar versões antigas como `LEGACY` ou `DEPRECATED` assim que novas versões forem homologadas reduz drasticamente o tempo de diagnóstico do suporte ao consultar o perfil do cliente no CRM.


---

## 39. Checklist Completo de Entrega & Prontidão de Produção

O checklist abaixo sintetiza o escopo **100% concluído, homologado e em operação produtiva** do ecossistema **Dragon Play**, servindo como inventário auditável das entregas técnicas realizadas sob contrato freelance.

### 39.1 Core Funcional — 8 Módulos Integrados
- [x] **1. Dashboard Overview & Analytics:** KPIs financeiros em tempo real (receita bruta, despesas, margem líquida), contagem de assinantes por status, ocupação de servidores, alertas proativos de DNS e gráficos interativos **Recharts**.
- [x] **2. Gestão de Clientes / CRM (`Clients`):** CRUD completo, vínculo relacional com servidores e aplicativos, fluxo de renovação rápida, busca textual e filtros avançados por status/servidor/vencimento.
- [x] **3. Monitoramento Inteligente de DNS (`DNS Monitor` + `DnsHistoryModal`):** Inventário de endpoints DNS, sondagem contínua em background via `node-cron`, sondagem sob demanda e modal histórico animado com **Framer Motion** e gráficos **Recharts**.
- [x] **4. Gestão de Servidores (`Servers`):** Inventário operacional, controle de `max_capacity`, cálculo em tempo real de ocupação, alertas de saturação e proteção contra exclusão de nós em uso.
- [x] **5. Catálogo de Aplicativos (`Apps`):** Versionamento, códigos de distribuição, status de ciclo de vida e integração com o suporte/CRM.
- [x] **6. Gestão Financeira & Despesas (`Expenses`):** Controle de custos fixos e variáveis, categorização estruturada, recorrência, status de pagamento e conciliação direta com a margem líquida.
- [x] **7. Calendário Operacional (`Calendar`):** Projeção unificada em tempo real de vencimentos de clientes (`Clients`) e vencimentos de despesas (`Expenses`) com código visual de prioridade.
- [x] **8. Configurações, Segurança & 2FA (`Settings`):** Onboarding controlado de administrador único, ativação guiada de **2FA TOTP (`otplib` + `qrcode`)** em duas etapas, troca segura de senha e gestão de sessão.

### 39.2 Arquitetura Dual-Database & Persistência
- [x] Camada de abstração **Dual-Database** unificando **`better-sqlite3`** (local/edge) e **`pg` PostgreSQL** (produção cloud).
- [x] Modo **WAL** + `PRAGMA foreign_keys = ON` + `busy_timeout` configurados no SQLite.
- [x] *Connection pooling* + TLS + sanitização de erros SQL configurados no PostgreSQL.
- [x] Consultas **100% parametrizadas** em todos os repositórios (zero concatenação de strings).
- [x] Índices compostos otimizados para `dns_history`, `clients` e `expenses`.
- [x] Migrações idempotentes e padronização temporal **ISO-8601 UTC**.

### 39.3 Motor Assíncrono de Monitoramento DNS
- [x] Agendador **`node-cron`** coordenando **`dnsWorker`** e **`dnsMonitorEngine`**.
- [x] Sondagens HTTP/DNS via **Axios** com timeouts rígidos e isolamento de exceções por alvo.
- [x] Trava anti-sobreposição (*overlap guard*) garantindo estabilidade de memória e sockets.
- [x] Classificação granular (`ONLINE`, `DEGRADED`, `OFFLINE`) com códigos diagnósticos padronizados.
- [x] Integração completa com o **`DnsHistoryModal`** e com os alertas do Dashboard.

### 39.4 Segurança & Hardening Enterprise
- [x] **Cloudflare Turnstile** obrigatório em produção (*server-side fail-closed*).
- [x] Autenticação **JWT assinada** entregue exclusivamente via cookies **`HttpOnly` / `Secure` / `SameSite`**.
- [x] Hashing de senhas com **`bcryptjs`** (salt único e comparação em tempo constante).
- [x] **2FA TOTP (`otplib` + `qrcode`)** com *Two-Phase Enrollment* à prova de *lockout*.
- [x] **`express-rate-limit`** configurado para **6 tentativas por IP a cada 15 minutos**.
- [x] Parametrização rigorosa de **`TRUST_PROXY_HOPS`** no Express 5 contra spoofing de `X-Forwarded-For`.
- [x] **`helmet`** (CSP, HSTS, anti-clickjacking, `nosniff`) e **`cors`** restrito por **`APP_ORIGIN`**.
- [x] Isolamento físico de segredos e storage fora do diretório público estático.
- [x] Bloqueio permanente pós-onboarding do administrador único.

### 39.5 Frontend Moderno & Qualidade de Código
- [x] Stack atualizada: **React 19**, **TypeScript 6**, **Vite 8**, **Tailwind CSS v4**, **Framer Motion**, **Recharts**, **Lucide React** e **Oxlint**.
- [x] Responsividade plena (desktop operacional, tablet e mobile) e estados completos de UI (`loading`, `error`, `empty`, `data`).
- [x] Build otimizado com *tree-shaking*, *code splitting* e cache imutável de assets versionados.
- [x] Conformidade integral com o **Freelance NDA** (*Zero-Leak Documentation*).

---

## 40. Regime de Manutenção Evolutiva Contínua

Diferente de entregas pontuais que congelam no tempo, o **Dragon Play** opera em **ciclo contínuo de evolução em produção**. Esse modelo garante que a plataforma acompanhe o crescimento real do negócio e o estado da arte da engenharia web.

### 40.1 Os 4 Pilares do Ciclo Evolutivo

```mermaid
flowchart LR
    E1["1. Evolucao Funcional\n(Novos filtros, metricas BI,\nmelhorias de UX operacional)"]
    E2["2. Otimizacao de Performance\n(Tuning SQL, indices,\nReact 19 + Vite 8)"]
    E3["3. Hardening Continuo\n(Auditoria npm, CSP/HSTS,\nrevisao de auth e proxy)"]
    E4["4. Modernizacao de Stack\n(Atualizacoes controladas\nExpress 5, TS 6, Tailwind v4)"]

    E1 --> E2 --> E3 --> E4 --> E1
```

1. **Melhorias Orientadas ao Uso Real:** Refinamentos contínuos de usabilidade nos fluxos mais frequentes do operador (como renovações em `Clients`, triagem no `Calendar` e inspeção no `DnsHistoryModal`), reduzindo atrito cognitivo a cada iteração.
2. **Performance Sustentada com o Crescimento dos Dados:** Monitoramento contínuo do volume acumulado em `dns_history` e `clients`, aplicando refinamentos de paginação, retenção e índices antes que qualquer lentidão seja percebida.
3. **Postura de Segurança Viva:** Revisão periódica de dependências, validação de cabeçalhos de segurança em produção, atualização de regras do Oxlint e verificação constante dos controles de borda (Turnstile, Rate Limit e `TRUST_PROXY_HOPS`).
4. **Atualização Tecnológica Sem Dívida Técnica:** Manutenção ativa das versões principais da stack (**React 19**, **TypeScript 6**, **Express 5**, **Vite 8**, **Tailwind CSS v4**), evitando o custo exponencial de migrações acumuladas após anos sem atualização.


---

## 41. Catálogo de Cenários de Borda (*Edge Cases*) Resolvidos em Produção

A diferença entre um protótipo funcional e um **software enterprise operando 24/7 em produção** aparece nos *edge cases*. Abaixo estão oito cenários reais de borda tratados explicitamente na engenharia do **Dragon Play**:

### Edge Case 1 — Renovação de Assinante Já Expirado vs. Assinante Ainda Ativo (`Clients`)
- **Situação:** Um cliente pode renovar antecipadamente (enquanto ainda possui dias restantes) ou renovar dias após a expiração da assinatura.
- **Tratamento Implementado:**
  - Se o cliente ainda está vigente (`expiration_date >= hoje`), a renovação soma o novo período **a partir da data de vencimento vigente**, preservando integralmente os dias já pagos.
  - Se o cliente já está expirado (`expiration_date < hoje`), o cálculo parte da **data atual**, garantindo que o assinante receba o ciclo completo contratado e que o `Calendar` reflita o vencimento real.

### Edge Case 2 — Navegação de Virada de Mês/Ano e Anos Bissextos (`Calendar`)
- **Situação:** Assinaturas iniciadas em dias como `31` de janeiro ou `29` de fevereiro geram distorções em cálculos ingênuos de soma de meses ou fusos horários locais.
- **Tratamento Implementado:**
  - Manipulação determinística de datas civis em **UTC** no backend, evitando saltos de mês indevidos e mantendo consistência absoluta entre a lista de `Clients`, os alertas do `Dashboard` e a grade mensal do `Calendar`.

### Edge Case 3 — Reutilização de Token Efêmero do Cloudflare Turnstile
- **Situação:** Tokens do Cloudflare Turnstile são estritamente de **uso único**; se o administrador errar a senha na 1ª tentativa e tentar reenviar o formulário sem renovar o widget, a verificação *server-side* rejeitará o token reutilizado.
- **Tratamento Implementado:**
  - Após qualquer resposta de erro no login, o componente React 19 reinicia automaticamente o widget Turnstile para emitir um token novo e limpo, mantendo a UX fluida sem enfraquecer a política *fail-closed* do servidor.

### Edge Case 4 — Expiração de Sessão JWT Durante Uso Ativo do Painel
- **Situação:** O administrador deixa a aba aberta por horas além da expiração do cookie `HttpOnly` e clica em uma ação no CRM ou em `Expenses`.
- **Tratamento Implementado:**
  - O cliente HTTP centralizado intercepta respostas `401 Unauthorized`, limpa o estado de sessão local no `AuthProvider`, exibe feedback claro ao operador e redireciona de forma segura para a tela de autenticação sem deixar a interface em estado corrompido.

### Edge Case 5 — Tentativa Concorrente no Fluxo de Onboarding Inicial
- **Situação:** Em um cenário teórico de condição de corrida (*race condition*) durante o primeiro boot, duas requisições simultâneas poderiam tentar criar o administrador único.
- **Tratamento Implementado:**
  - A verificação de existência e a inserção do administrador único são protegidas por transação e restrição de unicidade na camada Dual-Database, assegurando que apenas uma única conta raiz possa ser provisionada.

### Edge Case 6 — Desativação Temporária de Endpoint DNS Sem Perda de Histórico
- **Situação:** Um servidor ou domínio entra em manutenção planejada e precisa parar de ser sondado temporariamente sem apagar meses de métricas no `DnsHistoryModal`.
- **Tratamento Implementado:**
  - A flag `is_active = false` exclui o endpoint do lote do `dnsWorker` (`node-cron`), preservando 100% da série temporal em `dns_history` para consulta histórica e retomando normalmente assim que reativado.

### Edge Case 7 — Perda Momentânea de Conectividade Externa no Host do `dnsWorker`
- **Situação:** Uma oscilação momentânea de rede no servidor onde a API está hospedada faz múltiplas sondagens Axios atingirem timeout no mesmo ciclo.
- **Tratamento Implementado:**
  - Cada sondagem falha dentro do timeout rígido sem travar o processo; o *overlap guard* impede o empilhamento do próximo tick `node-cron` até a conclusão limpa do lote atual, liberando a trava obrigatoriamente em bloco `finally`.

### Edge Case 8 — Exclusão de Servidor com Assinantes Vinculados (`Servers` ↔ `Clients`)
- **Situação:** O operador tenta excluir um servidor desativado enquanto ainda existem clientes apontando para aquele `server_id`.
- **Tratamento Implementado:**
  - Tanto a regra de serviço quanto a integridade referencial SQL bloqueiam a exclusão, retornando HTTP `409 Conflict` e orientando o operador a migrar os clientes ativos primeiro — evitando registros órfãos no CRM.

---

## 42. Guia de Limiares Operacionais, Alertas & Ações Recomendadas

Para padronizar a operação diária do **Dragon Play** e reduzir decisões subjetivas durante incidentes ou picos de demanda, a plataforma adota limiares claros de atenção e criticidade em todos os módulos monitorados.

### 42.1 Matriz de Alertas de Infraestrutura & DNS

| Indicador Monitorado | Faixa Saudável (Verde) | Faixa de Atenção (Âmbar) | Faixa Crítica (Vermelho) | Ação Recomendada no Painel |
| :--- | :--- | :--- | :--- | :--- |
| **Disponibilidade DNS (`DNS Monitor`)** | `ONLINE` estável | `DEGRADED` intermitente | `OFFLINE` (2+ checagens) | Abrir `DnsHistoryModal`, verificar código diagnóstico (`ETIMEDOUT`/`ENOTFOUND`/`HTTP_5XX`) e atuar no provedor/zona DNS. |
| **Latência DNS (`dnsMonitorEngine`)** | Abaixo do limiar nominal | Acima do limiar (`HIGH_LATENCY`) | Timeout rígido excedido | Analisar curva **Recharts** no `DnsHistoryModal` para distinguir pico isolado de degradação contínua. |
| **Ocupação de Servidor (`Servers`)** | `< 75%` da `max_capacity` | `75% – 89%` da `max_capacity` | `>= 90%` da `max_capacity` | Direcionar novos cadastros de `Clients` para outro nó e planejar migração balanceada ou expansão de capacidade. |
| **Versão de Aplicativo (`Apps`)** | `ACTIVE` (homologada) | `LEGACY` (suportada) | `DEPRECATED` | Orientar clientes identificados no CRM a atualizar para a distribuição homologada vigente. |

### 42.2 Matriz de Alertas Comerciais & Financeiros

| Indicador Monitorado | Faixa Saudável (Verde) | Faixa de Atenção (Âmbar) | Faixa Crítica (Vermelho) | Ação Recomendada no Painel |
| :--- | :--- | :--- | :--- | :--- |
| **Vigência de Assinante (`Clients`)** | `ACTIVE` (> janela de alerta) | `EXPIRING_SOON` | `EXPIRED` | Acompanhar fila diária no `Calendar` e acionar fluxo de renovação rápida no CRM. |
| **Contas & Custos (`Expenses`)** | `PAID` | `PENDING` (vence em breve) | `OVERDUE` | Priorizar quitação de custos críticos de infraestrutura (`Servers`/domínios) evitando interrupção de serviço. |
| **Margem Líquida (`Dashboard`)** | Dentro ou acima da meta | Queda mensal consecutiva | Compressão abrupta | Revisar distribuição de despesas por categoria nos gráficos **Recharts** e avaliar custo por assinante. |

### 42.3 Indicadores de Saúde de Segurança (`Settings` & Logs)

- **Status 2FA TOTP:** Recomendado permanecer sempre **Ativo** (`totp_enabled = true`) na conta do administrador único em produção.
- **Eventos `AUTH_RATE_LIMITED` (`429`) e `AUTH_TURNSTILE_REJECTED` (`403`):** Picos súbitos indicam varreduras automatizadas de bots sendo bloqueadas com sucesso pela camada de borda.
- **Eventos `AUTH_ONBOARDING_BLOCKED`:** Confirmam que tentativas externas de reexecução do setup inicial foram neutralizadas pela trava permanente de administrador único.

---

## 43. Prontidão para Escala & Evolução Arquitetural (v2.6.0 → v3.0+)

Embora o **Dragon Play** atenda com ampla folga a operação atual sob a arquitetura de **Monólito Modular + PostgreSQL Cloud + `dnsWorker` Embarcado**, cada fronteira do sistema foi desenhada para permitir crescimento progressivo sem reescritas traumáticas (*big-bang rewrites*).

### 43.1 Três Ondas de Evolução Arquitetural

```mermaid
flowchart LR
    W0["Base Consolidada (v2.6.0)\nReact 19 + TS 6 + Express 5\nDual-DB (PG / SQLite WAL)\nTurnstile + 2FA + dnsWorker"]
    W1["Onda 1: Observabilidade Proativa\nWebhooks de Alerta DNS\nRelatorios Exportaveis SLA/Financeiro\nRetencao Automatizada dns_history"]
    W2["Onda 2: Inteligencia Operacional\nForecasting de Receita (30/60/90d)\nAudit Log UI em Settings\nSondagem Multi-Criterio (DNS+TLS)"]
    W3["Onda 3: Escala Distribuida\nExtracao de dnsWorker Dedicado\nProbes Multi-Regiao\nRBAC Multi-Operador Opcional"]

    W0 --> W1 --> W2 --> W3
```

### 43.2 Detalhamento das Garantias de Evolução Sem Quebra

1. **Onda 1 — Observabilidade & Alerting Externo:**
   - Como o `dnsMonitorEngine` já classifica deterministicamente transições de estado (`ONLINE` → `DEGRADED` / `OFFLINE`), acoplar um despachante assíncrono de webhooks (Telegram, Discord, Slack ou E-mail) exige apenas escutar a transição de estado no `dnsWorker`, sem alterar a interface do `DNS Monitor` nem o schema principal.

2. **Onda 2 — Inteligência Financeira & Auditoria Visual:**
   - A padronização temporal em **ISO-8601 UTC** e os índices existentes em `clients`, `expenses` e `dns_history` permitem adicionar projeções de fluxo de caixa e uma tela dedicada de trilha de auditoria em `Settings` sobre a mesma camada Dual-Database.

3. **Onda 3 — Escalabilidade Horizontal & Multi-Operador:**
   - Como a autenticação já utiliza **JWT stateless em cookies `HttpOnly`** e o banco de produção já opera sobre **PostgreSQL (`pg`)**, escalar o backend Express 5 para múltiplas réplicas atrás do load balancer requer apenas isolar a execução do `node-cron` em um processo worker dedicado (ou coordenar liderança via *PostgreSQL Advisory Locks*).
   - O particionamento declarativo de `dns_history` por mês no PostgreSQL sustenta dezenas de milhões de registros de sondagem mantendo a abertura do `DnsHistoryModal` instantânea.

### 43.3 Síntese de Valor Entregue ao Negócio

| Dimensão | Antes do Dragon Play | Com o Dragon Play em Produção |
| :--- | :--- | :--- |
| **Visibilidade Financeira** | Planilhas manuais sujeitas a atraso e erro humano. | **Dashboard Overview** em tempo real com receita, despesas e margem líquida em gráficos **Recharts**. |
| **Monitoramento de DNS** | Reativo (descoberto apenas via reclamação de clientes). | **Motor autônomo (`dnsWorker` + `dnsMonitorEngine`)** com detecção proativa e **`DnsHistoryModal`**. |
| **Gestão de Assinantes & Agenda** | Controle disperso de vencimentos e renovações. | **CRM (`Clients`) integrado ao `Calendar`**, `Servers` e `Apps` com renovação rápida. |
| **Portabilidade de Infraestrutura** | Acoplamento rígido a um único ambiente. | **Arquitetura Dual-Database** alternando transparentemente entre **SQLite WAL** e **PostgreSQL Cloud**. |
| **Postura de Segurança** | Exposição a bots, força bruta e vazamento de sessão. | **Defesa em Profundidade:** Cloudflare Turnstile, Rate Limit (6/15min), `TRUST_PROXY_HOPS`, `bcryptjs`, JWT `HttpOnly`/`Secure`, 2FA TOTP, `helmet` e `cors` `APP_ORIGIN`. |

---

## 44. Apêndice Técnico — Ciclo de Vida do Assinante & Referência de Índices

### 44.1 Máquina de Estados do Ciclo de Vida do Assinante (`Clients`)

O diagrama a seguir sintetiza todas as transições válidas de um assinante no módulo `Clients`, conectando renovações, vencimentos no `Calendar` e cálculo de ocupação em `Servers`:

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Novo Cadastro\n(Server + App + Plano)

    ACTIVE --> EXPIRING_SOON: Entra na Janela Critica\n(Alerta no Dashboard & Calendar)
    EXPIRING_SOON --> ACTIVE: Renovacao Rapida\n(Avanca expiration_date)
    EXPIRING_SOON --> EXPIRED: Ultrapassa expiration_date\nsem Renovacao

    EXPIRED --> ACTIVE: Renovacao Pos-Vencimento\n(Novo ciclo a partir de hoje)
    ACTIVE --> SUSPENDED: Suspensao Administrativa
    EXPIRING_SOON --> SUSPENDED: Suspensao Administrativa
    EXPIRED --> SUSPENDED: Arquivamento / Pausa

    SUSPENDED --> ACTIVE: Reativacao com Nova Vigencia
```

### 44.2 Mapa de Índices & Chaves da Camada Dual-Database

Para garantir consistência de performance entre **SQLite (`better-sqlite3` WAL)** e **PostgreSQL (`pg`)**, o schema idempotente aplica o seguinte conjunto de chaves e índices:

1. **`ADMIN_USER`**
   - Chave Primária: `id`
   - Chave Única: `username`
   - Regra de Aplicação: Trava permanente de administrador único após o onboarding inicial.

2. **`SERVERS`**
   - Chave Primária: `id`
   - Restrição de Domínio: `max_capacity > 0`
   - Proteção Referencial: Impede exclusão enquanto referenciado por clientes ativos em `CLIENTS`.

3. **`APPS`**
   - Chave Primária: `id`
   - Índice de Status: `status` (acelera filtragem de distribuições homologadas `ACTIVE`).

4. **`CLIENTS`**
   - Chave Primária: `id`
   - Chaves Estrangeiras: `server_id -> SERVERS(id)`, `app_id -> APPS(id)`
   - Índices Operacionais:
     - `idx_clients_expiration_date` (acelera consultas do `Calendar` e alertas de vencimento);
     - `idx_clients_status` (acelera agregações de Receita Bruta Ativa no `Dashboard Overview`);
     - `idx_clients_server_id` (acelera cálculo de ocupação em tempo real no módulo `Servers`).

5. **`DNS_ENDPOINTS`**
   - Chave Primária: `id`
   - Índice Operacional: `idx_dns_endpoints_active` (otimiza o carregamento periódico do lote de alvos ativos pelo `dnsWorker`).

6. **`DNS_HISTORY`**
   - Chave Primária: `id`
   - Chave Estrangeira: `dns_endpoint_id -> DNS_ENDPOINTS(id)`
   - Índice Composto Crítico: `idx_dns_history_endpoint_checked (dns_endpoint_id, checked_at DESC)` — garante leitura instantânea e paginada para os gráficos **Recharts** no **`DnsHistoryModal`**.

7. **`EXPENSES`**
   - Chave Primária: `id`
   - Índices Financeiros:
     - `idx_expenses_due_date` (alimenta a projeção mensal no `Calendar` e o fechamento no `Dashboard`);
     - `idx_expenses_category` (acelera agrupamentos de custos por categoria).

### 44.3 Resumo Comparativo dos 4 Perfis de Execução

- **Desenvolvimento Local:** Vite 8 HMR + Express 5 + SQLite (`better-sqlite3` WAL) + Oxlint — startup em segundos sem dependência externa.
- **Validação & Qualidade (CI):** `oxlint` + `tsc --noEmit` (Frontend & Backend) + build `vite build` + verificação de schema Dual-DB.
- **Implantação Edge / Compacta:** Node.js + Express 5 servindo `dist/` isolado + SQLite WAL fora da pasta pública + backups WAL-safe.
- **Produção Cloud Enterprise (Atual):** Reverse Proxy TLS 1.3 (`TRUST_PROXY_HOPS`) + Cloudflare Turnstile (*fail-closed*) + Express 5 (`helmet`, `cors` `APP_ORIGIN`, `express-rate-limit` 6/15min) + 2FA TOTP + `dnsWorker` (`node-cron`) + **PostgreSQL Cloud (`pg` com TLS e backups PITR)**.

### 44.4 Cartão de Referência Rápida para Avaliação Técnica

| Tópico de Engenharia | Implementação Real no Dragon Play |
| :--- | :--- |
| **Tipo de Projeto** | Plataforma Enterprise de Gestão Operacional, Monitoramento DNS, CRM & Financeiro |
| **Modalidade & Sigilo** | Desenvolvimento Full-Stack Freelance sob Acordo de Confidencialidade (NDA) |
| **Status em Produção** | 100% Concluído, Entregue e Operando em Produção (Manutenção Evolutiva Contínua) |
| **Linguagens** | TypeScript 6 (Frontend & Backend), SQL (PostgreSQL & SQLite), HTML5, CSS3, Bash/PowerShell |
| **Frontend Core** | React 19, TypeScript 6, Vite 8, Tailwind CSS v4, Framer Motion, Recharts, Lucide React, Oxlint |
| **Backend Core** | Node.js, Express 5, TypeScript 6, Axios, `node-cron` (`dnsWorker` + `dnsMonitorEngine`) |
| **Persistência Dual-DB** | `better-sqlite3` (Local/Edge em modo WAL) + `pg` PostgreSQL (Produção Cloud com TLS & Pool) |
| **Proteção Anti-Bot** | Cloudflare Turnstile com validação obrigatória *server-side* (*fail-closed* em produção) |
| **Autenticação & 2FA** | Onboarding de Administrador Único + `bcryptjs` + JWT em cookies `HttpOnly`/`Secure` + 2FA TOTP (`otplib` + `qrcode`) |
| **Hardening HTTP & Proxy** | `helmet` (CSP/HSTS), `cors` estrito via `APP_ORIGIN`, `express-rate-limit` (6 req/IP/15 min), `TRUST_PROXY_HOPS` |
| **Isolamento de Segredos** | Variáveis de ambiente e storage estritamente fora do diretório público compilado |
| **Módulos Entregues (8)** | `Dashboard Overview`, `Clients`, `DNS Monitor` (`DnsHistoryModal`), `Servers`, `Apps`, `Expenses`, `Calendar`, `Settings` |

---

## 45. Mapa Completo da Documentação Técnica

Este repositório está organizado em **quatro documentos complementares**, desenhados para oferecer desde uma visão executiva rápida até especificações profundas de arquitetura e segurança:

| Documento | Público-Alvo Principal | Conteúdo Abordado |
| :--- | :--- | :--- |
| **[README.md](./README.md)** | Recrutadores, Tech Leads, Clientes & Engenheiros | Visão executiva, contexto de negócio, macro-arquitetura (Mermaid), matriz de stack tecnológica, Dual-Database, deep-dive nos 8 módulos, motor DNS, modelagem de dados, contratos conceituais, performance, estudos de caso, changelog (`v1.0.0` → `v2.6.0`), roadmap, FAQ, edge cases e perfil profissional. |
| **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)** | Arquitetos de Software, Staff/Principal Engineers & Backend Leads | Modelo C4 (Níveis 1, 2 e 3), **8 ADRs formais**, design interno do Dual-DB Adapter, arquitetura de concorrência & FMEA do `dnsWorker`/`dnsMonitorEngine`, estado React 19, caching, planejamento de capacidade, SQL portável, *Graceful Shutdown* e *Architecture Review Checklist*. |
| **[docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md)** | AppSec Engineers, CISOs, Auditores & Clientes Corporativos | Política de NDA (*Zero-Leak*), **Modelagem de Ameaças STRIDE**, máquina de estados Auth + Turnstile + 2FA TOTP, **Matriz OWASP Top 10 & ASVS**, hardening de `TRUST_PROXY_HOPS`/`helmet`/`cors`, 8 cenários simulados de ataque, *Release Security Gate*, *Tabletop Drills* e Playbook de Incidentes. |
| **[LICENSE-NDA.md](./LICENSE-NDA.md)** | Jurídico, Recrutadores & Avaliadores | Termos formais de confidencialidade, titularidade de propriedade intelectual sob contrato Freelance NDA, usos permitidos/proibidos e canais para verificação técnica em processos seletivos. |

---

## 46. Perfil do Engenheiro Full-Stack (Freelance) & Contato

Este projeto foi arquitetado, desenvolvido, blindado e entregue em produção como **Engenheiro de Software Full-Stack (Freelance)**, atuando de ponta a ponta desde o levantamento operacional até a arquitetura Dual-Database, motor assíncrono DNS, interface React 19 e hardening de segurança enterprise.

### Principais Áreas de Atuação & Especialidades
- **Arquitetura & Desenvolvimento Full-Stack:** TypeScript, React 19, Node.js, Express 5, Vite 8, Tailwind CSS v4, APIs REST de alta confiabilidade e sistemas operacionais críticos.
- **Engenharia de Dados & Persistência:** PostgreSQL, SQLite (WAL), modelagem relacional, otimização de consultas analíticas, índices compostos e arquiteturas portáveis Dual-Database.
- **Segurança Aplicada (AppSec):** Defesa em profundidade, Cloudflare Turnstile, JWT `HttpOnly`/`Secure`, 2FA TOTP (`otplib`), `bcryptjs`, `helmet` (CSP/HSTS), `cors`, `express-rate-limit` e hardening de reverse proxy.
- **Automação, Monitoramento & Entrega Contínua:** Workers assíncronos (`node-cron`), observabilidade operacional, scripts Bash/PowerShell e manutenção evolutiva sustentável em produção.

### Disponibilidade & Formatos de Colaboração
- ✅ **Oportunidades Full-Time / PJ (Engenheiro Full-Stack Sênior / Staff / Tech Lead)**
- ✅ **Projetos Freelance End-to-End sob NDA** (sistemas sob medida, dashboards corporativos, CRMs, SaaS e integrações críticas)
- ✅ **Consultoria de Arquitetura, Performance & Hardening de Segurança**

### Canais de Contato (Substitua pelos seus links oficiais)

| Canal | Link / Identificador |
| :--- | :--- |
| **GitHub** | `https://github.com/<seu-usuario>` |
| **LinkedIn** | `https://linkedin.com/in/<seu-perfil>` |
| **Portfólio Web** | `https://<seu-portfolio>.dev` |
| **E-mail Profissional** | `<seu-email>@dominio.com` |

---

<div align="center">

**🐉 Dragon Play — Documentação Técnica de Portfólio (Freelance NDA)**  
*100% Concluído, Entregue e Operando em Produção · Evolução Contínua Ativa*

[⬆️ Voltar ao Topo](#-dragon-play--plataforma-enterprise-de-gest%C3%A3o-operacional-monitoramento-dns-crm--controle-financeiro) · [🏗️ Arquitetura](./docs/ARCHITECTURE.md) · [🛡️ Segurança & NDA](./docs/SECURITY_AND_NDA.md) · [📄 Licença NDA](./LICENSE-NDA.md)

</div>
