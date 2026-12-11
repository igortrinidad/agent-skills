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

O plano e as issues são **conversas com o usuário** e precisam rodar nesta sessão com Opus. Se a sessão não estiver em Opus, peça ao usuário para trocar o modelo antes de continuar.

1. **Plano:** chame a ferramenta de skill com `grilling` e entregue o interrogatório a ela. A partir daqui, a `grilling` é quem manda no formato:
   - Cada rodada traz só a **fronteira** da árvore de decisões, ou seja, as perguntas cujos pré-requisitos já foram respondidos. Uma pergunta que depende de outra ainda em aberto fica para uma rodada seguinte.
   - As perguntas vão em texto no chat, no formato ❓ **Qn** / ➡️ recomendação definido pela `grilling`. Depois de cada rodada, espere as respostas antes de recalcular a fronteira.
   - Escreva as perguntas como mensagem. A ferramenta de perguntas com opções fica só para a confirmação da seção 3.
   - O reconhecimento serve de **contexto** para as perguntas. Cada decisão de design continua sendo uma pergunta ao usuário, mesmo quando o código sugere uma resposta.
   - Se a skill `grilling` não carregar, pare e peça ao usuário para instalá-la (`npx skills add mattpocock/skills --skill grilling -g`).

   O passo termina quando a fronteira estiver vazia e o usuário aprovar o plano de implementação.
2. **Issues:** carregue a skill `to-tickets` e publique em `issues/`. Se o repositório tiver `issues/README.md`, ele manda no formato (numeração, frontmatter, labels, `blocked_by`) e prevalece sobre o template da skill. O passo termina quando os arquivos estiverem escritos e o usuário tiver aprovado a quebra.
3. **Implementação:** trabalhe a **fronteira**, ou seja, as issues abertas cujos bloqueadores já estão fechados (use o script de fronteira do repositório, se houver). Para cada issue, dispare um subagente `general` com **Sonnet**, um por issue:
   - O prompt leva o caminho da issue, a ordem de ler a issue e o mapa/spec que ela cita, as regras do `CLAUDE.md`, e a instrução de preencher o `assignee` ao começar.
   - Ao terminar, o subagente marca os critérios de aceite, muda o `status` para `closed`, registra as decisões tomadas pelo caminho e faz **um commit por issue**, adicionando só os arquivos dela (`git add <caminhos>` e nunca `git add -A`), com uma mensagem que cite o número da issue.
   - Por padrão, rode as issues da fronteira **em sequência**. Use paralelo só quando duas issues desbloqueadas mexerem em áreas disjuntas. Em caso de dúvida, rode em sequência.
   - Depois de cada rodada, recalcule a fronteira até não sobrar issue do conjunto.
4. **Revisão:** dispare um subagente `general` com **Opus** que carregue a skill `code-review` e revise o intervalo desde o commit anterior à primeira issue, com as issues da funcionalidade como spec. O que ele apontar como bloqueante volta para um subagente Sonnet corrigir, e depois disso a revisão roda de novo. Quando a revisão sair limpa, entregue ao usuário o resumo com as issues fechadas, os commits e os pontos que a revisão deixou como sugestão.

Se uma issue travar, seja por falha repetida ou por decisão de produto, pare a fronteira e leve a questão ao usuário. Não tente contornar.
