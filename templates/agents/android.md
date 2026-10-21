# {{PROJECT}}

Android app — {{FAMILY}} (Java + XML).

## Stack
- Java 11, AndroidX AppCompat/Material, XML
- Gradle catalog, Room, Retrofit, WorkManager
- minSdk 26, compile/targetSdk 36 (confirm in `build.gradle`)

## Commands
```bash
# Gradle lives under src/ (leitor, comanda)
./gradlew :app:assembleDebug
./gradlew :app:lintDebug
```

## Agent instructions (keep this file small)
- Chat in **Portuguese**; identifiers/comments in **English**.
- Before Grep/Glob/Read, use skill **codegraph** (`codegraph_explore`) when available.
- Load skill **claude-android-ninja** for Android work (Gradle, tests, security, permissions).
- These apps are **Java + XML**, not Kotlin Compose; do **not** migrate to Compose, Navigation3 or Hilt unless asked.
- Gradle root may be `src/`, not the git root; read `settings.gradle` there before changing the build.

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
- `claude-android-ninja` / `codegraph`
- `debug-issue` / `explore-codebase` / `refactor-safely` / `review-changes`
- `git-workflow-and-versioning` / `security-and-hardening` / `observability-and-instrumentation`

## Local
<!-- Keep project-only notes below. Install-AgentHub preserves this section. -->
