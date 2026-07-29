# Keeping docs in sync with source

Design spec. Internal — deliberately outside `docs/`, which is the published Jekyll source.

## Problem

Docs drift from code, silently. Recent examples, all found by hand:

- `CLAUDE.md` claimed "pre-scaffold, source filed as issues #1–#5" while the repo sat at v0.2.0.
- `:web` was listed as a real Gradle module for months. It has never been in `settings.gradle.kts`.
- The coverage-gate line named `:protocol` and `:storage`. Six modules apply the convention.
- `docs/configuration.md`'s env-var table went stale and needed manual reconciliation in PR #141.

Every one of these is a fact mechanically derivable from a file in the repo. Nothing compared them.

## Two tiers

The critical distinction is **audience**, which determines what "correct" means:

| | Audience | Tracks | Gated |
|---|---|---|---|
| **Tier 1** — `CLAUDE.md`, `CONTRIBUTING.md` | Whoever is editing the working tree | HEAD | Every PR |
| **Tier 2** — `README.md`, `docs/**` | Someone running the released artifact | Latest release | Release PR only |

Tier 1 must never be stale: it describes the tree you are about to change. Tier 2 must *not* run
ahead of the release — documenting an unreleased feature to someone who just pulled
`ghcr.io/chrisjenx/silo:latest` is a bug, not freshness. GitHub Pages publishes from `docs/**` on
push to `main`, so Tier 2 content on `main` is exactly what the world sees.

`CONTRIBUTING.md` is Tier 1: a contributor clones `main` and needs the build described as it is now.

## Mechanism

[Cog](https://nedbat.github.io/cog/) for derived content. Markers are HTML comments, so GitHub
renders the files normally and the generated text sits in the doc as plain markdown:

```markdown
<!-- [[[cog ... ]]] -->
generated content
<!-- [[[end]]] -->
```

`cog -r <files>` regenerates in place. `cog --check <files>` exits non-zero on drift — that is the
CI gate. Cog runs via `uvx --from cogapp cog`; the exact version pin is chosen at implementation
time and should be picked up by `renovate.json`. The `docs lint` CI job already shells out to `npx`
for markdownlint, so adding `uv` there is in keeping.

Version strings use release-please's native `extra-files` instead, because it rewrites them inside
the release PR — atomically with the tag, with no manual step.

## Tier 1 generators (gated every PR)

### Module layout — `CLAUDE.md`

Source of truth: `settings.gradle.kts`. The `include(...)` block gains a trailing comment per
module, which becomes the description:

```kotlin
include(
    ":protocol",   // CacheKey value class, content-types, errors (pure Kotlin)
    ":storage",    // CacheStore + EvictionPolicy + Reservation interfaces, no impls
)
```

The generator parses name + trailing comment and renders the aligned `:name - description` block.

This moves the per-module descriptions out of `CLAUDE.md` and into the build file. That is the
point: you cannot add a module without describing it, and you cannot document a module that is not
in the build. `:web` is absent from `include(...)`, so it cannot appear — its scaffold status stays
as hand-written prose immediately below the generated block.

### Coverage-gate scope — `CLAUDE.md`, `CONTRIBUTING.md`

Source of truth: which `modules/*/build.gradle.kts` files apply `silo.coverage-conventions`.
Rendered as a comma-joined list of module paths.

### Storage caps table — `CLAUDE.md`

Source of truth: `application.conf` for the six cap defaults. The "Trigger" prose is stable and
lives in a dict inside the cog snippet; only the numbers are derived.

Byte values render as raw integer plus a computed binary-unit suffix — `107374182400` becomes
`100 GiB`. Computing rather than hardcoding the suffix also corrects the current table, which
labels that value `100 GB`.

### Last-released version — `CLAUDE.md`

Source of truth: `.release-please-manifest.json`, which at HEAD holds the last released version.
Reading it via cog keeps this Tier 1 and HEAD-accurate; a hand-typed version literal in a
HEAD-tracking file is exactly the thing that rotted.

## Tier 2 generators (release PR only)

### Env-var table — `docs/configuration.md`

Source of truth: `application.conf`. The generator pairs each `${?SILO_*}` substitution with its
HOCON path and the literal default on the preceding line, rendering the three-column table.

Two escape hatches, both required by facts already in the doc:

- **Extras allowlist.** `SILO_LOG_SAMPLE_RATE` is not in `application.conf` — it drives the logback
  turbo filter. Allowlisted rows are appended after the generated ones.
- **Display overrides.** Keys with no literal default need human text rather than an empty cell:
  `SILO_USERS_FILE` renders `(unset — no Basic users)`, the `SILO_OIDC_*` keys render `—`.

The narrative HOCON block above the table stays hand-written. It is deliberately annotated
differently from `application.conf` (`# 100 GiB`, "until under cap") — it is teaching material, not
a copy, and embedding the real file verbatim would delete that.

### Version string — `README.md`

Only `README.md` carries a version literal (its Status section). `docs/index.md` says "Pre-1.0"
with no number, so it needs no annotation.

`.release-please-config.json` gains an `extra-files` entry for `README.md`, and the version
occurrence is annotated `<!-- x-release-please-version -->`. Note that release-please writes an
**exact** version, so the current series wording (`v0.2.x`) becomes `v0.2.0`. That is the intent —
a precise claim that updates itself beats a vague one that rots.

## Wiring

- **Tier 1 gate:** `cog --check CLAUDE.md CONTRIBUTING.md` added to the existing `docs lint` job in
  `ci.yml`. Drift fails the PR. Local fix: `cog -r CLAUDE.md CONTRIBUTING.md`.
- **Tier 2 gate:** `cog --check docs/configuration.md` runs *only* when the PR head branch is
  release-please's. Stale docs fail that PR; the maintainer runs `cog -r` and commits. One manual
  step per release — five releases in roughly three months — and the gate makes forgetting it
  impossible. `README.md` needs no cog gate: its only derived fact is the version, which
  release-please handles.
- **Not in the pre-commit hook.** `.githooks/pre-commit` fires only on staged `.kt`/`.kts` files.
  Making it rewrite markdown on every commit is a larger behaviour change than this warrants.

Tier 2 is deliberately *not* gated on ordinary PRs. Adding an env var mid-cycle leaves the published
reference correctly silent about it until release.

## What this does not do

It catches **mechanically derivable** drift only. It would have caught the module list, the
coverage-gate scope, and the env-var table.

It would **not** have caught "the admin SPA is Kobweb" — no code fact contradicts that sentence;
it needed a human to notice. Same for the feature list: "supports OIDC" is a human claim.

Two things stay hand-written by choice:

- **README's config table** is a curated 8-of-25 teaser with prose "Purpose" text. Generating it
  means teaching cog which rows are pedagogically interesting, for a table whose defaults rarely
  move.
- **README's feature list and comparison table** are judgement, not derivation.

## Testing

The CI gate is the test: `cog --check` fails iff generated content diverges from source.

Two verifications during implementation, both one-time and manual:

1. **Gate catches drift.** Edit a generated block by hand, confirm `cog --check` fails; add a module
   to `settings.gradle.kts`, confirm the module-layout check fails. Revert both.
2. **Round-trip is stable.** `cog -r` twice in a row produces no diff on the second run, so the
   generators are idempotent and cannot fight the gate.

No kotest coverage: this is CI plumbing over repo metadata, with no Kotlin runtime component.

## Sequencing

This depends on PR #151 landing first. That PR rewrites the exact `CLAUDE.md` lines this design
wraps in cog markers — the module layout block and the coverage-gate line — so implementing before
it merges guarantees a conflict. Land #151, then generate from the corrected text.

## Risks

- **Cog markers add noise to `CLAUDE.md`.** Accepted: the generated text sits inline as readable
  markdown, and the alternative is the drift that prompted this.
- **Descriptions move into `settings.gradle.kts`.** A build file grows documentation. Judged worth
  it for making the module-list invariant structural.
- **Python enters an all-Kotlin repo.** Scoped to CI plus optional local regeneration; nothing in
  the Gradle build or the shipped artifact depends on it.
- **A stale Tier 2 release gate could block a release.** Failure mode is a clear check failure with
  a one-command fix, not a broken release.
