# REPLAY — Guia de design inspirado no macOS e Liquid Glass

> **Objetivo:** orientar a evolução do REPLAY para uma biblioteca pessoal de jogos com acabamento premium, linguagem visual inspirada no macOS e uso seletivo de Liquid Glass — sem transformar o produto em uma cópia literal de aplicativos da Apple.
>
> **Pesquisa revisada em:** 5 de dezembro de 2026.  
> **Plataforma considerada:** aplicação web desktop, executada principalmente em navegadores modernos.

---

## 1. Direção visual

O REPLAY deve parecer uma biblioteca pessoal de mídia, não um launcher gamer nem um dashboard SaaS. A referência combina:

- **macOS Tahoe:** materiais, navegação, toolbars, profundidade e comportamento de janela.
- **Apple Music:** organização de biblioteca, capas, metadados e hierarquia de conteúdo.
- **Finder e Ajustes do Sistema:** navegação lateral, densidade, alinhamento e controles discretos.
- **Identidade própria do REPLAY:** paleta neutra, azul funcional e foco nas coleções pessoais.

A regra mais importante é preservar a hierarquia entre **conteúdo** e **controles**. As capas dos jogos são o conteúdo principal; sidebar e toolbar são camadas funcionais.

### Estado atual do REPLAY

![Captura atual da interface REPLAY](assets/replay-current-ui.png)

A interface já possui uma estrutura funcional: navegação lateral, filtros, grade de jogos e metadados. O trabalho de refinamento deve se concentrar na linguagem dos componentes, tipografia, espaçamento, superfícies e estados — não em reconstruir tudo sem necessidade.

### Conceito visual gerado anteriormente

![Mockup conceitual REPLAY](assets/replay-concept.png)

Use esse mockup como referência de composição e hierarquia, não como especificação literal. A próxima versão deve preservar o caráter de biblioteca pessoal e evitar excesso de elementos decorativos.

---

## 2. Referências visuais oficiais

### 2.1 Apple Music no macOS Tahoe

A captura oficial mostra como uma sidebar e uma toolbar podem coexistir com uma área de conteúdo dominada pelas capas. É a referência mais útil para a organização da biblioteca.

![Apple Music no macOS Tahoe](https://www.apple.com/newsroom/images/2025/06/macos-tahoe-26-makes-the-mac-more-capable-productive-and-intelligent-than-ever/article/Apple-WWDC25-macOS-Tahoe-26-Apple-Music-250609_big.jpg.large.jpg)

Fonte: [Apple — macOS Tahoe 26](https://www.apple.com/br/newsroom/2025/06/macos-tahoe-26-makes-the-mac-more-capable-productive-and-intelligent-than-ever/).

### 2.2 App Jogos da Apple

É uma referência de produto especialmente relevante porque também organiza jogos. Observe a navegação, a hierarquia da página inicial e a presença das capas. **Não** copie sua direção de arte vermelha ou o foco promocional: o REPLAY deve continuar sendo uma coleção pessoal, neutra e centrada na biblioteca.

![App Jogos da Apple no macOS Tahoe](https://www.apple.com/newsroom/images/2025/06/macos-tahoe-26-makes-the-mac-more-capable-productive-and-intelligent-than-ever/article/Apple-WWDC25-macOS-Tahoe-26-gaming-Assassins-Creed-Shadows-250609_big.jpg.large.jpg)

Fonte: [Apple — macOS Tahoe 26](https://www.apple.com/br/newsroom/2025/06/macos-tahoe-26-makes-the-mac-more-capable-productive-and-intelligent-than-ever/).

### 2.3 Apple Design Resources — UI Kit macOS 27

O kit oficial é a principal fonte para estudar estrutura, nomenclatura, componentes e estados de interface. Em 23 de junho de 2026, a Apple anunciou os kits de design para macOS 27 em Figma e Sketch, incluindo atualizações de Liquid Glass, mais estados de componentes, melhorias de redimensionamento e Dark Mode para macOS.

![Thumbnail oficial do UI Kit macOS 27](https://developer.apple.com/design/resources/images/thumbnails/Thumbnail-UIKit-macOS27_2x.png)

- [Apple Design Resources — baixar UI Kit macOS 27](https://developer.apple.com/design/resources/)
- [Anúncio da Apple sobre os Design Kits para macOS 27](https://developer.apple.com/news/?id=e2lxw9l1)

### 2.4 Referência de princípios Liquid Glass

![Liquid Glass no macOS — Finder](https://storage.ghost.io/c/25/31/25312b2a-2d5b-4d01-ba92-e6755efc202c/content/images/2025/06/Screenshot-2025-06-09-at-19.03.32%402x.png)

Imagem de referência publicada por [Birchtree](https://birchtree.me/blog/everyone-says-they-want-opinionated-design-until-they-get-it/). Use somente como inspiração visual. Para as regras de uso, prevalecem as diretrizes oficiais da Apple descritas a seguir.

---

## 3. O que Liquid Glass significa — e o que não significa

A Apple descreve Liquid Glass como um material translúcido que reflete e refrata elementos do ambiente, adaptando sua aparência ao conteúdo e ao contexto. No macOS, ele aparece principalmente em elementos de navegação e controle, como barras laterais e toolbars.

**Regra essencial da Apple:** Liquid Glass forma uma camada funcional distinta para controles e navegação, acima da camada de conteúdo. A Apple recomenda não aplicar Liquid Glass na camada de conteúdo; superfícies convencionais devem estruturar o conteúdo. A exceção são controles transitórios dentro do conteúdo, quando o material ajuda a indicar interação.

### Aplicação no REPLAY

| Região | Diretriz | Material recomendado |
|---|---|---|
| Toolbar principal | Pode flutuar visualmente sobre a biblioteca | Liquid Glass sutil |
| Sidebar | Pode usar translucidez controlada e separação da área de conteúdo | Liquid Glass sutil |
| Menus e popovers | Material mais evidente, pois são superfícies temporárias | Liquid Glass / fallback opaco |
| Campo de busca | Controle compacto, legível e com foco claro | Superfície neutra; vidro apenas se fizer sentido no contexto |
| Cards de jogos | Capas e títulos devem permanecer nítidos | Superfície normal, sem vidro |
| Área principal | Deve priorizar leitura e capas | Fundo opaco ou material padrão |
| Painel de detalhes | Conteúdo e notas precisam de contraste estável | Superfície normal |

**Evitar:** blur em todos os cards, transparência generalizada, brilho decorativo, reflexos falsos, bordas luminosas e grandes painéis translúcidos sem função.

Referências oficiais:

- [Human Interface Guidelines — Materials](https://developer.apple.com/design/human-interface-guidelines/materials)
- [WWDC25 — Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/)
- [Apple — introdução ao novo design de software](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/)

---

## 4. Skills para o agente de programação

### 4.1 `frontend-design` — Anthropic

**Papel:** direção estética, composição e implementação de interfaces com identidade visual deliberada, evitando layouts genéricos.

Repositório e skill:

- [SKILL.md — frontend-design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design/skills/frontend-design)
- [README do plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design)

Instalação pelo Skills CLI:

```bash
npx skills add anthropics/claude-plugins-official --skill frontend-design
```

Use para criar ou reformular componentes com uma direção visual coerente. Não trate essa skill como fonte oficial de regras Apple; ela orienta o processo criativo.

### 4.2 `web-design-guidelines` — Vercel

**Papel:** revisão de qualidade da interface web, com regras de acessibilidade, foco, formulários, animação, tipografia, imagens, UX e desempenho.

- [Repositório oficial](https://github.com/vercel-labs/agent-skills)
- [Guia Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines)

Instalação:

```bash
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
```

Use depois da implementação para auditar a qualidade. Ela não define a estética Apple; verifica boas práticas de interface web.

### Combinação recomendada

| Skill | Quando usar |
|---|---|
| `frontend-design` | Criar e refinar a linguagem visual |
| `web-design-guidelines` | Revisar a implementação e corrigir problemas de UX, acessibilidade e consistência |

---

## 5. Ferramentas

### 5.1 Figma + Apple Design Resources

Use o UI Kit oficial de macOS 27 como referência de componentes, nomenclatura, variantes e estados. Crie uma página de biblioteca com os elementos do REPLAY e centralize os tokens.

- [Apple Design Resources](https://developer.apple.com/design/resources/)
- [Figma](https://www.figma.com/)
- [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/)

O conector do Figma no ChatGPT pode ser conectado para trabalhar com designs diretamente na conversa. A conexão depende da autorização da conta do usuário.

### 5.2 SF Symbols — referência de iconografia

- [SF Symbols](https://developer.apple.com/sf-symbols/)
- [SF Symbols nas Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)

Use como referência para peso, escala, alinhamento e consistência dos ícones. Para produção web, escolha uma biblioteca com licença adequada ou crie símbolos próprios. **Não use SF Symbols como logo, ícone de marca ou elemento de trademark do REPLAY**; a Apple impõe restrições específicas para esse uso.

### 5.3 Playwright — testes visuais

- [Visual comparisons](https://playwright.dev/docs/test-snapshots)

Permite registrar screenshots de referência e comparar versões futuras. Execute no mesmo sistema, navegador, versão e ambiente para evitar ruído de renderização.

Exemplo:

```ts
import { test, expect } from '@playwright/test';

test('REPLAY library visual', async ({ page }) => {
  await page.setViewportSize({ width: 1440, height: 900 });
  await page.goto('http://localhost:3000');
  await expect(page).toHaveScreenshot('replay-library.png');
});
```

### 5.4 axe-core — acessibilidade

- [axe-core](https://github.com/dequelabs/axe-core)
- [Playwright Accessibility Testing](https://playwright.dev/docs/accessibility-testing)

Use testes automatizados para identificar problemas como contraste, nomes acessíveis ausentes e estrutura semântica inadequada. A auditoria automatizada não substitui a revisão manual.

---

## 6. Princípios visuais específicos do REPLAY

### 6.1 Paleta

Paleta sugerida para começar. **Estes valores são tokens propostos para o REPLAY, não valores oficiais da Apple.** Ajuste-os por comparação visual e teste de contraste.

| Token | Light | Dark |
|---|---|---|
| `--background` | `#F5F5F7` | `#1C1C1E` |
| `--surface` | `#FFFFFF` | `#252527` |
| `--surface-elevated` | `#F0F0F2` | `#303033` |
| `--text-primary` | `#1D1D1F` | `#F5F5F7` |
| `--text-secondary` | `#6E6E73` | `#A1A1A6` |
| `--separator` | `#D8D8DC` | `#414145` |
| `--accent` | `#007AFF` | `#0A84FF` |

Regras:

- Azul somente para ação primária, seleção, foco e estados funcionais.
- Não usar azul como cor dominante.
- Não usar neon, glow ou gradientes decorativos.
- Evitar preto absoluto em todas as superfícies ao mesmo tempo.
- Garantir contraste em estados normais, selecionados, hover e foco.

### 6.2 Tipografia

Use a fonte do sistema como primeira opção:

```css
font-family:
  -apple-system,
  BlinkMacSystemFont,
  "Segoe UI",
  sans-serif;
```

Crie uma escala tipográfica pequena e consistente para títulos, corpo, descrições e metadados. Evite muitos pesos, caixa alta excessiva e textos secundários com contraste insuficiente.

### 6.3 Layout e espaçamento

- Use espaço negativo para separar grupos, não caixas e bordas em excesso.
- Preserve alinhamentos consistentes entre sidebar, toolbar, cabeçalhos e grade.
- Mantenha a densidade de conteúdo confortável em janelas desktop.
- Use uma grade consistente para as capas; não altere aleatoriamente largura, proporção e espaçamento.
- Mostre metadados secundários em tamanho e contraste menores, sem torná-los ilegíveis.
- Evite botões grandes e coloridos quando um controle compacto resolver a ação.
- Não transforme cada área em um card arredondado.

### 6.4 Comportamento desktop

- Priorize teclado e mouse/trackpad.
- Implemente atalhos coerentes para busca, navegação e ações frequentes.
- Dê suporte a redimensionamento da janela e diferentes proporções de tela.
- Use menus, popovers e toolbars com agrupamentos consistentes.
- Não coloque controles de janela falsos dentro de uma página web. Se o REPLAY for empacotado em Electron/Tauri, avalie a integração com a moldura nativa.
- Não remova a barra do navegador nem simule uma janela do macOS dentro do conteúdo da página.

---

## 7. Liquid Glass na web: implementação aproximada

CSS consegue simular translucidez e desfoque, mas não reproduz integralmente as propriedades ópticas, a refração dinâmica, os reflexos e a adaptação contextual dos materiais nativos da Apple. Trate isto como **aproximação visual**, não como implementação nativa de Liquid Glass.

Exemplo inicial de material discreto:

```css
.replay-glass {
  background: rgba(248, 248, 250, 0.76);
  -webkit-backdrop-filter: blur(22px) saturate(160%);
  backdrop-filter: blur(22px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.48);
  box-shadow:
    0 1px 2px rgba(0, 0, 0, 0.04),
    0 8px 24px rgba(0, 0, 0, 0.06);
}

@media (prefers-color-scheme: dark) {
  .replay-glass {
    background: rgba(37, 37, 40, 0.78);
    border-color: rgba(255, 255, 255, 0.09);
  }
}

@supports not (backdrop-filter: blur(1px)) {
  .replay-glass {
    background: #F1F1F3;
  }
}

@media (prefers-reduced-motion: reduce) {
  .replay-glass,
  .replay-glass * {
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

Implemente também uma opção de acessibilidade para reduzir transparência, trocando o material por uma superfície opaca. Não dependa exclusivamente de uma media query de suporte irregular entre navegadores.

**Onde experimentar:** toolbar, sidebar, menus e popovers.  
**Onde evitar:** capas, cards, notas pessoais, área principal e painéis permanentes de conteúdo.

---

## 8. Guardrails permanentes (`AGENTS.md`)

Adicione o arquivo abaixo à raiz do repositório para que o agente tenha as regras disponíveis em todo trabalho futuro.

```md
# REPLAY — Design Guardrails

## Design intent
REPLAY is a premium personal game library for desktop.
It should feel calm, precise, content-first and at home
in the macOS ecosystem, while maintaining its own identity.

Use macOS Tahoe, Apple Music, Finder and System Settings
as design references. Do not copy an Apple app literally.
Do not produce a generic SaaS dashboard or gaming launcher.

## Liquid Glass
- Use Liquid Glass only for functional navigation and controls.
- Suitable areas: toolbar, sidebar, menus, popovers and transient controls.
- Keep game covers, game cards, notes and main content surfaces clear.
- Never add blur or transparency just for decoration.
- Keep contrast and text legibility stable over changing backgrounds.
- Provide opaque fallbacks and a reduced-transparency option.
- Treat CSS blur as an approximation, not native Liquid Glass.

## Color
- Use neutral black, white and gray surfaces.
- Reserve blue for primary actions, selection and focus.
- Do not use neon, cyan, purple, gold, orange or decorative gradients.
- Avoid making every dark surface pure black.
- Maintain accessible contrast in all interaction states.

## Typography
- Prefer the native system font stack.
- Define and reuse a restrained type scale.
- Keep metadata discreet but readable.
- Avoid arbitrary font weights, all-caps labels and inconsistent line heights.

## Layout
- Prefer generous, intentional spacing.
- Keep sidebar, toolbar, headings and game grid aligned.
- Use consistent card ratios and grid gaps.
- Use separators sparingly; do not outline every component.
- Avoid turning every component into a rounded card.
- Keep controls compact and group toolbar actions logically.

## Desktop behavior
- Prioritize keyboard and pointer interaction.
- Support window resizing and sensible desktop breakpoints.
- Implement clear keyboard focus states and shortcuts where appropriate.
- Do not fake macOS window chrome inside a browser page.
- Preserve the existing app architecture and functionality.

## Implementation discipline
- Inspect the existing code before changing it.
- Reuse existing components and dependencies where sensible.
- Centralize color, spacing, radius, shadow and material tokens.
- Do not add dependencies without a concrete need.
- Support light and dark appearances.
- Respect reduced-motion preferences and offer reduced transparency.

## Visual QA — required before completion
1. Run the application and inspect the rendered UI.
2. Capture screenshots at 1440x900 and a narrower desktop size.
3. Review both light and dark appearances.
4. Check typography, alignment, spacing and grid consistency.
5. Check hover, selected, focus, disabled and empty states.
6. Test keyboard navigation and accessibility.
7. Compare screenshots against approved baselines.
8. Fix visible regressions and repeat the review.
9. Never claim visual completion based only on source-code inspection.
```

---

## 9. Fluxo de trabalho recomendado

1. **Referência:** baixar o UI Kit macOS 27 e estudar materiais, toolbars, sidebars, menus, campos e estados.
2. **Auditoria do app:** revisar a interface e os componentes existentes antes de alterar a arquitetura.
3. **Tokens:** criar um sistema único de cores, tipografia, espaçamento, raios, sombras e materiais.
4. **Componentes:** refinar sidebar, toolbar, busca, filtros, cartões de jogos e painel de detalhes.
5. **Liquid Glass:** aplicar apenas às superfícies funcionais apropriadas, com fallback opaco.
6. **Acessibilidade:** validar contraste, foco, teclado, redução de movimento e redução de transparência.
7. **Regressão visual:** registrar screenshots com Playwright e comparar mudanças no mesmo ambiente.
8. **Polimento:** ajustar microespaçamentos, alinhamentos, estados vazios, hover e transições.

### Checklist de aceite

- [ ] A biblioteca continua sendo o foco visual principal.
- [ ] Sidebar e toolbar são discretas e coerentes.
- [ ] Liquid Glass aparece apenas onde tem função clara.
- [ ] As capas não recebem blur nem vidro decorativo.
- [ ] O azul aparece em poucos estados funcionais.
- [ ] Light Mode e Dark Mode possuem hierarquia equivalente.
- [ ] Busca, filtros e ações têm estados de foco e teclado.
- [ ] O layout funciona ao redimensionar a janela.
- [ ] Contraste e legibilidade foram verificados.
- [ ] Screenshots foram comparados com uma baseline aprovada.

---

## 10. Fontes e links de referência

### Apple — fontes primárias

1. [Apple Design Resources — UI Kits, macOS 27](https://developer.apple.com/design/resources/)
2. [Apple Developer — anúncio dos kits de design macOS 27, 23/06/2026](https://developer.apple.com/news/?id=e2lxw9l1)
3. [Human Interface Guidelines — Designing for macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos/)
4. [Human Interface Guidelines — Materials](https://developer.apple.com/design/human-interface-guidelines/materials)
5. [Human Interface Guidelines — Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
6. [Human Interface Guidelines — Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)
7. [Human Interface Guidelines — Color](https://developer.apple.com/design/human-interface-guidelines/color)
8. [Human Interface Guidelines — Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
9. [SF Symbols — Apple Developer](https://developer.apple.com/sf-symbols/)
10. [WWDC25 — Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/)
11. [Apple Newsroom — macOS Tahoe 26](https://www.apple.com/br/newsroom/2025/06/macos-tahoe-26-makes-the-mac-more-capable-productive-and-intelligent-than-ever/)
12. [Apple Support — novidades do macOS Tahoe](https://support.apple.com/pt-br/122868)

### Skills e ferramentas

13. [Anthropic — frontend-design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design)
14. [Vercel — agent-skills](https://github.com/vercel-labs/agent-skills)
15. [Vercel — Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines)
16. [Playwright — visual comparisons](https://playwright.dev/docs/test-snapshots)
17. [Playwright — accessibility testing](https://playwright.dev/docs/accessibility-testing)
18. [axe-core](https://github.com/dequelabs/axe-core)
19. [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/)

---

## Conclusão

A maior mudança de qualidade para o REPLAY não virá de adicionar blur em todos os lugares. Virá de acertar a hierarquia entre conteúdo e controles, espaçamento, tipografia, materiais, estados de interação e consistência dos componentes.

**Direção final:** Apple Music para a lógica da biblioteca, macOS Tahoe para navegação e materiais, e identidade própria para o REPLAY.
