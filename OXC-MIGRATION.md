# Oxc migration status

This is a staged migration, not a claim of Biome parity. Biome remains the gate for its recommended lint rules, formatting and import organization until those policies have been compared and replaced. Oxlint's default correctness rules and Oxfmt are additional checks on `src`, `tests`, `scripts`, and `vite.config.js`; the formatter config was generated from Biome. Oxfmt excludes CSS because its output differs from the current Biome output; package sorting is disabled. Other files remain covered by Biome, not Oxfmt. No equivalence of import organization or lint rule sets is asserted.

Use `npm run lint:oxc` and `npm run format:check` for the new checks; `npm run lint` runs both after Biome. The pre-existing Biome full-tree check reports nine YAML formatting errors on the baseline. Before removing Biome, inventory and map its effective rules, address non-source and CSS formatting and import assists, and compare representative diagnostics and formatter output.
