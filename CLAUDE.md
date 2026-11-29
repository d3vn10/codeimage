# CodeImage handoff

Read this file before making changes. This is Devan's fork of CodeImage, not the upstream-only application. The fork adds a Windows desktop build and editor customization features.

## Project identity and current source state

- Repository: `d3vn10/codeimage`
- Reviewed remote branch: `main`
- Reviewed tree commit: `f4c4087f06dc062873032e3ec7c32f18fb17414d`
- The GitHub branch API exposed only `main` during the 2026-11-29 review. A prior conversation referred to local branches `no-language` and `manual-syntax-categories`; those names were not present as remote branches at review time. Check local git branches and worktrees before assuming where a user's unpushed work lives.
- Root README is fork-specific and documents Desktop, local projects, Monoid, manual syntax colors, font sizing/line spacing, tab names/icons and custom themes.

## Main user goals and historical context

The user has been extending CodeImage into a Windows desktop editor with:
- local save/load for text and manual color assignments;
- plain-text/manual syntax coloring, exposed in the Editor > Language area;
- Monoid font support;
- independent tab naming and icons;
- custom theme controls and Catppuccin Latte/Mocha presets;
- a packaged local Windows executable rather than requiring the hosted app.

Prior conversation context says the desktop wrapper used Electron 45.3.1 and the user wanted a working local EXE. Re-check the current dependency lockfile before assuming that Electron version remains current.

## Architecture

This is a pnpm monorepo:

- `apps/codeimage`: SolidJS editor application, CodeMirror 6, UI, state and Vite builds.
- `apps/codeimage/electron-app`: Electron main process and Windows NSIS packaging.
- `apps/api`: Fastify/Prisma/Auth0 API application.
- `apps/website`: website.
- `packages/*`: shared UI, config, highlight, state, locale, DOM export and Prisma models.

The root package requires Node >=24 and pnpm >=10 (packageManager is pnpm 10.32.1). Do not switch package managers or install arbitrary global tooling without a reason.

## Manual syntax coloring implementation

The reviewed main branch already contains the key manual-color implementation:

- `apps/codeimage/src/components/CustomEditor/manual-highlight.ts`
  - `createManualHighlightExtension` applies CodeMirror mark decorations.
  - Each saved range's `color` field is a syntax category ID, not a literal color string.
  - The active theme resolves category IDs to current theme colors.
- `apps/codeimage/src/components/CustomEditor/CustomEditor.tsx`
  - Loads theme highlight categories from `getEditorThemeHighlightColors` plus `theme.properties.highlightColors`.
  - Installs the manual highlighting extension.
  - Maps colored ranges through user document changes.
- `apps/codeimage/src/state/editor/coloredRanges.ts`
  - `normalizeColoredRanges` sorts, validates, merges adjacent/overlapping ranges and rejects empty/invalid ranges.
  - `applyColorToSelections` applies or removes a category over selections.
  - `mapColoredRangesThroughChanges` remaps positions for CodeMirror changes.
  - `mapColoredRangesThroughTextReplacement` preserves the identical prefix/suffix but drops colors intersecting a replaced middle region instead of incorrectly applying them to unrelated text.
- `apps/codeimage/src/state/editor/model.ts`
  - `ColoredTextRange` is `{ from, to, color }`, where color means category ID.
  - `EditorState` and `PersistedEditorState` include `coloredRanges`.
  - `ProjectEditorPersistedState` carries editor state alongside frame and terminal state.

Important: do not replace the category ID with the current literal theme color in persistence. Keeping category IDs allows saved projects to follow a theme's current category colors. Preserve range mapping when editing or formatting text. Avoid letting a language extension silently override explicitly assigned manual colors.

The original user intent described the manual mode as useful for plain text/no-language workflows. Verify the current UI semantics before changing how the selected language and manual mode interact.

## Desktop app

- Electron entry: `apps/codeimage/electron-app/main.cjs`
- Desktop package: `apps/codeimage/electron-app/package.json`
- Desktop build command: `pnpm desktop:build`
- The root script builds workspace libraries, runs the app's Vite desktop build and packages Windows through electron-builder NSIS.
- Desktop package product name is CodeImage; output is a Windows setup executable. Check actual output directory and version after building rather than guessing the filename.

## Useful commands

From repo root:

```powershell
pnpm install
pnpm dev
pnpm typecheck
pnpm lint
pnpm build:prod
pnpm desktop:build
```

Use the smallest applicable check during iteration, then run typecheck/build for the touched package. The main root scripts and workspace package scripts are the source of truth.

## Change discipline

1. Inspect git status, branch and diff before editing. Preserve any existing local work.
2. Read the relevant SolidJS state store and persistence path before changing editor state.
3. Keep manual range operations in the existing colored-ranges module rather than duplicating range logic in UI components.
4. Test overlapping selections, adjacent ranges, edits before/inside/after a colored range, deleting selected text, paste/format replacement and project save/load.
5. Test at least two themes with different category colors to ensure category IDs remap to the new theme.
6. Confirm the desktop build uses the same persistence schema as the web build.
7. Don't treat a successful TypeScript build as proof that CodeMirror decorations or desktop project persistence work correctly.

## Current verified limits

The source at the reviewed commit shows category-based decoration and persisted range fields. This handoff does not claim that every UI action, migration path or desktop package has been tested on the user's current PC. The old local branch names and unpushed work must be checked on the actual working machine.
