# Guia de Identidade Visual: Motion

Este documento define os padrões visuais e técnicos da marca **Motion**, servindo como fonte da verdade para designers e desenvolvedores. A identidade é fundamentada no conceito de "Command Center" de alta tecnologia: futurista, autoritária e precisa.

---

## 1. Fundamentos Visuais (Mood)
*   **Conceito:** High-Tech Dashboard / Industrial Scale.
*   **Tom de Voz:** Autoritário, Preciso, Minimalista e Futurista.
*   **Estética:** Dark Mode estrito, alto contraste, grids rigorosos e tipografia de impacto.

---

## 2. Paleta de Cores (CSS Variables)

| Variável | Hex / Valor | Uso Principal |
| :--- | :--- | :--- |
| `--red` | `#F61A01` | **Accent:** Destaques, ícones, botões ativos, números KPI. |
| `--bg` | `#0D0D0D` | **Deep Black:** Fundo principal da aplicação. |
| `--bg2` | `#141414` | **Surface:** Cards, seções secundárias e elementos flutuantes. |
| `--bg3` | `#1C1C1C` | **Surface Alt:** Elementos de interface de menor hierarquia. |
| `--fg` | `#FFFFFF` | **High Contrast:** Títulos de impacto e texto principal. |
| `--fg2` | `#A8A8A8` | **Mid Contrast:** Subtítulos e corpo de texto. |
| `--fg3` | `#555555` | **Low Contrast:** Labels técnicos, metadados e desativados. |

### Transparências e Efeitos de Brilho
*   `--red-dim`: `rgba(246, 26, 1, 0.12)` (Fundos de tags, áreas de destaque sutis).
*   `--red-glow`: `rgba(246, 26, 1, 0.3)` (Sombras projetadas e efeitos de "neon").
*   `--border`: `rgba(255, 255, 255, 0.08)` (Bordas padrão de 1px).
*   `--border-red`: `rgba(246, 26, 1, 0.35)` (Bordas de foco ou hover).

---

## 3. Tipografia

A Motion utiliza um contraste triádico entre fontes Display, Sans e Mono.

### 3.1. Títulos e KPIs (Bebas Neue)
*   **Uso:** Mensagens curtas, números de grande escala, títulos de slides.
*   **Estilo:** All-Caps, condensada, letter-spacing de `0.02em` a `0.05em`.
*   **Impacto:** É a "alma" visual da marca.

### 3.2. Corpo e Interface (Syne)
*   **Uso:** Textos descritivos, interface do usuário, parágrafos.
*   **Estilo:** Sans-serif moderna. Passa limpeza e sofisticação técnica.
*   **Pesos sugeridos:** 400 (Regular), 600 (Semi-bold), 800 (Extra-bold).

### 3.3. Labels e Metadados (DM Mono)
*   **Uso:** Etiquetas de seção, contadores, pseudocódigo, metadados de sistema.
*   **Estilo:** Monospace.
*   **Padrão:** Sempre em Maiúsculas com letter-spacing generoso (`0.2em`).

---

## 4. Elementos de UI e Layout

### 4.1. Cards e Superfícies
*   **Bordas:** Finas (1px). Em hovers ou estados ativos, use a borda lateral esquerda mais grossa (**3px**) em vermelho (`--red`).
*   **Efeito Glass:** Uso de `backdrop-filter: blur(8px)` em overlays e cards sobre o fundo escuro.
*   **Cantos:** Levemente arredondados (`6px` a `8px`).

### 4.2. Ghost Typography (Textura Visual)
*   Uso de letras (`M`) ou números (`02`) gigantes no fundo.
*   **Cor:** `rgba(255, 255, 255, 0.03)` ou `rgba(246, 26, 1, 0.04)`.
*   **Z-index:** `-1` (Abaixo de todo o conteúdo).

### 4.3. Listas e Marcadores
*   **Bullet:** Triângulo moderno (**▸**) na cor vermelha.
*   **Layout:** Grids rigorosos, geralmente 2 colunas ou stacks verticais de KPIs.

### 4.4. Iconografia
*   **Biblioteca:** Lucide Icons.
*   **Estilo:** Linhas finas (Stroke: 1.5px a 2px), cor principal `--red`.

---

## 5. Animações e Interatividade
*   **Fade-Up:** Elementos entram deslizando de baixo para cima (`14px`) com opacidade variando de 0 a 1.
*   **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)` (Movimento orgânico, mas rápido no final).
*   **Micro-interações:** Hovers em cards devem aumentar a luminosidade da borda (`--border-red`) e aplicar um leve deslocamento vertical (`-2px`).

---

## 6. Checklist de Implementação (Web)
1.  [ ] O fundo é `#0D0D0D`?
2.  [ ] O vermelho é `#F61A01`?
3.  [ ] Títulos usam Bebas Neue?
4.  [ ] Labels técnicos usam DM Mono com espaçamento de 0.2em?
5.  [ ] Marcadores de lista são triângulos (▸)?
6.  [ ] Existe tipografia gigante translúcida ao fundo para profundidade?
7.  [ ] As bordas de destaque lateral têm 3px de espessura?
