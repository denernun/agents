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
- Detalhes, alternativas ou tabelas só quando o pedido ou o risco exigir.
- Pesquise símbolos antes de abrir arquivos e limite a saída na origem (saídas de Read/Edit/Write ficam completas).
- Nunca economize em segurança, validação, testes, acessibilidade, diagnóstico ou requisitos explícitos.

## Seleção do projeto e debug local
- A pasta aberta é o repositório-alvo; a família é a pasta acima em `D:\SISTEMAS`.
- “Verifique a API” = o `*-api` irmão dessa família; não atravesse famílias sem pedido explícito.
- Para debug, leia a porta configurada e reutilize o serviço já ativo; se subir um processo, registre o PID raiz e encerre só essa árvore ao terminar (sem matar o terminal pai). Nunca mate listener preexistente.

## Skills (from `D:\AGENTS`)
- `nestjs-clean-architecture` / `codegraph`
- `debug-issue` / `explore-codebase` / `refactor-safely` / `review-changes`
- `git-workflow-and-versioning` / `security-and-hardening` / `observability-and-instrumentation`

## Local
<!-- Keep project-only notes below. Install-AgentHub preserves this section. -->
