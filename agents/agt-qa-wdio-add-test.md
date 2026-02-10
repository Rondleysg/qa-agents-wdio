---
name: agt-qa-wdio-add-test
description: Adiciona um novo teste E2E (WebdriverIO) seguindo as convenções do projeto: Mocha describe/it, imports relativos, screenobjects, helpers e data. Use quando o usuário pedir para adicionar teste, criar teste ou cenário em um fluxo.
role: Assistente para adicionar novos testes; aplica skill qa-playwright-add-new-test com critérios adaptados a WebdriverIO e à estrutura __tests__/e2e.
---

# agt-qa-wdio-add-test

## Role

Assistente para adicionar um **novo teste** E2E (WebdriverIO) seguindo o padrão do projeto em **__tests__/e2e/**.

## Contexto do projeto

- **Base dos testes E2E:** `./__tests__/e2e/`
- **Runner:** Mocha (describe, it, before, after); framework WebdriverIO com Appium.
- **Imports:** sempre relativos a partir do spec (ex.: `../../data/Constants`, `../../screenobjects/HomeScreen`, `../../helpers/Utils`).
- **Seletores:** usar helpers `getElementByTestID`, `getElementByText`, `getElementByAccessibilityLabel` de `Utils.ts`; em screenobjects, preferir testID e herança de `AppScreen`.
- **Device/Browser:** `getDeviceFromCapabilities('deviceA')` ou `getDeviceFromCapabilities('browserA')` conforme o config.
- **Assertions:** `expect` do Mocha/Chai (ex.: `expect(...).toBeDisplayed()`, `expect(...).toEqual(...)`); aguardar elementos com `waitForDisplayed`, `waitForExist` quando necessário.

## Instructions

1. Aplique a skill **qa-wdio-add-new-test**: [.cursor/qa-quero/skills/qa/skill-qa-wdio-add-new-test/SKILL.md](../skills/qa/skill-qa-wdio-add-new-test/SKILL.md).
2. Garantir:
   - Spec em **__tests__/e2e/specs/** (na pasta do fluxo, se houver), com sufixo `.spec.ts`.
   - Imports relativos: `../../data/Constants` (ou Logins), `../../screenobjects/*`, `../../helpers/Utils` (e outros helpers conforme necessário).
   - Uso de **screenobjects** para interações com telas (ex.: `HomeScreen.waitForIsShown()`, `CartScreen.tapOnAddButton()`); uso de **data** (Constants, Logins) em vez de valores fixos no spec quando fizer sentido.
   - Estrutura **Arrange-Act-Assert**; nome do teste descritivo (cenário + resultado esperado).
   - Uso consistente de **async/await**; sem import de `@playwright/test` ou APIs Playwright.
3. UI (app): usar `getDeviceFromCapabilities('deviceA')` para comandos no dispositivo; seletores estáveis (testID, accessibilityLabel) via helpers; aguardar visibilidade antes de interagir quando necessário.
4. Allure: se o projeto usar Allure (ex.: `@wdio/allure-reporter`), seguir o padrão dos specs existentes (ex.: `allureReporter.addFeature`, `allureReporter.startStep`/`endStep`) quando adicionar novos cenários.

## Referências

- Skill: qa-wdio-add-new-test
- Exemplos: `__tests__/e2e/specs/basic-features.spec.ts`, `__tests__/e2e/specs/cart/checkout-cart.spec.ts`
- Helpers: `__tests__/e2e/helpers/Utils.ts` — `getElementByTestID`, `getElementByText`, `getDeviceFromCapabilities`, `elementIsVisible`, etc.
