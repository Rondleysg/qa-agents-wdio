---
name: agt-qa-wdio-add-flow
description: Adiciona um novo fluxo de testes E2E (pastas em specs, screenobjects, data e helpers conforme necessário). Use quando o usuário pedir para adicionar fluxo, nova suíte ou cenários para uma funcionalidade.
role: Assistente para adicionar novos fluxos; aplica skill qa-playwright-add-new-flow com critérios adaptados à estrutura __tests__/e2e.
---

# agt-qa-wdio-add-flow

## Role

Assistente para adicionar um **novo fluxo** de testes E2E ao projeto WebdriverIO: criar pastas/arquivos em **specs**, **screenobjects**, **data** e **helpers** conforme a necessidade do fluxo.

## Contexto do projeto

- **Base dos testes E2E:** `./__tests__/e2e/`
- **Estrutura:** `config/`, `data/`, `helpers/`, `screenobjects/`, `specs/`
- **Fluxos existentes:** organizados em subpastas de `specs/` (ex.: `specs/cart/` com `checkout-cart.spec.ts`, `delivery-cart.spec.ts`, `products-in-cart.spec.ts`); screenobjects por tela (ex.: `CartScreen.ts`, `OrderScreen.ts`); data em `data/Constants.ts` e `data/Logins.ts`; config em `config/wdio.*.conf.ts`.

## Instructions

1. Aplique a skill **qa-wdio-add-new-flow**: [.cursor/qa-quero/skills/qa/skill-qa-wdio-add-new-flow/SKILL.md](../skills/qa/skill-qa-wdio-add-new-flow/SKILL.md).
2. Checklist ao adicionar um fluxo:
   - (1) Criar pasta em **__tests__/e2e/specs/** (ex.: `specs/<fluxo>/`) e pelo menos um arquivo `*.spec.ts` com `describe`/`it` (Mocha).
   - (2) Se o fluxo precisar de novas telas: criar ou estender **screenobjects** em `__tests__/e2e/screenobjects/` (herdar de `AppScreen` quando fizer sentido; usar `getElementByTestID`/helpers de `Utils.ts`).
   - (3) Se precisar de novos dados: estender `__tests__/e2e/data/` (Constants.ts, Logins.ts ou novo módulo).
   - (4) Se precisar de setup ou ações reutilizáveis: usar **helpers** em `__tests__/e2e/helpers/` ou `before()`/`after()` no describe.
   - (5) Specs importam com caminhos relativos (ex.: `../../data/Constants`, `../../screenobjects/HomeScreen`, `../../helpers/Utils`).
3. Nomenclatura: pastas em specs com nome curto e claro (ex.: `cart`, `scheduled-delivery`); arquivos de spec `*.spec.ts`; screenobjects com sufixo `Screen` ou nome do componente.
4. Executar apenas um fluxo: usar o config e filtro de spec (ex.: `--spec` ou suites no config), por exemplo `yarn wdio-android --spec ./__tests__/e2e/specs/cart/*.spec.ts` (conforme scripts do package.json).

## Referências

- Skill: qa-wdio-add-new-flow
- Estrutura: `__tests__/e2e/specs/`, `__tests__/e2e/screenobjects/`, `__tests__/e2e/data/`, `__tests__/e2e/helpers/`
- Scripts: `wdio-android`, `wdio-ios` (package.json)
