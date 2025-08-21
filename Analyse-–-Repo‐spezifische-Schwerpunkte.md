- **Monorepo-Setup:** Nutzung von pnpm, Nx und Lerna zur Verwaltung mehrerer Pakete wie Komponenten, Adapter, Themes, Samples und Tools  
- **Komponenten & Schema:** Stencil-basierte Web Components mit zentral gepflegten Schemas unter `packages/components/src/schema`
- **Theming & Styles:** Fünfstufiges Styling-Layer-Konzept sowie separat versionierte Themes (`packages/themes/*`)
- **Tests & Qualität:** Visual‑Regression‑Tests (`@public-ui/visual-tests`), Benchmark-Tests und CI-Pipeline für Build, Linting und Tests
- **Migration & Releases:** SemVer-Konvention mit Migrationstool (`@public-ui/kolibri-cli`) und ausführlicher Migrationsdokumentation

### KoliBri‑Team‑Heatmap (repo-spezifisch, zum Ausfüllen)

**Legende:** 🟩 kann & mag ich · 🟦 will ich lernen · 🟨 mache ich bei Bedarf · 🟥 stresst mich/nicht mein Bereich

| Aufgabenfeld (aus Repo/Doku abgeleitet)                                                                                       | Anna | Ben | Cem | Dana | Erik | Fatma |
| ----------------------------------------------------------------------------------------------------------------------------- | ---: | --: | --: | ---: | ---: | ----: |
| Monorepo‑Wartung (pnpm, lerna, Nx · `pnpm-workspace.yaml`, `lerna.json`, `nx.json`)                                           | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Komponentenentwicklung (Stencil · `packages/components`)                                                                      | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Schema‑Pflege (`packages/components/src/schema`)                                                                              | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Konsistente Props/Events (Properties‑Konzept in Komponenten)                                                                  | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| A11y‑Engineering (WCAG/BITV · global a11y styles & ARIA)                                                                       | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geräte-/Browser‑Besonderheiten triagen (Visual‑/Benchmark‑Tests)                                                               | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| i18n/l10n (Locales pflegen · `packages/components/src/locales`)                                                                | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Theming (Default & weitere Themes · Design Tokens · `packages/themes/*`)                                                       | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CSS‑Layer‑Governance & Styles (5‑Layer‑Konzept)                                                                               | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| KoliBri‑Designer (Themes bauen/exportieren; Zusammenarbeit mit Themes/CLI)                                                    | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Framework‑Adapter (React/Solid/Angular/Vue/Preact/Hydrate/Vaadin · `packages/adapters/*`)                                     | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Templates & Starter (Beispiele/Samples · `packages/samples/*`)                                                                | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CLI & Migrations (`packages/tools/kolibri-cli`, `MIGRATION*.md`)                                                               | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Doku-Website & Guides (`docs/`, How‑tos, Styleguides)                                                                          | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Health‑State/Testergebnisse sichtbar halten (Status‑Badges, Reports, Benchmarks)                                              | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Unit-/E2E-/Visuelle Regressionstests (Stencil‑Tests, Playwright, `@public-ui/visual-tests`)                                   | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Performance/Bundlesize/Tree‑Shaking (`@public-ui/benchmark-tests`, Build‑Analyse)                                             | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Security & Lizenz‑Audits (Deps/Policies · `license-report`, `license-reports/`)                                               | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CI/CD (GitHub Actions · `.github/workflows/*`)                                                                                | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Release‑Management (LTS/STS, SemVer, Versionspflege)                                                                          | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Roadmap/Backlog/Issue‑Triage (Project Boards, Issues)                                                                          | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Community & CoP (Issues/Discussions/Support)                                                                                   | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Partner‑Integrationen (z. B. ECL‑Theme · `packages/themes/ecl`)                                                                | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Migration Guides/Codemods pflegen (`MIGRATION.md`, CLI‑Migrationspfad)                                                         | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Browser‑Support/Polyfills überwachen (z. B. Shadow‑DOM‑Polyfills in Komponenten)                                              | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
