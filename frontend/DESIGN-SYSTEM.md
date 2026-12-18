# Design system Alquimia (ADS) no Golden Path

Todo visual criado no Golden Path segue o design system Alquimia. Este guia diz como aplicá-lo na interface React. Procedimento passo a passo: `frontend/react/skills/design-system/SKILL.md`. Regras de usabilidade: [UX-GUIDELINES.md](UX-GUIDELINES.md).

Fonte oficial: <https://alquimia-ds.2-end.online/design-system>. Cada seção do site mostra o componente real, os parâmetros, o código e a tabela de propriedades. Em dúvida sobre um componente, a página do site vale mais que este resumo. Quando o site mudar, atualize este arquivo e `frontend/design-system/globals.css`.

## Qual identidade visual seguir

Antes de escolher cor, componente ou fonte, decida de onde vem a identidade visual. Nesta ordem:

1. **Referência explícita da pessoa.** Se ela informar outro design system, marca, paleta, fonte ou arquivo de identidade, esse vale. O Alquimia não entra no projeto. Siga a referência e diga na resposta qual foi usada.
2. **Projeto existente.** Se o projeto já tem interface, a identidade dele vale. Leia o que já existe antes de criar qualquer coisa: arquivo de tema e tokens (CSS ou configuração do Tailwind), pasta de componentes de interface e as cores, fontes e espaçamentos usados nas telas. Reuse esses tokens e componentes. Não troque pelo Alquimia e não misture os dois sistemas no mesmo projeto.
3. **Projeto novo sem referência.** Use o Alquimia, descrito neste guia.

A identidade do projeto não dispensa as regras de comportamento e acessibilidade do [UX-GUIDELINES.md](UX-GUIDELINES.md). Se a identidade quebrar uma regra de severidade 3 ou 4 (por exemplo, contraste de texto abaixo de 4,5:1), siga a identidade e avise a pessoa em "Sugestões de melhoria da interface", no formato O que / Por quê / Sugestão.

## Vue no site, React aqui

O site documenta o design system em Vue (Nuxt UI): `AdsButton`, `v-model`, slots. O padrão do Golden Path é React. A regra é **reproduzir em React o mesmo visual e o mesmo contrato**, sem trazer Vue para o projeto:

- mesmos nomes de componente (com o prefixo `Ads`), mesmas propriedades, mesmos valores e mesmos estados;
- mesmos tokens de cor, raio e texto;
- ícones da coleção Lucide (`lucide-react`). O `i-lucide-search` do site vira `<Search />`.

Assim a tela de hoje é fácil de comparar com o design system e de trocar por uma biblioteca React oficial, se ela existir.

| No site (Vue) | Em React |
| --- | --- |
| `v-model="x"` | `value={x}` e `onChange={setX}` |
| `v-model:open`, `v-model:page`, `v-model:view` | `open` e `onOpenChange`; `page` e `onPageChange`; `view` e `onViewChange` |
| Evento `pick`, `add`, `close`, `confirm` | `onPick`, `onAdd`, `onClose`, `onConfirm` |
| Slot `default` | `children` |
| Slot nomeado (`header`, `footer`, `trigger`, `actions`) | prop com o mesmo nome em JSX (`header`, `footer`, `trigger`, `actions`) |
| `to` (link do roteador) | `href` ou o `Link` do roteador, quando a propriedade existir |
| `useToast`, `useOverlayLoading` | hooks do mesmo nome em `src/hooks/` |
| Propriedade `state` (congela um estado) | não implemente: existe só para a documentação do site |

Props que repetem o contrato do design system (`disabled`, `loading`, `block`, `inline`, `selected`, `hoverable`) mantêm o nome do site, mesmo sem o prefixo `is`/`has`/`can` da skill `component-development`. Nos demais casos, o contrato dessa skill continua valendo.

## Tokens

O arquivo pronto é `frontend/design-system/globals.css` (cópia em `templates/frontend/globals.css`). Vai para `src/styles/globals.css` da aplicação.

Duas camadas, como no site:

- **Tokens de uso** (preferidos na interface): `text-ads-text-primary`, `text-ads-text-secondary`, `text-ads-text-tertiary`, `text-ads-text-brand`, `text-ads-text-brand-strong`, `text-ads-text-ai`, `text-ads-text-contrast`, `bg-ads-surface-main`, `bg-ads-surface-card`, `bg-ads-surface-brand`, `bg-ads-surface-ai`, `border-ads-border-subtle`, `border-ads-border-input`.
- **Escalas** (matéria-prima, para quando não há token de uso): `bg-ads-radar-500`, `text-ads-neutro-escuro-800`, `border-ads-warning-500`. O passo é o número do token.

| Escala | Para quê |
| --- | --- |
| `radar`, `radar-base` | Marca, ação primária, navegação |
| `neutro-claro`, `neutro-medio`, `neutro-escuro` | Fundos, bordas, textos |
| `sucesso` | Confirmação, estado positivo |
| `warning` | Erro, ação destrutiva, estado negativo (é vermelho) |
| `atencao` | Aviso (amarelo) |
| `innovation` | Modo IA (`aiSuggestion`) |
| `oportunidade`, `void` | Apoio e áreas escuras |
| `grafico-c1`, `c3`, `c4`, `c5` | Séries de gráfico |
| `produtos-radar-1` a `11` | Cor da tag de produto na navbar |

Regras:

1. Não use as escalas padrão do Tailwind (`bg-blue-600`, `text-gray-500`) nem hexadecimal solto.
2. Cor nova é token novo, em `globals.css`. O token nasce do design system, nunca de gosto pessoal.
3. Medidas de raio documentadas: `rounded-ads-md` (12px, card) e `rounded-ads-sm` (8px, card painel). O valor de `--ads-radius-xsm` não está publicado: `[A CONFIRMAR]` antes de usar.
4. O significado nunca fica só na cor (UX A.2): estado leva ícone ou texto.
5. Foco visível com anel na escala `radar` (`focus-visible:ring-2 focus-visible:ring-ads-radar-500`). O site não define um token de foco.

## Catálogo de componentes

Antes de criar qualquer elemento visual, procure aqui. Cada linha é um componente do design system, com o nome que ele tem em React. Os que a aplicação ainda não tem são criados em `src/components/ui/` na primeira tela que precisar, com o contrato do site (veja a seção do componente no site para a lista completa de propriedades).

### Ação

| Componente | Quando usar | Contrato essencial |
| --- | --- | --- |
| `AdsButton` | Ação de tela | `type`: `filled` (padrão), `outline`, `unfilled`, `secondary`, `ia`. `size`: `md` (padrão), `sm`. `label` (vazio = só ícone, quadrado), `leading`, `trailing`, `icon`, `disabled`, `loading` (troca o ícone por spinner e bloqueia novo clique), `nativeType`: `button` (padrão), `submit`, `reset` |
| `AdsButtonGroup` | Alternar entre poucos segmentos unidos | `value`, `options` `{ value, label }[]`, `ariaLabel` |
| `AdsButtonMenu` | Painel de um dropdown de botão | `options` `{ value, title, subtitle?, icon? }[]`, `onSelect` |
| `AdsDropdownMenu` | Menu de **ações**. Para escolher **valores**, use `AdsSelect` | `items` (arrays aninhados viram grupos), `content` |

### Campos de formulário

| Componente | Quando usar | Contrato essencial |
| --- | --- | --- |
| `AdsInput` | Texto de uma linha | `label` (acima do campo), `hint`, `error` (some o `hint` e marca inválido), `info` (tooltip ao lado do rótulo), `placeholder`, `disabled`, `icon`, `type`: `text` ou `number`, `suffix`, `min`, `step` |
| `AdsNumberInput` | Número com setas e unidade | mesmas props do `AdsInput`, com `suffix`, `min`, `step` |
| `AdsSearchInput` | Busca | `placeholder` (padrão "Pesquisar"), `ariaLabel`, `hint`, `size`: `md` (45px) ou `sm` (40px). Com valor, mostra o botão de limpar |
| `AdsSelect` | Qualquer escolha de lista (veja abaixo) | `type`: `checkbox`, `radio`, `month` |
| `AdsTextarea` | Texto em várias linhas | `label`, `hint`, `error`, `placeholder`, `disabled` |
| `AdsDatePicker` | Data única ou período | Valor `AAAA-MM-DD`. `range` com `start` e `end`. `min`, `max`, `maximumDays`, `size`: `sm`, `md`, `lg` |
| `AdsMonthPicker` | Grade de meses (embutida no `AdsSelect` `month`) | `value` no formato `AAAA-MM` |
| `AdsSwitch` | Liga e desliga | `value` booleano, `label`, `disabled` |
| `AdsCheckbox` | Marca, desmarca ou estado misto | `value`, `indeterminate`, `label`, `disabled` |
| `AdsRadio` | Uma escolha num grupo | `value`, `name`, `label`, `disabled` |

#### `AdsSelect` em detalhe

É o **único** componente de seleção (Select e Super dropdown do Figma). Não crie `<select>` próprio nem outra lista suspensa.

- `type="radio"`: escolha simples; o painel fecha ao escolher. Valor é `string`.
- `type="checkbox"`: escolha múltipla. Valor é `string[]`. Ganha busca (`searchable`) e "selecionar todos" (`selectAll`) por padrão.
- `type="month"`: escolha de mês, valor `AAAA-MM`. Não usa `options`.
- `options`: `{ value, label, subtitle?, badge?: { label, tone?: "brand" | "ai", icon? }, disabled? }`. A busca procura no título e no subtítulo.
- Campos de texto de apoio: `label`, `hint`, `error`, `placeholder` (padrão "Selecione"), `emptyLabel` ("Nenhum resultado"), `searchPlaceholder` ("Pesquisar"), `selectAllLabel`, `allSelectedLabel`.
- Gatilho: em campo (padrão), próprio (`trigger`, que recebe `{ open, label, hasValue }`) ou nenhum (`inline`, só a lista; `label`, `hint` e `error` não aparecem).
- `block` ocupa a largura do campo; `panelWidthClass` ajusta o painel (padrão 320px).
- `addLabel` mostra a ação de cadastrar no rodapé da lista (`{query}` vira a busca atual); `onAdd` recebe a busca.
- Rótulo longo ganha reticências e tooltip.
- Evento `onPick` com o valor escolhido.

Mais de 7 opções: ligue a busca (UX H6.3, H8.2). Texto de apoio (`hint`) em campo que precise de explicação (UX H10.1).

### Navegação e organização

| Componente | Quando usar | Contrato essencial |
| --- | --- | --- |
| `AdsTabs` | Trocar a visão da mesma tela | `value`, `items`, `content` (`false` = só a faixa) |
| `AdsSegmentedTabs` | Filtro curto em pílula, até 8 itens | `value`, `items` (`icon`, `subtitle` opcionais), `ariaLabel` |
| `AdsStepper` | Fluxo com 3 passos ou mais (UX H1.4) | `steps` (2 a 6), `variant`: `simple` ou `visual`, `orientation`, `indicator`, `clickable`, `allowForward`, `ariaLabel` |
| `AdsPagination` | Páginas de uma lista | `page`, `totalPages`, `prevLabel`, `nextLabel` |
| `AdsMenuBar` | Barra vertical do Radar | `items`, `activeId`, `openId` |
| `AdsSideMenu` | Menu lateral de 224px com filhos | `items` (árvore), `defaultOpen` |
| `AdsNavbarDesk` | Barra superior de 64px | `product`, `productLabel`, `broadcastLabel`, `avatarUrl` |
| `AdsNavbarApp` | Barra inferior do app, cinco destinos | `items`, `activeId` |
| `AdsProductTag` | Tag de produto da navbar | `product`, `label` |
| `AdsFooter` | Rodapé | `developerLabel` |

### Feedback, estado e ajuda

| Componente | Quando usar | Contrato essencial |
| --- | --- | --- |
| `AdsToast` e `useToast` | Confirmar resultado ou avisar na página | `status`: `success`, `error`, `warning`, `attention`, `neutral`, `loading`. `appearance`: `banner` ou `status`. `message`, `description`, `closable`, `actionLabel` (UX H3.3: "Desfazer") |
| `AdsModal` | Confirmação que interrompe | `open`, `title`, `description`, `cancelLabel`, `confirmLabel`, `variant`: `dialog` ou `sheet`, `size`, `scrollable`, `dismissible`, `closable` |
| `AdsEmptyState` | Área sem conteúdo (UX H10.2) | `title`, `subtitle`, `small`, ações |
| `AdsTooltip` | Explicação curta no hover e no foco | `title`, `description`, `wing`, `align`, `delayDuration` |
| `AdsSteptip` | Tour guiado | `step`, `totalSteps`, `title`, `description`, `side` |
| `AdsCharttip` | Leitura de ponto de gráfico | `title`, `rows` `{ label, value, colorClass? }[]`, `wing` |
| `AdsSmalltip` | Dica de uma linha, em 10px | `text` |
| `AdsLoading` | Espera na tela | `variant`: `spinner`, `skeleton`, `shimmer`, `logo`. `size`: `sm`, `md`, `lg`. `tone`, `region`, `label`, `lines`, `overlay` |
| `useOverlayLoading` | Processo que cobre a página | `show`, `update`, `close`, `isOpen`. `variant`: `loading`, `search`, `info`, `success`, `error`, `warning` |
| `ProgressBarLoading` | Percentual de trabalho longo (UX: acima de 10 s) | `title`, `description`, `percent`, `indeterminate`, `variant`: `primary` ou `success`, `ariaLabel` |
| `AdsTableSkeleton` | Carregamento de tabela | `rows` (1 a 8), `variant`: `skeleton` ou `logo` |
| `AdsBadge` | Contador compacto | `color`, `mini`, `value` |
| `AdsPill` | Estado em peça compacta | `variant`: `default`, `soft`, `text`. `color`: `default`, `success`, `attention`, `warning`, `new`, `blocked`. `size`: `md`, `sm`. `label`, `icon` |
| `AdsNotabilityPill` | Notabilidade do produto | `notability`: `image`, `traffic`, `profit` |

### Conteúdo

| Componente | Quando usar | Contrato essencial |
| --- | --- | --- |
| `AdsCard` | Cartão de conteúdo | `type`: `container`, `details`, `informative`. `variant`, `padding`, `title`, `hint`, `period`, `rows`, `selected`, `loading`, `empty`, `as` (`div` ou `button`) |
| `AdsMetricCard` | Número em destaque | `type`: `kpi`, `pending`, `metric`. `title`, `value`, `delta`, `deltaDirection`, `deltaTone`, `loading`, `empty` |
| `AdsPanelCard` | Painel de gráfico ou tabela | `title`, `hint`, `subtitle`, `viewToggle`, `view`, `loading` |
| `AdsFeatureCard` | Entrada de um fluxo | `title`, `description`, `icon` (obrigatórios), `color`, `size`, `actions` |
| `AdsFileCard` | Arquivo enviado | `name`, `detail`, `status`: `success` ou `error`, `message`, `removable` |
| `AdsTable` | Tabela operacional | `data`, `columns`, `sticky`, `striped`, `borders`, `density`, `loading`, `framed`, ordenação e coluna fixa por coluna. Usa `<table>` de verdade (UX A.6) |
| `AdsHeavyTable` | Tabela financeira com grupos | `data`, `columns` aninhadas, `getSubRows`, `getRowId`, `expanded` |

## Como o design system atende o guia de UX

Use esta tabela ao conferir a interface: o que já vem pronto no componente e o que o agente ainda precisa preencher. O que sobrar a melhorar vai para "Sugestões de melhoria da interface".

| Regra de UX | Componente | O que o agente preenche |
| --- | --- | --- |
| H1.1, H1.2 | `AdsButton` `loading`; `AdsLoading`; `AdsTableSkeleton` | Ligar `loading` em todo envio e `AdsLoading`/skeleton em toda busca de dados |
| H1.3 | `AdsToast`, `useToast` | Mensagem de resultado no particípio (T.6) |
| H1.4 | `AdsStepper` | Passos nomeados; "Etapa 2 de 4" visível |
| H1.5 | `AdsMenuBar`, `AdsSideMenu`, `AdsNavbarApp` (`activeId`) | Sempre informar o item ativo |
| H3.2 | `AdsModal` (`dismissible`, `closable`) | Perguntar antes de fechar se há dados não salvos |
| H3.3 | `AdsToast` `actionLabel` | Texto "Desfazer"; manter ao menos 5 s e pausar com mouse ou foco em cima |
| H5.4, T.3 | `AdsModal` | Passar `title`, `description` e `confirmLabel` com a ação e o objeto. Nunca deixar "Continuar" |
| H6.1, H9.2, H10.1 | `AdsInput`, `AdsSelect`, `AdsTextarea` | Sempre `label`; `error` com texto; `hint` quando o campo precisa de explicação |
| H10.2 | `AdsEmptyState`, `AdsCard` `empty` | Título que explica o vazio e ação para começar |
| H10.3 | `AdsTooltip`, `info` do campo | Explicar conceito pouco familiar |
| A.5 | `AdsButton` sem `label` | `aria-label` com verbo e objeto |
| A.8 | `AdsToast`, resultado de busca | `aria-live` na região que muda |

## O que o design system ainda não cobre

Quando a necessidade cair numa destas lacunas, crie o componente em `src/components/ui/` com os tokens `ads-*`, avise a pessoa e inclua-o em "Sugestões de melhoria da interface", para o time de design system avaliar:

- botão ou confirmação destrutiva (não há tipo de `AdsButton` para isso; use a escala `warning` e mantenha a ação longe das ações comuns, UX H5.6);
- migalha de pão (breadcrumb), seção de formulário com título e máscara de CPF, CNPJ, CEP e telefone (UX H5.1, H6.4);
- fonte, escala de espaço e breakpoints: valem as regras V.3 a V.9 do guia de UX até o site definir;
- tema escuro: não documentado.

Não invente variante de um componente que existe. Se a variante falta, é lacuna do design system: avise e use o componente mais próximo.

## Como acrescentar ou atualizar componente

1. Abra a seção do componente no site e confira a tabela de propriedades.
2. Crie ou ajuste o arquivo em `src/components/ui/` com o nome `Ads…` e o contrato do site.
3. Propriedade marcada "Só no código" no site existe no código do design system, mas não no Figma (o desenho). Implemente somente se a tela precisar.
4. Registre aqui qualquer componente novo do site, e atualize `globals.css` se houver token novo.
