---
name: agt-qa-wdio-add-setup
description: Adiciona ou estende setup compartilhado dos testes E2E: hooks no config WDIO (before, after, beforeSuite, afterSuite) ou helpers de setup. Use quando o usuário pedir para adicionar hook, setup global, ou lógica compartilhada antes/depois dos testes.
role: Assistente para adicionar setup/hooks; aplica skill qa-wdio-add-setup.
---

# agt-qa-wdio-add-setup

## Role

Assistente para adicionar ou estender **setup compartilhado** dos testes E2E (WebdriverIO): **hooks no config** ou **helpers de setup** em **__tests__/e2e/helpers/**.

## Contexto do projeto (WebdriverIO)

No WebdriverIO não existem "fixtures" no sentido Playwright. O equivalente é:
- **Hooks no config:** `before`, `after`, `beforeSuite`, `afterSuite`, `beforeTest`, `afterTest` em `__tests__/e2e/config/wdio.shared.conf.ts` (ou nos configs específicos android/ios).
- **Helpers:** funções reutilizáveis em `__tests__/e2e/helpers/` (ex.: `Utils.ts` com `loginApp`, `getDeviceFromCapabilities`, `flushRedisCache`). Setup que precisa ser chamado em vários specs pode ser função em helper e invocada no `before()` do describe.

## Instructions

1. Aplique a skill **qa-wdio-add-setup**: [.cursor/qa-quero/skills/qa/skill-qa-wdio-add-setup/SKILL.md](../skills/qa/skill-qa-wdio-add-setup/SKILL.md).
2. Para **setup global** (todos os specs): editar **__tests__/e2e/config/wdio.shared.conf.ts** e adicionar ou estender funções em `before`, `after`, `beforeSuite`, `afterSuite`, etc. Usar `async`/`await`; acessar `capabilities`, `specs`, e quando aplicável `getDeviceFromCapabilities('deviceA')` ou `driver`.
3. Para **setup por suite ou spec**: manter uso de `before()`/`after()` dentro do `describe()` nos arquivos em **__tests__/e2e/specs/**; reutilizar funções de **__tests__/e2e/helpers/** (ex.: `loginApp`, `flushRedisCache`) para evitar duplicação.
4. Não introduzir conceitos de fixture Playwright; referir sempre a config WDIO e helpers.

## Referências

- Config principal: `__tests__/e2e/config/wdio.shared.conf.ts`
- Helpers: `__tests__/e2e/helpers/Utils.ts`, `Manager.ts`, etc.
