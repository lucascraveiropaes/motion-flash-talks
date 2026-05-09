# Motion Flash Talks

Um portal de apresentações técnicas de alta performance da **Motion Industries** (Aurum Tech Team).

Este repositório contém uma coleção de "Flash Talks" — apresentações rápidas de 5 minutos focadas em engenharia de sistemas complexos, inteligência artificial em produção e modernização de legado em escala industrial.

## O Projeto

O projeto funciona como um dashboard interativo que centraliza diversas apresentações. Cada apresentação é independente, possuindo seu próprio diretório com o conteúdo em Markdown (`PRESENTATION.md`) e uma visualização web (`index.html`).

### Estrutura do Repositório

- `/`: Portal principal com o catálogo de palestras.
- `/0-motion-numbers`: Apresentação sobre a escala massiva da Motion.
- `/1-kb-para-ai`: Estratégias de documentação técnica para agentes de IA.
- `/2-mcp-memoria-ai`: Uso do Model Context Protocol (MCP) para memória de agentes.
- `/3-legado-moderno`: Case de migração incremental de COBOL para React.
- `MOTION_BRAND_GUIDELINES.md`: Diretrizes de identidade visual "Command Center".

## Identidade Visual

As apresentações seguem uma estética **High-Tech Dashboard**, inspirada em centros de comando industriais:
- **Dark Mode estrito** (`#0D0D0D`) com acentos em **Vermelho Motion** (`#F61A01`).
- **Tipografia de Impacto:** *Bebas Neue* para títulos, *Syne* para interface e *DM Mono* para dados técnicos.
- **Grids Rigorosos:** Layouts precisos e minimalistas.

Para detalhes completos, consulte o [Guia de Marca](./MOTION_BRAND_GUIDELINES.md).

## Como Visualizar

Como o projeto é composto por arquivos estáticos (HTML/CSS/JS), basta abrir o arquivo `index.html` na raiz do projeto em qualquer navegador moderno.

Para uma experiência completa (incluindo ícones do Lucide), recomenda-se o uso de um servidor local simples:

```bash
# Exemplo usando Python
python -m http.server 8000
```

## Conteúdo das Palestras

As palestras são estruturadas para serem diretas e impactantes:
1. **Motion em Números:** Foco em impressionar com a escala (8B em vendas, 12k tabelas DB2).
2. **Knowledge Base para AI:** Como transformar documentação em contexto navegável para LLMs.
3. **MCP — Memória para AI:** Implementação prática de memória sem infra pesada.
4. **COBOL + React:** Engenharia real de migração sem downtime.

---

**Motion Industries · Aurum Tech Team**  
*Engineering at Scale*
