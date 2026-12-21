# Frontend

Entrada das skills React. Antes de escrever código, abra a skill do contexto.

| Contexto | Skill |
| --- | --- |
| Pasta, componente, página, hook, estado, props, acessibilidade | `frontend/react/skills/component-development/SKILL.md` |
| Qual componente usar, tokens do design system Alquimia, ícones | `frontend/react/skills/design-system/SKILL.md` |
| Tailwind, `className`, token, espaçamento, cor, variante, primitivo visual | `frontend/react/skills/styling-tailwind/SKILL.md` |
| Usabilidade: estados, textos, acessibilidade, sugestões de melhoria | `frontend/react/skills/ux-guidelines/SKILL.md` |

Guias que as skills aplicam. Leia o guia antes da skill:

- [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md): design system Alquimia (fonte: <https://alquimia-ds.2-end.online/design-system>), catálogo de componentes e tokens. O arquivo de tokens pronto é `frontend/design-system/globals.css`.
- [UX-GUIDELINES.md](UX-GUIDELINES.md): heurísticas de Nielsen e Leis de UX em regras verificáveis (H1 a H10, A, T, V).

Tela ou componente novo: leia `component-development`, `design-system`, `styling-tailwind` e `ux-guidelines`, nesta ordem. Se sobrar algo a melhorar na interface, termine a resposta com "Sugestões de melhoria da interface" (O que / Por quê / Sugestão). Se tudo estiver OK, não mencione a revisão.

Mudança só de estrutura ou dados: `component-development`. Mudança só visual: `design-system` e `styling-tailwind`. Texto de botão, mensagem ou estado vazio: `ux-guidelines`.

Identidade visual: se a pessoa informar um design system, uma marca ou uma paleta, ele vale. Se o projeto já existir, vale a identidade dele. Só em projeto novo sem referência o padrão é o Alquimia (`design-system`). Em conflito, vale esta ordem: o pedido explícito da pessoa, a identidade do projeto existente, o design system Alquimia, o guia de UX, a convenção da plataforma. Pedido que quebre regra de severidade 3 ou 4 do guia de UX é atendido, com aviso no formato O que / Por quê / Sugestão.
