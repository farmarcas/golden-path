---
name: ux-guidelines
description: >-
  Aplica as heurísticas de Nielsen e as Leis de UX em toda tela, fluxo e
  componente: estados, textos em português, acessibilidade e, só quando houver
  algo a melhorar, as "Sugestões de melhoria da interface". Use ao criar ou
  alterar interface, formulário, modal, mensagem, tabela ou fluxo de várias etapas.
---

# Guia de UX

Esta skill é o procedimento. As regras (H1 a H10, A, T, V e valores padrão) estão em `frontend/UX-GUIDELINES.md`. O visual e os componentes estão em `frontend/DESIGN-SYSTEM.md`. Leia o guia de UX antes de seguir os passos.

Vale para qualquer pessoa que peça interface, mesmo sem pedir usabilidade: aplicar este guia faz parte da entrega.

## Quando aplicar

Leia esta skill antes de:

- criar ou alterar tela, página, fluxo, formulário, modal, tabela, menu ou componente de interface;
- escrever texto de botão, mensagem, erro, confirmação ou estado vazio;
- revisar uma interface que já existe.

Pule quando o pedido for só backend, banco ou ambiente, sem nenhuma mudança visível.

## Passos obrigatórios

1. Em uma frase, nomeie a **tarefa principal** do usuário na tela ou no fluxo.
2. Defina a **ação primária**. Só pode haver uma por tela (H8.1).
3. Liste os **estados**: carregando, vazio, erro, sucesso e sem permissão. Implemente todos, não só o caminho feliz.
4. Procure um componente pronto em `frontend/DESIGN-SYSTEM.md` e no repositório antes de criar algo (V.1, H4.1).
5. Se a tarefa ou o público não estiverem claros, pergunte antes de gerar código. Só pergunta de negócio, no máximo 2 por etapa (`SPECKIT.md`).
6. Construa seguindo `component-development` (estrutura) e `styling-tailwind` (visual), aplicando H1 a H10, A, T e V.
7. Escreva todos os textos em português do Brasil, na linguagem do usuário final, pelas regras T.
8. Confira a interface contra o guia e feche o checklist abaixo.
9. Se sobrar algo que não está OK, termine a resposta com **Sugestões de melhoria da interface**, no formato de `frontend/UX-GUIDELINES.md` (seção "Formato da entrega"). Se tudo estiver OK, não mencione a revisão.

## Prioridade em conflito

1. O que a pessoa pediu explicitamente, incluindo design system ou identidade visual que ela informar.
2. Identidade visual e design system do projeto existente, quando houver.
3. O design system Alquimia, em projeto novo sem outra referência.
4. As regras deste guia. Comportamento e acessibilidade valem sempre.
5. Convenções da plataforma.

Quando a identidade visual vier do pedido ou do projeto existente, use a skill `design-system` para decidir a fonte antes de aplicar estas regras.

Se o pedido violar regra de severidade 3 ou 4, faça o que foi pedido e avise no formato de sugestão (O que / Por quê / Sugestão), em linguagem simples.

## Severidade

- 0: não mencione.
- 3 ou 4: corrija antes de entregar. Se não for possível, avise a pessoa no formato de sugestão.
- 1 ou 2: entre em "Sugestões de melhoria da interface".
- Referência: perda de dados, ação irreversível sem confirmação e fluxo sem saída são 4. Erro sem mensagem clara e falta de estado de carregamento são 3.

## Como falar com a pessoa

- Sem tabela de heurísticas. Sem "OK", "Atenção" ou "Problema". Sem códigos (H1, A.2, T.3).
- Só mostre o que ainda precisa melhorar.
- Cada ponto usa o mesmo espírito do Spec Kit:

```text
O que: [o ponto, em uma frase]
Por quê: [o risco ou o prejuízo para quem usa, em uma frase]
Sugestão: [o que fazer para resolver, em uma frase]
```

## Os pontos que mais falham

Confira estes primeiro, porque são os que mais passam despercebidos:

- botão de envio sem estado de carregamento e sem bloqueio de clique duplo (H1.1, H1.2);
- só o caminho feliz: faltam vazio, erro e carregando (lista de estados do passo 3);
- erro de campo só na cor, ou texto genérico como "Ocorreu um erro" (H9.1, H9.2, A.2);
- campo sem `label` visível, com placeholder no lugar dele (H6.1, A.4);
- ação destrutiva sem confirmação nomeando o objeto, ou colada em "Salvar" (H5.4, H5.6);
- texto com "você", "seu", "sua", exclamação, "OK" ou "Confirmar" sem objeto (T.1 a T.4);
- mais de um botão primário na tela (H8.1);
- cor, fonte ou espaço fora dos tokens do design system (H4.1, V.2, V.3).

## Checklist de conclusão

- [ ] Tarefa principal e ação primária definidas; só há uma ação primária por tela.
- [ ] Carregando, vazio, erro, sucesso e sem permissão tratados (ou ausência justificada).
- [ ] Componentes e tokens do design system; componente novo justificado e, se existir, listado nas sugestões.
- [ ] Todo campo com `label`, texto de apoio quando preciso, erro junto ao campo.
- [ ] Teclado completo, foco visível, `aria-label` em botão só de ícone, `aria-live` em mudança dinâmica.
- [ ] Textos em português do Brasil pelas regras T; datas, números e moedas no padrão brasileiro.
- [ ] Ações destrutivas com confirmação ou "Desfazer" e longe das ações comuns.
- [ ] Se houver pendência, a resposta traz "Sugestões de melhoria da interface" no formato O que / Por quê / Sugestão. Se tudo estiver OK, a revisão não aparece.

## Limites desta skill

- Estrutura de pastas, props, estado e hooks: `frontend/react/skills/component-development/SKILL.md`.
- Tokens, classes e componentes visuais: `frontend/react/skills/styling-tailwind/SKILL.md` e `frontend/react/skills/design-system/SKILL.md`.
- Não cobre teste de usabilidade com pessoas reais nem pesquisa com usuários.
