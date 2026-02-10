# Cursor Configuration

Configuração compartilhada de Cursor para a empresa: agents, skills, commands e rules. Use link ou cópia para o `.cursor/` do seu projeto.

## Como usar

**Symlink (recomendado):**
```bash
ln -s /caminho/para/.cursor-configs .cursor
```

**Cópia:**
```bash
cp -r /caminho/para/.cursor-configs/* .cursor/
```

## Prefixos

- **Agents**: prefixo `agt-`; domínio `dev` (uso geral) ou `qa` (focado em QA); sem sufixo `-assistant`.
- **Skills**: prefixo `skill-` nas pastas.

## Localização dos agents

- **Agentes ficam somente** em `.cursor/agents/` (sem subpastas). O Cursor só reconhece agentes nesse nível.
- **Nome único** por arquivo: `agt-<domínio>-<nome>.md` (ex.: `agt-dev-dotnet-logging.md`, `agt-qa-wdio-maintain.md`) para evitar colisão.

## Como invocar

No chat do Cursor, use **`/`** (barra) + nome do agente + prompt/tarefa. Exemplo: `/agt-qa-wdio-add-flow` + "Adicionar fluxo de login na UI". A invocação é com **`/`**, não com `@`.

## Agents (agt-)

### Dev (uso geral)
- `agt-dev-commit` — Conventional Commits, agrupamento por contexto, GitHub CLI
- `agt-dev-test` — Sugere/cria testes (unit, integration)
- `agt-dev-security` — Vulnerabilidades, OWASP Top 10
- `agt-dev-refactor` — Refatoração, SOLID, code quality
- `agt-dev-documentation` — JSDoc, XML docs, README, API
- `agt-dev-idempotency` — Operações idempotentes
- `agt-dev-jira-update` — Atualiza cards Jira (MCP Atlassian)
- `agt-dev-dotnet-logging` — Logging estruturado (.NET), correlation-ID
- `agt-dev-dotnet-opentelemetry` — OpenTelemetry (.NET)
- `agt-dev-nodejs-logging` — Logging estruturado (Node.js), correlation-ID
- `agt-dev-nodejs-opentelemetry` — OpenTelemetry (Node.js)
- `agt-dev-frontend-quality` — Frontend testável para QA (acessibilidade, seletores estáveis; uso pelo dev)

### QA (focado em QA / E2E WebdriverIO)
- `agt-qa-code-reviewer` — Revisa código de automação E2E delegando às perspectivas dos subagents e entrega resumo de melhorias (manutenção, qualidade, padronização)
- `agt-qa-wdio-maintain` — Mantém convenções do projeto E2E (WebdriverIO) em __tests__/e2e
- `agt-qa-wdio-add-test` — Adiciona novo teste E2E (specs, screenobjects, helpers)
- `agt-qa-wdio-add-data` — Adiciona/estende dados de teste em __tests__/e2e/data
- `agt-qa-wdio-add-setup` — Adiciona/estende hooks ou setup compartilhado (config, helpers)
- `agt-qa-wdio-add-flow` — Adiciona novo fluxo (specs, screenobjects, data, helpers)
- `agt-qa-wdio-context` — Responde sobre estrutura, convenções e execução dos testes E2E (não edita código)

## Skills (skill-)

- **dotnet**: `skill-correlation-id-tracking`, `skill-opentelemetry-instrumentation`
- **nodejs**: `skill-correlation-id-tracking`, `skill-opentelemetry-instrumentation`
- **shared**: `skill-code-quality`, `skill-conventional-commits`, `skill-idempotency`, `skill-jira-update`, `skill-performance`, `skill-security`, `skill-testing`
- **qa**: `skill-qa-code-review`, `skill-qa-wdio-maintain-conventions`, `skill-qa-wdio-add-new-test`, `skill-qa-wdio-add-test-data`, `skill-qa-wdio-add-setup`, `skill-qa-wdio-add-new-flow`, `skill-frontend-qa-friendly`

## Referências

- [README.md](README.md) — visão geral e Quick Start
- [docs/CREATING_ASSETS.md](docs/CREATING_ASSETS.md) — como criar novos agents e skills
