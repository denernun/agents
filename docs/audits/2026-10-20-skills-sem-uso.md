# Skills sem uso — revisão para o AgentHub (2026-10-20)

**Fonte:** contadores de uso do Claude Code (`~/.claude.json` → `skillUsage`, total desde a instalação, ~ago/2026) + 50 sessões de 13 a 20/10/2026.
**Atenção:** só mede o **Claude Code**. Uso no Codex, Cursor, Kiro e outros harnesses não aparece aqui — conferir lá antes de remover, porque o AgentHub distribui a mesma configuração para todos.
**Custo:** skills que o modelo pode acionar sozinho ocupam contexto (nome + descrição) em toda sessão; skills só de comando `/` (`disable-model-invocation: true`) custam ~0.

## A) Zero uso — candidatas a remover (o modelo pode acionar)

| Skill | Assunto | Tokens est./sessão |
|---|---|---|
| constraint-driven-development | contrato de qualidade (CONSTRAINTS.md) | ~227 |
| unlazy | disciplina de conclusão em tarefas longas | ~117 |
| deprecation-and-migration | descontinuação e migração de sistemas/APIs | ~89 |
| browser-testing-with-devtools | testes no navegador via Chrome DevTools MCP | ~88 |
| frontend-ui-engineering | UI de produção e acessibilidade | ~82 |
| performance-optimization | otimização de desempenho | ~79 |
| documentation-and-adrs | ADRs e documentação de decisões | ~78 |
| shipping-and-launch | checklist de lançamento em produção | ~72 |
| receiving-code-review | como receber feedback de revisão | ~63 |
| verification-before-completion | verificar antes de declarar pronto | ~63 |
| ci-cd-and-automation | pipelines de CI/CD | ~56 |
| using-git-worktrees | trabalho isolado com git worktree | ~53 |
| browser-harness | controle de navegador via CDP (duplica o plugin `browser-harness`) | ~50 |
| archify-review | revisão de issues/PRs do Archify | ~49 |
| dispatching-parallel-agents | dividir tarefas em agentes paralelos | ~33 |
| finishing-a-development-branch | fechamento de branch | ~32 |
| writing-skills | criar e editar skills | ~27 |
| ide-file-operations | ler/gravar arquivos pelo RAD Studio (Delphi) | ~26 |
| project-management | gerenciar units/projeto no RAD Studio (Delphi) | ~22 |
| debugging | breakpoints e depuração no RAD Studio (Delphi) | ~20 |
| orchestration | coordenação de workers no Orca (instalada pelo Orca) | ~3 |

**Subtotal: cerca de 1,4k tokens est. por sessão.**

- As três de RAD Studio (`ide-file-operations`, `project-management`, `debugging`) têm a ver com o ERP Delphi e nunca foram usadas. Ver se dependem de um MCP do RAD Studio que não está instalado.
- `orchestration` vem do Orca e pode voltar sozinha se o Orca reinstalar.

## B) Zero uso — só rodam via comando `/` (custo de contexto ~0)

| Skill | Assunto |
|---|---|
| grill-me | sabatina sobre um plano |
| handoff | passar o trabalho para outro agente |
| setup-matt-pocock-skills | configuração inicial das skills de engenharia |
| triage | triagem de issues |
| wayfinder | navegação/orientação |

Removê-las é só organização: não economiza contexto.

## C) Zero uso, mas citadas no `AGENTS.md` do erpclass-erp — decidir junto

| Skill | Tokens est./sessão |
|---|---|
| security-and-hardening | ~150 |
| git-workflow-and-versioning | ~112 |
| observability-and-instrumentation | ~85 |
| using-agent-skills | ~64 |
| explore-codebase | ~46 |
| refactor-safely | ~43 |

O AGENTS.md as recomenda, mas o Claude nunca as acionou. Ou falta um gatilho melhor na descrição, ou dá para tirá-las do AGENTS.md e remover.

## D) Pouco uso — manter (referência)

| Skill | Usos no Claude |
|---|---|
| codebase-design | 1 |
| improve-codebase-architecture | 1 |
| orca-cli | 1 |
| e2e-testing | 1 |
| computer-use | 1 |
| api-and-interface-design | 2 |
| archify | 2 |
| tdd | 2 |
| systematic-debugging | 2 |
| codegraph | 2 |

## Observação

`~/.claude/skills/synced` é uma pasta sem `SKILL.md`, provavelmente sobra de sincronização. Pode ser apagada.

> **Correção (20/10/2026):** é o bundle do app Claude Desktop; **não apague**. Ver item 2 da revisão abaixo.

## Revisão de 20/10/2026 — o que foi aceito (correção desta auditoria)

A auditoria acima listou como "remover" coisas que **não são do hub** e leu "zero uso" como "sem valor". Correções aplicadas na revisão:

1. **Não é do hub:** `debugging`, `ide-file-operations` e `project-management` são pastas reais em `~/.agents/skills` e `~/.claude/skills`, instaladas pelo RAD Studio; `orchestration` e `archify-review` vêm do Orca e do Archify. O catálogo não as gerencia — removê-las ali não teria efeito.
2. **`~/.claude/skills/synced` não pode ser apagada.** É o bundle sincronizado do app Claude Desktop, com `docs`, `pptx`, `xlsx`, `pdf`, `skill-creator`, `canvas` etc. (cada um com `SKILL.md` dentro de uma pasta UUID). Apagar remove essas skills até a próxima sincronização.
3. **A lista C não é só do `erpclass-erp`.** `security-and-hardening`, `git-workflow-and-versioning`, `observability-and-instrumentation`, `using-agent-skills`, `explore-codebase` e `refactor-safely` estão em `templates/agents/*.md` e aparecem no AGENTS.md dos 34 projetos. Mexer nelas exige editar os templates e rodar `-WriteAgents`.
4. **O contador é cego para o mesmo fluxo via plugin.** `superpowers:using-git-worktrees` (1) e `superpowers:test-driven-development` (2) foram usadas — "zero" na cópia do hub não prova que o fluxo não serve.
5. **Faltaram 3 skills do hub com zero uso:** `skill-stocktake`, `eval-harness` e `security-scan` (manutenção, só no AgentHub).

Aplicado nesta revisão (nível 1 — sem perda de capacidade):

| Mudança | Efeito |
|---|---|
| `frontend-ui-engineering`, `browser-testing-with-devtools` e `browser-harness` saíram de `globalSkillExtras` e voltaram para a família `angular` | Nenhum projeto de API, Delphi ou Android carrega skill de front |
| Nova família `web` (`*-www`, `*-ajuda`) com `browser-harness` e `frontend-ui-engineering`; `e2e-testing` segue por nome | Sites continuam com as skills de navegador sem contaminar `minimal` |
| `using-agent-skills` removida do catálogo | Roteamento fica no AGENTS.md e no `USO-SKILLS.md` |
| Espelho órfão `skills/code-review-and-quality` removido | Sobra do `0df2f87`; o vendor continua intacto |

Resultado medido (dry-run de 20/10/2026): **−364 tokens por sessão em 23 dos 34 projetos** (front/browser/E2E + roteador), sem mudança de custo nos 10 Angular e no site.

Não aplicado — seguem como decisão pendente: os 6 skills de processo do Addy Osmani (curadoria do `9ceec8d`), os Superpowers redundantes com o plugin, `unlazy` e a lista C.
