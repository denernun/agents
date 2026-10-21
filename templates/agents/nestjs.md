# {{PROJECT}}

NestJS API — established layered architecture ({{FAMILY}} family).

## Stack
- TypeScript + NestJS + TypeORM + PostgreSQL + Redis — Controller → Application → Database → Repository

## Commands
```bash
npm install
npm run start:dev
npm run lint && npm run build && npm test
```

## Agent instructions (keep this file small)
- Chat in **Portuguese**; identifiers/comments/JSDoc in **English**; business nouns keep the project vocabulary.
- Before Grep/Glob/Read, use skill **codegraph** (`codegraph_explore`) when available.
- For architecture, naming, cache and feature checklist, load skill **nestjs-clean-architecture**.
- Preserve features and accepted ADRs; the skill does not authorize migrations or renames outside the requested scope.
- Property decorators always on their own line above the field.

## Eficiência de execução
- Resultado primeiro: não repita o pedido nem narre passos rotineiros.
- Tabelas e detalhes só quando o pedido, o risco ou a decisão exigir.
- Pesquise símbolos antes de abrir arquivos e limite a saída na origem (Read/Edit/Write ficam completos).
- Nunca economize em segurança, validação, testes, acessibilidade, diagnóstico ou requisitos explícitos.

## Seleção do projeto e debug local
- A pasta aberta é o repositório-alvo; a família é a pasta pai em `D:\SISTEMAS`.
- “Verifique a API” = o `*-api` da mesma família (se o atual já for a API, use-o); não cruze famílias sem pedido.
- Debug: reuse o serviço já ativo na porta configurada; se subir um processo, anote o PID raiz e encerre só essa árvore ao final (sem matar o terminal pai). Nunca mate listener alheio.

## Skills (from `D:\AGENTS`)
- `nestjs-clean-architecture` / `codegraph`
- `debug-issue` / `explore-codebase` / `refactor-safely` / `review-changes`
- `git-workflow-and-versioning` / `security-and-hardening` / `observability-and-instrumentation`

## Local
<!-- Keep project-only notes below. Install-AgentHub preserves this section. -->
