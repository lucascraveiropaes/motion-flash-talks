# Flash-Palestra: Como Documentar Sistemas Técnicos Complexos para AI

**Duração:** 5-6 minutos
**Público:** Devs Python sênior + trainees
**Contexto:** Evento de comunidade BR

---

## Slide 1 — O Problema

### Documentação que Humanos Entendem, AI Não

```
📚 Documentação Tradicional:
   ├── README.md genérico
   ├── /docs/architecture.pdf  ← binário
   ├── Wiki desatualizado
   └── "Pergunta pro João" ← conhecimento tácito

🤖 O que a AI vê:
   ❌ Sem estrutura navegável
   ❌ Informação dispersa
   ❌ Links quebrados
   ❌ Contexto inexistente
```

> 🎤 **Script:**
> Fala galera, vamos direto ao ponto. Vocês já tentaram usar um agente de AI tipo Claude ou Gemini pra entender um sistema legado? A primeira coisa que acontece é: ele se perde. Por quê? Porque a documentação que a gente faz pros humanos — README bonito, wiki com print, aquele PDF de arquitetura — não funciona pra AI. O agente não consegue *navegar*. Ele não sabe se aquela info tá atualizada, não consegue relacionar uma tela com o backend, não consegue responder "qual tabela essa feature mexe?". Hoje eu vou mostrar como resolver isso usando uma estrutura de Knowledge Base navegável — baseada num sistema real de e-commerce que vou chamar de ShopFlow.

---

## Slide 2 — A Solução

### Knowledge Base Navegável por Agentes

**3 princípios fundamentais:**

| Princípio | Como | Por quê |
|-----------|------|---------|
| **1. Hierarquia Clara** | Estrutura de pastas previsível | AI sabe onde procurar |
| **2. Documentos Indexados** | `INDEX.md` em cada nível | Ponto de entrada consistente |
| **3. Links Explícitos** | Referências diretas entre docs | AI monta o grafo de contexto |

**Exemplo de arquivo INDEX.md:**
```markdown
## Quick Links

| Preciso...                  | Vá para...                        |
|-----------------------------|-----------------------------------|
| Entender o fluxo de pedido  | [workflows/order-lifecycle.md]    |
| Achar tabela de pagamentos  | [database/payments/INDEX.md]      |
| Ver regras de estoque       | [rules/inventory-validation.md]   |
```

> 🎤 **Script:**
> A solução tem três pilares. Primeiro: hierarquia clara. Você organiza por *tipo* de conhecimento — business, técnico, processos — e a AI aprende o padrão. Segundo: índices. Todo diretório tem um INDEX.md que funciona como sumário executivo. Terceiro: links explícitos. Você não escreve "veja a documentação do pagamento" — você escreve `[payment-entity.md](entities/payment.md)`. Com isso, a AI monta um *grafo* do seu sistema e consegue responder "qual o impacto de mudar a tabela X?" em segundos. Vamos ver isso na prática com o ShopFlow.

---

## Slide 3 — Na Prática: Estrutura do ShopFlow

### Árvore de Diretórios (Sistema Mockado)

```
shopflow/
├── INDEX.md                          ← Master index
├── quick-reference.md                ← Termo → Screen → API → Tabela
├── Documentation/
│   ├── Business/
│   │   ├── INDEX.md
│   │   ├── entities/
│   │   │   ├── order.md              ← Entidade Order
│   │   │   ├── payment.md            ← Entidade Payment
│   │   │   └── shipment.md           ← Entidade Shipment
│   │   ├── workflows/
│   │   │   ├── order-lifecycle.md    ← Estados do pedido
│   │   │   ├── order-lifecycle.mermaid
│   │   │   ├── payment-flow.md
│   │   │   └── payment-flow.mermaid
│   │   ├── rules/
│   │   │   ├── order-validation.md   ← Regras de negócio
│   │   │   └── payment-rules.md
│   │   └── procedures/
│   │       ├── how-to-create-order.md ← SOP passo-a-passo
│   │       └── how-to-process-refund.md
│   ├── Technical/
│   │   ├── api/
│   │   │   ├── orders-api.md         ← Endpoints /orders
│   │   │   └── payments-api.md       ← Endpoints /payments
│   │   └── database/
│   │       ├── tables/
│   │       │   ├── orders.md         ← Schema da tabela orders
│   │       │   ├── payments.md
│   │       │   └── inventory.md
│   │       └── INDEX.md
│   └── Frontend/
│       ├── components/
│       │   ├── CheckoutForm.md       ← Componente React
│       │   └── OrderList.md
│       └── INDEX.md
└── knowledge/
    ├── systems/shopflow.md           ← Overview de arquitetura
    └── processes/order-flow.md       ← Fluxo end-to-end
```

> 🎤 **Script:**
> Esse é o ShopFlow, um e-commerce fictício com React, FastAPI e Postgres. Reparem: a pasta `Business/` tem as *entidades* (Order, Payment), os *workflows* (ciclo de vida), as *regras* (validação), e os *procedimentos* (how-to). A pasta `Technical/` mapeia API, tabelas, componentes. E tem um `knowledge/` com arquivos compactos de contexto rápido. Quando o agente precisa responder "como funciona o checkout?", ele lê `workflows/order-lifecycle.md`. Quando precisa saber "qual tabela grava o status do pagamento?", ele lê `database/tables/payments.md`. Tudo conectado via links. Agora vamos abrir um arquivo de verdade.

---

## Slide 4 — Anatomia de um .md Bem Feito

### Exemplo: `entities/order.md` do ShopFlow

```markdown
# Order Entity

> **Definition:** A customer order represents a purchase request,
> progressing from cart to payment to shipment.

---

## Overview

| Attribute      | Value                              |
|----------------|------------------------------------|
| Primary Table  | `public.orders`                    |
| API Endpoint   | `/api/v1/orders`                   |
| Frontend       | `CheckoutForm.tsx`, `OrderList.tsx`|
| Status Field   | `status` (ENUM)                    |

---

## Key Fields

| Field          | Type      | Description                     |
|----------------|-----------|---------------------------------|
| id             | UUID      | Primary key                     |
| customer_id    | UUID      | FK → customers.id               |
| status         | VARCHAR   | pending/paid/shipped/delivered  |
| total_amount   | DECIMAL   | Order total in cents            |
| created_at     | TIMESTAMP | Order creation time             |

---

## Status Codes

| Status    | Description              | Transitions From | Transitions To    |
|-----------|--------------------------|------------------|-------------------|
| pending   | Cart confirmed, unpaid   | —                | paid, cancelled   |
| paid      | Payment received         | pending          | shipped           |
| shipped   | Items dispatched         | paid             | delivered         |
| delivered | Customer received        | shipped          | Terminal          |
| cancelled | Order cancelled          | pending          | Terminal          |

---

## Related Tables

| Table          | Relationship | Purpose           |
|----------------|--------------|-------------------|
| order_items    | order_id     | Line items        |
| payments       | order_id     | Payment records   |
| shipments      | order_id     | Shipping tracking |

---

## See Also

- [Order Lifecycle](../workflows/order-lifecycle.md)
- [Order Validation Rules](../rules/order-validation.md)
- [How to Create Order](../procedures/how-to-create-order.md)
- [Orders API](../../Technical/api/orders-api.md)
- [Orders Table Schema](../../Technical/database/tables/orders.md)
```

**Por que funciona:**
- **Metadata no topo** → AI sabe tabela, API, componente relacionados
- **Tabelas estruturadas** → AI extrai campos sem ambiguidade
- **Links explícitos** → AI sabe onde ir pra aprofundar
- **Seção "See Also"** → AI monta grafo de navegação

> 🎤 **Script:**
> Esse é um arquivo de *entidade* do padrão que achei na KB real. Reparem o que tem aqui: metadata logo no início — tabela, API, componente. A AI já sabe onde procurar o código. Campos descritos em tabela — zero ambiguidade. Status codes com *transições* explícitas — a AI entende a máquina de estados. E no final, "See Also" com links diretos. Quando o agente lê isso, ele não só entende o que é um Order — ele sabe navegar pro workflow, pras regras de validação, pro código da API. Esse é o segredo: um documento não vive sozinho, ele é um *nó* numa rede de conhecimento.

---

## Slide 5 — Diagramas .mermaid: Por Que e Como

### Por que separar .mermaid do .md?

| Problema | Solução |
|----------|---------|
| AI não renderiza Mermaid nativamente | AI lê sintaxe como texto estruturado |
| Diagramas grandes poluem o .md | Arquivo separado, referenciado |
| Versionamento visual difícil | Sintaxe texto = diff/merge limpo |

### Exemplo: `workflows/order-lifecycle.mermaid`

```mermaid
stateDiagram-v2
    [*] --> pending: Checkout completed
    pending --> paid: Payment received
    pending --> cancelled: Customer cancels
    paid --> shipped: Items dispatched
    shipped --> delivered: Customer confirms
    delivered --> [*]
    cancelled --> [*]

    note right of paid
        Triggers: payment_processor.webhook
        Updates: orders.status, payments table
    end note
```

**Como usar no .md:**
```markdown
## State Diagram

See: [order-lifecycle.mermaid](order-lifecycle.mermaid)

**Key transitions:**
- `pending → paid`: Triggered by Stripe webhook...
```

> 🎤 **Script:**
> Agora, diagramas. Por que não deixar o Mermaid inline no .md? Três motivos. Um: AI não renderiza, mas ela *lê* a sintaxe como texto estruturado — ela entende `stateDiagram`, `note`, transições. Dois: diagrama grande polui o documento. Três: versionamento — Mermaid é texto, então você faz diff, merge, tudo limpo. Na prática: você cria `order-lifecycle.mermaid` separado e referencia no .md. O agente lê os dois e consegue responder "qual evento dispara a transição pra shipped?" lendo o `note` no diagrama. É documentação viva que a AI consegue *interpretar*, não só mostrar.

---

## Slide 6 — Como Mapear Seu Projeto Automaticamente

### Usando o Prompt de Mapeamento

**O problema:** Mapear manualmente um projeto grande é trabalhoso.
**A solução:** Usar Claude com um prompt estruturado para fazer o "deep harvest".

**Prompt Master (adaptado do AI_MAPPING_PROMPT.md):**

```markdown
# ROLE: Principal Software Architect & AI Knowledge Engineer
# OBJECTIVE: Transcribe code into structured Markdown dataset

## MODE 1: INITIAL MAPPING (Deep Harvest)

Analise este repositório e crie uma Knowledge Base completa:

1. **Entity Extraction:**
   - Para cada objeto de negócio, documente:
     * Primary keys do banco
     * Todos os status codes possíveis (enums/constantes)
     * Lifecycle completo

2. **Logic Deconstruction:**
   - Documente pseudocódigo das regras
   - Ex: "IF order_total > 500 AND customer_type = 'COD' THEN credit_hold"

3. **Screen-to-Backend Lineage:**
   - Frontend call → API method → SQL/Query
   - Trace completo de cada feature

4. **Data Dictionary:**
   - Para cada tabela: colunas, tipos, significado de negócio
   - Ex: `status`: 'pending'=Aguardando, 'paid'=Pago

**Output:**
- Markdown files (AI knowledge): Tabelas densas, specs técnicas
- Mermaid files (Human visuals): Diagramas limpos, high-level
```

**Workflow para o ShopFlow:**

```bash
# 1. Aponte Claude para o repo
cd ~/projects/shopflow

# 2. Use o prompt acima e peça:
"Analise este projeto usando MODE 1: INITIAL MAPPING.
Antes de gerar, mostre:
- Frameworks detectados
- Entidades encontradas
- Tabelas do banco
- Árvore de arquivos proposta"

# 3. Claude retorna plano → você confirma → ele gera tudo
```

**Resultado do mapeamento:**
```
/_knowledge_base_export/
├── Business/
│   ├── entities/
│   │   ├── order.md          ← Gerado automaticamente
│   │   ├── payment.md        ← Extraído do código
│   │   └── shipment.md
│   ├── workflows/
│   │   ├── order-lifecycle.md
│   │   └── order-lifecycle.mermaid
│   └── rules/
│       └── order-validation.md  ← Lógica extraída dos controllers
├── Technical/
│   ├── api/
│   │   └── orders-api.md     ← Endpoints documentados
│   └── database/
│       └── tables/
│           └── orders.md     ← Schema + colunas + FKs
└── INDEX.md                  ← Índice master
```

**MODE 2: Manutenção Incremental**

Quando o código mudar:

```bash
# 1. Cheque último commit sincronizado
grep "Last Sync Commit" Documentation/INDEX.md
# Output: abc123def

# 2. Gere diff desde a última sync
git diff abc123def HEAD > changes.diff

# 3. Use o prompt MODE 2
"Analise este git diff e atualize a KB:
- Identifique impacto nas regras de negócio
- Atualize specs técnicas nos .md
- Re-desenhe diagramas se o fluxo mudou
- Atualize INDEX.md com novo commit ID"
```

**Por que funciona:**
- ✅ Claude entende código melhor que você documenta manualmente
- ✅ Extração exaustiva — não pula nada
- ✅ Formato estruturado e consistente
- ✅ Git diff = sync incremental eficiente

> 🎤 **Script:**
> Agora a parte poderosa: você não precisa mapear na mão. Tem um prompt estruturado — o AI_MAPPING_PROMPT — que você joga pro Claude e ele faz o "deep harvest". Ele analisa o repo, extrai entidades, mapeia status codes, traça frontend até banco, documenta regras com pseudocódigo. Você aponta pro ShopFlow, manda o prompt MODE 1, ele mostra o plano — "encontrei 4 entidades, 12 tabelas, 8 APIs" — você confirma, ele gera tudo. Resultado: pasta _knowledge_base_export com entities, workflows, rules, database, tudo no padrão. E tem MODE 2 pra manutenção: você roda git diff desde o último sync, joga pro Claude, ele atualiza só o que mudou. É engenharia reversa automatizada. Por que funciona? Porque Claude entende código melhor que você consegue documentar manualmente. E o formato sai consistente, exaustivo, pronto pra navegação.

---

## Slide 7 — Resultado: O Que um Agente Consegue Fazer

### Antes (Documentação Tradicional)
```
👤 Dev: "Qual tabela armazena o status do pedido?"
🤖 AI: "Provavelmente é a tabela 'orders' ou 'order_status'..."
       [resposta genérica, sem confiança]
```

### Depois (Knowledge Base Estruturada)
```
👤 Dev: "Qual tabela armazena o status do pedido?"
🤖 AI: "A tabela `public.orders`, coluna `status` (VARCHAR).
       Valores possíveis: pending, paid, shipped, delivered, cancelled.

       Fonte: Documentation/Business/entities/order.md:18
       Schema: Documentation/Technical/database/tables/orders.md

       Estados gerenciados por: workflows/order-lifecycle.md
       API que atualiza: /api/v1/orders/{id}/status (PATCH)
       Componente frontend: CheckoutForm.tsx:142"
```

### Casos de Uso Reais
- **"Qual o impacto de mudar a tabela payments?"**
  → AI lê `impact-matrix.md` e lista: API `/payments`, componente `CheckoutForm`, workflow `payment-flow`

- **"Como processar um reembolso?"**
  → AI navega `procedures/how-to-process-refund.md` e retorna SOP passo-a-passo

- **"Por que esse pedido travou em 'paid'?"**
  → AI lê `rules/order-validation.md` + `workflows/order-lifecycle.md` e identifica regra bloqueante

> 🎤 **Script:**
> Aqui tá o ganho real. Antes: você pergunta "qual tabela tem o status?" e a AI chuta. Depois: ela responde com *precisão* — tabela, coluna, tipo, valores possíveis, *e* te dá os links: entidade, schema, workflow, API. Ela não só responde, ela te dá o *contexto navegável*. Casos de uso: impacto de mudança? Ela lê o impact-matrix e lista tudo que depende daquela tabela. Como processar reembolso? Ela abre o procedure e te dá o SOP. Pedido travado? Ela cruza workflow com regras de validação e aponta o gargalo. Isso não é mágica — é *estrutura*.

---

## Slide 8 — Encerramento + Gancho Aurum

### Checklist: Como Começar

```markdown
✅ Use o AI_MAPPING_PROMPT.md para mapeamento automático:
   1. Aponte Claude pro seu repo
   2. Use MODE 1: INITIAL MAPPING
   3. Revise o plano gerado
   4. Confirme → Claude gera toda a KB

✅ OU faça manualmente:
   - Crie estrutura base:
     /Business (entities, workflows, rules, procedures)
     /Technical (api, database, frontend)
     /knowledge (context rápido)

   - Escreva INDEX.md em cada nível com Quick Links

   - Documente entidades com:
     * Metadata (tabela, API, componente)
     * Fields (tipo, descrição)
     * Status codes (transições)
     * Links relacionados

   - Extraia workflows pra .mermaid separados
   - Use links relativos ([text](../path/file.md))

✅ Para manutenção:
   - Use MODE 2: git diff → atualização incremental
   - Atualize INDEX.md com novo commit ID
```

### Template Inicial
```
github.com/seu-user/kb-template-python
   ↳ Estrutura base pronta pro seu projeto
   ↳ Exemplos do ShopFlow incluídos
   ↳ AI_MAPPING_PROMPT.md incluído
   ↳ Scripts pra gerar INDEX.md automaticamente
```

### E no Aurum?

**Motion Knowledge Base — Sistema Real Documentado**
- 25,000+ arquivos .md + .mermaid
- 259 telas, 426 SAMs, 12,814 tabelas
- Estrutura *exatamente* como mostrado aqui
- Navegável por Claude/Gemini/qualquer agente

> **Curiosidade:**
> A KB do Motion foi construída *por* AI pra ser navegada *por* AI.
> O próprio Claude escreveu 78 procedures analisando PDFs + vídeos de treinamento.

**Convite:**
Se você trabalha no Aurum/Motion e quer ver a KB real em ação,
ou se quer ajudar a expandir — me procura no Slack.

---

### Obrigado!

**Perguntas?**

> 🎤 **Script:**
> Pra fechar: como começar? Checklist rápido — cria a estrutura Business/Technical/knowledge, escreve INDEX.md com Quick Links, documenta entidades com metadata e campos, separa diagramas em .mermaid, usa links relativos. Eu vou deixar um template no GitHub com a estrutura do ShopFlow pronta pra copiar. E o gancho final: isso aqui não é teoria. No Aurum, a gente tem uma Knowledge Base real — eCOS, 25 mil arquivos, 426 SAMs Java, 12 mil tabelas DB2 — *exatamente* nesse padrão. O próprio Claude escreveu 78 procedures lendo PDFs de treinamento. Se vocês trabalham lá ou têm curiosidade, me procurem. Se trabalham em outro lugar e querem aplicar isso — peguem o template e adaptem. A documentação do futuro não é pra humanos *ou* pra AI — é pra *ambos* navegarem juntos. Valeu!

---

**Metadados da Apresentação**

| Item | Valor |
|------|-------|
| Tempo total estimado | 5min 30s |
| Slides | 7 |
| Linha narrativa | Problema → Solução → Prática → Exemplo → Diagramas → Resultado → Call-to-action |
| Tom | Técnico, direto, sem hype |
| Takeaway principal | Estrutura > Conteúdo quando o leitor é uma AI |
| Repo template | `github.com/[seu-user]/shopflow-kb-template` (criar) |
| Contato Aurum | Slack interno / email corporativo |

---

**Notas para o Apresentador**

- **Tempo por slide:** ~45s/slide (exceto Slide 6 = 1min)
- **Slides visuais:** 3, 4, 5 têm código — mostrar no projetor
- **Demonstração ao vivo (opcional):** Abrir Claude, perguntar "qual tabela armazena pedidos?" e mostrar resposta precisa
- **Pitch Aurum (Slide 7):** Ajustar conforme política interna de divulgação de ferramentas
