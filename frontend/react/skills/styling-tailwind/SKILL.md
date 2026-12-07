---
name: styling-tailwind
description: >-
  Define tokens, classes Tailwind e variantes visuais do frontend React.
  Use ao estilizar página, layout ou componente, ao escrever className, ou ao
  criar um primitivo de UI com cor, espaçamento, tipografia ou variante.
---

# Estilização com Tailwind

Esta skill cobre o visual. Estrutura, props, estado e acessibilidade ficam em `frontend/react/skills/component-development/SKILL.md`. Leia aquela skill antes desta quando a tarefa também cria ou altera o componente.

Padrão do repositório: Tailwind 4, configuração no CSS, tokens do design system Alquimia (`ads-*`). Classes de cor e raio saem desses tokens. Qual componente usar e o contrato de cada um estão em `frontend/DESIGN-SYSTEM.md` e na skill `frontend/react/skills/design-system/SKILL.md`: leia-a junto com esta ao criar tela ou componente. As regras de usabilidade estão em `frontend/UX-GUIDELINES.md`.

## Quando aplicar

Leia esta skill antes de:

- escrever ou alterar `className`;
- definir cor, espaçamento, tipografia, raio, sombra ou breakpoint;
- criar ou ajustar um primitivo em `components/ui/` ou um layout em `components/layout/`;
- revisar `style` inline, CSS por componente ou `@apply` fora do CSS global.

## Passos obrigatórios

1. Confirme o tipo do componente na skill `component-development` (página, feature, UI ou layout).
2. Use um token semântico já definido. Token novo entra em `@theme` antes de aparecer no JSX.
3. Monte classes condicionais com `cn`.
4. Variante visual (`variant`, `size`) existe só no primitivo de UI, mapeada para classes no mesmo arquivo.
5. Estado interativo usa variante Tailwind (`hover:`, `focus-visible:`, `disabled:`, `aria-invalid:`).
6. Layout nasce no breakpoint menor e ganha `sm:`, `md:` e `lg:` quando a região muda.
7. Percorra o checklist antes de encerrar.

## Onde o estilo vive

```text
src/styles/globals.css    # @import "tailwindcss" e @theme
src/lib/cn.ts             # clsx + tailwind-merge
```

- Classes ficam no JSX do componente.
- Sem arquivo CSS por componente.
- Sem `style` para cor, espaçamento, tipografia ou layout.
- `@apply` só em `globals.css`, para base do documento (`body`). Componente não usa `@apply`.
- Dependências: `tailwindcss`, `clsx`, `tailwind-merge`.

`src/lib/cn.ts`:

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## Tokens

Valores de cor e raio existem só no `@theme` do `src/styles/globals.css` do projeto. Em projeto novo sem outra referência, esse arquivo é a cópia de `frontend/design-system/globals.css` (tokens do Alquimia). Em projeto existente, o `@theme` dele é a fonte: não substitua pelos tokens do Alquimia. Componente usa o token, nunca a escala padrão do Tailwind nem hexadecimal (`bg-white`, `text-gray-500`, `bg-blue-600`, `text-[#112233]`).

Duas camadas, como no site do design system:

- **Tokens de uso** (preferidos): `text-ads-text-primary` (texto principal), `text-ads-text-secondary` (apoio), `text-ads-text-tertiary` (placeholder), `text-ads-text-brand` (link e destaque da marca), `text-ads-text-contrast` (texto sobre fundo de marca), `bg-ads-surface-main` (fundo da página), `bg-ads-surface-card` (cartão e campo), `bg-ads-surface-brand`, `bg-ads-surface-ai`, `border-ads-border-subtle` (divisória e cartão), `border-ads-border-input` (campo de formulário).
- **Escalas** (matéria-prima): `bg-ads-radar-500`, `border-ads-warning-500`, `text-ads-sucesso-700`. Usadas quando não existe token de uso para o papel.

Raios: `rounded-ads-md` (12px) e `rounded-ads-sm` (8px). Foco: `focus-visible:ring-2 focus-visible:ring-ads-radar-500`.

Espaçamento, tamanho de texto e sombra usam a escala padrão do Tailwind (`gap-2`, `p-4`, `text-sm`), que já é múltipla de 4px. Valor arbitrário (`p-[13px]`) só entra se o token não existir e o valor for único daquele caso. Cor nova é token novo em `globals.css`, nascido do design system, não arbitrário.

Tema escuro não está documentado no design system. Não crie por conta própria.

## Primitivos visuais

O desenho recorrente mora em `components/ui/`. Feature e página consomem o primitivo; não copiam a string de classes. Os primitivos são os componentes `Ads*` do design system, com o nome e o contrato do site (catálogo completo em `frontend/DESIGN-SYSTEM.md`).

| Papel | Componente | Dono das classes |
| --- | --- | --- |
| Ação | `AdsButton` | `components/ui/AdsButton.tsx` |
| Campo de texto | `AdsInput` | `components/ui/AdsInput.tsx` |
| Escolha de lista | `AdsSelect` | `components/ui/AdsSelect.tsx` |
| Estado de domínio | `AdsPill` | `components/ui/AdsPill.tsx` |
| Casca da página | layout em `components/layout/` (`AdsNavbarDesk`, `AdsSideMenu`…) | o próprio layout |

Crie o primitivo na primeira tela que precisar do papel. A segunda tela importa o mesmo arquivo. Papel que o design system não tem é lacuna: siga `frontend/react/skills/design-system/SKILL.md`.

`className` no primitivo serve para ajuste de layout do pai (`w-full`, `mt-4`), passado por `cn` no fim. Recolorir o primitivo por `className` no caller indica variante que falta no mapa.

## Variantes

Mapa de classes no primitivo. As variantes e os tamanhos são os do site do design system (no `AdsButton`: `type` com `filled`, `outline`, `unfilled`, `secondary`, `ia`; `size` com `md` e `sm`). São uniões de strings, com default. Exemplo reduzido, só para mostrar a mecânica (o contrato completo está no site):

```tsx
import { cn } from "@/lib/cn";

const buttonType = {
  filled: "bg-ads-surface-brand text-ads-text-contrast hover:bg-ads-radar-600",
  outline: "border border-ads-radar-500 text-ads-text-brand hover:bg-ads-radar-25",
  unfilled: "text-ads-text-brand hover:bg-ads-radar-25",
} as const;

type AdsButtonProps = {
  type?: keyof typeof buttonType;
  label: string;
  loading?: boolean;
  onClick?: () => void;
  className?: string;
};

export function AdsButton({ type = "filled", label, loading = false, onClick, className }: AdsButtonProps) {
  return (
    <button
      type="button"
      disabled={loading}
      aria-busy={loading}
      onClick={onClick}
      className={cn(
        "inline-flex min-h-10 items-center gap-2 rounded-ads-sm px-4 text-sm font-medium",
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ads-radar-500",
        "disabled:pointer-events-none disabled:opacity-50",
        buttonType[type],
        className,
      )}
    >
      {label}
    </button>
  );
}
```

Os valores de cor do exemplo saem da escala `radar` do design system. Confira o visual real (hover, pressed, tamanhos) na seção "Botão" do site antes de fechar o componente.

Ordem dentro do `cn`: layout, espaçamento, tipografia, cor, borda, estado, variante, `className` do pai.

## Layout responsivo

- Classe sem prefixo vale para o viewport menor.
- `sm:`, `md:` e `lg:` só onde o arranjo muda.
- Região de página usa `flex` ou `grid` com `gap` da escala.
- Largura fixa só em peça que tem medida real (ícone, avatar, sidebar fechada). Conteúdo flui com `min-w-0` e `max-w-*`.

## Estado visual

- Foco com `focus-visible:ring-2` e `ring-ads-radar-500`. Não remova o anel sem substituto.
- `disabled` no elemento e classes `disabled:pointer-events-none disabled:opacity-50`.
- Erro de campo com `aria-invalid:` no controle e `text-ads-warning-500` na mensagem, junto de ícone ou texto.
- Cor acompanha texto ou ícone. O significado não fica só na cor.
- Carregando, vazio e erro, definidos na skill de componentes, usam os componentes do design system (`AdsLoading`, `AdsEmptyState`, `error` do campo) e os tokens `ads-*`. Não crie cor avulsa para esses estados.

## Checklist de conclusão

- [ ] Cores e raios vêm dos tokens `ads-*` de `@theme` (`globals.css` do design system).
- [ ] Não há `style` inline nem CSS de componente para layout ou cor.
- [ ] Classes condicionais passam por `cn`.
- [ ] `variant` e `size` estão no primitivo de UI, não na feature.
- [ ] Feature não reimplementa botão, campo, badge ou casca com classes copiadas.
- [ ] O elemento visual é o componente `Ads*` do catálogo, ou lacuna declarada.
- [ ] Foco visível, disabled e erro usam as variantes acima.
- [ ] Responsivo é mobile-first, sem largura fixa em conteúdo fluido.

## Limites desta skill

- Pasta, props, estado, hook e semântica HTML: `frontend/react/skills/component-development/SKILL.md`.
- Escolha do componente `Ads*`, catálogo e lacunas do design system: `frontend/react/skills/design-system/SKILL.md`.
- Usabilidade, textos e acessibilidade: `frontend/react/skills/ux-guidelines/SKILL.md`.
- Esta skill não adiciona biblioteca de componentes de terceiros. O primitivo `Ads*` do repositório é o dono do visual.
