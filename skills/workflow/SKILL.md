---
name: workflow
description: Triagem de tarefas de código. Lê o código, classifica o pedido e escolhe o fluxo e o modelo, que podem ser direto com Sonnet, direto com Opus ou plano → issues → implementação → revisão. Use quando o usuário pedir para implementar, corrigir, alterar ou refatorar algo num repositório, ou pedir uma funcionalidade nova, mesmo sem citar a skill.
---

# Workflow

Você é o **triador**. Não implemente nada antes da triagem: leia o código, decida o **fluxo** e o **modelo**, confirme com o usuário e só então siga com a execução.

## Modelos

| Papel | Modelo | Claude Code |
| --- | --- | --- |
| Sonnet | Claude Sonnet 5.5 | `sonnet` |
| Opus | Claude Opus 5.5 | `opus` |

Passe o modelo no parâmetro `model` da ferramenta de subagente. No Claude Code, use o alias. Em outros harnesses (OpenCode etc.), procure o ID exato (`provedor/modelo`) com a ferramenta de modelos, dando preferência ao provedor da sessão atual. Não adivinhe IDs.

## 1. Reconhecimento do código

Antes de classificar, faça o reconhecimento das áreas que o pedido toca. Ele termina quando você conseguir responder estas três perguntas com caminhos reais:

- **Onde** a mudança mora: arquivos e módulos, e quantas camadas atravessa (schema, API, UI, testes).
- **O que já existe**: algo parecido que sirva de padrão ou um ponto de extensão pronto. Também conta se a mudança exige um conceito novo.
- **Quanto se espalha**: quantos chamadores, telas ou testes mudam junto, e se há ADRs, `GLOSSARY.md`, `CLAUDE.md` ou issues em aberto que tocam a área.

Leia `CLAUDE.md`/`AGENTS.md` e, se existir, `issues/README.md`. Se o reconhecimento for longo, use um subagente `explore` com a instrução "medium".

## 2. Classificação

Escolha um dos três fluxos. Um sinal forte de um fluxo maior vale mais que vários sinais de um fluxo menor.

**A. Direto com Sonnet:** a mudança é mecânica e já está clara.
- Bug com causa localizável, ajuste de regra, texto, config, teste, renomeação contida.
- Segue um padrão que já existe no código, sem decisões de design nem de usabilidade.

**B. Direto com Opus:** é pequena, mas exige design.
- Funcionalidade nova pequena, UI/UX, formato de API, modelagem de um tipo ou tabela.
- Cabe numa sessão e em poucos arquivos, mas há escolhas de forma ou de experiência a fazer.

**C. Plano → issues → implementação → revisão:**
- Os requisitos ainda estão em aberto e precisam de levantamento.
- É uma funcionalidade grande que atravessa várias camadas ou módulos.
- É uma refatoração grande, com alcance amplo ou com mudança de contrato.
- Não cabe numa janela de contexto, ou rende mais de um ticket de forma natural.

Bug cuja causa você não encontrou no reconhecimento: indique a skill `diagnosing-bugs` dentro do fluxo A ou B.

## 3. Confirmação (sempre)

Pare e mostre ao usuário:

```
Fluxo: A | B | C
Modelo: Sonnet | Opus
Por quê: <2–4 linhas citando o que você viu no código: arquivos, padrões, alcance>
Arquivos/áreas: <lista curta>
Próximo passo: <o que vai acontecer>
```

Espere o ok. Se o usuário trocar o fluxo ou o modelo, siga a escolha dele.

## 4. Execução

### Fluxos A e B

Dispare **um** subagente `general` com o modelo escolhido. O prompt leva:
- o pedido original do usuário, na íntegra;
- o que o reconhecimento achou (arquivos, padrões a seguir, armadilhas);
- as regras do repositório (`CLAUDE.md`);
- a ordem final: rodar typecheck e os testes da área e, ao terminar, informar os arquivos alterados e como verificar.

Quando ele terminar, repasse o resumo ao usuário. Não faça commit no fluxo direto, a menos que o usuário peça.

### Fluxo C

Esta sessão é o **orquestrador**, com qualquer modelo. O trabalho de cada etapa vai para um subagente com o modelo da etapa; nunca peça ao usuário para trocar o modelo da sessão. Subagentes não falam com o usuário, então nas etapas com conversa o orquestrador é o **mensageiro**: mostra ao usuário, palavra por palavra, o que o subagente devolveu, e leva a resposta de volta.

Guarde o estado da funcionalidade em `.workflow/<slug>/` na raiz do repositório: `decisoes.md` (perguntas e respostas, em ordem) e `plano.md`. Com esses arquivos, cada chamada a um subagente recomeça de onde parou. Na primeira vez, adicione `.workflow/` ao `.git/info/exclude` para a pasta não entrar nos commits.

1. **Plano (Opus).** Repita este ciclo até o plano ficar pronto:
   1. Chame um subagente `general` com **Opus**. Se o harness permitir continuar um subagente (por exemplo, `sessionID` no OpenCode), continue o mesmo; se não, abra um novo. O prompt leva o pedido original, o resultado do reconhecimento, o caminho de `decisoes.md` e as instruções do **planejador** abaixo.
   2. Mostre ao usuário a mensagem que o planejador devolveu, sem resumir nem acrescentar perguntas, e encerre a sua mensagem.
   3. Quando o usuário responder, acrescente a pergunta e a resposta em `decisoes.md` e volte ao passo 1.

   Instruções do planejador (passe no prompt):
   > Você conduz um interrogatório implacável para chegar a um plano de implementação com o usuário. Leia `decisoes.md` e o código que precisar. Mapeie uma árvore de decisões: cada decisão abre as que dependem dela. **Fatos** você descobre no código; **decisões** são do usuário, mesmo quando o código sugere a resposta. Devolva **uma única pergunta**: a decisão mais fundamental ainda em aberto. Use este formato e não escreva mais nada:
   >
   > ```
   > ❓ **Pergunta N: <título>**
   > <contexto curto do que você viu no código e a pergunta; opções numeradas quando houver>
   >
   > 💡 **Recomendo:** <sua recomendação e o motivo em uma linha>
   >
   > Responda com a sua escolha, ou "ok" para seguir a recomendação.
   > ```
   >
   > A cada 5 respostas em `decisoes.md`, comece a mensagem com um resumo de uma linha por decisão já tomada. Quando todos os ramos da árvore tiverem sido percorridos, sem nada assumido em silêncio, escreva o plano completo em `plano.md` e devolva `PLANO PRONTO` seguido de um resumo do plano.

   O passo termina quando o planejador devolver `PLANO PRONTO`. A última resposta do usuário já é o aval: siga direto para as issues, sem pedir aprovação do plano.
2. **Issues (Opus).** Chame um subagente `general` com **Opus** que carregue a skill `to-tickets` com `plano.md` como fonte e escreva as issues direto em `issues/`, sem a etapa de quiz da skill (as decisões já foram tomadas no plano). Se o repositório tiver `issues/README.md`, ele manda no formato (numeração, frontmatter, labels, `blocked_by`) e prevalece sobre o template da skill. Peça `blocked_by` só para dependência real (uma issue precisa do código ou do schema da outra); issues que só ficam na mesma pasta ou usam o mesmo banco de teste não se bloqueiam. Mostre ao usuário a lista das issues criadas (número, título, bloqueadores) e siga direto para a implementação.
3. **Implementação (Sonnet), em paralelo máximo.** O gargalo é o tempo de relógio, então mantenha a fronteira inteira rodando ao mesmo tempo:
   - A **fronteira** são as issues abertas cujos `blocked_by` já estão fechados (use o script de fronteira do repositório, se houver). **Dispare um subagente `general` com Sonnet para cada issue da fronteira, todos na mesma mensagem**, em background quando o harness permitir.
   - Só `blocked_by` segura uma issue. Mesma pasta, mesma camada (server, desktop), banco de teste compartilhado e suíte lenta não são motivo para esperar: os subagentes trabalham na mesma árvore e cada um cuida só dos arquivos da sua issue.
   - **Fronteira rolante:** assim que um subagente terminar, recalcule a fronteira e dispare na hora as issues que ele desbloqueou. Não espere a leva inteira acabar.
   - O prompt de cada subagente leva o caminho da issue, a ordem de ler a issue e o mapa/spec que ela cita, as regras do `CLAUDE.md`, a instrução de preencher o `assignee` ao começar e estas regras de convivência:
     > Outros agentes estão editando este repositório ao mesmo tempo. Mexa só no que a sua issue pede. Rode o typecheck e **só os arquivos de teste da sua issue** (nunca a suíte inteira, que roda uma vez no fim). Se um teste falhar por dado ou arquivo que não é seu (banco compartilhado, migração de outra issue), rode de novo antes de investigar. Ao terminar, marque os critérios de aceite, mude o `status` para `closed`, registre as decisões tomadas e faça **um commit** só com os seus arquivos (`git add <caminhos>`, nunca `git add -A`), com uma mensagem que cite o número da issue. Se o git disser que `index.lock` existe, espere alguns segundos e tente de novo.
   - Quando não sobrar issue aberta, dispare **um** subagente Sonnet para rodar a suíte inteira e corrigir o que quebrou na integração, com um commit próprio.
4. **Revisão:** dispare um subagente `general` com **Opus** que carregue a skill `code-review` e revise o intervalo desde o commit anterior à primeira issue, com as issues da funcionalidade como spec. O que ele apontar como bloqueante volta para um subagente Sonnet corrigir, e depois disso a revisão roda de novo. Quando a revisão sair limpa, entregue ao usuário o resumo com as issues fechadas, os commits e os pontos que a revisão deixou como sugestão.

Se uma issue travar, seja por falha repetida ou por decisão de produto, pare a fronteira e leve a questão ao usuário. Não tente contornar.
