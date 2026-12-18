---
name: design-system
description: >-
  Define a identidade visual da interface React (referência da pessoa, design system do projeto existente ou o Alquimia em projeto novo) e aplica tokens de cor, raio
  e texto, escolha do componente `Ads*` certo (botão, campo, select, modal,
  tabela, toast) e criação do que ainda falta. Use ao criar ou alterar tela,
  componente ou visual, ou ao escolher qual componente usar.
---

# Design system Alquimia

Esta skill é o procedimento. O catálogo, os tokens e as regras de tradução do site para React estão em `frontend/DESIGN-SYSTEM.md`. Leia o guia antes dos passos. Fonte oficial: <https://alquimia-ds.2-end.online/design-system>.

O design system está documentado em Vue, e o padrão do Golden Path é React. Reproduza o mesmo visual e o mesmo contrato (nome, propriedades, estados) em React. Não adicione Vue ao projeto.

## Quando aplicar

Leia esta skill antes de:

- criar ou alterar tela, página, componente ou qualquer visual;
- escolher qual componente usar (botão, campo, seleção, aviso, modal, tabela, navegação);
- definir cor, raio, estado ou ícone.

Pule quando o pedido for só backend, banco ou ambiente.

## Antes de tudo: de onde vem a identidade visual

Confirme a fonte da identidade, nesta ordem, antes de qualquer passo:

1. **Referência explícita da pessoa** (design system, marca, paleta, fonte ou arquivo de identidade): use-a. O Alquimia não entra no projeto.
2. **Projeto existente**: leia o tema e os componentes que já existem (tokens de CSS ou do Tailwind, pasta de componentes de interface, telas atuais). Use-os. Não crie `Ads*` nem troque os tokens do projeto pelos do Alquimia.
3. **Projeto novo sem referência**: use o Alquimia, pelos passos abaixo.

Nos casos 1 e 2, os passos abaixo valem como método (necessidades, estados, textos e regras de UX), e a escolha de componente e cor segue a fonte escolhida. Diga na resposta qual identidade foi usada.

## Passos obrigatórios

1. Nomeie a necessidade visual ("escolher uma loja", "avisar que salvou", "listar pedidos").
2. Com o Alquimia, procure a necessidade no catálogo de `frontend/DESIGN-SYSTEM.md`. Se houver componente, use-o. Se ele ainda não existir na aplicação, crie-o em `src/components/ui/` com o nome `Ads…` e o contrato da seção do componente no site.
3. Em dúvida sobre propriedade ou estado, abra a seção do componente no site oficial. O site vale mais que o resumo do guia.
4. Em projeto novo sem referência, garanta que `src/styles/globals.css` vem de `frontend/design-system/globals.css` (cópia em `templates/frontend/globals.css`) e instale `lucide-react` para os ícones. Em projeto existente, use o tema que ele já tem e não sobrescreva o `globals.css` dele.
5. Estilize só com tokens da identidade em uso. Com o Alquimia: de uso (`text-ads-text-primary`, `bg-ads-surface-card`, `border-ads-border-subtle`…) primeiro, escalas (`bg-ads-radar-500`) quando não houver token de uso. Sem hexadecimal solto e sem as cores padrão do Tailwind.
6. Use os estados que o componente já oferece (`loading`, `disabled`, `error`, `hint`, `empty`) em vez de recriá-los.
7. Se a necessidade não está no catálogo nem em "O que o design system ainda não cobre", pare e avise a lacuna. Se está em "ainda não cobre", crie o componente com tokens `ads-*`, avise a pessoa e inclua-o em "Sugestões de melhoria da interface" (O que / Por quê / Sugestão).
8. Passe os textos pelas regras T de `frontend/UX-GUIDELINES.md`: o design system não define o texto final. Preencha sempre `label`, `confirmLabel` e `cancelLabel` com o texto real, sem os valores de exemplo (`Continuar`, `Button Test`).
9. Percorra o checklist antes de encerrar.

## Regras que não mudam

- Escolha de lista: sempre `AdsSelect` (`radio`, `checkbox` ou `month`). Sem `<select>` próprio.
- Ação: `AdsButton`. Menu de ações: `AdsDropdownMenu`. Escolha de valores: `AdsSelect`.
- Carregando: `loading` do botão, `AdsLoading` ou skeleton. Vazio: `AdsEmptyState`. Confirmar resultado: `AdsToast`.
- Fluxo de 3 passos ou mais: `AdsStepper`.
- Confirmação que interrompe: `AdsModal`, com título, descrição da consequência e botão que repete a ação.
- Cor não é o único sinal: estado leva ícone ou texto.
- Não invente variante de componente existente. Variante que falta é lacuna: avise e use o mais próximo.

## Checklist de conclusão

- [ ] A identidade visual usada foi confirmada (referência da pessoa, projeto existente ou Alquimia) e dita na resposta.
- [ ] Todo elemento visual vem da identidade em uso (componente `Ads*` no Alquimia, ou o componente do projeto) ou de lacuna declarada e listada.
- [ ] Nenhum hexadecimal, `bg-gray-*`, `text-blue-*` ou valor arbitrário de cor; só tokens da identidade em uso.
- [ ] Em projeto novo sem referência, `globals.css` é o do design system e ícones são Lucide.
- [ ] Contrato do componente igual ao do site (nome, propriedades, valores).
- [ ] Textos finais em português, sem valores de exemplo do design system.
- [ ] Componente novo entra em "Sugestões de melhoria da interface" (O que / Por quê / Sugestão), para o time de design system.

## Limites desta skill

- Estrutura, estado e hooks: `frontend/react/skills/component-development/SKILL.md`.
- Mecânica de classes Tailwind, `cn` e variantes: `frontend/react/skills/styling-tailwind/SKILL.md`.
- Usabilidade, textos e acessibilidade: `frontend/react/skills/ux-guidelines/SKILL.md`.
