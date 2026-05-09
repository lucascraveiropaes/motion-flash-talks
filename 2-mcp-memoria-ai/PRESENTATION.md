# Flash-Palestra: Como Dar Memória Real a um Agente de AI com MCP

**Duração:** 5-6 minutos
**Público:** Devs Python sênior + trainees
**Contexto:** Evento de comunidade BR

---

## Slide 1 — O Problema

### Agentes Cegos Sem Contexto dos Sistemas

```
👤 Dev: "Claude, qual tabela armazena pedidos no nosso sistema?"

🤖 AI (sem MCP):
   "Não tenho acesso ao seu código. Posso especular que seja
   'orders' ou 'pedidos', mas não tenho certeza..."

   ❌ Chuta nomes genéricos
   ❌ Não sabe a estrutura real
   ❌ Não consegue navegar documentação
   ❌ Perde contexto entre sessões
```

**O gap:**
- AI tem bilhões de parâmetros, mas **zero conhecimento do SEU sistema**
- Documentação existe, mas está **inacessível** para o agente
- Cada pergunta começa do zero

> 🎤 **Script:**
> Fala pessoal, direto ao ponto. Vocês já tentaram usar Claude ou ChatGPT pra entender o sistema da empresa? O agente chuta. "Deve ser a tabela orders", "provavelmente tem uma coluna status". Por quê? Porque ele não tem acesso ao seu código, à sua documentação, ao seu sistema. Ele tem bilhões de parâmetros mas zero contexto do que vocês construíram. Hoje vou mostrar como resolver isso com MCP — Model Context Protocol — dando memória *real* pra AI. E não, não precisa de LLM próprio, não precisa de banco vetorial, não precisa de infra nenhuma. É só Python.

---

## Slide 2 — O Que É MCP

### Protocolo, Não Magia

**MCP = Model Context Protocol**
- Protocolo aberto da Anthropic (JSON-RPC sobre stdio/SSE)
- Define como **tools** são expostas para agentes de AI
- Agente chama `search_kb("order status")` → MCP Server executa → retorna resultado
- Cliente: Claude Desktop, VSCode, qualquer agente compatível

```
┌─────────────┐                  ┌──────────────┐
│   Agente    │  JSON-RPC        │  MCP Server  │
│  (Claude)   │ ←──────────────→ │  (Python)    │
└─────────────┘                  └──────┬───────┘
                                        │
                                        ▼
                                 ┌──────────────┐
                                 │ Knowledge    │
                                 │ Base (.md)   │
                                 └──────────────┘
```

**Não é:**
- ❌ RAG com embeddings
- ❌ Fine-tuning do modelo
- ❌ Chatbot customizado

**É:**
- ✅ Tools expostas via protocolo padrão
- ✅ Agente decide quando chamar
- ✅ Você controla a lógica

> 🎤 **Script:**
> MCP é protocolo, não mágica. É JSON-RPC — o agente envia `{"tool": "search_kb", "args": {"query": "order"}}`, o seu servidor Python executa a busca na documentação, retorna o resultado. O agente *decide* quando chamar, você *controla* o que acontece. Não é RAG com embeddings, não é fine-tuning, não é nada mirabolante. É uma API que a AI sabe usar. Qualquer agente MCP-compatível — Claude Desktop, VSCode, o que vier — se conecta e ganha superpoderes. Vamos ver como implementar isso.

---

## Slide 3 — Arquitetura

### Knowledge Base + MCP Server + Agente

**Estrutura do ShopFlow (e-commerce mockado):**
```
shopflow/
├── Documentation/
│   ├── Business/
│   │   ├── entities/order.md
│   │   ├── workflows/order-lifecycle.md
│   │   └── procedures/how-to-create-order.md
│   ├── Technical/
│   │   ├── api/orders-api.md
│   │   └── database/tables/orders.md
│   └── INDEX.md
└── mcp_server/
    ├── server.py              ← Implementação MCP
    ├── tools/
    │   ├── search_kb.py       ← Busca em .md
    │   ├── read_file.py       ← Lê arquivo específico
    │   └── list_systems.py    ← Lista módulos
    └── kb_index.json          ← Índice de arquivos
```

**Fluxo:**
1. Dev: "Qual tabela armazena pedidos?"
2. Agente decide chamar `search_kb(query="orders table")`
3. MCP Server: grep em `.md` → encontra `database/tables/orders.md`
4. MCP Server retorna caminho + snippet
5. Agente lê via `read_file("database/tables/orders.md")`
6. Agente responde: "Tabela `public.orders`, coluna `status`..."

> 🎤 **Script:**
> Arquitetura: três camadas. Camada 1: Knowledge Base — arquivos .md com entidades, workflows, APIs, tabelas. É documentação estruturada, nada de especial. Camada 2: MCP Server — código Python que expõe tools tipo search_kb, read_file, list_systems. Camada 3: Agente — Claude, Gemini, o que for, que chama essas tools quando precisa. Fluxo: você pergunta "qual tabela armazena pedidos?", o agente decide chamar search_kb, o servidor faz grep nos .md, retorna o caminho, agente lê o arquivo, responde com precisão. Zero banco de dados, zero LLM próprio, zero infra. Só arquivos e Python.

---

## Slide 4 — As Tools na Prática

### Código Real Adaptado para ShopFlow

**Tool 1: `search_kb` — Busca fuzzy em Markdown**

```python
# mcp_server/tools/search_kb.py
import os
import re
from pathlib import Path

def search_kb(query: str, max_results: int = 10) -> list[dict]:
    """
    Busca termo na Knowledge Base (.md files).
    Retorna: [{"file": "path", "line": 42, "snippet": "..."}]
    """
    kb_root = Path("./Documentation")
    results = []

    # Regex case-insensitive
    pattern = re.compile(re.escape(query), re.IGNORECASE)

    for md_file in kb_root.rglob("*.md"):
        with open(md_file, encoding="utf-8") as f:
            for line_num, line in enumerate(f, start=1):
                if pattern.search(line):
                    results.append({
                        "file": str(md_file.relative_to(kb_root)),
                        "line": line_num,
                        "snippet": line.strip()[:100]
                    })
                    if len(results) >= max_results:
                        return results

    return results
```

**Tool 2: `read_file` — Lê arquivo específico**

```python
# mcp_server/tools/read_file.py
def read_file(file_path: str) -> str:
    """
    Lê conteúdo completo de um arquivo da KB.
    """
    kb_root = Path("./Documentation")
    full_path = kb_root / file_path

    # Security: previne path traversal
    if not full_path.resolve().is_relative_to(kb_root.resolve()):
        raise ValueError("Path traversal não permitido")

    with open(full_path, encoding="utf-8") as f:
        return f.read()
```

**Tool 3: `list_systems` — Lista módulos documentados**

```python
# mcp_server/tools/list_systems.py
def list_systems() -> list[str]:
    """
    Lista sistemas/módulos com documentação disponível.
    """
    return [
        "orders — Order processing and lifecycle",
        "payments — Payment processing and refunds",
        "inventory — Stock management",
        "shipping — Shipment tracking"
    ]
```

> 🎤 **Script:**
> Código real, adaptado. Tool 1: search_kb. Recebe um termo, faz regex case-insensitive em todos os .md, retorna arquivo + linha + snippet. Simples, eficaz, sem dependências. Tool 2: read_file. Recebe caminho, lê o arquivo completo, com proteção contra path traversal — segurança básica mas essencial. Tool 3: list_systems. Lista módulos documentados — orders, payments, inventory, shipping. O agente chama isso primeiro pra entender o que existe, depois faz search_kb no módulo relevante. Zero complexidade, zero infra. Só Python puro.

---

## Slide 5 — Demo Conceitual

### Agente Navegando o ShopFlow

**Conversa real com Claude Desktop + MCP:**

```
👤 Dev:
"Qual tabela armazena o status dos pedidos no ShopFlow?"

🤖 Claude (thinking):
   Vou chamar list_systems() primeiro...
   → Retorna: ["orders", "payments", "inventory", "shipping"]

   Agora search_kb("orders status table")...
   → Retorna: [
       {"file": "Technical/database/tables/orders.md", "line": 12,
        "snippet": "| status | VARCHAR | pending/paid/shipped/delivered |"}
     ]

   Vou ler o arquivo completo: read_file("Technical/database/tables/orders.md")
   → Retorna schema completo da tabela

🤖 Claude (resposta):
"A tabela `public.orders` armazena o status na coluna `status` (VARCHAR).

Valores possíveis:
- pending: Pedido criado, aguardando pagamento
- paid: Pagamento confirmado
- shipped: Enviado ao cliente
- delivered: Entregue

Fonte: Documentation/Technical/database/tables/orders.md:12"
```

**Navegação em cadeia:**
```
👤 "E qual API atualiza esse status?"

🤖 search_kb("orders API update status")
   → read_file("Technical/api/orders-api.md")

   "Endpoint PATCH /api/v1/orders/{id}/status
   Body: {"status": "shipped"}

   Implementado em: CheckoutService.update_order_status()
   Fonte: Documentation/Technical/api/orders-api.md:45"
```

> 🎤 **Script:**
> Demo conceitual — como funciona na prática. Você pergunta "qual tabela tem o status dos pedidos?". Claude pensa: vou chamar list_systems pra ver o que existe. Retorna orders, payments, inventory, shipping. Beleza, agora search_kb com "orders status table". Encontra o arquivo database/tables/orders.md linha 12. Lê o arquivo completo com read_file. Responde: "Tabela public.orders, coluna status, VARCHAR, valores pending/paid/shipped/delivered". E dá a fonte. Você pergunta "qual API atualiza?". Ele busca, lê, responde: "PATCH /api/v1/orders/{id}/status". Navegação em cadeia, precisa cirúrgica. Isso é memória real.

---

## Slide 6 — Por Que Sem LLM, Sem Banco, Sem Infra

### Simplicidade Como Feature

**O que NÃO precisamos:**

| Abordagem Tradicional | Por que NÃO? |
|----------------------|-------------|
| **Vector DB (Pinecone, Weaviate)** | • Embeddings desatualizados<br>• Custo de sincronização<br>• Infra adicional |
| **Fine-tuning do modelo** | • Treino caro<br>• Documentação muda toda semana<br>• Vendor lock-in |
| **RAG com LLM próprio** | • Precisamos hospedar modelo<br>• Latência alta<br>• Custo por query |

**O que USAMOS:**

```python
# Dependências: ZERO extras
import os
import re
from pathlib import Path

# Busca = grep
# Index = filesystem
# "Embedding" = texto puro
# Storage = arquivos .md
```

**Vantagens:**
- ✅ Documentação muda → basta commitar o .md (git push)
- ✅ Zero custo de sincronização (arquivos = fonte da verdade)
- ✅ Debug trivial (grep manual funciona igual ao search_kb)
- ✅ Roda em qualquer máquina (até Raspberry Pi)
- ✅ Latência <50ms (filesystem é rápido)

**Trade-off honesto:**
- ⚠️ Busca exata, não semântica (mas pra docs técnicos, regex > embeddings)
- ⚠️ Não escala pra milhões de docs (mas quem tem milhões de .md?)

> 🎤 **Script:**
> Por que sem LLM, sem banco, sem infra? Porque simplicidade é feature. Vector DB tipo Pinecone? Você precisa gerar embeddings, sincronizar quando atualiza a doc, pagar infra. Fine-tuning? Treino caro, doc muda toda semana, você fica refazendo. RAG com LLM próprio? Precisa hospedar modelo, latência alta, custo por query. Nossa abordagem: zero dependências extras. Busca é grep, index é filesystem, storage é arquivos .md. Doc muda? Git push. Debug? Grep manual funciona igual. Roda em qualquer máquina. Latência 50ms. Trade-off: busca exata, não semântica. Mas pra docs técnicos — "tabela orders", "API payments" — regex funciona melhor que embeddings genéricos. E quem tem milhões de .md? Pra 99% dos casos, isso escala tranquilo.

---

## Slide 7 — Resultado + Encerramento

### De Agente Cego pra Agente com Memória

**Antes:**
```
👤 "Qual o impacto de mudar a tabela payments?"
🤖 "Não tenho acesso ao seu código..."
```

**Depois:**
```
👤 "Qual o impacto de mudar a tabela payments?"
🤖 [search_kb → read impact-matrix.md]
   "Impacta:
   - API: /api/v1/payments (POST, GET, PATCH)
   - Frontend: CheckoutForm.tsx, PaymentHistory.tsx
   - Background: payment_processor.py (webhook handler)
   - Tabelas relacionadas: orders (FK), refunds (FK)

   Fonte: Documentation/Technical/impact-matrix.md"
```

**Casos de uso reais:**
- Onboarding: "Como funciona o fluxo de pedidos?"
- Debug: "Por que esse pedido travou em 'paid'?"
- Refactoring: "Quais componentes dependem da tabela X?"
- Compliance: "Onde armazenamos dados de cartão?"

### Como Replicar em Casa

**Checklist:**
```markdown
1. ✅ Estruture sua documentação (.md organizados)
2. ✅ Crie mcp_server/server.py (esqueleto do protocolo)
3. ✅ Implemente 3 tools: search_kb, read_file, list_systems
4. ✅ Configure Claude Desktop (.mcp.json):
   {
     "mcpServers": {
       "shopflow-kb": {
         "command": "python",
         "args": ["mcp_server/server.py"]
       }
     }
   }
5. ✅ Teste: "Liste os sistemas disponíveis"
```

**Repo template:**
```
github.com/[seu-user]/mcp-kb-server-template
   ↳ Código completo do MCP Server
   ↳ Exemplo do ShopFlow incluído
   ↳ Instruções de setup para Claude Desktop
```

### E no Aurum/Motion?

**Knowledge Base real implementando este padrão:**
- 25,000+ arquivos .md navegáveis via MCP
- Tools: search_entities, read_workflow, list_tables
- Agente responde "qual SAM mexe na tabela ORDER_HDR?" em <2s
- Zero infra além do filesystem

> **Curiosidade:**
> A própria documentação foi escrita *por* AI (Claude) e agora
> é navegada *por* AI via MCP. Meta-documentação.

**Convite:**
Se você trabalha no Aurum e quer contribuir com o MCP Server,
ou se quer ver a implementação real — me procura no Slack.

---

### Obrigado!

**TL;DR:**
MCP = dar tools pra AI navegar SUA documentação.
Sem LLM, sem banco, sem hype. Só Python + arquivos.

**Perguntas?**

> 🎤 **Script:**
> Pra fechar. Resultado: agente sai de cego pra cirúrgico. Você pergunta "impacto de mudar tabela payments?", ele busca no impact-matrix, lista API, frontend, background jobs, tabelas relacionadas. Casos de uso: onboarding, debug, refactoring, compliance. Como replicar? Cinco passos — estrutura docs em .md, cria server.py, implementa as três tools, configura Claude Desktop no .mcp.json, testa. Vou deixar repo template no GitHub com tudo pronto. E o gancho: no Aurum, isso tá rodando em produção. 25 mil arquivos .md navegáveis, agente responde "qual SAM mexe na tabela X?" em menos de 2 segundos. Zero infra além do filesystem. A doc foi escrita por AI e agora é navegada por AI via MCP. É meta-documentação. Se vocês trabalham lá, me procurem. Se trabalham em outro lugar, peguem o template e adaptem. MCP não é futuro, é presente. É só dar as tools certas pra AI trabalhar com o que você já tem. Valeu!

---

**Metadados da Apresentação**

| Item | Valor |
|------|-------|
| Tempo total estimado | 5min 45s |
| Slides | 7 |
| Linha narrativa | Problema → Conceito → Arquitetura → Código → Demo → Justificativa → Resultado |
| Tom | Técnico, pragmático, anti-hype |
| Takeaway principal | MCP = tools simples que dão superpoderes à AI |
| Repo template | `github.com/[seu-user]/mcp-kb-server-template` (criar) |
| Linguagem | Python (stdlib only, zero deps extras) |

---

**Notas para o Apresentador**

- **Tempo por slide:** ~50s/slide (exceto Slide 5 demo = 1min)
- **Slides visuais:** 3, 4, 5 têm código/diagramas — projetor essencial
- **Demo ao vivo (MUITO recomendado):** Abrir Claude Desktop, perguntar algo ao MCP server e mostrar chamadas das tools no log
- **Código completo:** Disponibilizar no GitHub antes da palestra
- **Pitch Aurum (Slide 7):** Opcional, ajustar conforme política interna
