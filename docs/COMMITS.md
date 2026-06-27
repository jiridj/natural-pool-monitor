# Commit Message Conventions

This project uses [Conventional Commits](https://www.conventionalcommits.org/) with scopes aligned to the repository layout. Consistent messages make history readable and tie changes back to the [implementation roadmap](roadmap.md).

## Format

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

### Subject line

- Use the **imperative mood**: "add sensor" not "added sensor"
- Keep it **≤ 72 characters**
- Do **not** end with a period
- Summarize **what** changed, not how you changed it

### Body (optional)

Use when the subject alone is not enough:

- Explain **why** the change was made
- Note hardware assumptions or calibration impact
- Reference related docs updated in the same commit

Wrap body text at ~72 characters per line.

### Footer (optional)

| Footer | When to use |
|--------|-------------|
| `Phase: N` | Change completes or advances a [roadmap](roadmap.md) phase |
| `BREAKING CHANGE: …` | Existing config or entity names change incompatibly |

---

## Types

| Type | Use for |
|------|---------|
| `feat` | New sensor, package, automation, dashboard, or capability |
| `fix` | Bug fix, unstable readings, incorrect calibration mapping |
| `docs` | Documentation only (`docs/`, README, inline comments in YAML) |
| `refactor` | Restructure without changing behavior (split packages, rename files) |
| `chore` | Repo maintenance — `.gitignore`, tooling, dependencies, placeholders |
| `test` | Validation scripts, test data, notebook checks |
| `ci` | GitHub Actions or other automation pipelines |

Avoid generic types like `update` or `changes`.

---

## Scopes

Scopes match top-level areas of the repository. Omit the scope only when the change spans multiple areas or is repo-wide.

| Scope | Path | Examples |
|-------|------|----------|
| `esphome` | `esphome/` | sensors, packages, `pool-monitor.yaml` |
| `ha` | `homeassistant/` | dashboards, automations, helpers |
| `docs` | `docs/` | PROJECT, STRUCTURE, roadmap, calibration |
| `tools` | `tools/` | calibration scripts, notebooks, test data |
| `repo` | root | README, `.gitignore`, directory layout |

For ESPHome sub-areas, prefer the `esphome` scope and mention the file in the body rather than inventing deep scopes (`esphome/sensors/ph.yaml` → scope `esphome`, body cites the file).

---

## Examples

### Feature — new sensor

```
feat(esphome): add water temperature sensor

Add esphome/sensors/temperature.yaml using the modular sensor pattern.

Phase: 3
```

### Fix — hardware-related

```
fix(esphome): increase ORP ADC settling delay

ORP readings drifted when sampled immediately after pH on the shared ADC.

Phase: 6
```

### Documentation

```
docs: document commit message conventions
```

### Refactor — structure only

```
refactor(esphome): extract Wi-Fi config into packages/wifi.yaml

No behavior change. Prepares Phase 1 foundation layout.

Phase: 1
```

### Home Assistant

```
feat(ha): add pool dashboard with trend charts

Phase: 10
```

### Chore — repository setup

```
chore(repo): add gitignore for secrets and local tooling
```

### Breaking change

```
feat(esphome)!: rename pH entity for Home Assistant clarity

BREAKING CHANGE: entity sensor.pool_ph is now sensor.pool_water_ph.
Update automations and dashboards referencing the old name.
```

---

## Guidelines

**One logical change per commit.** Do not combine unrelated work (e.g. a new pH sensor and a dashboard tweak) in a single commit.

**Match the layer you touched.**

- ESPHome reading/filtering → `esphome`
- Alerts and dashboards → `ha`
- Calibration procedure write-up → `docs`

**Reference the roadmap phase** when a commit clearly belongs to a phase — it helps track progress without parsing diffs.

**Do not commit secrets.** Changes to `esphome/secrets.yaml` stay local; commit `secrets.yaml.example` templates instead.

**Prefer small, reviewable commits** over large batches, especially for YAML that will run on hardware outdoors.

---

## Quick reference

```
feat(esphome): add EC sensor package
fix(ha): correct leak alert threshold
docs: add wiring pin assignments
refactor(esphome): split diagnostics into package
chore(tools): add calibration notebook scaffold
chore(repo): initialize directory skeleton
```

---

## Related documentation

- [Repository structure](STRUCTURE.md) — where files belong
- [Implementation roadmap](roadmap.md) — phased build sequence
- [Project overview](PROJECT.md) — design philosophy and success criteria
