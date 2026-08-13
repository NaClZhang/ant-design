# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Ant Design (`antd`) is an enterprise-class React UI component library written in TypeScript, styled with CSS-in-JS (`@ant-design/cssinjs`). Documentation site is built with `dumi`.

## Setup

```bash
corepack enable   # required once
npm install
```

## Common commands

```bash
npm start                 # run the dumi documentation site locally (http://localhost:8001)
npm run compile           # compile TypeScript to lib/ and es/
npm run dist               # build UMD bundle
npm run build              # compile + dist

npm test                   # run the full jest suite (.jest.js config)
npm test -- --watch Button # run/watch tests matching a name
npm test -- -u              # update jest snapshots
npm run test-node          # node-environment tests (.jest.node.js), e.g. SSR
npm run test-image         # visual regression tests (requires Docker), -u to update image snapshots
npm run site:test          # site/docs tests (.jest.site.js)

npm run lint                # runs version + tsc + lint:script + lint:demo + lint:md + lint:style
npm run lint:script         # eslint on .js/.jsx/.ts/.tsx
npm run lint:demo           # eslint on components/*/demo/*.md
npm run lint:style          # stylelint / cssinjs checks (scripts/check-cssinjs.ts)
npm run lint:md             # remark markdown lint
npm run tsc                 # type-check only (no emit)
npm run lint-fix            # auto-fix script + demo lint issues
```

To run a single test file directly with jest, target its path, e.g.:
```bash
npx jest --config .jest.js components/button/__tests__/index.test.tsx
```

Every component's `demo/*.md` files are automatically exercised via a shared `demoTest` helper (see `components/button/__tests__/demo.test.ts`, which just calls `demoTest('button')`) — adding a demo doc automatically gets a render smoke test.

Bugfix PRs target `master`; feature PRs target the `feature` branch (see `docs/react/contributing.en-US.md`).

## High-level architecture

### Component package layout

Every component lives under `components/<name>/` and follows the same internal shape:

- `<name>.tsx` (or a subfolder like `button/button.tsx`) — the component implementation.
- `index.ts` — the public export surface (re-exports the component + its prop/type exports). This is what `antd`'s root `index.ts`/`components/index.ts` aggregates.
- `style/index.ts` (+ helper files like `style/group.ts`) — the component's CSS-in-JS styles, built from design tokens (see Theme/token system below). Uses `genComponentStyleHook` / `genSubStyleComponent` from `theme/internal` to register the style hook, and exposes a component-specific `ComponentToken` interface for token overrides.
- `demo/*.tsx` + matching `demo/*.md` — live usage examples that double as documentation (rendered on the dumi site) and as automated smoke tests.
- `__tests__/` — jest tests, usually including `demo.test.ts` (renders every demo), `index.test.tsx` (behavior/snapshot tests), and sometimes `image.test.ts` (visual regression, run via `test-image`).
- `index.en-US.md` / `index.zh-CN.md` — bilingual API documentation consumed by the dumi doc site.

When adding/changing a component, keep all of these pieces in sync (implementation, styles, demos, tests, and both locale doc files).

### Theme / design token system (`components/theme/`)

Styling is CSS-in-JS driven by a token system, not static Less/CSS files:
- `components/theme/interface` — token type definitions (seed tokens, map/alias tokens, global tokens).
- `components/theme/themes/{default,dark,compact}` — algorithms that derive the full token set from seed tokens.
- `components/theme/internal.ts` — internal helpers (`useToken`, `genComponentStyleHook`, `mergeToken`, `FullToken`, etc.) used by every component's `style/index.ts`.
- `components/theme/index.ts` — the public `theme` export (`useToken`, `defaultAlgorithm`, `darkAlgorithm`, `compactAlgorithm`) consumed via `ConfigProvider`.

Each component can define its own `ComponentToken` (component-scoped design tokens) inside its `style/index.ts`, layered on top of the global token via `mergeToken`.

### Shared internals

- `components/_util/` — shared utility functions used across components (not part of the public API).
- `components/config-provider/` — global configuration context (locale, theme/token overrides, size, prefixCls, direction, etc.) that most components read from.
- `components/locale/` — built-in locale packs.
- `components/style/` — shared/global style generators (e.g. `compact-item` styles, focus styles) reused by multiple components' `style/index.ts`.

### Root entry points

- `components/index.ts` — aggregates and re-exports every component; this is what `antd` resolves to (see `tsconfig.json` path mapping `antd -> components/index.ts`).
- `index.js` / `index-with-locales.js` / `index-style-only.js` — alternate root entry variants (e.g. for style-only or locale-bundled imports).

### Docs site

- `.dumirc.ts` — dumi site configuration.
- `docs/` — non-component documentation (guides, spec, blog, changelog-adjacent content) rendered by the dumi site alongside each component's `index.*.md`.

### Build tooling

- `.antd-tools.config.js` + `antd-tools` (the `scripts` in `package.json` calling `antd-tools run <task>`) drive compile/dist/clean/publish tasks.
- `scripts/` — misc project scripts (version generation, token statistics, changelog printing, commit checks, etc.), mostly run via `ts-node` against `tsconfig.node.json`.

## Key conventions

- TypeScript path alias: import the library itself as `antd` inside the repo the same way consumers do (mapped to `components/index.ts` in `tsconfig.json`).
- ESLint config extends `airbnb` + `prettier` + React/TS/jest/import plugins (`.eslintrc.js`); Prettier settings are in `.prettierrc`.
- Stylelint (`.stylelintrc.js`) applies to actual stylesheet content, including CSS-in-JS conventions checked separately via `scripts/check-cssinjs.ts` (`npm run lint:style`).
- Husky git hooks run lint on commit (`npm run prepare` installs husky).
- Support both React 16/17/18 in tests — helper scripts `install-react-16/17/18` swap the installed React version for compatibility testing.
