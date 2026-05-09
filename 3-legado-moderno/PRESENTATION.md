# Flash-Palestra: COBOL de 15k Linhas Convivendo com React

**Duração:** 5 minutos
**Público:** Desenvolvedores (todos os níveis)
**Contexto:** Recrutamento técnico
**Objetivo:** Mostrar a escala da migração incremental + "Aprenda engenharia de verdade"

---

## Slide 1 — TÍTULO

### COBOL DE 15K LINHAS
**Convivendo com React**

**Engenharia Incremental em Escala Industrial**

> 🎤 **Script:**
> COBOL de 15 mil linhas por arquivo rodando lado a lado com React moderno. Isso não é migração de fim de semana. É engenharia incremental em escala industrial. Vou mostrar os números.

---

## Slide 2 — O LEGADO

### 30+ ANOS DE CÓDIGO

**O que herdamos:**
- **COBOL:** 15.000+ linhas por arquivo
- **Java:** 30+ anos de evolução
- **DB2:** 12.814 tabelas mapeadas
- **ExtJS:** 259 telas legadas
- **Monolito:** Sistema único 24/7
- **0 downtime:** Não pode parar

> 🎤 **Script:**
> 30 anos de código rodando. COBOL com 15 mil linhas por arquivo. Java de três décadas. DB2 com 12.814 tabelas. ExtJS com 259 telas. Monolito rodando 24/7 que não pode parar nem um segundo. Esse é o ponto de partida.

---

## Slide 3 — MIGRAÇÃO FRONTEND

### 259 TELAS EXTJS → REACT

**Números da migração:**
- **259 telas** ExtJS legadas
- **Framework:** ExtJS 4.x (2012)
- **Migração:** Incremental — tela por tela
- **Stack moderno:** React + Next.js + TypeScript
- **Convivência:** ExtJS + React no mesmo sistema
- **0 downtime:** Migração transparente ao usuário

**Status:**
- ExtJS ainda roda em produção
- React coexiste no mesmo runtime
- Roteamento híbrido gerencia ambos

> 🎤 **Script:**
> 259 telas ExtJS de 2012. Migrando pra React incrementalmente — tela por tela. ExtJS e React rodam *juntos* no mesmo sistema. Zero downtime. Usuário não percebe a migração acontecendo. Roteamento híbrido decide qual framework renderizar cada tela. Isso é engenharia.

---

## Slide 4 — MIGRAÇÃO BACKEND

### MONOLITO → 50+ MICROSERVIÇOS

**Arquitetura:**
- **Monolito legado:** Java 30+ anos
- **Microserviços:** 50+ serviços orquestrados
- **Stack moderno:** Python (FastAPI), NestJS, TypeScript
- **DB2 ativo:** 12.814 tabelas ainda em uso
- **Postgres novo:** Migração incremental de dados
- **Convivência:** Dual-database até completar migração

**Orquestração:**
- API Gateway gerencia tráfego
- Monolito serve chamadas legadas
- Microserviços capturam funcionalidades novas
- Sincronização bidirecional entre DBs

> 🎤 **Script:**
> Monolito Java de 30 anos virando 50 microserviços. Python com FastAPI, NestJS, TypeScript. DB2 com 12 mil tabelas ainda rodando. Postgres capturando dados novos. Dual-database — os dois bancos sincronizados bidirecionalmente. API Gateway roteia: legado pro monolito, novo pros microserviços. Migração sem parar o sistema.

---

## Slide 5 — DADOS EM ESCALA

### 12.814 TABELAS DB2 → POSTGRES

**Migração de dados:**
- **12.814 tabelas** DB2 mapeadas
- **30+ anos** de dados históricos
- **Migração:** Schema-by-schema incremental
- **ETL:** Pipeline automático de sincronização
- **Validação:** Checksums + testes de integridade
- **Rollback:** Dual-write permite voltar atrás

**Desafios:**
- COBOL lendo DB2 diretamente (15k linhas/arquivo)
- Triggers legados dependendo de campos específicos
- Stored procedures com lógica de negócio crítica
- Refatorar queries sem quebrar regras

> 🎤 **Script:**
> 12.814 tabelas DB2 migrando pra Postgres. 30 anos de dados históricos. Schema por schema, incremental. ETL automático sincronizando os dois bancos. Checksums pra garantir integridade. Dual-write — grava nos dois até confirmar. Tem COBOL lendo DB2 direto, triggers legados, stored procedures críticas. Refatorar sem quebrar nada. Isso é escala.

---

## Slide 6 — COEXISTÊNCIA TÉCNICA

### COBOL + REACT NO MESMO SISTEMA

**Como funciona:**

| Camada | Legado | Moderno | Convivência |
|--------|--------|---------|-------------|
| **Frontend** | ExtJS 259 telas | React + Next.js | Roteador híbrido |
| **Backend** | Java monolito | 50+ microserviços | API Gateway |
| **Database** | DB2 12.814 tabelas | Postgres | Dual-write ETL |
| **Lógica** | COBOL 15k linhas | Python + TypeScript | Wrappers/adapters |

**Padrões de migração:**
- Strangler Fig Pattern (substituição gradual)
- Anti-Corruption Layer (isolamento de legado)
- Feature Toggles (liga/desliga funcionalidades)
- Blue-Green Deployment (testa antes de ativar)

> 🎤 **Script:**
> Como COBOL e React convivem? Frontend: roteador híbrido decide ExtJS ou React. Backend: API Gateway roteia monolito ou microserviços. Database: dual-write sincroniza DB2 e Postgres. Lógica: wrappers adaptam COBOL pra Python. Padrões: Strangler Fig pra substituir gradual, Anti-Corruption Layer pra isolar legado, Feature Toggles pra ligar/desligar, Blue-Green pra testar antes de ativar. Engenharia de verdade.

---

## Slide 7 — RESUMO DA MIGRAÇÃO

### NÚMEROS DA TRANSFORMAÇÃO

| Métrica | Legado | Moderno | Status |
|---------|--------|---------|--------|
| Frontend | **259 telas ExtJS** | React + Next.js | Incremental |
| Backend | **Monolito Java 30+ anos** | 50+ microserviços | Coexistindo |
| Database | **12.814 tabelas DB2** | Postgres | Dual-write |
| COBOL | **15.000+ linhas/arquivo** | Wrappers Python | Refatorando |
| Downtime | **0 segundos** | 0 segundos | SLA mantido |
| Usuários impactados | **0** | 0 | Transparente |

**Aprendizados:**
- Migração incremental > Big Bang
- Dual-write > Parar pra migrar
- Feature Toggles > Deploy arriscado
- Monitoramento > Esperança

> 🎤 **Script:**
> Resumindo a migração. 259 telas ExtJS virando React — incremental. Monolito Java de 30 anos virando 50 microserviços — coexistindo. 12.814 tabelas DB2 migrando pra Postgres — dual-write. COBOL de 15 mil linhas sendo refatorado com wrappers Python. Downtime: zero segundos. Usuários impactados: zero. Migração transparente. Aprendizados: incremental vence big bang, dual-write vence parada total, feature toggles vencem deploy arriscado, monitoramento vence esperança. Isso é engenharia.

---

## Slide 8 — ENCERRAMENTO

### APRENDA ENGENHARIA DE VERDADE

**Não é CRUD. É Sistemas Complexos.**

- COBOL de **15k linhas** rodando com **React**
- **30 anos** de legado migrando sem parar
- **12.814 tabelas** sincronizadas em dual-write
- **259 telas** migradas incrementalmente
- **0 downtime** mantido

**Por quê aqui?**
- Migração real de sistemas industriais
- Padrões de arquitetura avançados
- Cliente **$8B**, desafios globais
- Stack completo: legado + moderno
- Aprenda o que **faculdade não ensina**

**Interessou?**
- 💼 Vagas: [LinkedIn / Site Aurum]
- 💬 Perguntas: [Email / Slack]

---

### OBRIGADO

> 🎤 **Script:**
> Aprenda engenharia de verdade. COBOL de 15 mil linhas convivendo com React. 30 anos de legado migrando sem parar o sistema. 12 mil tabelas sincronizadas em dual-write. 259 telas migradas incrementalmente. Zero downtime mantido. Por que aqui? Porque você vai aprender migração real de sistemas industriais. Padrões de arquitetura que faculdade não ensina. Cliente de 8 bilhões de dólares, desafios globais. Stack completo — legado E moderno. Se você quer aprender engenharia de sistemas complexos, fala com a gente. Valeu!

---

**Metadados da Apresentação**

| Item | Valor |
|------|-------|
| Tempo total | **5 minutos** |
| Slides | **8** |
| Linha narrativa | Legado → Frontend → Backend → Dados → Coexistência → Resumo → Call-to-action |
| Tom | Técnico, impactante, foco em escala |
| Takeaway principal | **Migração incremental = engenharia real** |
| Público-alvo | Devs que querem aprender sistemas complexos |
| Call-to-action | Candidate-se |

---

**Notas para o Apresentador**

- **Tempo por slide:** 35-40s (rápido e impactante)
- **Energia:** ALTA - mostrar orgulho da complexidade
- **Foco:** Números da migração, não teoria de patterns
- **Demonstração (opcional):** Mostrar ExtJS + React rodando juntos
- **Mensagem final:** "Aprenda o que faculdade não ensina"
