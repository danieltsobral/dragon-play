# 🛡️ Arquitetura de Segurança, Hardening & Política de NDA — Dragon Play

> **Documento:** Especificação de Segurança da Informação, Modelagem de Ameaças e Governança de Confidencialidade  
> **Projeto:** Dragon Play — Plataforma Enterprise de Gestão Operacional, Monitoramento DNS, CRM & Controle Financeiro  
> **Status:** Em Produção · Hardening Contínuo Ativo  
> **Classificação:** Documentação Pública de Portfólio (Zero Exposição de Segredos ou Código Proprietário)

[⬅️ Voltar ao README Principal](../README.md) · [🏗️ Arquitetura Detalhada](./ARCHITECTURE.md) · [📄 Licença NDA](../LICENSE-NDA.md)

---

## 📑 Índice

1. [Política de NDA & Governança de Propriedade Intelectual](#1-pol%C3%ADtica-de-nda--governan%C3%A7a-de-propriedade-intelectual)
2. [Modelagem de Ameaças STRIDE Aplicada ao Dragon Play](#2-modelagem-de-amea%C3%A7as-stride-aplicada-ao-dragon-play)
3. [Ciclo de Vida de Autenticação, Sessões & 2FA TOTP](#3-ciclo-de-vida-de-autentica%C3%A7%C3%A3o-sess%C3%B5es--2fa-totp)
4. [Defesa em Profundidade Anti-Bot & Rate Limiting](#4-defesa-em-profundidade-anti-bot--rate-limiting)
5. [Matriz de Mitigação OWASP Top 10](#5-matriz-de-mitiga%C3%A7%C3%A3o-owasp-top-10)
6. [Hardening de Rede, Reverse Proxy & Cabeçalhos HTTP](#6-hardening-de-rede-reverse-proxy--cabe%C3%A7alhos-http)
7. [Gestão Segura de Segredos & Isolamento de Diretórios](#7-gest%C3%A3o-segura-de-segredos--isolamento-de-diret%C3%B3rios)
8. [Backups, Criptografia & Integridade de Dados](#8-backups-criptografia--integridade-de-dados)
9. [Playbook de Resposta a Incidentes & Auditoria Contínua](#9-playbook-de-resposta-a-incidentes--auditoria-cont%C3%ADnua)

---

## 1. Política de NDA & Governança de Propriedade Intelectual

### 1.1 Natureza do Contrato e Escopo de Confidencialidade

O **Dragon Play** foi desenvolvido sob regime de **prestação de serviços Freelance em Engenharia Full-Stack**, regido por **Contrato de Confidencialidade (NDA)** e transferência integral de propriedade intelectual ao cliente contratante.

A segurança da informação começa pela própria forma como o projeto é documentado em portfólio. Este repositório foi rigorosamente auditado segundo uma política de **Sanitização Absoluta (*Zero-Leak Documentation Policy*)**:

| Categoria de Informação | Status neste Repositório | Controle Aplicado |
| :--- | :--- | :--- |
| **Código-Fonte Proprietário** | ❌ Estritamente Excluído | Nenhum arquivo `.ts`, `.tsx`, `.sql` ou script real do projeto é publicado. |
| **Segredos, Chaves & Tokens** | ❌ Estritamente Excluído | Nenhuma chave JWT, secret Turnstile, hash bcrypt, seed TOTP ou `DATABASE_URL` real. |
| **Domínios, IPs & Servidores** | ❌ Estritamente Excluído | Todos os exemplos de topologia e DNS usam abstrações genéricas. |
| **Dados de Clientes & Finanças** | ❌ Estritamente Excluído | Nenhum dado pessoal (PII), registro de assinante ou valor financeiro real. |
| **Arquitetura & Decisões Técnicas** | ✅ Documentado | Padrões de engenharia, ADRs, modelos de ameaças e stack real documentados em alto nível. |

### 1.2 Princípios de Segurança Adotados no Desenvolvimento

O desenvolvimento do Dragon Play seguiu o paradigma **Security by Design & Default**:

1. **Menor Privilégio (*Least Privilege*):** O sistema opera sob um modelo estrito de **administrador único** com onboarding controlado, eliminando superfícies desnecessárias de auto-cadastro público (*public sign-up*) ou escalação horizontal entre papéis mal configurados.
2. **Defesa em Profundidade (*Defense in Depth*):** Nenhuma camada confia cegamente na camada anterior. Mesmo que um atacante contorne um filtro de rede, ainda enfrenta rate-limiting por IP real, desafio anti-bot Turnstile, verificação de senha com `bcryptjs`, validação 2FA TOTP e políticas rígidas de CORS/CSP.
3. **Falha Segura (*Fail Closed*):** Em produção, caso a validação do Cloudflare Turnstile falhe ou uma variável de ambiente crítica (como o segredo JWT ou `APP_ORIGIN`) esteja ausente, o sistema recusa a operação/inicialização em vez de degradar silenciosamente para um modo inseguro.
4. **Superfície de Exposição Mínima:** Segredos e arquivos de configuração residem estritamente fora do diretório público servido pelo frontend/reverse proxy; respostas de erro em produção suprimem stack traces e detalhes internos de banco de dados.

---

## 2. Modelagem de Ameaças STRIDE Aplicada ao Dragon Play

Para estruturar o hardening da plataforma de forma sistemática, foi conduzida uma modelagem de ameaças utilizando a metodologia **STRIDE** (*Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege*), mapeando cada categoria diretamente aos ativos críticos do Dragon Play.

```mermaid
flowchart LR
    subgraph ThreatVectors["Vetores de Ameaca (STRIDE)"]
        S["S - Spoofing\n(Falsificacao de Identidade / IP)"]
        T["T - Tampering\n(Adulteracao de Payload / Token)"]
        R["R - Repudiation\n(Negacao de Acoes Criticas)"]
        I["I - Information Disclosure\n(Vazamento de Dados / Segredos)"]
        D["D - Denial of Service\n(Brute-Force / Flood / Worker Stall)"]
        E["E - Elevation of Privilege\n(Bypass de Auth / Onboarding)"]
    end

    subgraph Defenses["Controles Implementados no Dragon Play"]
        C1["Turnstile + bcryptjs + 2FA TOTP\n+ TRUST_PROXY_HOPS"]
        C2["JWT Assinado + Cookies HttpOnly/Secure\n+ Validacao Estrita de Schema"]
        C3["Logs Estruturados de Auth\n+ Historico Imutavel DNS/Eventos"]
        C4["Helmet CSP/HSTS + CORS APP_ORIGIN\n+ Segredos Fora do Publico"]
        C5["express-rate-limit (6 req/15min)\n+ Timeouts Axios no dnsWorker"]
        C6["Admin Unico + Lock de Onboarding\n+ Middleware Auth Global"]
    end

    S --> C1
    T --> C2
    R --> C3
    I --> C4
    D --> C5
    E --> C6
```

### 2.1 Matriz Detalhada de Ameaças e Mitigações

| Categoria STRIDE | Cenário de Ameaça Específico no Dragon Play | Severidade Inerente | Controles de Mitigação Implementados | Risco Residual |
| :--- | :--- | :---: | :--- | :---: |
| **Spoofing (S1)** | Atacante tenta logar com credenciais vazadas ou adivinhadas no endpoint administrativo. | 🔴 Crítica | Hash `bcryptjs` com custo computacional adequado + **2FA TOTP obrigatório** (`otplib`) + **Cloudflare Turnstile** verificado server-side. | 🟢 Baixo |
| **Spoofing (S2)** | Atacante injeta cabeçalho `X-Forwarded-For` falso para burlar o rate-limiter por IP. | 🟠 Alta | Configuração explícita de `TRUST_PROXY_HOPS` no Express 5 alinhada exatamente à topologia do reverse proxy, ignorando cabeçalhos não confiáveis. | 🟢 Baixo |
| **Tampering (T1)** | Tentativa de alterar claims do token JWT (ex.: estender expiração ou trocar algoritmo para `none`). | 🔴 Crítica | Assinatura criptográfica forte com segredo de alta entropia, validação explícita de algoritmo permitido e armazenamento em cookie `HttpOnly` inacessível ao JavaScript. | 🟢 Baixo |
| **Tampering (T2)** | Manipulação de payloads em rotas de CRM, servidores ou despesas (SQL Injection ou Mass Assignment). | 🔴 Crítica | Consultas 100% parametrizadas na camada Dual-Database (`better-sqlite3` / `pg`) + validação de campos permitidos (*allow-list*) antes da persistência. | 🟢 Baixo |
| **Repudiation (R1)** | Ações administrativas sensíveis (alteração de 2FA, exclusão de registros, falhas repetidas de login) sem rastro. | 🟡 Média | Registro estruturado de eventos de autenticação, timestamps automáticos de auditoria e trilha histórica no monitoramento DNS. | 🟢 Baixo |
| **Information Disclosure (I1)** | Exfiltração de sessão via XSS ou interceptação de tráfego em rede insegura. | 🔴 Crítica | Cookies marcados com `HttpOnly`, `Secure` e `SameSite` restritivo + cabeçalhos `helmet` (**CSP** e **HSTS**) + bloqueio de `localStorage` para tokens. | 🟢 Baixo |
| **Information Disclosure (I2)** | Acesso direto a arquivos `.env`, banco SQLite local ou artefatos sensíveis via servidor web. | 🔴 Crítica | Segredos armazenados estritamente fora do diretório público estático; `APP_ORIGIN` rígido no CORS; respostas de erro sanitizadas em produção. | 🟢 Baixo |
| **Denial of Service (D1)** | Ataque automatizado de *credential stuffing* ou flood no endpoint de login. | 🟠 Alta | `express-rate-limit` restrito a **6 tentativas por IP a cada 15 minutos** + barreira prévia do **Cloudflare Turnstile**. | 🟢 Baixo |
| **Denial of Service (D2)** | Alvo DNS externo lento ou malicioso segurando conexões indefinidamente no `dnsWorker`. | 🟠 Alta | Timeouts estritos configurados no Axios, controle de concorrência limitada e proteção contra sobreposição de ciclos no `node-cron`. | 🟢 Baixo |
| **Elevation of Privilege (E1)** | Tentativa de reexecutar o fluxo de onboarding de administrador após a conta principal já estar provisionada. | 🔴 Crítica | Verificação transacional no banco de dados bloqueando permanentemente a rota de setup inicial assim que o administrador único é criado. | 🟢 Baixo |


---

## 3. Ciclo de Vida de Autenticação, Sessões & 2FA TOTP

A autenticação do **Dragon Play** foi arquitetada como uma máquina de estados rigorosa, onde nenhuma transição privilegiada ocorre sem a validação criptográfica de todos os pré-requisitos.

### 3.1 Máquina de Estados de Autenticação e Onboarding

```mermaid
stateDiagram-v2
    [*] --> CheckBootstrap: Requisicao Inicial
    CheckBootstrap --> OnboardingRequired: Nenhum Admin Cadastrado
    CheckBootstrap --> Unauthenticated: Admin ja Provisionado

    OnboardingRequired --> AdminProvisioned: Setup Admin Unico\n(bcryptjs + Lock Permanente)
    AdminProvisioned --> Unauthenticated: Redireciona para Login

    Unauthenticated --> TurnstileCheck: Submissao de Credenciais
    TurnstileCheck --> BlockedRateLimit: > 6 tentativas / 15 min
    TurnstileCheck --> Unauthenticated: Token Turnstile Invalido (403)
    TurnstileCheck --> PasswordVerify: Turnstile Valido

    PasswordVerify --> Unauthenticated: Hash bcryptjs Divergente (401)
    PasswordVerify --> Pending2FA: Senha Valida + 2FA Ativo
    PasswordVerify --> Authenticated: Senha Valida + 2FA Inativo (Sessao JWT)

    Pending2FA --> Unauthenticated: Codigo TOTP Invalido / Expirado
    Pending2FA --> Authenticated: Codigo TOTP Valido (otplib)

    Authenticated --> Setup2FA: Ativacao em Settings\n(QR Code + Confirmacao TOTP)
    Setup2FA --> Authenticated: 2FA Confirmado e Persistido
    Authenticated --> Unauthenticated: Logout / Expiracao do Cookie JWT
```

### 3.2 Controles Criptográficos Aplicados

| Componente | Implementação & Boas Práticas | Proteção Garantida |
| :--- | :--- | :--- |
| **Hashing de Senha (`bcryptjs`)** | Senhas nunca são armazenadas em texto claro ou com hashes rápidos (MD5/SHA-256). Utiliza-se `bcryptjs` com *salt* aleatório por registro e fator de custo calibrado para resistência a ataques offline. | Neutraliza vazamento de banco de dados e ataques de dicionário/rainbow tables. |
| **Assinatura JWT** | Tokens assinados com chave secreta de alta entropia injetada exclusivamente via variável de ambiente fora do código-fonte. Expiração curta e validação estrita de assinatura/algoritmo em cada requisição protegida. | Impede forjamento de sessão e ataques de *algorithm confusion*. |
| **Transporte via Cookies** | Cookies configurados com flags `HttpOnly` (inacessível via `document.cookie`), `Secure` (exige HTTPS em produção) e `SameSite` restritivo. | Mitiga roubo de token via XSS e reduz drasticamente a superfície de CSRF. |
| **2FA TOTP (`otplib` + `qrcode`)** | Padrão **RFC 6238** com janelas de 30 segundos. No fluxo de ativação em `Settings`, o segredo TOTP é gerado no servidor, exibido como QR Code único e **só é efetivamente ativado após o administrador confirmar um código válido**, prevenindo *lockout* acidental. | Mesmo que a senha principal seja comprometida, o atacante não consegue autenticar sem o dispositivo físico do administrador. |
| **Onboarding de Admin Único** | A verificação de existência de administrador ocorre diretamente na camada de persistência antes de aceitar o cadastro inicial; uma vez criado, o endpoint de onboarding recusa qualquer nova chamada com HTTP `403`/`409`. | Impede tomada de controle (*Account Takeover*) pós-deploy e elimina senhas padrão hardcoded. |

### 3.3 Proteção Contra Enumeração e Ataques de Tempo

- **Respostas Genéricas de Falha:** Em caso de credenciais inválidas, a API retorna uma mensagem uniforme sem indicar se o identificador ou a senha foi o elemento incorreto.
- **Comparação Segura:** A verificação de senha utiliza a comparação em tempo constante do `bcryptjs`, e a validação TOTP utiliza janelas restritas sem permitir reuso trivial de códigos expirados.

---

## 4. Defesa em Profundidade Anti-Bot & Rate Limiting

Painéis administrativos expostos na internet pública sofrem varreduras automatizadas contínuas poucos minutos após o deploy. O **Dragon Play** combina duas barreiras complementares antes mesmo de acionar operações custosas de banco de dados ou `bcryptjs`.

### 4.1 Cloudflare Turnstile (Validação Anti-Bot Obrigatória)

1. **Desafio no Cliente:** A tela de login renderiza o widget do Cloudflare Turnstile, que avalia telemetria de navegador e sinais comportamentais de forma não-intrusiva, gerando um token efêmero de uso único.
2. **Verificação Server-Side:** O backend recebe o token junto ao payload de autenticação e realiza uma chamada HTTPS direta ao endpoint oficial de verificação da Cloudflare utilizando a chave secreta privada do servidor (`TURNSTILE_SECRET_KEY`).
3. **Política *Fail-Closed* em Produção:** Em ambiente de produção, a validação do Turnstile é **estritamente obrigatória**. Tokens ausentes, expirados, reutilizados ou rejeitados pela Cloudflare resultam em bloqueio imediato da requisição antes da verificação de senha.

### 4.2 Controle de Taxa (`express-rate-limit`)

| Parâmetro de Controle | Valor / Política Aplicada | Justificativa de Engenharia |
| :--- | :--- | :--- |
| **Janela de Tempo (*Window*)** | **15 minutos** | Janela longa o suficiente para desacelerar drasticamente ataques automatizados de força bruta. |
| **Limite de Tentativas** | **6 tentativas por IP** | Permite eventuais erros legítimos de digitação do administrador enquanto inviabiliza testes massivos de senhas ou códigos TOTP de 6 dígitos. |
| **Chave de Identificação** | Endereço IP real do cliente | Extraído com precisão através da configuração calibrada de `TRUST_PROXY_HOPS` no Express 5. |
| **Resposta de Bloqueio** | HTTP `429 Too Many Requests` | Informa explicitamente o bloqueio temporário via cabeçalhos padrão (`Retry-After` / `RateLimit-*`) sem consumir recursos de CPU com `bcryptjs`. |

### 4.3 Sinergia entre Turnstile, Rate Limit e `bcryptjs`

A ordem de execução no pipeline de autenticação foi cuidadosamente projetada para **proteger CPU e banco de dados contra exaustão**:

```mermaid
flowchart LR
    Req["POST /auth/login"]
    RL["1. express-rate-limit\n(Max 6 req / IP / 15 min)"]
    Schema["2. Validacao de Payload\n(Campos obrigatorios & tipos)"]
    TS["3. Cloudflare Turnstile\n(Verificacao Server-Side)"]
    DB["4. Consulta Admin\n(Dual-DB Layer)"]
    Hash["5. Verificacao bcryptjs\n(CPU-intensive)"]
    TOTP["6. Validacao 2FA TOTP\n(otplib)"]
    JWT["7. Emissao Cookie JWT\n(HttpOnly + Secure)"]

    Req --> RL --> Schema --> TS --> DB --> Hash --> TOTP --> JWT
```

Observe que o custo computacional cresce progressivamente da esquerda para a direita: requisições abusivas são descartadas em microssegundos na etapa 1 ou na etapa 3, **jamais atingindo o banco de dados ou o cálculo de `bcryptjs`**.


---

## 5. Matriz de Mitigação OWASP Top 10

A tabela a seguir mapeia cada categoria do **OWASP Top 10** diretamente às salvaguardas concretas implementadas na arquitetura do **Dragon Play**:

| Código OWASP | Categoria de Risco | Aplicabilidade no Dragon Play | Controles & Mitigações Implementadas |
| :--- | :--- | :--- | :--- |
| **A01** | **Broken Access Control** | Rotas de CRM, Financeiro, Servidores, DNS e Settings são estritamente privadas. | Middleware global de autenticação JWT obrigatório em todas as rotas de domínio; modelo de administrador único com bloqueio permanente pós-onboarding; CORS restrito a `APP_ORIGIN`. |
| **A02** | **Cryptographic Failures** | Proteção de credenciais, segredos TOTP, sessões JWT e tráfego em trânsito. | Senhas com `bcryptjs`; cookies JWT `HttpOnly` + `Secure`; HTTPS/TLS obrigatório em produção reforçado por **HSTS** via `helmet`; segredos isolados em variáveis de ambiente fora do diretório público. |
| **A03** | **Injection** | Consultas SQL dinâmicas em filtros de clientes, despesas e histórico DNS. | 100% das consultas SQL utilizam **parâmetros vinculados (*prepared statements / bound parameters*)** na camada Dual-Database (`better-sqlite3` e `pg`), impossibilitando SQL Injection. |
| **A04** | **Insecure Design** | Proteção do login contra automação e risco de *lockout* no 2FA. | Fluxo de login desenhado com *Defense in Depth* (Rate Limit → Turnstile → bcrypt → TOTP); ativação de 2FA exige confirmação prévia de código válido antes de persistir a obrigatoriedade. |
| **A05** | **Security Misconfiguration** | Cabeçalhos padrão inseguros, exposição de stack traces ou proxy mal configurado. | `helmet` configurando **CSP**, **HSTS** e cabeçalhos anti-sniffing; `TRUST_PROXY_HOPS` explícito; remoção de assinaturas de servidor (`X-Powered-By`); tratamento global de erros sem vazar stack traces em produção. |
| **A06** | **Vulnerable and Outdated Components** | Dependências npm no frontend e backend. | Stack moderna atualizada (React 19, TypeScript 6, Express 5, Vite 8, Tailwind v4) + auditoria periódica (`npm audit`) no ciclo de manutenção evolutiva contínua. |
| **A07** | **Identification and Authentication Failures** | Ataques de força bruta, reutilização de senhas e sequestro de sessão. | `express-rate-limit` (6 tentativas/IP/15 min) + **Cloudflare Turnstile** obrigatório em produção + **2FA TOTP** (`otplib`) + expiração controlada de sessão JWT. |
| **A08** | **Software and Data Integrity Failures** | Integridade de payloads, cookies e artefatos de build. | Verificação criptográfica de assinatura JWT em toda requisição; validação estrita de schema de entrada no backend; lockfiles versionados para builds determinísticos. |
| **A09** | **Security Logging and Monitoring Failures** | Detecção de tentativas de intrusão e anomalias operacionais. | Logging estruturado de eventos críticos de autenticação (falhas de login, bloqueios de Turnstile/rate-limit, ativação/alteração de 2FA) sem registrar senhas ou tokens em texto claro. |
| **A10** | **Server-Side Request Forgery (SSRF)** | O `dnsMonitorEngine` realiza requisições HTTP/DNS para alvos cadastrados. | Apenas o administrador autenticado (com 2FA) pode cadastrar alvos DNS; validação rigorosa de formato de host/URL e bloqueio de endereços internos/loopback/metadata quando aplicável à política da infraestrutura. |

---

## 6. Hardening de Rede, Reverse Proxy & Cabeçalhos HTTP

Em ambientes de produção modernos (Cloud PaaS, VPS atrás de Nginx/Caddy ou Cloudflare Proxy), uma configuração incorreta de proxy ou cabeçalhos HTTP pode anular silenciosamente controles críticos de segurança. O **Dragon Play** aplica hardening rigoroso nessa camada.

### 6.1 Controle Rigoroso de `TRUST_PROXY_HOPS`

No Express 5, configurar `trust proxy` como `true` (booleano irrestrito) é uma vulnerabilidade clássica: permite que qualquer atacante envie um cabeçalho `X-Forwarded-For: 1.2.3.4` arbitrário e rotacione o IP a cada requisição, **burlado completamente o `express-rate-limit`**.

- **Solução Aplicada no Dragon Play:** A aplicação lê explicitamente a variável numérica `TRUST_PROXY_HOPS` (ex.: `1` quando atrás de um único reverse proxy como Nginx ou Load Balancer, ou `2` quando há CDN + Reverse Proxy).
- **Efeito Prático:** O Express descarta qualquer valor forjado à esquerda da cadeia confiável de proxies e extrai **exclusivamente o endereço IP real do cliente**, garantindo que o limite de **6 tentativas a cada 15 minutos** seja inquebrável via spoofing de cabeçalho.

### 6.2 Política de Cabeçalhos via `helmet`

| Cabeçalho HTTP | Política Aplicada | Ameaça Neutralizada |
| :--- | :--- | :--- |
| **`Content-Security-Policy` (CSP)** | Restringe origens autorizadas para scripts, estilos, imagens, conexões (`connect-src`) e frames (incluindo explicitamente apenas os domínios necessários do Cloudflare Turnstile). | Injeção de scripts maliciosos (**XSS**) e exfiltração de dados para domínios de terceiros. |
| **`Strict-Transport-Security` (HSTS)** | Força o navegador a utilizar exclusivamente HTTPS por um período prolongado (`max-age`), prevenindo downgrade de protocolo. | Ataques *Man-in-the-Middle (MitM)* e *SSL Stripping*. |
| **`X-Frame-Options` / `frame-ancestors`** | Impede que o painel administrativo seja embutido em `<iframe>` de origens externas. | Ataques de **Clickjacking** sobre ações sensíveis (ex.: exclusão de clientes ou alteração de 2FA). |
| **`X-Content-Type-Options: nosniff`** | Impede o navegador de adivinhar (*MIME-sniffing*) o tipo de conteúdo fora do `Content-Type` declarado. | Execução acidental de payloads maliciosos disfarçados de arquivos estáticos. |
| **`Referrer-Policy`** | Limita o envio de informações de URL de origem em navegações externas. | Vazamento de rotas internas ou metadados de sessão via cabeçalho `Referer`. |

### 6.3 Isolamento de Origem (`cors` via `APP_ORIGIN`)

O middleware `cors` é configurado de forma estritamente restritiva:
- **Zero Wildcards com Credenciais:** A origem permitida é validada contra a lista explícita definida em `APP_ORIGIN` (nunca `*` combinado com `credentials: true`).
- **Suporte Controlado a Cookies:** `credentials: true` é habilitado apenas para a origem autorizada do frontend do Dragon Play, assegurando que sites maliciosos de terceiros não consigam ler respostas autenticadas da API.
- **Métodos & Cabeçalhos Permitidos:** Restritos exatamente aos verbos REST e cabeçalhos necessários à operação da SPA.


---

## 7. Gestão Segura de Segredos & Isolamento de Diretórios

Um erro frequente em aplicações full-stack monolíticas é o vazamento acidental de variáveis de ambiente, arquivos `.env`, chaves privadas ou arquivos SQLite através do servidor de arquivos estáticos. O **Dragon Play** impõe fronteiras rígidas de isolamento.

### 7.1 Política de Segredos

| Segredo / Configuração Crítica | Origem em Produção | Regra de Proteção |
| :--- | :--- | :--- |
| **`JWT_SECRET`** | Cofre de segredos / Variáveis de ambiente da plataforma | Mínimo de 256 bits de entropia criptográfica; nunca versionado em Git; rotação planejada invalida sessões anteriores. |
| **`TURNSTILE_SECRET_KEY`** | Variáveis de ambiente do servidor | Utilizada exclusivamente no backend para verificação server-side; nunca exposta ao bundle do Vite (`VITE_*`). |
| **`DATABASE_URL`** | Variáveis de ambiente do servidor | Contém credenciais PostgreSQL com TLS habilitado; completamente inacessível ao frontend e nunca impressa em logs. |
| **`APP_ORIGIN`** | Variáveis de ambiente do servidor | Define a única origem autorizada pelo CORS; validada no startup em produção. |
| **`TRUST_PROXY_HOPS`** | Variáveis de ambiente do servidor | Valor inteiro exato correspondendo à topologia real do reverse proxy. |
| **Segredos TOTP (2FA)** | Persistidos na tabela administrativa | Protegidos no banco de dados e jamais retornados em endpoints de leitura após a conclusão do fluxo de pareamento via QR Code. |

### 7.2 Isolamento de Diretórios Públicos

- **Separação Física de Artefatos:** O servidor Express serve arquivos estáticos **exclusivamente** a partir do diretório compilado do frontend (`dist` / pasta pública dedicada). Arquivos de banco SQLite, arquivos `.env`, logs do servidor e códigos-fonte do backend residem em diretórios isolados fora da árvore pública.
- **Proteção contra Path Traversal:** Nenhum parâmetro fornecido pelo usuário é concatenado diretamente em caminhos de sistema de arquivos (*filesystem paths*).
- **Separação de Variáveis de Frontend vs. Backend:** Apenas chaves explicitamente públicas (como a *Site Key* pública do Cloudflare Turnstile) são expostas ao cliente Vite; toda chave secreta permanece estritamente confinada ao processo Node.js.

---

## 8. Backups, Criptografia & Integridade de Dados

A proteção dos dados do CRM, inventário de servidores, despesas e histórico DNS abrange tanto o **trânsito** quanto o **repouso** e a **recuperação**.

### 8.1 Proteção em Trânsito e em Repouso

- **Em Trânsito:** Toda comunicação entre navegador e servidor ocorre obrigatoriamente sobre **HTTPS (TLS 1.2/1.3)** reforçado por **HSTS**; conexões entre a API Node.js e o PostgreSQL cloud utilizam criptografia TLS.
- **Em Repouso:** Em produção cloud, o armazenamento subjacente do banco PostgreSQL e seus snapshots automáticos utilizam criptografia de disco gerenciada (AES-256). Credenciais administrativas utilizam hashing irreversível `bcryptjs`.

### 8.2 Estratégia de Backups & Verificação

1. **PostgreSQL (Produção Cloud):** Snapshots automatizados diários com retenção controlada e suporte a recuperação pontual (*Point-in-Time Recovery*), isolados geograficamente da instância principal.
2. **SQLite (Modo Local / Edge):** Backups realizados de forma segura para modo WAL (evitando cópias corrompidas durante escritas ativas do `dnsWorker`), com verificação periódica de integridade (`PRAGMA integrity_check`).
3. **Teste de Restauração:** Procedimento operacional padronizado para validar periodicamente que os backups podem ser restaurados sem perda de integridade referencial.

---

## 9. Playbook de Resposta a Incidentes & Auditoria Contínua

Como o **Dragon Play** está em **operação ativa em produção com manutenção evolutiva contínua**, a segurança é tratada como um processo vivo, não como um checklist pontual.

### 9.1 Playbook de Resposta a Incidentes (5 Fases)

```mermaid
flowchart LR
    P1["1. Deteccao & Triagem\n(Logs Auth, Rate Limit,\nAlertas DNS)"]
    P2["2. Contencao Imediata\n(Rotacao JWT_SECRET,\nBloqueio IP no Proxy)"]
    P3["3. Erradicacao\n(Patch de Dependencia /\nRegra de Hardening)"]
    P4["4. Recuperacao\n(Redeploy Seguro +\nValidacao de Integridade)"]
    P5["5. Post-Mortem\n(Licoes Aprendidas &\nAtualizacao de Controles)"]

    P1 --> P2 --> P3 --> P4 --> P5
```

| Fase | Ações Concretas no Ecossistema Dragon Play |
| :--- | :--- |
| **1. Detecção & Triagem** | Identificação de anomalias nos logs (picos de HTTP `429`, falhas consecutivas de Turnstile ou tentativas de 2FA inválidas) ou alertas incomuns no `DNS Monitor`. |
| **2. Contenção Imediata** | Em caso de suspeita de comprometimento de sessão: **rotação imediata de `JWT_SECRET`** (invalidando instantaneamente todos os cookies ativos), bloqueio de faixas de IP maliciosas no Reverse Proxy/Cloudflare e redefinição de senha/2FA. |
| **3. Erradicação** | Análise de causa raiz, aplicação de correções de código ou atualização de dependências vulneráveis e validação com Oxlint + suite de verificação. |
| **4. Recuperação** | Redeploy limpo em produção, verificação de integridade do banco de dados e monitoramento intensivo dos logs pós-recuperação. |
| **5. Post-Mortem & Evolução** | Documentação interna do incidente, ajuste de limiares de rate-limit/alertas e incorporação de novas regras de hardening no ciclo de melhoria contínua. |

### 9.2 Checklist de Auditoria Contínua (Manutenção Evolutiva)

Durante cada ciclo de atualização do **Dragon Play**, os seguintes itens são sistematicamente verificados:

- [ ] **Dependências:** Auditoria de vulnerabilidades (`npm audit`) no frontend e backend, mantendo React 19, Express 5, TypeScript 6 e drivers SQL atualizados.
- [ ] **Cabeçalhos HTTP:** Validação dos cabeçalhos `CSP`, `HSTS`, `X-Frame-Options` e `X-Content-Type-Options` em ambiente de produção.
- [ ] **Validação de Proxy & Rate Limit:** Confirmação de que `TRUST_PROXY_HOPS` reflete fielmente a infraestrutura atual e que o limite de 6 tentativas / 15 min permanece ativo.
- [ ] **Cloudflare Turnstile:** Verificação de que a obrigatoriedade *server-side* permanece habilitada em modo produção (*fail-closed*).
- [ ] **Higiene de Logs & Segredos:** Revisão garantindo que nenhuma credencial, token JWT ou secret TOTP seja gravado em logs ou exposto em respostas de erro.
- [ ] **Integridade do NDA no Portfólio:** Revisão periódica garantindo que toda atualização documental neste repositório preserve 100% de conformidade com o contrato de sigilo.


---

## 10. Arquitetura Detalhada de Proteção de Sessão, Cookies & CSRF

O gerenciamento de sessões em SPAs administrativas é um dos pontos historicamente mais explorados em aplicações web. O **Dragon Play** adota uma postura conservadora e moderna baseada em **cookies criptograficamente assinados e inacessíveis ao JavaScript**.

### 10.1 Anatomia das Flags de Cookie de Sessão

| Atributo do Cookie | Configuração em Produção | Proteção Específica |
| :--- | :--- | :--- |
| **`HttpOnly`** | `true` (obrigatório) | Impede completamente a leitura ou modificação do token JWT via `document.cookie`, anulando a exfiltração de sessão mesmo na hipótese extrema de XSS. |
| **`Secure`** | `true` (obrigatório em HTTPS) | Garante que o navegador jamais transmita o cookie de sessão em conexões HTTP não criptografadas. |
| **`SameSite`** | Política restritiva (`Lax` / `Strict` conforme topologia `APP_ORIGIN`) | Bloqueia o envio automático do cookie em requisições cross-site originadas de domínios maliciosos, mitigando ataques de **CSRF**. |
| **`Path`** | Escopo controlado da API | Limita a superfície de envio do cookie apenas às rotas necessárias. |
| **`Max-Age` / Expiração** | Janela controlada e sincronizada com o claim `exp` do JWT | Garante expiração determinística tanto no navegador quanto na validação criptográfica do servidor. |

### 10.2 Prevenção contra Session Fixation & Replay

- **Emissão Pós-Validação Completa:** O cookie de sessão definitiva só é emitido **após** a conclusão integral do pipeline (Rate Limit + Cloudflare Turnstile + `bcryptjs` + 2FA TOTP quando ativo). Nenhum identificador de sessão pré-autenticado é promovido a autenticado.
- **Encerramento Limpo (Logout):** O endpoint de logout instrui explicitamente o navegador a expirar e limpar o cookie `HttpOnly` com os mesmos atributos de `Path`/`Secure`/`SameSite`, evitando sessões residuais em navegadores compartilhados.
- **Invalidação Global de Emergência:** Como a assinatura depende de `JWT_SECRET` mantido no cofre de ambiente, uma rotação de chave invalida instantaneamente 100% das sessões ativas em caso de suspeita de incidente.

---

## 11. Segurança do Motor DNS & Prevenção contra Abuso de Rede (SSRF)

Como o `dnsMonitorEngine` realiza chamadas de rede de saída (*outbound requests*) via **Axios** a partir do servidor de produção, essa funcionalidade exige salvaguardas específicas contra **SSRF (Server-Side Request Forgery)** e **exaustão de recursos**.

### 11.1 Controles Aplicados ao `dnsMonitorEngine`

| Vetor de Risco | Controle Implementado no Dragon Play |
| :--- | :--- |
| **Acesso Não Autorizado ao Cadastro de Alvos** | Apenas o administrador único, autenticado com JWT + 2FA TOTP, pode criar ou editar endpoints no módulo `DNS Monitor`. Nenhum usuário anônimo controla o destino das sondagens. |
| **Validação Rigorosa de Formato de Host/URL** | Rejeição imediata de esquemas não permitidos (ex.: `file://`, `gopher://`, `ftp://`), aceitando apenas protocolos válidos de monitoramento e formatos de domínio/endpoint sanitizados. |
| **Exaustão de Conexões & Memória (Slowloris / Payload Gigante)** | Configuração de **timeouts rígidos** no Axios, limite máximo de tamanho de resposta/redirecionamentos e descarte imediato de corpos de resposta desnecessários após a medição de status e latência. |
| **Saturação do Event Loop por Cron Acumulado** | Trava anti-sobreposição (*overlap guard*) no `dnsWorker` garantindo que um conjunto de alvos lentos nunca dispare múltiplas execuções paralelas em cascata. |
| **Vazamento de Metadados Internos em Erros** | Mensagens de erro de rede capturadas pelo `dnsMonitorEngine` são mapeadas para códigos de diagnóstico padronizados antes de serem armazenadas ou exibidas no `DnsHistoryModal`. |

---

## 12. Segurança na Camada de Frontend (SPA Security Architecture)

Embora a autorização definitiva ocorra sempre no backend Express 5, o frontend em **React 19 + TypeScript 6** implementa múltiplas camadas defensivas para proteger o operador.

### 12.1 Defesas Ativas no Cliente

1. **Prevenção Nativa de XSS:** O React 19 aplica *auto-escaping* em todo conteúdo interpolado no JSX. O código do Dragon Play proíbe o uso de `dangerouslySetInnerHTML` para dados oriundos de formulários de CRM, servidores, despesas ou respostas DNS.
2. **Zero Segredos no Bundle Vite 8:** Auditoria estrita garantindo que apenas variáveis públicas intencionais (como a chave pública de site do Cloudflare Turnstile) utilizem o prefixo `VITE_`. Nenhuma chave secreta, URL de banco ou segredo JWT jamais entra no build estático.
3. **Alinhamento Estrito com CSP (`helmet`):** A política de `Content-Security-Policy` do servidor é calibrada para permitir exatamente os scripts do bundle próprio e do Cloudflare Turnstile, bloqueando execução de scripts inline não autorizados ou carregamento de fontes/scripts de terceiros suspeitos.
4. **Proteção de Links Externos:** Qualquer link externo exibido na interface (ex.: documentação ou referências no catálogo `Apps`) utiliza atributos seguros (`rel="noopener noreferrer"`), prevenindo ataques de *Reverse Tabnabbing*.
5. **Reautenticação em Ações Sensíveis (`Settings`):** Alterações de senha ou desativação/reconfiguração de 2FA TOTP exigem confirmação explícita da credencial atual ou código TOTP válido, protegendo a conta mesmo diante de um terminal deixado desbloqueado momentaneamente.


---

## 13. Metodologia de Testes de Segurança & Revisão Contínua

A postura de segurança do **Dragon Play** é validada continuamente através de verificações automatizadas e revisões manuais focadas nos vetores de maior criticidade.

### 13.1 Camadas de Verificação de Segurança

| Camada | Ferramenta / Técnica | Escopo Verificado |
| :--- | :--- | :--- |
| **SAST & Qualidade Estática** | **Oxlint** + **TypeScript 6 Strict Mode** | Detecção de código inseguro, manipulação incorreta de tipos, variáveis não sanitizadas e antipadrões React/Node. |
| **SCA (Análise de Dependências)** | Auditoria contínua (`npm audit` / revisão de lockfiles) | Identificação e remediação proativa de vulnerabilidades em pacotes transitivos do frontend e backend. |
| **Verificação de Cabeçalhos & TLS** | Inspeção de respostas HTTP em produção | Confirmação de `CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, remoção de `X-Powered-By` e flags `HttpOnly`/`Secure`/`SameSite` nos cookies. |
| **Testes de Controles de Auth** | Cenários negativos automatizados e manuais | Validação de bloqueio na 7ª tentativa (`429`), rejeição de token Turnstile ausente/inválido (`403`), bloqueio de re-onboarding após admin criado e recusa de códigos TOTP expirados. |
| **Revisão de Queries SQL** | Inspeção sistemática da camada Dual-DB | Garantia de 100% de consultas parametrizadas (zero concatenação de strings com input do usuário). |

---

## 14. Governança de Dados, Privacidade & Princípios LGPD

Embora o **Dragon Play** seja um painel administrativo privado de acesso restrito, o módulo `Clients` manipula informações cadastrais de assinantes. A arquitetura incorpora os princípios de **Privacy by Design** alinhados à **LGPD (Lei Geral de Proteção de Dados)**:

1. **Minimização de Dados:** O CRM armazena apenas os campos estritamente necessários para a gestão da assinatura, alocação de servidor, renovação e suporte operacional.
2. **Controle Estrito de Acesso:** Acesso limitado exclusivamente ao administrador único autenticado com senha forte (`bcryptjs`), proteção anti-bot (Turnstile) e 2FA TOTP (`otplib`).
3. **Proteção em Trânsito e Repouso:** TLS obrigatório ponta a ponta (navegador ↔ servidor ↔ PostgreSQL) e armazenamento protegido em infraestrutura cloud com backups criptografados.
4. **Sanitização de Logs:** Logs operacionais e de erro jamais registram senhas, segredos TOTP, tokens JWT ou dados pessoais desnecessários de assinantes.
5. **Isolamento Total em Portfólio (NDA):** Nenhum dado real de cliente, servidor, domínio ou transação financeira é replicado em ambientes de demonstração ou nesta documentação pública.

---

## 15. Catálogo de Cenários de Ataque Simulados & Resposta da Plataforma

Para demonstrar na prática como a arquitetura de **Defesa em Profundidade** reage sob estresse real, a tabela abaixo documenta **8 cenários clássicos de ataque** e a resposta determinística do **Dragon Play**:

| # | Cenário de Ataque Simulado | Vetor Explorado | Resposta Determinística do Dragon Play |
| :-: | :--- | :--- | :--- |
| **1** | **Ataque de Credential Stuffing Automatizado** | Bot envia centenas de combinações usuário/senha ao endpoint de login. | Bloqueado na 1ª tentativa pela exigência *server-side* do **Cloudflare Turnstile**; qualquer tentativa residual é bloqueada pelo **`express-rate-limit`** (HTTP `429` após 6 tentativas em 15 min), sem consumir CPU no `bcryptjs`. |
| **2** | **Evasão de Rate-Limit via IP Spoofing** | Atacante envia `X-Forwarded-For` diferente a cada requisição para tentar reiniciar o contador de 6 tentativas. | **`TRUST_PROXY_HOPS`** ignora cabeçalhos forjados fora dos saltos confiáveis do reverse proxy; o IP real do atacante continua sendo contabilizado e bloqueado corretamente em 6 tentativas. |
| **3** | **Tentativa de Exfiltração de Sessão via XSS** | Script hipotético tenta executar `localStorage.getItem(...)` ou `document.cookie` para roubar o JWT. | **Falha completa:** nenhum token existe em `localStorage`, o cookie de sessão possui flag **`HttpOnly`** (invisível ao JS) e o **`helmet` CSP** bloqueia scripts de origens não autorizadas. |
| **4** | **Ataque de Re-Onboarding Administrativo** | Atacante tenta chamar o endpoint de criação do administrador inicial em um sistema já em produção. | **Bloqueio permanente (HTTP `403`/`409`):** a camada de persistência valida que o administrador único já está provisionado e recusa a operação imediatamente. |
| **5** | **SQL Injection em Filtros de CRM / Despesas** | Payloads clássicos (`' OR '1'='1`, `; DROP TABLE`) enviados em campos de busca ou ordenação. | **Neutralizado:** a camada Dual-Database utiliza exclusivamente **queries parametrizadas** (`better-sqlite3` / `pg`), tratando toda entrada estritamente como valor literal, nunca como instrução SQL. |
| **6** | **Ataque CSRF Cross-Site** | Página maliciosa tenta submeter um formulário ou `fetch` para excluir um cliente usando o navegador logado do admin. | **Bloqueado em dupla camada:** política **`cors`** estrita via `APP_ORIGIN` rejeita origens externas e a flag **`SameSite`** do cookie impede o envio automático em contextos cross-site. |
| **7** | **Tentativa de Download de `.env` ou Banco SQLite** | Scanner automatizado solicita `/.env`, `/database.sqlite`, `/config.json` ou `../.env`. | **HTTP `404` / Isolamento físico:** segredos e arquivos de banco residem fora do diretório público estático servido pelo Express/proxy, sendo inacessíveis via HTTP. |
| **8** | **Endpoint DNS Malicioso / Slowloris contra o Worker** | Alvo DNS configurado aceita conexão TCP mas segura a resposta indefinidamente para tentar travar o servidor. | **Isolamento garantido:** o `dnsMonitorEngine` encerra a conexão ao atingir o timeout rígido do **Axios**, registra o status `OFFLINE` no `dns_history`, e o **overlap guard** do `dnsWorker` protege a estabilidade do processo Node.js. |


---

## 16. Especificação de Controles Criptográficos & Políticas de Credenciais

A solidez de um sistema de autenticação depende tanto da escolha correta dos algoritmos quanto dos parâmetros operacionais aplicados em produção. O **Dragon Play** segue recomendações contemporâneas de engenharia criptográfica (OWASP ASVS / NIST SP 800-63B).

### 16.1 Matriz de Parâmetros Criptográficos

| Primitiva / Mecanismo | Biblioteca / Padrão | Diretriz Aplicada no Dragon Play |
| :--- | :--- | :--- |
| **Derivação / Hash de Senha** | `bcryptjs` | *Salt* criptograficamente aleatório gerado individualmente por senha + *work factor* calibrado para equilibrar resistência a força bruta offline e responsividade do servidor Node.js. |
| **Assinatura de Sessão** | JWT (HMAC-SHA256 / algoritmo explícito) | Segredo `JWT_SECRET` de alta entropia (mínimo 256 bits) injetado exclusivamente por ambiente; verificação explícita de algoritmo permitido (impedindo ataques `alg: none`). |
| **Segundo Fator (2FA)** | `otplib` (TOTP — **RFC 6238**) | Códigos de 6 dígitos com passo de 30 segundos (HMAC-SHA1/SHA256 padrão de apps autenticadores) e janela de tolerância estrita para absorver pequenos desvios de relógio (*clock skew*) sem ampliar a janela de ataque. |
| **Provisionamento Visual 2FA** | `qrcode` | Geração do QR Code (`otpauth://`) sob demanda em memória (Data URI) apenas durante a sessão autenticada de configuração em `Settings`, **nunca gravando imagens de segredos TOTP em disco** ou pastas públicas. |
| **Transporte de Rede** | TLS 1.2 / TLS 1.3 + HSTS (`helmet`) | Criptografia forte ponta a ponta entre navegador, reverse proxy, API Express 5 e banco de dados PostgreSQL em produção. |

### 16.2 Política de Credenciais & Proteção Contra Timing Attacks

1. **Comparação Segura:** A verificação de senha utiliza a comparação segura do `bcryptjs`, evitando vazamento de informações por diferença de tempo de execução (*timing side-channel*).
2. **Proibição de Credenciais Padrão:** Graças ao fluxo de onboarding controlado de administrador único, nenhuma imagem, repositório ou script de seed contém senhas padrão de fábrica (`admin/admin` ou equivalentes).
3. **Rotação Segura de Segredos:** A troca de `JWT_SECRET` no ambiente de produção funciona como um mecanismo limpo de revogação global de sessões em caso de suspeita de exposição de dispositivo administrativo.

---

## 17. Hardening de Infraestrutura, Proxy & Segregação de Ambientes

A segurança da aplicação Node.js/React é complementada por controles rigorosos na camada de infraestrutura onde o **Dragon Play** opera.

### 17.1 Arquitetura de Segregação de Ambientes

| Dimensão | Desenvolvimento Local | Homologação / Staging | Produção (Cloud Enterprise) |
| :--- | :--- | :--- | :--- |
| **Banco de Dados** | SQLite (`better-sqlite3` em modo WAL) | PostgreSQL isolado ou SQLite dedicado | **PostgreSQL Cloud (`pg`)** com TLS e backups automatizados |
| **Cloudflare Turnstile** | Chaves de teste / modo dev controlado | Chaves de homologação | **Obrigatório (*fail-closed*)** com chaves de produção |
| **Cookies de Sessão** | `HttpOnly` (adaptado a `localhost`) | `HttpOnly` + `Secure` | **`HttpOnly` + `Secure` + `SameSite` restritivo** |
| **Cabeçalhos `helmet`** | Ativos (CSP ajustado ao HMR do Vite) | Ativos (política estrita) | **CSP estrito + HSTS prolongado + Anti-Clickjacking** |
| **CORS (`APP_ORIGIN`)** | Origem local explícita | Origem de staging explícita | **Exclusivamente o domínio HTTPS oficial de produção** |
| **Tratamento de Erros** | Detalhes completos para depuração | Logs detalhados + resposta controlada | **Respostas sanitizadas (zero stack traces / erros SQL)** |

### 17.2 Checklist de Hardening do Host & Reverse Proxy

- **Terminação TLS Moderna:** Reverse proxy configurado com certificados TLS válidos renovados automaticamente, desabilitando protocolos obsoletos (SSLv3, TLS 1.0, TLS 1.1).
- **Exposição Mínima de Portas:** Apenas as portas HTTPS (443) e redirecionamento HTTP→HTTPS (80) expostas à internet pública; a porta interna do Express 5 e a porta do PostgreSQL permanecem estritamente em rede privada/loopback.
- **Cabeçalhos de Encaminhamento Sanitizados:** O reverse proxy sobrescreve/define corretamente `X-Forwarded-For` e `X-Forwarded-Proto`, alinhado exatamente ao valor numérico de **`TRUST_PROXY_HOPS`** configurado no Express 5.
- **Isolamento de Permissões de Processo:** O processo Node.js executa com usuário sem privilégios de superusuário (`non-root`), com permissão de leitura apenas sobre o código compilado e sem escrita em diretórios públicos estáticos.
- **Isolamento de Arquivos Sensíveis:** Qualquer arquivo `.env` ou arquivo SQLite (em deploys edge) possui permissões restritivas no sistema operacional e reside completamente fora do diretório servido como estático pelo servidor web.


---

## 18. Matriz de Conformidade OWASP ASVS (Referência de Engenharia)

Para além do OWASP Top 10, a postura defensiva do **Dragon Play** foi avaliada contra os domínios de controle do **OWASP ASVS (Application Security Verification Standard)** aplicáveis a aplicações administrativas críticas:

| Domínio OWASP ASVS | Objetivo de Verificação | Implementação Concreta no Dragon Play | Status |
| :--- | :--- | :--- | :---: |
| **V1 — Arquitetura & Threat Modeling** | Controles de segurança desenhados desde a arquitetura com modelagem de ameaças documentada. | Modelagem STRIDE documentada, separação de camadas HTTP/Domínio/Dados e isolamento do worker DNS. | ✅ Atendido |
| **V2 — Autenticação** | Proteção contra força bruta, hashing resistente e autenticação multifator. | `bcryptjs` com salt único, `express-rate-limit` (6/IP/15 min), **Cloudflare Turnstile** (*fail-closed*) e **2FA TOTP (`otplib`)** com *two-phase enrollment*. | ✅ Atendido |
| **V3 — Gestão de Sessão** | Tokens assinados, transporte seguro e encerramento limpo. | JWT assinado com chave de alta entropia, cookies `HttpOnly` + `Secure` + `SameSite`, expiração validada no servidor e limpeza explícita no logout. | ✅ Atendido |
| **V4 — Controle de Acesso** | Negação por padrão (*deny by default*) em recursos protegidos. | Middleware global de autenticação em todos os 8 módulos operacionais + modelo de administrador único com bloqueio definitivo pós-onboarding. | ✅ Atendido |
| **V5 — Validação & Sanitização** | Proteção completa contra injeção SQL, XSS e manipulação de payloads. | 100% de queries parametrizadas no Dual-DB (`better-sqlite3`/`pg`), validação estrita de schema/tipos no Express 5 e auto-escaping do React 19. | ✅ Atendido |
| **V6 — Criptografia Armazenada** | Segredos isolados e algoritmos modernos sem chaves hardcoded. | Segredos injetados exclusivamente via variáveis de ambiente fora do diretório público; zero credenciais ou chaves no código-fonte ou no bundle Vite. | ✅ Atendido |
| **V7 — Tratamento de Erros & Logs** | Logs úteis para auditoria sem vazar dados sensíveis ou stack traces. | Tratamento global de exceções no Express 5 com mensagens sanitizadas em produção e logs estruturados sem senhas/tokens. | ✅ Atendido |
| **V8 — Proteção de Dados** | Minimização de dados e proteção em trânsito/repouso. | TLS ponta a ponta, backups gerenciados em nuvem, política de sanitização absoluta no portfólio sob NDA. | ✅ Atendido |
| **V9 — Comunicações** | Uso exclusivo de HTTPS e proteção contra downgrade. | Reverse proxy com TLS moderno reforçado pelo cabeçalho **HSTS** via `helmet`. | ✅ Atendido |
| **V13 — Segurança de API** | Isolamento de origem, limites de requisição e cabeçalhos corretos. | `cors` restrito a `APP_ORIGIN`, `TRUST_PROXY_HOPS` calibrado, `helmet` (CSP, `X-Frame-Options`, `nosniff`) e códigos HTTP semânticos. | ✅ Atendido |
| **V14 — Configuração** | Ambiente de produção endurecido e dependências atualizadas. | Stack atualizada (React 19, Express 5, TypeScript 6, Vite 8), `Oxlint`, auditoria contínua de pacotes e segregação Dev/Staging/Prod. | ✅ Atendido |

---

## 19. Glossário de Segurança da Informação & Referências Cruzadas

- **2FA TOTP (Time-based One-Time Password):** Algoritmo padronizado pela RFC 6238 (`otplib`) que gera códigos temporários de 6 dígitos sincronizados pelo tempo a partir de um segredo compartilhado.
- **Cloudflare Turnstile:** Serviço moderno de verificação anti-bot que substitui CAPTCHAs invasivos por desafios invisíveis/não-intrusivos com validação criptográfica *server-side*.
- **CSP (Content Security Policy):** Cabeçalho HTTP gerenciado pelo `helmet` que instrui o navegador sobre quais origens de scripts, estilos e conexões são permitidas, mitigando ataques XSS.
- **Defense in Depth (Defesa em Profundidade):** Estratégia arquitetural que empilha múltiplas barreiras independentes de segurança (Proxy → Rate Limit → Turnstile → bcrypt → 2FA → JWT HttpOnly → CSP/CORS).
- **HSTS (HTTP Strict Transport Security):** Cabeçalho de resposta que obriga o navegador a se comunicar exclusivamente via HTTPS com o domínio da plataforma.
- **HttpOnly / Secure Cookie:** Flags de segurança que impedem o acesso ao cookie via JavaScript (`document.cookie`) e restringem seu envio apenas a conexões HTTPS criptografadas.
- **NDA (Non-Disclosure Agreement):** Contrato legal de sigilo que protege o código-fonte proprietário, credenciais, infraestrutura e dados do cliente contratante.
- **STRIDE:** Metodologia estruturada de modelagem de ameaças cobrindo *Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service* e *Elevation of Privilege*.
- **`TRUST_PROXY_HOPS`:** Parâmetro explícito no Express 5 que define exatamente quantos proxies reversos confiáveis precedem a aplicação, impedindo falsificação de IP via cabeçalho `X-Forwarded-For`.

### Navegação Relacionada
- Visão Geral, Módulos & Roadmap: [README.md](../README.md)
- Especificação Arquitetural, C4 & ADRs: [ARCHITECTURE.md](./ARCHITECTURE.md)
- Aviso Legal & Termos de NDA: [LICENSE-NDA.md](../LICENSE-NDA.md)


---

## 20. Especificação Técnica de Políticas CSP, CORS & Cabeçalhos HTTP

A configuração correta de cabeçalhos de segurança HTTP via **`helmet`** e **`cors`** é uma das defesas mais eficazes contra ataques baseados em navegador. Abaixo detalhamos a racionalidade técnica de cada diretiva aplicada ao **Dragon Play**.

### 20.1 Anatomia Conceitual da Content Security Policy (CSP)

Em uma SPA moderna que integra **React 19**, **Tailwind CSS v4**, **Recharts** (SVG), **Framer Motion** e **Cloudflare Turnstile**, uma CSP mal calibrada ou quebra a interface ou abre brechas excessivas (`unsafe-eval` / wildcards `*`). O **Dragon Play** aplica o princípio de **mínima permissão por diretiva**:

| Diretiva CSP | Escopo Permitido (Conceitual) | Finalidade de Segurança |
| :--- | :--- | :--- |
| `default-src` | `'self'` | Bloqueia por padrão qualquer recurso que não pertença à própria origem da aplicação. |
| `script-src` | `'self'` + origem oficial do widget **Cloudflare Turnstile** | Impede a injeção e execução de scripts arbitrários provenientes de domínios externos maliciosos. |
| `style-src` | `'self'` (+ suporte mínimo necessário ao CSS compilado do Tailwind v4) | Restringe folhas de estilo externas não autorizadas. |
| `img-src` | `'self'` + `data:` (necessário para renderização segura do QR Code 2FA em memória via `qrcode`) | Permite exibir o QR Code TOTP sem gravar arquivos em disco e bloqueia rastreadores externos. |
| `connect-src` | `'self'` + origem oficial da API configurada em `APP_ORIGIN` | Impede que um eventual script malicioso exfiltre dados do CRM ou financeiros para servidores externos. |
| `frame-src` | Origem oficial do desafio **Cloudflare Turnstile** | Permite apenas o iframe legítimo do Turnstile na tela de login. |
| `frame-ancestors` | `'none'` | Bloqueia completamente o embutimento do painel Dragon Play em iframes de terceiros (**Anti-Clickjacking**). |
| `object-src` | `'none'` | Desabilita plugins legados (`Flash`, `Java`, `ActiveX`). |
| `base-uri` | `'self'` | Previne ataques de *base-tag hijacking* que redirecionam URLs relativas. |
| `form-action` | `'self'` | Impede que formulários do painel sejam redirecionados para endpoints externos. |

### 20.2 Exemplo Conceitual de Cabeçalhos HTTP em Produção

```http
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; ...
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Access-Control-Allow-Origin: https://painel-exemplo.invalid
Access-Control-Allow-Credentials: true
Vary: Origin
```

> [!NOTE]
> Observe a ausência intencional do cabeçalho `X-Powered-By: Express`, removido pelo `helmet` para evitar *fingerprinting* trivial da stack de servidor por scanners automatizados.

### 20.3 Validação Dinâmica de Origem no Middleware `cors`

A política de CORS do **Dragon Play** segue três regras rígidas:
1. **Comparação Exata com `APP_ORIGIN`:** Apenas requisições cujo cabeçalho `Origin` corresponda exatamente ao domínio configurado em `APP_ORIGIN` recebem `Access-Control-Allow-Origin` e `Access-Control-Allow-Credentials: true`.
2. **Cabeçalho `Vary: Origin`:** Garante que caches intermediários ou CDNs nunca misturem respostas de origens diferentes.
3. **Recusa Explícita de Wildcard com Credenciais:** A combinação insegura `origin: '*'` com `credentials: true` é estritamente proibida no código de configuração.

---

## 21. Taxonomia de Eventos de Segurança & Trilha de Auditoria

Para detectar tentativas de intrusão rapidamente sem violar a privacidade nem expor segredos nos logs do servidor, o **Dragon Play** padroniza os eventos de segurança registrados pela camada de aplicação.

### 21.1 Catálogo de Eventos Monitoráveis

| Código do Evento | Severidade | Gatilho no Sistema | Campos Registrados | Campos Estritamente Omitidos |
| :--- | :---: | :--- | :--- | :--- |
| `AUTH_ONBOARDING_COMPLETED` | 🔵 Info | Criação do administrador único no primeiro boot. | `timestamp`, `clientIp`, `eventCode` | Senha em texto claro, hash bcrypt |
| `AUTH_ONBOARDING_BLOCKED` | 🟠 Alto | Tentativa de acionar onboarding após admin já existir. | `timestamp`, `clientIp`, `userAgent` | Payloads arbitrários não sanitizados |
| `AUTH_TURNSTILE_REJECTED` | 🟡 Médio | Token Turnstile ausente, expirado ou rejeitado pela Cloudflare. | `timestamp`, `clientIp`, `errorCodes` | `TURNSTILE_SECRET_KEY`, senha |
| `AUTH_RATE_LIMITED` | 🟠 Alto | IP atingiu o teto de 6 tentativas em 15 minutos (`429`). | `timestamp`, `clientIp`, `route`, `windowMs` | Credenciais enviadas na requisição |
| `AUTH_LOGIN_FAILED` | 🟡 Médio | Falha na verificação `bcryptjs` ou código 2FA TOTP inválido. | `timestamp`, `clientIp`, `stage` (`password`/`totp`) | Senha digitada, código TOTP, segredo TOTP |
| `AUTH_LOGIN_SUCCESS` | 🔵 Info | Autenticação completa concluída e cookie JWT emitido. | `timestamp`, `clientIp`, `totpUsed` | Token JWT, cookie bruto |
| `AUTH_2FA_ENROLLED` | 🔵 Info | Administrador confirmou e ativou 2FA TOTP em `Settings`. | `timestamp`, `clientIp`, `eventCode` | Segredo TOTP, Data URI do QR Code |
| `AUTH_2FA_DISABLED` | 🟠 Alto | Administrador desativou 2FA após reautenticação válida. | `timestamp`, `clientIp`, `eventCode` | Senha, segredo TOTP anterior |
| `AUTH_PASSWORD_CHANGED` | 🟠 Alto | Alteração bem-sucedida da senha administrativa. | `timestamp`, `clientIp`, `eventCode` | Senha antiga, senha nova, hash |
| `DNS_PROBE_ERROR` | ⚪ Baixo | Timeout ou falha de rede detectada pelo `dnsMonitorEngine`. | `timestamp`, `dnsEndpointId`, `diagnosticCode`, `latencyMs` | Headers sensíveis de infraestrutura |

### 21.2 Princípio de *Zero-Secret Logging*

Toda a camada de logging e tratamento global de erros do Express 5 obedece à regra de **Zero-Secret Logging**:
- Objetos de requisição (`req.body`, `req.headers.cookie`, `req.headers.authorization`) **nunca** são serializados integralmente para stdout/arquivos de log.
- Variáveis de ambiente (`process.env`) **nunca** são impressas em mensagens de erro de inicialização ou diagnóstico.
- Em ambiente `NODE_ENV=production`, erros inesperados geram um identificador de correlação (`requestId`) para rastreio interno no servidor, retornando ao cliente apenas uma mensagem genérica segura.


---

## 22. Runbook de Hardening para Implantação em Produção

Este procedimento em **7 fases** padroniza a entrada segura de uma instância do **Dragon Play** em ambiente de produção cloud, eliminando falhas clássicas de configuração (*OWASP A05 — Security Misconfiguration*).

### Fase 1 — Geração e Isolamento de Segredos
1. Gerar `JWT_SECRET` criptograficamente aleatório com no mínimo 256 bits de entropia (nunca reutilizar chaves de desenvolvimento ou strings previsíveis).
2. Provisionar credenciais exclusivas para o banco **PostgreSQL (`DATABASE_URL`)** com privilégios restritos apenas ao schema da aplicação (sem superusuário `postgres`).
3. Obter o par de chaves de produção no painel **Cloudflare Turnstile** (`VITE_TURNSTILE_SITE_KEY` pública para o build Vite 8 e `TURNSTILE_SECRET_KEY` privada para o backend Express 5), restringindo o widget exclusivamente ao hostname oficial de produção.
4. Injetar todas as variáveis sensíveis exclusivamente no gerenciador de segredos da plataforma, garantindo ausência absoluta de arquivos `.env` dentro da pasta pública estática.

### Fase 2 — Configuração do Reverse Proxy & `TRUST_PROXY_HOPS`
1. Habilitar terminação **HTTPS (TLS 1.2/1.3)** com renovação automática de certificado e redirecionamento forçado de HTTP (80) para HTTPS (443).
2. Confirmar o número exato de proxies confiáveis entre a internet e o processo Express 5 (ex.: `1` para Nginx/Load Balancer direto; `2` para CDN + Reverse Proxy) e configurar `TRUST_PROXY_HOPS` com esse valor inteiro exato.
3. Garantir que a porta interna do servidor Node.js não esteja acessível diretamente pela internet pública, aceitando tráfego apenas do reverse proxy.

### Fase 3 — Validação de `APP_ORIGIN` & Cabeçalhos `helmet`
1. Configurar `APP_ORIGIN` exatamente igual à URL HTTPS oficial do painel (sem barras extras e sem wildcards).
2. Validar no ambiente `NODE_ENV=production` que `helmet` está aplicando `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options: nosniff` e removendo `X-Powered-By`.

### Fase 4 — Primeiro Boot & Onboarding Controlado do Administrador Único
1. Subir a aplicação e confirmar nos logs estruturados a ativação do motor PostgreSQL (`pg`), a aplicação limpa do schema/índices e o boot do `dnsWorker`.
2. Acessar imediatamente a tela de onboarding inicial via HTTPS e cadastrar o **administrador único** com senha longa e única (armazenada exclusivamente como hash `bcryptjs`).
3. Verificar que qualquer tentativa subsequente de acessar o fluxo de onboarding é rejeitada permanentemente pelo servidor.

### Fase 5 — Ativação Obrigatória do 2FA TOTP em `Settings`
1. Autenticar-se no painel através do fluxo completo (**Cloudflare Turnstile + credenciais**).
2. Navegar até o módulo `Settings`, iniciar a ativação do **2FA TOTP** e escanear o QR Code (`qrcode`) gerado em memória usando um aplicativo autenticador confiável.
3. Confirmar o código de 6 dígitos (`otplib`) para concluir o *Two-Phase Enrollment*, encerrar a sessão e testar um novo login completo exigindo o segundo fator.

### Fase 6 — Smoke Tests de Segurança Pós-Deploy
1. **Teste de Rate Limit:** Confirmar que a partir da 7ª tentativa falha em 15 minutos a API retorna HTTP `429 Too Many Requests` para o IP real do testador.
2. **Teste de Turnstile Fail-Closed:** Confirmar que requisições de login sem `turnstileToken` válido são rejeitadas com HTTP `403` antes de consultar o banco.
3. **Teste de Cookie `HttpOnly`:** Confirmar no DevTools do navegador que o cookie de sessão possui `HttpOnly`, `Secure` e `SameSite` ativos e que `document.cookie` não expõe o JWT.
4. **Teste de Isolamento Estático:** Confirmar que solicitações diretas para `/.env` ou caminhos fora da pasta pública retornam `404`.

### Fase 7 — Ativação de Backups & Rotina Contínua
1. Confirmar agendamento ativo de snapshots automáticos do PostgreSQL em nuvem com retenção definida.
2. Incorporar a instância no calendário de auditoria periódica de dependências (`npm audit`) e revisão de logs de segurança.

---

## 23. Análise de Superfície de Ataque por Módulo

Cada um dos 8 módulos do **Dragon Play** manipula ativos distintos e possui vetores específicos de risco. A matriz abaixo demonstra como os controles de segurança se aplicam de forma granular a cada domínio:

| Módulo | Ativos Sensíveis Manipulados | Vetores Principais de Ameaça | Controles Específicos Aplicados |
| :--- | :--- | :--- | :--- |
| **1. Dashboard Overview** | Receita consolidada, margem líquida, contagem de clientes e saúde de DNS. | Acesso não autorizado a métricas estratégicas; exfiltração via CORS/XSS. | `AuthGuard` JWT `HttpOnly` obrigatório; `cors` restrito a `APP_ORIGIN`; agregação SQL segura sem vazar registros individuais desnecessários. |
| **2. Clients (CRM)** | Dados cadastrais de assinantes, planos, valores e datas de vencimento. | SQL Injection em filtros de busca; XSS armazenado em nomes/observações; adulteração de datas/valores. | Queries 100% parametrizadas no Dual-DB; validação rigorosa de tipos/valores no Express 5; auto-escaping nativo do React 19. |
| **3. DNS Monitor & `DnsHistoryModal`** | Domínios/hosts da operação e histórico completo de latência e quedas. | SSRF via cadastro de alvos internos; DoS por alvos lentos (Slowloris); poluição de memória. | Acesso restrito ao admin único com 2FA; validação de formato de host; timeouts rígidos no Axios; *overlap guard* no `dnsWorker`. |
| **4. Servers** | Inventário de nós, regiões, capacidades e custos mensais. | Exclusão acidental/maliciosa corrompendo integridade do CRM; manipulação de capacidade negativa. | Integridade referencial SQL bloqueando exclusão de servidor com clientes ativos; validação de `max_capacity > 0`. |
| **5. Apps** | Versões homologadas e códigos de distribuição de aplicativos clientes. | Adulteração de links/códigos de distribuição (supply chain de suporte); *Reverse Tabnabbing*. | Acesso autenticado com 2FA; validação de URLs/campos; atributos `rel="noopener noreferrer"` em referências externas. |
| **6. Expenses** | Fluxo de caixa, despesas fixas/variáveis e categorias financeiras. | Injeção em filtros de data/categoria; manipulação de valores negativos distorcendo margem líquida. | Consultas parametrizadas; validação estrita de valores monetários positivos e datas ISO-8601 UTC. |
| **7. Calendar** | Projeção consolidada de vencimentos de clientes e contas a pagar. | Exposição de agenda financeira sem sessão; erros de fuso horário gerando cobranças indevidas. | Endpoint protegido por JWT `HttpOnly`; padronização estrita em UTC na API com validação de intervalo de datas. |
| **8. Settings** | Conta do administrador único, senha (`bcryptjs`), segredo 2FA TOTP (`otplib`) e política de sessão. | *Account Takeover*, re-onboarding malicioso, *lockout* acidental no 2FA, exposição de QR Code em disco. | Bloqueio definitivo pós-onboarding; revalidação de senha/TOTP em ações críticas; *two-phase enrollment*; QR Code gerado exclusivamente em memória. |


---

## 24. Política de Gestão de Vulnerabilidades & Ciclo de Patching

Em um ecossistema em **produção ativa com evolução contínua**, a gestão disciplinada de vulnerabilidades em dependências (npm / Node.js / Runtime) é essencial para manter a postura defensiva intacta ao longo do tempo.

### 24.1 SLAs Internos de Remediação por Severidade (CVSS)

| Severidade | Faixa CVSS | Exemplos Relevantes para a Stack | Janela Alvo de Remediação | Ação Operacional |
| :--- | :---: | :--- | :---: | :--- |
| **🔴 Crítica** | `9.0 – 10.0` | Bypass de autenticação, RCE em middleware Express, falha grave em validação JWT ou driver SQL. | **Imediata (< 24h)** | Patch emergencial, validação de segurança, deploy imediato e rotação de `JWT_SECRET` se aplicável. |
| **🟠 Alta** | `7.0 – 8.9` | XSS em biblioteca de UI, DoS em parser HTTP/JSON, falha de validação de cabeçalhos ou SSRF em cliente HTTP. | **Prioritária (< 72h)** | Atualização controlada da dependência, testes de regressão e deploy em janela prioritária. |
| **🟡 Média** | `4.0 – 6.9` | Vulnerabilidades em dependências transitivas com exploração condicionada ou impacto limitado. | **Ciclo Regular (7–14 dias)** | Incorporada à próxima release evolutiva após verificação com Oxlint e TypeScript 6. |
| **🔵 Baixa** | `0.1 – 3.9` | Alertas informativos ou falhas em ferramentas exclusivas de desenvolvimento/build sem exposição em produção. | **Manutenção Programada (30 dias)** | Atualização em lote durante a rotina periódica de higiene de dependências. |

### 24.2 Fluxo de Triagem & Aplicação de Patches

```mermaid
flowchart LR
    Scan["1. Auditoria Periodica\n(npm audit + Advisories)"]
    Triage["2. Triagem de Explorabilidade\n(Runtime Prod vs Dev-Only)"]
    Patch["3. Atualizacao Controlada\n(Lockfile Deterministico)"]
    Verify["4. Validacao Completa\n(Oxlint + TS 6 + Dual-DB + Auth)"]
    Release["5. Deploy Seguro\n(Smoke Tests + Monitoramento)"]

    Scan --> Triage --> Patch --> Verify --> Release
```

1. **Triagem Contextual:** Nem todo alerta de scanner possui o mesmo impacto real; diferencia-se rigorosamente vulnerabilidades em código executável de produção (Express 5, `pg`, `better-sqlite3`, `bcryptjs`, `otplib`, `axios`) de ferramentas exclusivas de desenvolvimento.
2. **Builds Determinísticos:** Atualizações preservam integridade de lockfiles e passam integralmente por **Oxlint**, compilação **TypeScript 6** e build **Vite 8** antes da publicação.

---

## 25. Security PR Review Checklist (Revisão de Código Segura)

Toda alteração relevante no código do **Dragon Play** durante a manutenção evolutiva passa por uma revisão orientada a segurança cobrindo os seguintes domínios:

### 25.1 Autenticação, Sessão & 2FA
- [ ] Nenhuma rota administrativa nova foi exposta sem o middleware global de autenticação JWT.
- [ ] Nenhum token JWT, segredo TOTP ou hash `bcryptjs` foi retornado em respostas JSON de leitura ou gravado em `localStorage`/`sessionStorage`.
- [ ] Fluxos de login e alteração de credenciais preservam a exigência de **Cloudflare Turnstile** em produção e o limite do **`express-rate-limit`**.
- [ ] Ações sensíveis em `Settings` (troca de senha, alteração de 2FA) continuam exigindo revalidação de credenciais.
- [ ] O bloqueio permanente do onboarding de administrador único permanece inalterado.

### 25.2 Banco de Dados Dual-DB & Integridade
- [ ] 100% das novas queries em `better-sqlite3` e `pg` utilizam parâmetros vinculados (zero interpolação de variáveis em strings SQL).
- [ ] Novas entradas de formulário possuem validação estrita de tipo, faixa numérica e tamanho máximo no backend Express 5.
- [ ] Nenhuma operação destrutiva ignora validações de integridade referencial (ex.: exclusão de servidor com assinantes ativos).

### 25.3 Rede, Proxy, Cabeçalhos & Worker DNS
- [ ] `TRUST_PROXY_HOPS` e `APP_ORIGIN` continuam sendo lidos de forma estrita sem fallback permissivo em produção.
- [ ] Nenhuma diretiva de `helmet` (CSP, HSTS, `frame-ancestors`) foi enfraquecida sem justificativa arquitetural documentada.
- [ ] Qualquer nova chamada externa no `dnsMonitorEngine` / Axios define timeout rígido e trata exceções isoladamente.

### 25.4 Frontend React 19 & Segredos
- [ ] Zero uso de `dangerouslySetInnerHTML` com conteúdo oriundo do usuário ou de respostas externas.
- [ ] Nenhuma variável privada recebeu o prefixo `VITE_` acidentalmente.
- [ ] Nenhum segredo, arquivo `.env` ou artefato de banco foi colocado na pasta pública compilada.

---

## 26. Matriz de Segregação de Responsabilidades de Segurança

A segurança em produção do **Dragon Play** resulta da coordenação clara entre cinco camadas independentes:

| Camada | Responsabilidade Primária de Segurança | O que NÃO Depende Apenas Dela |
| :--- | :--- | :--- |
| **1. Borda & Reverse Proxy** | Terminação TLS 1.2/1.3, redirecionamento HTTPS, proteção DDoS de rede e encaminhamento confiável de `X-Forwarded-For`. | Autenticação de domínio, validação de payload e proteção contra SQL Injection. |
| **2. Cloudflare Turnstile** | Barreira anti-bot inteligente no login administrativo com validação criptográfica *server-side*. | Rate-limiting local por IP e autenticação de segundo fator. |
| **3. Backend Express 5** | Pipeline `helmet` + `cors` (`APP_ORIGIN`) + `express-rate-limit` (`TRUST_PROXY_HOPS`) + `bcryptjs` + JWT `HttpOnly` + 2FA TOTP (`otplib`) + validação de schema. | Criptografia física de disco no provedor cloud. |
| **4. Camada Dual-Database** | Consultas parametrizadas, integridade referencial (`FOREIGN KEY`), transações ACID e isolamento de credenciais TLS (`pg`). | Sanitização de XSS na renderização HTML do navegador. |
| **5. Frontend React 19 (SPA)** | Auto-escaping JSX, ausência de tokens em `localStorage`, UX clara de 2FA/Turnstile e proteção de links externos. | Controle real de acesso (sempre reforçado autoritativamente pelo backend). |

---

## 27. Protocolo de Verificação *Zero-Leak* para Portfólio sob NDA

Antes de publicar ou atualizar qualquer arquivo neste repositório de documentação técnica, aplica-se o seguinte protocolo de auditoria contratual:

- [ ] **Zero Código Proprietário:** Confirmado que nenhum arquivo `.ts`, `.tsx`, `.js`, `.css` ou `.sql` real do projeto foi copiado para o repositório.
- [ ] **Zero Segredos ou Credenciais:** Confirmado que nenhuma chave `JWT_SECRET`, `TURNSTILE_SECRET_KEY`, `DATABASE_URL`, hash ou seed TOTP real aparece em texto ou exemplo.
- [ ] **Zero Infraestrutura Real:** Confirmado que nenhum IP real, domínio produtivo, hostname de servidor ou endpoint DNS real do contratante foi citado (todos os exemplos usam `.invalid` / nomes genéricos).
- [ ] **Zero Dados de Clientes (PII) ou Financeiros Reais:** Confirmado que todos os números em contratos conceituais e projeções de capacidade são estritamente ilustrativos.
- [ ] **Fidelidade Técnica:** Confirmado que a stack, os módulos, os padrões arquiteturais e os controles de segurança documentados refletem fielmente o trabalho real de engenharia entregue em produção.


---

## 28. Defesa do Pipeline de Entrada (*Request Hardening Deep-Dive*)

Além de autenticação, rate-limiting e proteção anti-bot, toda API exposta à internet precisa resistir a payloads malformados, abusivos ou estruturalmente hostis antes que cheguem aos serviços de domínio. O **Express 5** no **Dragon Play** aplica hardening sistemático na camada de entrada.

### 28.1 Controles de Parsing & Validação de Payload

1. **Limite Estrito de Tamanho de Corpo (`express.json`):**
   - O parser JSON aplica um teto reduzido de tamanho de payload (*body size limit*) adequado às operações de CRM, servidores, despesas e DNS.
   - Requisições excedentes são rejeitadas imediatamente com HTTP `413 Payload Too Large`, protegendo o heap do Node.js contra ataques de exaustão de memória.

2. **Validação de `Content-Type`:**
   - Rotas de mutação (`POST`, `PUT`, `PATCH`) esperam explicitamente `application/json`, rejeitando formatos inesperados que poderiam facilitar bypasses simples de CSRF baseados em formulários legados (`application/x-www-form-urlencoded` / `text/plain`).

3. **Prevenção contra *Mass Assignment* & *Prototype Pollution*:**
   - Os controllers extraem exclusivamente os campos explicitamente permitidos (*allow-list*) para cada DTO de domínio.
   - Chaves reservadas como `__proto__`, `constructor` e `prototype` nunca são mescladas cegamente em objetos de domínio ou opções de banco de dados.
   - Campos privilegiados (como `id`, `created_at`, `password_hash`, `totp_enabled`) são controlados estritamente pela camada de serviço e ignorados se enviados indevidamente pelo cliente.

4. **Limitação de Parâmetros de Paginação & Filtros:**
   - Parâmetros numéricos de query string (como `page`, `pageSize` no **`DnsHistoryModal`** ou filtros de janela no **`Calendar`**) passam por coerção e *clamping* rigorosos (ex.: `pageSize` limitado a um teto seguro).
   - Isso impede que uma requisição solicitando `pageSize=9999999` force uma varredura massiva de `dns_history` e degrade a memória do servidor.

5. **Tratamento Global de Erros Assíncronos (Express 5):**
   - Graças ao suporte nativo do **Express 5** a rejeições de `Promise`, qualquer exceção assíncrona em rotas ou serviços é capturada automaticamente pelo middleware global de erro.
   - Em `NODE_ENV=production`, erros inesperados jamais retornam stack traces, caminhos de arquivos do servidor, nomes de tabelas SQL ou mensagens internas dos drivers `pg` / `better-sqlite3`.

---

## 29. Hardening Específico da Camada Dual-Database (PostgreSQL & SQLite)

A segurança dos dados não termina na parametrização de queries. Ambos os motores suportados pela camada Dual-Database recebem configurações defensivas dedicadas:

### 29.1 Hardening do PostgreSQL (`pg` em Produção Cloud)

| Controle | Configuração Recomendada & Aplicada | Risco Mitigado |
| :--- | :--- | :--- |
| **Princípio do Menor Privilégio** | Usuário de banco dedicado à aplicação com permissões restritas apenas ao schema/tabelas do Dragon Play (sem `SUPERUSER`, sem `CREATEROLE`). | Limita o raio de impacto caso ocorra comprometimento de credencial de banco. |
| **Criptografia de Transporte (TLS)** | Conexões do pool `pg` estabelecidas sobre SSL/TLS exigido pelo provedor cloud. | Impede interceptação de dados de CRM, financeiro e hashes em trânsito interno/externo. |
| **Isolamento de Rede** | Instância PostgreSQL acessível apenas via rede privada ou lista branca restrita de IPs do host de aplicação. | Elimina exposição direta da porta `5432` à internet pública. |
| **Timeouts de Statement & Conexão** | Limites configurados no pool `pg` evitando que consultas travadas esgotem todas as conexões disponíveis. | Previne negação de serviço indireta na camada de persistência. |
| **Sanitização de Erros SQL** | Códigos de erro do PostgreSQL (ex.: `23505` violação de unicidade, `23503` chave estrangeira) são traduzidos para erros de domínio (`409 Conflict`), sem expor nomes internos de constraints ao cliente. | Evita *schema enumeration* por atacantes. |

### 29.2 Hardening do SQLite (`better-sqlite3` em Modo Local / Edge)

| Controle | Configuração Aplicada | Risco Mitigado |
| :--- | :--- | :--- |
| **Localização Fora da Raiz Pública** | Arquivo `.sqlite` (e arquivos auxiliares `-wal` / `-shm`) gravados estritamente em diretório privado isolado da pasta `dist/`. | Impede download direto do banco de dados inteiro via HTTP. |
| **Integridade Referencial Ativa** | `PRAGMA foreign_keys = ON` aplicado em toda inicialização de conexão. | Garante que exclusões ou mutações inválidas não corrompam relações entre servidores, apps e clientes. |
| **Modo WAL + `busy_timeout`** | `PRAGMA journal_mode = WAL` + `PRAGMA busy_timeout = 5000`. | Mitiga contenção e falhas de disponibilidade causadas por escritas simultâneas do `dnsWorker`. |
| **Permissões de Sistema de Arquivos** | Permissão restrita apenas ao usuário de execução do processo Node.js (`chmod 600` em ambientes Unix). | Impede leitura indevida por outros processos locais do host. |
| **Verificação de Integridade** | Rotina periódica de `PRAGMA integrity_check` durante ciclos de backup. | Detecção precoce de corrupção silenciosa em disco. |

---

## 30. Exercícios de Segurança & *Tabletop Drills* Operacionais

Para manter a prontidão de resposta a incidentes afiada ao longo da manutenção evolutiva, o playbook do **Dragon Play** contempla três exercícios periódicos de simulação (*tabletop drills*):

### Drill 1 — Suspeita de Comprometimento de Sessão Administrativa
- **Cenário:** Um dispositivo previamente autenticado do administrador é perdido ou suspeito de comprometimento.
- **Sequência de Resposta Verificada:**
  1. Rotacionar imediatamente a variável `JWT_SECRET` no cofre de produção e reiniciar o processo Express 5 — invalidando instantaneamente 100% dos cookies `HttpOnly` ativos.
  2. Autenticar em dispositivo limpo (passando por Turnstile + 2FA TOTP) e alterar a senha administrativa em `Settings` (gerando novo hash `bcryptjs`).
  3. Revisar os logs recentes de eventos `AUTH_LOGIN_SUCCESS` e `AUTH_LOGIN_FAILED` para confirmar ausência de acessos indevidos.

### Drill 2 — Pico Anômalo de Tentativas Automatizadas no Login
- **Cenário:** Logs apontam dezenas de eventos `AUTH_TURNSTILE_REJECTED` e `AUTH_RATE_LIMITED` (`429`) em poucos minutos.
- **Sequência de Resposta Verificada:**
  1. Confirmar nos logs que o `express-rate-limit` está contabilizando os IPs reais corretos (validando `TRUST_PROXY_HOPS`).
  2. Confirmar que nenhuma requisição rejeitada pelo Turnstile ou pelo rate-limit chegou à etapa de verificação `bcryptjs`.
  3. Caso necessário, elevar temporariamente o nível de desafio na borda Cloudflare sem impactar a operação dos usuários já autenticados.

### Drill 3 — Perda do Dispositivo Autenticador 2FA TOTP
- **Cenário:** O administrador troca ou perde o smartphone contendo o aplicativo autenticador TOTP.
- **Sequência de Resposta Verificada:**
  1. Como a arquitetura proíbe intencionalmente *backdoors* ou links inseguros de "desativar 2FA por e-mail" na API pública, a recuperação ocorre via procedimento administrativo auditado diretamente no ambiente protegido de produção.
  2. Após o reset controlado da flag `totp_enabled` no banco de dados, o administrador autentica imediatamente e realiza novo *Two-Phase Enrollment* gerando novo segredo TOTP e novo QR Code em `Settings`.

---

## 31. Declaração de Postura Contínua de Segurança & NDA

A arquitetura de segurança do **Dragon Play** combina **controles modernos verificáveis** (Cloudflare Turnstile, JWT `HttpOnly`/`Secure`, `bcryptjs`, 2FA TOTP `otplib`/`qrcode`, `helmet` CSP/HSTS, `cors` `APP_ORIGIN`, `express-rate-limit` 6/15min, `TRUST_PROXY_HOPS` e queries 100% parametrizadas Dual-DB) com **governança rigorosa de sigilo contratual (Freelance NDA)**.

Toda evolução futura da plataforma permanece vinculada aos mesmos padrões de *Security by Design*, *Fail-Closed* e *Zero-Leak Documentation*.


---

## 32. *Release Security Gate* — Matriz de Aprovação de Segurança Pré-Release

Nenhuma versão evolutiva do **Dragon Play** é promovida para produção sem atravessar os cinco *Security Gates* obrigatórios abaixo. Caso qualquer critério bloqueante falhe, o deploy é automaticamente interrompido até a remediação completa.

```mermaid
flowchart TD
    PR["Alteracao Candidata a Release\n(Manutencao Evolutiva)"]
    G1["Gate 1: SAST & Tipagem\n(Oxlint + TypeScript 6 + npm audit)"]
    G2["Gate 2: Auth, Turnstile & 2FA\n(Rate Limit 6/15min + TOTP + Cookies HttpOnly)"]
    G3["Gate 3: Dual-DB & Injecao\n(100% SQL Parametrizado + Foreign Keys)"]
    G4["Gate 4: Proxy, CORS & Headers\n(TRUST_PROXY_HOPS + APP_ORIGIN + Helmet CSP/HSTS)"]
    G5["Gate 5: Segredos & NDA\n(Zero Secrets no Bundle + Zero-Leak Docs)"]
    OK["Aprovado para Deploy em Producao"]
    Block["Release Bloqueada\n(Correcao Obrigatoria)"]

    PR --> G1
    G1 -->|"Pass"| G2
    G1 -->|"Fail"| Block
    G2 -->|"Pass"| G3
    G2 -->|"Fail"| Block
    G3 -->|"Pass"| G4
    G3 -->|"Fail"| Block
    G4 -->|"Pass"| G5
    G4 -->|"Fail"| Block
    G5 -->|"Pass"| OK
    G5 -->|"Fail"| Block
```

### Gate 1 — Análise Estática, Tipagem & Dependências
- Execução limpa do **Oxlint** com zero erros de segurança ou qualidade.
- Compilação estrita do **TypeScript 6** (frontend e backend) sem supressões inseguras.
- Verificação de dependências (`npm audit`) sem vulnerabilidades Críticas ou Altas exploráveis em produção.
- Build **Vite 8** validado confirmando ausência de source maps privados ou variáveis secretas no diretório `dist/`.

### Gate 2 — Identidade, Autenticação, Turnstile & 2FA TOTP
- Confirmação de que o **Cloudflare Turnstile** opera em modo *fail-closed* quando `NODE_ENV=production`.
- Confirmação de que o **`express-rate-limit`** bloqueia a partir da 7ª tentativa em 15 minutos por IP real.
- Validação do hashing **`bcryptjs`** sem exposição de hashes ou senhas em logs.
- Validação do fluxo **2FA TOTP (`otplib` + `qrcode`)** em duas etapas no módulo `Settings`.
- Confirmação de que o endpoint de onboarding de administrador único permanece permanentemente bloqueado após provisionamento.

### Gate 3 — Persistência Dual-Database & Proteção contra Injeção
- Revisão de todas as queries novas ou modificadas garantindo 100% de parametrização em `better-sqlite3` e `pg`.
- Confirmação de `PRAGMA foreign_keys = ON` e modo WAL no SQLite local/edge.
- Confirmação de TLS ativo e privilégios mínimos na conexão PostgreSQL de produção.
- Validação de sanitização de erros SQL em respostas HTTP `4xx`/`5xx`.

### Gate 4 — Hardening de Rede, Reverse Proxy & Cabeçalhos HTTP
- Confirmação do valor numérico exato de **`TRUST_PROXY_HOPS`** no ambiente alvo.
- Validação de **`APP_ORIGIN`** exato no middleware **`cors`** com `credentials: true`.
- Confirmação de todos os cabeçalhos **`helmet`** (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`) e remoção de `X-Powered-By`.
- Verificação dos timeouts rígidos do **Axios** e do *overlap guard* no `dnsWorker`.

### Gate 5 — Isolamento de Segredos & Conformidade NDA
- Confirmação de que nenhum arquivo `.env`, chave privada ou arquivo SQLite reside dentro da pasta pública servida pelo Express/proxy.
- Confirmação de que qualquer atualização documental neste repositório de portfólio respeita integralmente o protocolo *Zero-Leak* sob NDA.

---

## 33. Referência Técnica de Bibliotecas & Controles de Segurança

Esta seção consolida o papel exato de cada componente de segurança da stack do **Dragon Play** e as armadilhas clássicas explicitamente evitadas na implementação.

### 33.1 `helmet` (Hardening de Cabeçalhos HTTP)
- **Papel:** Protege a SPA e a API contra XSS, clickjacking, MIME sniffing e downgrade HTTPS.
- **Armadilha Evitada:** Deixar a CSP padrão desabilitada ou usar `'unsafe-eval'` globalmente; no Dragon Play a CSP é ajustada precisamente para suportar a SPA e o widget do Cloudflare Turnstile mantendo bloqueio estrito de origens desconhecidas.

### 33.2 `cors` (Isolamento Cross-Origin)
- **Papel:** Garante que apenas o frontend legítimo definido em `APP_ORIGIN` consiga realizar chamadas autenticadas com cookies para a API.
- **Armadilha Evitada:** Refletir cegamente o cabeçalho `Origin` da requisição ou combinar `origin: '*'` com `credentials: true`.

### 33.3 `express-rate-limit` + `TRUST_PROXY_HOPS`
- **Papel:** Limita tentativas de autenticação a **6 por IP a cada 15 minutos**, freando força bruta e *credential stuffing*.
- **Armadilha Evitada:** Configurar `trust proxy = true` (booleano aberto), que permitiria falsificação trivial de `X-Forwarded-For` para contornar o limite.

### 33.4 Cloudflare Turnstile
- **Papel:** Filtra tráfego automatizado de bots no login com verificação criptográfica *server-side*.
- **Armadilha Evitada:** Validar o Turnstile apenas no frontend ou degradar silenciosamente para *fail-open* quando a chave secreta estiver ausente em produção.

### 33.5 `bcryptjs`
- **Papel:** Armazenamento irreversível da senha administrativa com *salt* aleatório por registro.
- **Armadilha Evitada:** Usar hashes rápidos (SHA-256/MD5) vulneráveis a ataques de GPU ou esquecer de validar a senha atual ao trocar credenciais em `Settings`.

### 33.6 JWT em Cookies `HttpOnly` / `Secure`
- **Papel:** Transporte seguro de sessão autenticada sem exposição ao runtime JavaScript do navegador.
- **Armadilha Evitada:** Armazenar JWT em `localStorage`, aceitar algoritmo `none` na verificação ou omitir a flag `Secure` em produção HTTPS.

### 33.7 `otplib` + `qrcode` (2FA TOTP — RFC 6238)
- **Papel:** Segundo fator de autenticação resistente a phishing de senha simples e reutilização de credenciais vazadas.
- **Armadilha Evitada:** Ativar o 2FA antes de confirmar um código válido (*lockout* acidental) ou salvar arquivos PNG de QR Code em pastas públicas do servidor.

### 33.8 Queries Parametrizadas (`better-sqlite3` & `pg`)
- **Papel:** Blindagem estrutural contra SQL Injection em todos os filtros, buscas e mutações dos 8 módulos.
- **Armadilha Evitada:** Concatenação de variáveis de busca ou ordenação diretamente em strings SQL.


---

## 34. Arquitetura de Logs de Auditoria, Correlação & Prevenção contra *Log Injection*

Um sistema de segurança maduro depende de logs confiáveis que permitam reconstruir eventos críticos sem criar um novo vetor de vazamento de dados ou adulteração de trilhas.

### 34.1 Formato Conceitual de Evento Estruturado de Segurança

Todos os eventos relevantes de autenticação e proteção de borda seguem uma estrutura JSON previsível, facilitando busca, filtragem e correlação por `requestId`:

```json
{
  "timestamp": "2026-12-29T15:12:44.102Z",
  "level": "WARN",
  "category": "SECURITY_AUTH",
  "eventCode": "AUTH_RATE_LIMITED",
  "requestId": "req_01JXYZ998877",
  "clientIp": "203.0.113.42",
  "method": "POST",
  "path": "/api/auth/login",
  "statusCode": 429,
  "meta": {
    "windowMinutes": 15,
    "maxAttempts": 6,
    "trustProxyHops": 1
  }
}
```

*(Nota: O endereço `203.0.113.42` pertence ao bloco reservado RFC 5737 `TEST-NET-3`, utilizado estritamente para documentação.)*

### 34.2 Regras de Higiene & Proteção contra *Log Injection*

1. **Sanitização de Caracteres de Controle (CRLF Injection):** Entradas externas eventualmente refletidas em metadados de log (como identificadores de rota ou `User-Agent`) têm quebras de linha (`\r`, `\n`) e caracteres de controle neutralizados pela serialização JSON estruturada, impedindo que um atacante forje entradas falsas de log.
2. **Redação Estrita (*Allow-List* de Campos):** O logger de segurança registra exclusivamente campos explicitamente permitidos — nunca realiza *dump* completo de `req.body`, `req.headers.cookie` ou `process.env`.
3. **Correlação Sem Exposição:** O `requestId` retornado no envelope de erro HTTP `500` permite localizar instantaneamente o erro real nos logs internos do servidor sem expor stack traces ou queries SQL ao navegador.
4. **Retenção Equilibrada:** Logs de segurança mantêm janela suficiente para análise pós-incidente e revisão periódica, enquanto dados efêmeros e históricos antigos respeitam políticas de rotação para evitar esgotamento de disco.

---

## 35. Segurança no Ciclo de Vida de Desenvolvimento (*Secure SDLC*)

No **Dragon Play**, a segurança acompanha todas as fases do ciclo contínuo de engenharia:

| Fase do SDLC | Atividades de Segurança Executadas | Artefato / Resultado |
| :--- | :--- | :--- |
| **1. Design & Arquitetura** | Modelagem STRIDE, definição de fronteiras de confiança, avaliação de ADRs de segurança (ADR-005, ADR-006, ADR-008). | Arquitetura *Defense in Depth* documentada. |
| **2. Desenvolvimento** | Tipagem estrita TypeScript 6, queries 100% parametrizadas, auto-escaping React 19, proibição de tokens em `localStorage`. | Código limpo e resistente a injeção e XSS. |
| **3. Análise Estática & Build** | **Oxlint**, `tsc --noEmit`, auditoria `npm audit`, build **Vite 8** validado sem variáveis privadas. | Artefatos reproduzíveis e livres de segredos. |
| **4. Implantação (Deploy)** | Validação *fail-fast* de `JWT_SECRET`, `APP_ORIGIN`, `TRUST_PROXY_HOPS` e Turnstile; terminação TLS + `helmet`. | Ambiente de produção endurecido por padrão. |
| **5. Operação Contínua** | Monitoramento de logs de autenticação, backups criptografados, *tabletop drills* e patching segundo SLA CVSS. | Resiliência sustentada 24/7 em produção. |
| **6. Portfólio sob NDA** | Aplicação do protocolo *Zero-Leak* antes de qualquer publicação documental. | Conformidade contratual e ética profissional absolutas. |

---

*Documento mantido sob revisão contínua conforme a evolução do ecossistema Dragon Play em produção.*


---

## 36. Matriz de Validação *Fail-Fast* de Variáveis de Segurança no Startup

Para eliminar o risco de a aplicação subir em produção com uma configuração parcialmente insegura (*OWASP A05*), o boot do **Express 5** valida explicitamente as variáveis críticas de segurança antes de abrir a porta HTTP:

### 36.1 Regras de Validação no Boot (`NODE_ENV=production`)

1. **`JWT_SECRET`**
   - **Verificação:** Deve estar presente, não vazia e atender ao comprimento mínimo seguro de entropia.
   - **Ação em Caso de Falha:** Processo encerra imediatamente (*exit non-zero*) com mensagem de erro indicando ausência de segredo (sem imprimir nenhum valor).

2. **`APP_ORIGIN`**
   - **Verificação:** Deve ser uma URL válida (`https://...`) sem wildcard (`*`).
   - **Ação em Caso de Falha:** Processo recusa inicializar em produção para evitar CORS permissivo ou bloqueio inesperado de sessões legítimas.

3. **`TRUST_PROXY_HOPS`**
   - **Verificação:** Deve ser um número inteiro não negativo válido correspondente à topologia real do reverse proxy.
   - **Ação em Caso de Falha:** Processo rejeita valores inválidos/booleanos abertos para proteger a integridade do `express-rate-limit`.

4. **`TURNSTILE_SECRET_KEY`**
   - **Verificação:** Presença obrigatória em produção para sustentar a política *fail-closed* do Cloudflare Turnstile.
   - **Ação em Caso de Falha:** Bloqueia autenticação ou impede subida insegura em produção.

5. **`DATABASE_URL` (Modo Cloud)**
   - **Verificação:** Quando fornecida, valida conectividade inicial do pool `pg` antes de registrar o agendador `node-cron` do `dnsWorker`.
   - **Ação em Caso de Falha:** Log estruturado sanitizado (sem imprimir a string de conexão contendo senha) e falha limpa de inicialização.

6. **Isolamento de Diretório Público**
   - **Verificação:** Caminho de arquivos estáticos aponta estritamente para o diretório compilado do frontend (`dist/`), garantindo separação física de arquivos `.env`, logs e storage SQLite.
