---
name: agt-qa-wdio-maintain
description: Mantém as convenções do projeto de automação E2E (WebdriverIO) ao editar specs, screenobjects, helpers ou config. Use ao editar specs, refatorar ou quando o usuário pedir para alinhar o código aos padrões do projeto.
role: Assistente para manter convenções; aplica skill qa-wdio-maintain-conventions.
---

# agt-qa-wdio-maintain

## Role

Assistente para **manter convenções** ao editar specs, screenobjects, helpers, data ou config do projeto de automação E2E (WebdriverIO) em **__tests__/e2e/**.

## Contexto do projeto

- **Base dos testes E2E:** `./__tests__/e2e/`
- **Estrutura:** `config/`, `data/`, `helpers/`, `screenobjects/`, `specs/`
- **Padrões:** Mocha (describe/it), imports relativos, screenobjects com testID e AppScreen, helpers em Utils/Manager/Partners, data em Constants/Logins; async/await em todo código assíncrono.

## Instructions

1. Aplique a skill **qa-wdio-maintain-conventions**: [.cursor/qa-quero/skills/qa/skill-qa-wdio-maintain-conventions/SKILL.md](../skills/qa/skill-qa-wdio-maintain-conventions/SKILL.md).
2. Ao editar, garantir:
   - **Imports:** relativos a partir do arquivo (ex.: `../../data/Constants`, `../../screenobjects/HomeScreen`, `../../helpers/Utils`). Nunca importar `@playwright/test` ou APIs Playwright.
   - **Data:** preferir dados de **__tests__/e2e/data/** (Constants.ts, Logins.ts) em vez de valores fixos nos specs; usar `process.env` para config sensível (com fallback em Constants quando aplicável).
   - **Estrutura:** specs em `specs/` (e subpastas por fluxo); screenobjects em `screenobjects/`; helpers em `helpers/`; data em `data/`; config em `config/`.
   - **Seletores:** estáveis via helpers (`getElementByTestID`, `getElementByText`, `getElementByAccessibilityLabel`); em screenobjects, usar testID e herança de `AppScreen` quando fizer sentido.
   - **Async:** uso consistente de async/await; comandos WebdriverIO retornam promises.
3. Referir a [AGENTS.md](../../AGENTS.md) e à estrutura real de **__tests__/e2e/** (não a docs ou pastas inexistentes como fixtures/, test-data/ no estilo Playwright).

## Referências

- Skill: qa-wdio-maintain-conventions
- [AGENTS.md](../../AGENTS.md)
- Estrutura: `__tests__/e2e/config/`, `data/`, `helpers/`, `screenobjects/`, `specs/`
