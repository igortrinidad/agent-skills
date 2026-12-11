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

1. **Plano:** faça um interrogatório implacável até chegar a um entendimento comum com o usuário. Este passo tem formato próprio e substitui o da skill `grilling` (não a carregue aqui, porque ela pergunta em lotes):
   - Mapeie uma **árvore de decisões**: cada decisão abre as decisões que dependem dela. Mantenha essa árvore só para você.
   - **Uma pergunta por mensagem.** Escolha a decisão mais fundamental que ainda está em aberto, pergunte e encerre a mensagem. Espere a resposta antes de escrever a próxima pergunta. Cada resposta muda a árvore, então decida a próxima pergunta só depois de ler a resposta.
   - Formato de cada mensagem:

     ```
     ❓ **Pergunta N: <título>**
     <contexto curto do que você viu no código e a pergunta; opções numeradas quando houver>

     💡 **Recomendo:** <sua recomendação e o motivo em uma linha>

     Responda com a sua escolha, ou "ok" para seguir a recomendação.
     ```
   - Escreva a pergunta como mensagem de texto. A ferramenta de perguntas com opções fica só para a confirmação da seção 3.
   - **Fatos** são trabalho seu: o que der para descobrir no código, descubra (com um subagente `explore`, se for longo) em vez de perguntar. **Decisões** são do usuário: cada decisão de design vira uma pergunta, mesmo quando o código sugere a resposta.
   - A cada 5 perguntas, ou quando o usuário pedir, mostre um resumo curto das decisões tomadas até ali.

   O passo termina quando todos os ramos da árvore tiverem sido percorridos, sem nada assumido em silêncio. Então mostre o plano de implementação completo e espere o usuário aprová-lo.
2. **Issues:** carregue a skill `to-tickets` e publique em `issues/`. Se o repositório tiver `issues/README.md`, ele manda no formato (numeração, frontmatter, labels, `blocked_by`) e prevalece sobre o template da skill. O passo termina quando os arquivos estiverem escritos e o usuário tiver aprovado a quebra.
3. **Implementação:** trabalhe a **fronteira**, ou seja, as issues abertas cujos bloqueadores já estão fechados (use o script de fronteira do repositório, se houver). Para cada issue, dispare um subagente `general` com **Sonnet**, um por issue:
   - O prompt leva o caminho da issue, a ordem de ler a issue e o mapa/spec que ela cita, as regras do `CLAUDE.md`, e a instrução de preencher o `assignee` ao começar.
   - Ao terminar, o subagente marca os critérios de aceite, muda o `status` para `closed`, registra as decisões tomadas pelo caminho e faz **um commit por issue**, adicionando só os arquivos dela (`git add <caminhos>` e nunca `git add -A`), com uma mensagem que cite o número da issue.
   - Por padrão, rode as issues da fronteira **em sequência**. Use paralelo só quando duas issues desbloqueadas mexerem em áreas disjuntas. Em caso de dúvida, rode em sequência.
   - Depois de cada rodada, recalcule a fronteira até não sobrar issue do conjunto.
4. **Revisão:** dispare um subagente `general` com **Opus** que carregue a skill `code-review` e revise o intervalo desde o commit anterior à primeira issue, com as issues da funcionalidade como spec. O que ele apontar como bloqueante volta para um subagente Sonnet corrigir, e depois disso a revisão roda de novo. Quando a revisão sair limpa, entregue ao usuário o resumo com as issues fechadas, os commits e os pontos que a revisão deixou como sugestão.

Se uma issue travar, seja por falha repetida ou por decisão de produto, pare a fronteira e leve a questão ao usuário. Não tente contornar.
