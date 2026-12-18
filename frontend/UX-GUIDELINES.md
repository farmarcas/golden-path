# Guia de UX — Heurísticas de Nielsen e Leis de UX

Regras verificáveis de usabilidade para toda tela, fluxo e componente criados no Golden Path. Transformam as 10 heurísticas de Nielsen e as Leis de UX em itens que o agente aplica e confere, para que qualquer pessoa, mesmo sem experiência em design, entregue uma interface com base mínima de usabilidade.

Procedimento de aplicação: `frontend/react/skills/ux-guidelines/SKILL.md`. Visual e componentes: [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md).

Fonte: documento "Guia de UX para IA: Heurísticas de Nielsen e Leis de UX" (Deise, 03/12/2026). Quando esse documento mudar, atualize este arquivo.

## Instruções para a IA

Quem pede pode não ter formação em design. O agente garante que toda interface siga este guia, mesmo quando a pessoa não pedir.

Prioridades, em caso de conflito:

1. O que a pessoa pediu explicitamente, incluindo design system, marca, paleta ou fonte que ela informar. Esse pedido vale sobre tudo.
2. Projeto existente: a identidade visual e o design system que ele já usa (tokens, tema, componentes, telas). Não é trocado pelo Alquimia.
3. O design system Alquimia (`frontend/DESIGN-SYSTEM.md`): padrão em projeto novo, sem outra referência.
4. As regras deste guia. Comportamento e acessibilidade valem sempre, inclusive sobre a identidade visual de projeto existente.
5. Convenções gerais da plataforma (web ou mobile).

Se um pedido da pessoa violar uma regra de severidade 3 ou 4, faça o que ela pediu, mas avise qual regra foi quebrada e qual é o risco.

O design system define o **visual** (cor, forma, estados). Os **textos** da interface seguem a seção T deste guia: valores padrão de propriedades de texto do design system (ex.: `Continuar`, `Button Test`) são só exemplos de documentação e não servem como texto final.

## Antes de criar

1. Identifique a tarefa principal do usuário na tela ou no fluxo, em uma frase.
2. Defina a ação primária de cada tela. Só pode haver uma.
3. Liste os estados que a tela precisa ter: carregando, vazio, erro, sucesso e sem permissão.
4. Procure primeiro no design system e no repositório um componente que já resolva o problema (V.1).
5. Se a tarefa ou o público não estiverem claros, pergunte antes de gerar código (só pergunta de negócio, conforme `SPECKIT.md`).

## Durante a criação

Aplique as regras de H1 a H10, A, T e V e os "Valores padrão". Implemente todos os estados listados, não só o caminho feliz. Escreva os textos da interface em português do Brasil, na linguagem do usuário final e seguindo as regras T.

## Depois de criar

Faça a revisão final em silêncio, contra as regras H1 a H10, A, T e V. Corrija os problemas de severidade 3 e 4 antes de entregar. Só mostre algo na resposta quando houver item que não ficou OK: use "Sugestões de melhoria da interface", no formato abaixo. Se tudo estiver OK, não mencione a revisão.

## Regras por heurística

Cada regra tem um ID (H1.1, H1.2…) para o agente citar internamente ao decidir o que sugerir. "Deve" é obrigatório. "Evite" lista anti-padrões que contam como problema.

### H1. Visibilidade do status do sistema

O usuário sempre sabe o que está acontecendo. Leis: Limiar de Doherty, Gradiente de meta.

- **H1.1** Toda ação assíncrona deve dar feedback visual em até 100 ms (botão em estado de carregamento, spinner ou skeleton).
- **H1.2** Botões de envio devem ficar desabilitados e em estado de carregamento enquanto a requisição roda.
- **H1.3** Ações concluídas devem confirmar o resultado (toast, mensagem inline ou mudança visível na tela).
- **H1.4** Fluxos com 3 ou mais etapas devem mostrar a etapa atual e o total ("Etapa 2 de 4").
- **H1.5** A navegação deve destacar onde o usuário está (item ativo no menu, breadcrumb).

Evite: cliques sem resposta visual; telas em branco durante o carregamento; salvar sem confirmação.

### H2. Correspondência com o mundo real

A interface fala a língua do usuário, não a do sistema. Leis: Jakob, Modelo mental.

- **H2.1** Textos devem usar termos do usuário final, sem jargão técnico, nomes de tabelas ou códigos internos.
- **H2.2** Datas, números e moedas devem seguir o padrão brasileiro: dd/mm/aaaa, 1.234,56 e R$.
- **H2.3** Campos e informações devem seguir a ordem natural da tarefa (ex.: endereço começa pelo CEP e preenche o resto).
- **H2.4** Ícones devem ter significado convencional e, nas ações principais, vir com texto.

Evite: "Erro 500", "payload inválido", "id_usuario"; ícones inventados sem rótulo.

### H3. Controle e liberdade do usuário

O usuário sempre tem uma saída. Leis: Paradoxo do usuário ativo, Pico-fim.

- **H3.1** Todo fluxo deve ter como voltar ou cancelar, sem perder o que já foi preenchido.
- **H3.2** Modais devem fechar pelo X e pela tecla Esc. Se houver dados não salvos, pergunte antes de fechar.
- **H3.3** Ações destrutivas reversíveis (arquivar, remover da lista) devem oferecer "Desfazer" por pelo menos 5 s, em vez de confirmação. O toast com ação não some enquanto estiver com o mouse em cima ou com o foco do teclado.
- **H3.4** Nenhuma tela pode ser beco sem saída: sempre deve existir um próximo passo ou caminho de volta.

Evite: fluxos sem voltar; cancelamento escondido; formulários que se apagam ao voltar.

### H4. Consistência e padrões

O mesmo elemento significa sempre a mesma coisa. Leis: Jakob, Semelhança.

- **H4.1** Use os componentes e tokens do design system. Só crie componente novo se nenhum existente resolver, e explique por quê.
- **H4.2** A mesma ação deve ter o mesmo nome em todo o produto (ex.: sempre "Salvar alterações", nunca "Salvar alterações" em uma tela e "Confirmar" em outra).
- **H4.3** O botão primário deve ter sempre o mesmo estilo e a mesma posição relativa (ex.: à direita no rodapé de modais e formulários).
- **H4.4** Siga as convenções da plataforma: logo leva à home, links parecem links, carrinho e perfil no topo.

Evite: cores, espaçamentos ou fontes fora dos tokens; dois estilos de botão para a mesma hierarquia.

### H5. Prevenção de erros

O design impede o erro antes que ele aconteça. Leis: Postel, Tesler, Fitts.

- **H5.1** Use o tipo de campo certo (data, número, e-mail, telefone) e máscaras para CPF, CNPJ, CEP e telefone.
- **H5.2** Aceite a entrada em formatos variados (com ou sem pontuação, espaços extras) e normalize no sistema.
- **H5.3** Valide campos ao sair do campo (on blur), não só no envio.
- **H5.4** Ações destrutivas irreversíveis devem pedir confirmação nomeando o que será perdido ("Deseja excluir o projeto Alfa? Esta ação não pode ser desfeita.", com os botões "Excluir projeto" e "Cancelar").
- **H5.5** Bloqueie opções inválidas em vez de aceitar e dar erro depois (datas passadas, quantidade acima do estoque).
- **H5.6** Ações destrutivas não podem ficar coladas a ações comuns.

Evite: campos de texto livre para datas; envio duplicado por clique duplo; "Excluir" ao lado de "Salvar" com o mesmo peso.

### H6. Reconhecer em vez de lembrar

O usuário não precisa memorizar nada. Leis: Miller, Chunking, Carga cognitiva, Posição serial.

- **H6.1** Todo campo deve ter rótulo visível. O placeholder não substitui o rótulo.
- **H6.2** Informações de etapas anteriores necessárias para decidir devem continuar visíveis (ex.: resumo do pedido no pagamento).
- **H6.3** Ofereça sugestões, autocomplete e itens recentes em buscas e seleções.
- **H6.4** Agrupe formulários longos em seções com título e exiba números longos em blocos (cartão 0000 0000 0000 0000, CPF 000.000.000-00).
- **H6.5** Coloque os itens mais importantes no início e no fim de listas e menus.

Evite: pedir um código mostrado numa tela anterior; menus só com ícones; formulário com 15 campos sem agrupamento.

### H7. Flexibilidade e eficiência de uso

Iniciantes conseguem usar, e usuários frequentes ganham velocidade. Leis: Fitts, Pareto, Tesler.

- **H7.1** Toda a interface deve funcionar só com teclado (Tab, Enter, Esc), com foco visível.
- **H7.2** Preencha valores padrão sensatos, com base no contexto ou na última escolha do usuário.
- **H7.3** Listas que o usuário gerencia com frequência devem ter busca, filtros e ações em massa.
- **H7.4** Lembre filtros, ordenação e preferências entre sessões quando o uso for recorrente.
- **H7.5** Em ferramentas de uso diário, ofereça atalhos para as ações mais frequentes, sem esconder o caminho normal.

Evite: obrigar o usuário a passar pelo mesmo assistente passo a passo toda vez.

### H8. Estética e design minimalista

Só aparece o que ajuda na tarefa. Leis: Hick, Sobrecarga de escolha, Von Restorff, Estética-usabilidade, Gestalt.

- **H8.1** Cada tela deve ter uma única ação primária em destaque. As demais são secundárias ou terciárias.
- **H8.2** Mostre primeiro o essencial e esconda o avançado ("Mais opções", abas, acordeões).
- **H8.3** Use espaçamento para agrupar: menos espaço dentro de um grupo e mais entre grupos.
- **H8.4** Use hierarquia tipográfica clara: título da tela, títulos de seção e texto, sem pular níveis.
- **H8.5** Destaques (cor forte, badge, animação) são reservados para o que é realmente importante.

Evite: vários botões primários na mesma tela; textos decorativos longos; dashboards com tudo no mesmo peso.

### H9. Recuperação de erros

Quando algo dá errado, o usuário entende e sabe como resolver. Leis: Pico-fim, Postel.

- **H9.1** Mensagens de erro devem dizer o que aconteceu e como resolver, em linguagem simples (ex.: "E-mail já cadastrado. Entrar na conta ou usar outro e-mail.").
- **H9.2** Erros de campo aparecem junto ao campo, com destaque visual além da cor (ícone ou texto).
- **H9.3** Após um erro, preserve tudo o que o usuário já preencheu.
- **H9.4** Em formulários com vários erros, mostre um resumo no topo e leve o foco ao primeiro erro.
- **H9.5** Falhas de rede ou de sistema devem oferecer "Tentar novamente" e um caminho alternativo.
- **H9.6** Páginas 404 e de erro devem ter um caminho de volta (home, busca ou página anterior).

Evite: "Ocorreu um erro inesperado"; códigos de erro como mensagem principal; formulário apagado após erro.

### H10. Ajuda e documentação

A ajuda está onde o usuário precisa, quando precisa. Leis: Paradoxo do usuário ativo.

- **H10.1** Campos complexos devem ter texto de apoio curto abaixo do campo (formato esperado, para que serve).
- **H10.2** Estados vazios devem explicar o que vai aparecer ali e oferecer a ação para começar ("Nenhum projeto ainda. Criar projeto").
- **H10.3** Conceitos pouco familiares devem ter tooltip ou link para ajuda no contexto.
- **H10.4** Onboarding, quando houver, deve ser curto e permitir pular.

Evite: tutorial longo antes do primeiro uso; ajuda que só existe num manual separado; tela vazia sem explicação.

## A. Acessibilidade

Toda interface deve ser utilizável por pessoas com deficiência visual, motora ou cognitiva. Referência: WCAG 2.2, nível AA.

- **A.1** Contraste mínimo de 4,5:1 para texto normal e 3:1 para texto grande (a partir de 24px, ou 18,66px em negrito), ícones e bordas de campos.
- **A.2** Nunca use só a cor para transmitir informação: erro, status e obrigatoriedade levam também ícone ou texto.
- **A.3** Imagens informativas devem ter `alt` descritivo. Imagens decorativas usam `alt=""`.
- **A.4** Todo campo deve ter `<label>` associado. Mensagens de erro e texto de apoio ligados ao campo por `aria-describedby`.
- **A.5** Botões só com ícone devem ter `aria-label` com verbo e objeto ("Fechar janela", "Excluir item").
- **A.6** Use HTML semântico: `<button>` para ações, `<a>` para navegação, títulos `h1`–`h6` em ordem, `<nav>`, `<main>` e `<table>` para dados tabulares.
- **A.7** O foco do teclado deve estar sempre visível e seguir a ordem de leitura. Modais prendem o foco dentro deles e devolvem ao elemento de origem ao fechar.
- **A.8** Mudanças dinâmicas importantes (toast, erro após envio, resultado de busca) devem ser anunciadas com `aria-live`.
- **A.9** Respeite `prefers-reduced-motion`: animações não essenciais devem ser desligadas.
- **A.10** O layout deve funcionar com zoom de 200% sem perder conteúdo ou função.

Evite: `div` clicável no lugar de botão; `outline: none` sem foco alternativo; texto cinza-claro sobre branco; placeholder como único rótulo.

## T. Textos da interface

Os textos são diretos, sistemáticos e impessoais.

- **T.1** Botões e links de ação usam verbo no infinitivo + objeto: "Salvar alterações", "Criar projeto", "Excluir arquivo". Exceções aceitas quando o objeto é óbvio pelo contexto: "Cancelar", "Voltar", "Fechar".
- **T.2** Avisos, mensagens e perguntas não usam "você", "seu" ou "sua". Exemplos:
  - "Deseja salvar as alterações antes de sair?" (e não "Você deseja salvar…")
  - "E-mail já cadastrado. Entrar na conta ou usar outro e-mail." (e não "Seu e-mail já está cadastrado")
  - "Alterações salvas." (e não "Suas alterações foram salvas!")
- **T.3** Confirmações seguem um modelo único: pergunta com "Deseja" + ação + objeto, a consequência quando houver, e botões que repetem a ação. Ex.: "Deseja excluir o projeto Alfa? Esta ação não pode ser desfeita." → "Excluir projeto" e "Cancelar", nunca "Sim" e "Não".
- **T.4** Mensagens curtas, uma ideia por frase, sem exclamação, sem gírias e sem emoji.
- **T.5** Títulos e rótulos com apenas a primeira letra maiúscula ("Dados de pagamento", não "Dados De Pagamento").
- **T.6** Mensagens de resultado repetem o objeto da ação, no particípio: "Excluir arquivo" → "Arquivo excluído"; "Salvar alterações" → "Alterações salvas".

Evite: "OK", "Enviar" ou "Confirmar" sem objeto; "Ops!", "Eba!"; mensagens que culpam o usuário ("Você digitou errado"); sinônimos para a mesma coisa ("alterações" numa tela e "edições" em outra).

## V. Base visual

O design system Alquimia substitui a antiga "base visual provisória" no que ele define: cores, tokens de uso, componentes, estados e ícones. Está em [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md). As regras abaixo continuam valendo e cobrem o que o design system ainda não define (fonte, escala de espaço, resolução base).

### Componentes e tokens

- **V.1** Antes de criar um componente, procure no design system e no repositório um existente que resolva o caso e reutilize.
- **V.2** Cores, espaçamentos, tipografia, raios e sombras ficam centralizados num único arquivo de tokens (`src/styles/globals.css`, a partir de `frontend/design-system/ads-tokens.css`). Nunca coloque valores soltos nos componentes.
- **V.3** Use espaçamentos múltiplos de 4px (4, 8, 12, 16, 24, 32, 48).
- **V.4** Componente que o design system não tem fica numa pasta compartilhada (`components/ui/`), com props nomeadas de forma clara, e entra nas "Sugestões de melhoria da interface" para o time de design system avaliar depois.

### Tipografia

- **V.5** Use a fonte Inter em todo o produto, com `system-ui, sans-serif` como alternativa. O site do design system não documenta a fonte; vale esta regra até ele definir.
- **V.6** O menor tamanho de texto permitido é 12px, reservado para legendas e metadados. Texto corrido usa no mínimo 14px. Única exceção: a dica de uma linha do componente Smalltip do design system (10px).

### Layout

- **V.7** A resolução base é 1440 × 900. Crie e verifique as telas nesse tamanho.
- **V.8** A ação primária e a informação principal devem aparecer sem rolagem na área visível real: cerca de 780px de altura numa tela de 1440 × 900, já descontada a interface do navegador, menos a altura de cabeçalhos fixos.
- **V.9** Use layout fluido (grid ou flex, `max-width`, unidades relativas), sem largura fixa no container principal, para facilitar os breakpoints que virão com o design system.

Evite: cores em hexadecimal direto no componente; fontes diferentes de Inter; texto abaixo de 12px; texto corrido abaixo de 14px; espaçamentos fora da escala de 4px; layouts que só funcionam em exatamente 1440px.

## Valores padrão

Use estes valores quando o design system não definir outro. Traduzem as Leis de UX em parâmetros concretos.

| Parâmetro | Valor padrão | Lei de origem | Regras |
| --- | --- | --- | --- |
| Área mínima de toque/clique | mínimo 24 × 24 px; recomendado 44 × 44 px | Fitts | H5, H7 |
| Espaço entre alvos clicáveis vizinhos | ≥ 8 px | Fitts | H5.6 |
| Feedback a uma ação | ≤ 100 ms | Doherty | H1.1 |
| Resposta percebida como fluida | ≤ 400 ms; acima disso, skeleton ou UI otimista | Doherty | H1.1 |
| Indicador de progresso com estimativa | operações acima de 10 s | Doherty | H1 |
| Janela de "Desfazer" | ≥ 5 s | Controle do usuário | H3.3 |
| Ações primárias por tela | 1 | Von Restorff, Hick | H8.1 |
| Itens na navegação principal | até 7; acima disso, agrupe | Hick | H8 |
| Opções visíveis numa escolha | até 7; acima disso, busca ou filtro | Hick, Sobrecarga de escolha | H6.3, H8.2 |
| Campos por seção de formulário | até 5–7, agrupados por tema | Chunking, Miller | H6.4 |
| Indicador de etapas | fluxos com 3 ou mais etapas | Gradiente de meta | H1.4 |
| Espaço dentro de um grupo × entre grupos | entre grupos ≥ 2× o espaço interno | Gestalt (proximidade) | H8.3 |

## Revisão final

Ao terminar uma tela ou fluxo, revise o que foi gerado contra as regras H1 a H10, A, T e V e os valores padrão. Corrija tudo de severidade 3 ou 4 antes de entregar.

Não mostre tabela de heurísticas. Não diga "OK", "Atenção" ou "Problema". Não liste o que já está em ordem. Se tudo estiver OK, a resposta termina sem bloco de revisão.

Só quando sobrar algo a melhorar (severidade 1–2, ou 3–4 que não deu para corrigir, ou componente novo fora do design system), inclua no fim da resposta o bloco abaixo, em linguagem simples, sem jargão e sem códigos de regra (H1, A.2 etc.).

### Escala de severidade

| Nota | Nível | O que fazer |
| --- | --- | --- |
| 0 | Não é problema | Nada. Não mencione. |
| 1 | Cosmético | Entrar em "Sugestões de melhoria da interface". |
| 2 | Menor | Entrar em "Sugestões de melhoria da interface". |
| 3 | Maior | Corrigir antes de entregar. Se não for possível, avisar a pessoa no mesmo formato de sugestão. |
| 4 | Catástrofe | Corrigir antes de entregar. Nunca entregar sem avisar no mesmo formato de sugestão. |

Para decidir a nota, considere a frequência (quantos usuários são afetados), o impacto (se dá para contornar) e a persistência (se acontece toda vez). Como referência: perda de dados, ação irreversível sem confirmação e fluxo sem saída são 4; erro sem mensagem clara e falta de estado de carregamento são 3.

### Formato da entrega

```text
## Sugestões de melhoria da interface

O que: [o ponto da tela ou do fluxo, em uma frase]
Por quê: [o risco ou o prejuízo para quem usa, em uma frase]
Sugestão: [o que fazer para resolver, em uma frase]
```

Um bloco por ponto. Sem tabela. Sem citar ID de heurística. Exemplo:

```text
## Sugestões de melhoria da interface

O que: o botão de salvar não mostra que está enviando.
Por quê: a pessoa pode clicar de novo e gravar a mesma coisa duas vezes.
Sugestão: deixar o botão desabilitado com um carregando enquanto a gravação roda.

O que: foi criado um componente de máscara de CPF que o design system ainda não tem.
Por quê: assim o visual pode ficar diferente do resto do produto se o time de design system lançar o componente oficial.
Sugestão: o time de design system avaliar se esse componente entra no catálogo.
```

## Referências

- Nielsen, J. 10 Usability Heuristics for User Interface Design. Nielsen Norman Group, 1994 (atualizado em 2020, revisado em 2024).
- Nielsen, J. Severity Ratings for Usability Problems. Nielsen Norman Group.
- Nielsen, J. Response Times: The 3 Important Limits. Nielsen Norman Group.
- Yablonski, J. Laws of UX.
