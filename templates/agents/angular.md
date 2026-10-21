# {{PROJECT}}

Angular 22+ frontend — Clean Architecture + CoreUI.

## Stack
- Angular (standalone, zoneless, signals)
- CoreUI / Bootstrap + Font Awesome
- Vitest for unit tests

## Commands
```bash
npm install
npm start
npm run build && npm test
```

## Agent instructions (keep this file small)
- Chat in **Portuguese**; identifiers/comments/commits in **English**.
- Before Grep/Glob/Read, use skill **codegraph** (`codegraph_explore`) when available.
- For architecture and naming, load skill **angular-coreui**.
- For UI classes/layout, load skill **coreui-styling**.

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
- `angular-coreui` / `coreui-styling` / `codegraph`
- `debug-issue` / `explore-codebase` / `refactor-safely` / `review-changes`
- `git-workflow-and-versioning` / `security-and-hardening` / `observability-and-instrumentation`

## Local
<!-- Keep project-only notes below. Install-AgentHub preserves this section. -->
