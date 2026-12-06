# Oxc migration status

Oxlint 1.96.0 and Oxfmt 0.81.0 (both pinned) are the only lint and format
gates. Biome is gone: `biome.json`, the `@biomejs/biome` dev dependency, its
`npm run lint` step and its pre-commit job. `npm run lint` is now
`npm run lint:oxc && npm run format:check` — Oxlint with `--deny-warnings` and
a non-writing Oxfmt check over `src`, `tests`, `scripts` and `vite.config.js`.

## What Biome covered and Oxlint/Oxfmt do not

Accepted deliberately; this was a cutover, not a rule-by-rule translation.

- Biome's `recommended` lint preset. Oxlint's default `correctness` category is
  not a translation of it.
- The organize-imports assist. Nothing sorts imports.
- CSS formatting and lint. `.oxfmtrc.json` ignores `**/*.css` because Oxfmt's
  output differs from Biome's, and no linter reads CSS now.
- Formatting of everything outside those four paths — JSON, Markdown and YAML
  were in Biome's full-tree check. For the record, that check was already
  reporting nine YAML formatting errors on the pre-migration baseline, so this
  drops a gate that was not passing anyway.

The Oxfmt configuration was generated from the Biome one; package sorting is
disabled. ast-grep, jscpd, knip, CSpell, Gitleaks and commitlint are unchanged
and still carry the architecture, duplication, dead-code, spelling, secret and
commit-message rules.
