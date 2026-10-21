# {{PROJECT}}

Delphi VCL ERP — Domain / Providers / legado convivendo.

## Stack
- Delphi 12 / VCL · Firebird · FireDAC/UniDAC · ACBr · Horse

## Agent instructions (keep this file small)
- Responder em **Português do Brasil**; código/identificadores em **inglês**.
- Antes de alterar código: plano resumido e confirmação (exceto trivial ou "pode fazer").
- Código novo: Domain + Providers/Services; não expandir `Global.pas` / `Funcoes.pas`.
- `.pas`/`.dfm`: preservar encoding (ANSI vs UTF-8); não usar edit cego em linhas com acento.
- Guia completo: skill **delphi-erpclass**.
- Docs: `source/docs/` (forms, relatórios, observer) e `docs/reforma/`.

## Eficiência de execução
- Resultado primeiro: não repita o pedido nem narre passos rotineiros.
- Detalhes, alternativas ou tabelas só quando o pedido ou o risco exigir.
- Pesquise símbolos antes de abrir arquivos e limite a saída na origem (saídas de Read/Edit/Write ficam completas).
- Nunca economize em segurança, validação, testes, acessibilidade, diagnóstico ou requisitos explícitos.

## Seleção do projeto e debug local
- A pasta aberta é o repositório-alvo; a família é a pasta acima em `D:\SISTEMAS`.
- “Verifique a API” = o `*-api` irmão dessa família; não atravesse famílias sem pedido explícito.
- Para debug, leia a porta configurada e reutilize o serviço já ativo; se subir um processo, registre o PID raiz e encerre só essa árvore ao terminar (sem matar o terminal pai). Nunca mate listener preexistente.

## Skills (from `D:\AGENTS`)
- `delphi-erpclass`
- `codegraph` / `debug-issue` / `explore-codebase` / `refactor-safely` / `review-changes`
- `git-workflow-and-versioning` / `security-and-hardening` / `observability-and-instrumentation`

## Local
<!-- Keep project-only notes below. Install-AgentHub preserves this section. -->
