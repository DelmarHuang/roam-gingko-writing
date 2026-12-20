# Development and verification

Treat the current repository, requested scope and actual package scripts as authoritative. Read relevant existing code, tests and README before edits. Reproduce defects with synthetic fixtures, add a focused regression test, fix only causes within scope and rerun affected and full checks. Do not waive failures or describe an unrun test as passing. Never test destructive operations on a real Roam graph. Preserve existing settings, UIDs, children, references, native editing and user data. Distinguish built, tested, installed, released and live-client verification. Use isolated branches; no automatic merge, release, version bump, graph modification, licensing or permission changes.

## Gingko Writing

- Run `node --check extension.js` and `npm test` for layout, navigation, drag, mutation, lifecycle, Folio compatibility and Zen behavior. Run `npm run test:browser` with test-only Playwright/Chromium; browser fixtures are synthetic, not a live graph.
- For changed UI, check native title/block editing, indentation/siblings, branch highlighting, scroll/resize, keyboard input and focus, draggable bullets, Folio on/off and Zen/unload cleanup; entering/leaving must not mutate graph data or break native full screen.
- Report browser test coverage and any unverified native desktop or mobile behaviors. Verify version and installation artifacts separately before delivery.
