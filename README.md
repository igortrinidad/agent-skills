# agent-skills

Skills de agente que usamos no dia a dia de desenvolvimento. Elas funcionam no **Claude Code**, no **OpenCode**, no **Codex**, no **Cursor** e em outros agentes compatíveis com o padrão [Agent Skills](https://agentskills.io).

## Skills

| Skill | O que faz |
| --- | --- |
| [`workflow`](skills/workflow/SKILL.md) | Faz a triagem de uma tarefa de código. Lê o código, escolhe o fluxo e o modelo e conduz a execução: direto com Sonnet, direto com Opus ou plano → issues → implementação → revisão. |

## Instalação

Requer Node.js 22.20 ou mais recente.

```bash
# 1. A skill workflow (global, vale para todos os projetos)
npx skills add igortrinidad/agent-skills --skill workflow -g

# 2. Dependências usadas pelo fluxo grande
npx skills add mattpocock/skills --skill to-tickets --skill code-review --skill diagnosing-bugs -g
```

O instalador pergunta em quais agentes instalar (Claude Code, OpenCode etc.). Para instalar só no projeto atual, tire o `-g`.

Para conferir: `npx skills list -g`. Para atualizar: `npx skills update`.

<details>
<summary>Instalação manual (sem npx)</summary>

Copie a pasta `skills/workflow` para o diretório de skills do seu agente:

| Agente | Global | Projeto |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/workflow/` | `.claude/skills/workflow/` |
| OpenCode / Codex / outros | `~/.agents/skills/workflow/` | `.agents/skills/workflow/` |

```bash
git clone https://github.com/igortrinidad/agent-skills.git
cp -r agent-skills/skills/workflow ~/.claude/skills/
```

Faça o mesmo com as dependências do [mattpocock/skills](https://github.com/mattpocock/skills).

</details>

## Usando a skill `workflow`

### Como chamar

Descreva a tarefa normalmente. O agente aciona a skill sozinho quando o pedido é implementar, corrigir, alterar ou refatorar algo. Para forçar o uso:

```
/workflow adicionar filtro por data na tela de requisições do admin
```

Ou, em linguagem natural: *"Use a skill workflow: preciso refatorar o módulo de cobrança para suportar várias moedas."*

### O que acontece

1. **Análise do código.** O agente lê `CLAUDE.md`/`AGENTS.md`, `issues/README.md` e as partes do código que o pedido toca. Ele levanta onde a mudança fica, que padrões já existem e quanto da base ela afeta.
2. **Classificação** em um de três fluxos:

   | Fluxo | Quando | Modelo |
   | --- | --- | --- |
   | **A. Direto** | Mudança mecânica e clara: bug localizado, ajuste, algo que segue um padrão existente | Sonnet 5.5 |
   | **B. Direto com design** | Funcionalidade nova pequena, UI/UX, formato de API, modelagem | Opus 5.5 |
   | **C. Plano → issues** | Requisitos em aberto, funcionalidade grande, refatoração grande, não cabe numa sessão | Opus 5.5 planeja, Sonnet 5.5 implementa, Opus 5.5 revisa |

3. **Confirmação.** O agente mostra o fluxo, o modelo, o motivo (citando os arquivos que viu) e o próximo passo, e espera o seu ok. Você pode trocar o fluxo ou o modelo nessa hora.
4. **Execução:**
   - **A e B:** um subagente com o modelo escolhido faz a tarefa, roda typecheck e testes e devolve um resumo. Não faz commit.
   - **C:**
     1. **Plano (Opus):** primeiro, o agente levanta todas as decisões em aberto. Depois, enxuga a lista para **no máximo 12 perguntas**: descobre os fatos no código, assume as decisões de baixo risco (e anota o motivo) e junta as que andam juntas. As perguntas vêm **uma por vez**, com um texto curto em linguagem simples explicando a situação, as opções e uma recomendação. Responda com a sua escolha ou "ok" para seguir a recomendação. Depois da última resposta, o resto do fluxo roda sozinho.
     2. **Issues (Opus):** a skill `to-tickets` escreve uma issue por fatia em `issues/`, seguindo o `issues/README.md` do projeto se houver um, e mostra a lista criada.
     3. **Implementação (Sonnet), em paralelo:** um subagente para cada issue desbloqueada, todos ao mesmo tempo. Só uma dependência declarada (`blocked_by`) faz uma issue esperar. Quando um termina, as issues que ele desbloqueou saem na hora. Cada subagente roda só os testes da própria issue e faz **um commit por issue**. No fim, um subagente roda a suíte inteira e corrige o que quebrou na integração.
     4. **Revisão (Opus):** um subagente com a skill `code-review`. O que ele apontar como bloqueante volta para um Sonnet corrigir.
     5. **Próxima rodada:** o agente junta o que ficou de fora: as perguntas além das 12, as dúvidas e divergências da implementação e as correções que você fez em decisões assumidas. Se sobrar algo, ele avisa que precisa de uma nova rodada, explica o que ela vai decidir e pergunta se pode começar.

> Você não precisa trocar o modelo da sessão. A sessão principal só orquestra: cada etapa roda num subagente com o modelo certo, e a sessão repassa as perguntas e respostas entre você e o subagente. As decisões e o plano ficam em `.workflow/<funcionalidade>/`, fora do git.

### Exemplos

| Pedido | Fluxo provável |
| --- | --- |
| "O botão de salvar não desabilita durante o envio no formulário de clientes" | A, Sonnet |
| "Trocar o texto do e-mail de boas-vindas" | A, Sonnet |
| "Adicionar uma tela de configurações de notificação para o usuário" | B, Opus |
| "Criar um endpoint para exportar relatório em CSV" | B, Opus |
| "Sistema de assinaturas com planos, cobrança recorrente e painel" | C |
| "Migrar a autenticação de sessão para JWT em todo o app" | C |

### Convenções que a skill espera no projeto (opcionais)

- **`CLAUDE.md` ou `AGENTS.md`:** as regras do repositório. São repassadas a todos os subagentes.
- **`issues/README.md`:** o formato das issues locais (numeração, frontmatter, `blocked_by`, labels). Quando existe, prevalece sobre o template padrão da `to-tickets`.
- **Script de fronteira** (por exemplo, `scripts/fronteira.py`): lista as issues abertas e desbloqueadas. Sem ele, o agente calcula a fronteira lendo o `blocked_by` das issues.

## Modelos

A skill usa **Claude Sonnet 5.5** e **Claude Opus 5.5**. No Claude Code, usa os aliases `sonnet`/`opus`. Em outros agentes, procura o ID exato do modelo no provedor da sessão. Para usar outros modelos, edite a tabela "Modelos" em [`skills/workflow/SKILL.md`](skills/workflow/SKILL.md).

## Contribuindo

Cada skill fica em `skills/<nome>/SKILL.md`. Abra um PR com a skill nova ou com a alteração e descreva no PR um caso real em que ela foi usada.
