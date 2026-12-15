# Language code-authority closure implementation plan (T2 — v0.6.0)

> **For workers:** Execute task-by-task via `tdd` + `verification-before-completion`. Review gate: `paxman-momus-review` (plan), `paxman-oracle-review` (after impl).

**Goal:** Close every path by which the Language capability emits a canonical value it will not accept as input — `Serbo-Croatian` → `sh`, `Bihari` → `bih`, `bh` → `bih`, `bu` → `mm`, `yd` → `ye` — so ADR-0010 Property 2 (re-entry) holds over the capability's *entire* emittable surface, not only the hand-picked fixture rows. Two of the five are wrong answers on the merits (`sh` is a current IANA macrolanguage; `bu`/`yd` are region subtags in a language map), not merely un-re-enterable ones.

**Architecture:** Three surgical changes plus one data deletion, all inside `paxman/capabilities/Language/`. (1) `SectionIANARegistry` gains the `language_code` target semantics so bare registry subtags validate against the IANA table that the tag lane already consults — excluding collection-scoped subtags, which belong to the gated ISO 639-5 lane. (2) The two rules that *emit* codes from names/deprecated forms learn the same `include_collective` gate the ISO 639-5 rule already carries: `SectionEnglishNameMapping` will not emit a gated collection target, and `SectionAlpha2Code.normalize` will not resolve a deprecated code into a gated collection target. (3) `bu`/`yd` — ISO 3166 region subtags that were folded into the *language* deprecated map — are deleted, so they stop resolving to `mm`/`ye`. No `paxman/core` change, no contract field change, no new data module.

**What this plan does NOT change (deliberately):**

- **`include_collective` keeps its documented meaning.** `bih` and `ber` are collection-scoped and stay opt-in; `bh` stays accepted as its ISO 639-1 code and only resolves to the collection `bih` when the flag is on. The rejected alternative (make IANA registration sufficient, so `bih`/`ber` resolve unconditionally) would silently widen the default contract and make `ber` `SUCCESS` while `aav` stays `INVALID` — two collection-scoped IANA registrations differing only because a human curated 215 of 8,275 subtags. See Decision D1.
- **The tag lane's handling of collection primaries.** `ber-Latn` is `SUCCESS` today and `bh-Latn` is `AMBIGUOUS`; neither is an ADR-0010 violation (a non-`SUCCESS` result emits no canonical to re-enter). Making the tag lane honour the collection gate is a separate contract question with its own migration cost; Task 5 discloses the gap as a known limitation rather than fixing it here.
- **The curated-subset model.** 7,162 registered 2–3 letter IANA subtags are covered by neither an ISO rule nor the curated 215-entry table (`aaa` → `INVALID`). That is a documented completeness limitation in `paxman/shared_data/language_snapshot.json` `_meta` and `docs/user/capabilities/language.md:25`, not a defect to fix in this PR.
- **`_resolve_deprecated`**, the ISO 639-2 B→T mapping, `Section 4-collective-code`, the private lane, and `format_value()`.

**Tech Stack:** Python 3.11+, uv, ruff, strict pyright, import-linter, pytest (markers: unit/capability/integration/property), `paxman/capabilities/Language/{rules,grammar,notation.py}`, `paxman/core/grammar/engine_loop.py` rule routing (`_filter_rules` / `requires_features`).

**References:** Readiness plan `docs/development/plans/2026-10-22-release-0.6.0-readiness-plan.md` (task T2, finding E2), release audit `docs/development/reports/2026-10-22-release-0.6.0-experiment.md` (E2), `docs/adr/0010-re-entry-fixed-point-invariant.md` (Property 2), `docs/adr/0012-candidate-qualification.md` (`PARSER` vs `LOOKUP_TABLE`), `paxman/capabilities/Language/rules/iso_639_1_ed2002.py:33-92`, `paxman/capabilities/Language/rules/iana_language_subtag_registry_ed2026.py:129-136` (`_resolve_deprecated`), `:152-289` (`SectionIANARegistry`), `paxman/capabilities/Language/rules/iso_639_5_ed2008.py:24-45` (`SectionCollectiveCode`), `paxman/capabilities/Language/rules/data/iana_deprecated_map.py:42-44` (`bu`/`yd`), `paxman/capabilities/Language/rules/data/english_language_map.py:39,77` (`bihari`, `serbo croatian`), `paxman/capabilities/Language/rules/data/iana_language_subtags.py:14`, `paxman/capabilities/Language/grammar/language_code_recognition.py:28-44`, `paxman/capabilities/Language/notation.py:24-52` (`LanguageNotation`), `tests/property/test_reentry_invariant.py:193-204`, `tests/capabilities/language/test_rules.py:209-245`, `tests/capabilities/language/test_capability.py:173` (`Section-iana-registry` target-semantics pin), `tests/integration/test_language_capability.py:177-196`, `docs/user/capabilities/language.md:15,17,71,79,95-100`, IANA Language Subtag Registry File-Date 2026-09-17 (`sh` = macrolanguage, `bih` = collection added 2026-06-14, `bh` deprecated 2026-06-14 → `bih`, `BU`/`YD` = **region** subtags).

**Branch:** `fix/language-code-authority-closure` (cut from `dev` @ `408a2a6`)

---

## Background the implementer needs

### Current state (verbatim)

`paxman/capabilities/Language/rules/iso_639_1_ed2002.py:76-92` — the name rule validates the **name**, never its target:

```python
    def matches(self, notation: LanguageNotation, contract: Contract) -> bool:
        """Check English name membership via normalized lookup."""
        key = (
            normalize_name(notation.raw_value)
            if notation.raw_value
            else normalize_name(notation.compact)
        )
        return key in _NAME_TO_CANONICAL_NORMALIZED
```

`paxman/capabilities/Language/rules/iso_639_1_ed2002.py:43-58` — the alpha-2 rule accepts any key of `DEPRECATED_MAP` as a language code, and resolves it unconditionally:

```python
        if lang in ISO6391_CODES:
            return True
        # Deprecated codes like iw→he are accepted via ISO 639-1 lifecycle
        return lang in DEPRECATED_MAP
    ...
        return DEPRECATED_MAP.get(lang, lang)
```

`paxman/capabilities/Language/rules/iana_language_subtag_registry_ed2026.py:162` — the IANA authority is **tag-only**, which is why `sh` validates inside a tag and not as a bare code:

```python
    target_semantics = frozenset({"bcp47_tag"})
```

`paxman/capabilities/Language/rules/data/iana_deprecated_map.py:42-44` — region subtags in a language map:

```python
    # Region deprecated: BU→MM (Burma/Myanmar), YD→YE (Yemen)
    "bu": "mm",
    "yd": "ye",
```

### The five broken paths, and why each fails

| Path | Rule that emits | Why the emitted value is rejected |
|------|-----------------|-----------------------------------|
| `Serbo-Croatian` → `sh` | `Section-english-name-mapping` | `sh` is not in ISO 639-1 (withdrawn 2000), not in 639-2 T/B, not in 639-3, not in 639-5 — and the IANA rule (which does list `sh`) is `bcp47_tag`-only, so bare `sh` reaches no authority. `sh-Latn` **is** `SUCCESS`, so the capability already contradicts itself. |
| `Bihari` → `bih` | `Section-english-name-mapping` | `bih` is ISO 639-5 (collection). The bare rule is gated on `include_collective`; the name rule is not. The gate is bypassed by the name lane. |
| `bh` → `bih` | `Section 4-alpha-2-code` | `bh` is a valid ISO 639-1 code, but `normalize()` resolves it through `DEPRECATED_MAP` to `bih` — a gated collection — regardless of the flag. |
| `bu` → `mm` | `Section 4-alpha-2-code` | `bu` matches only via the `lang in DEPRECATED_MAP` branch; the map value `mm` is a **region** code (Myanmar), not a language code. |
| `yd` → `ye` | `Section 4-alpha-2-code` | Same defect; `ye` is a region code (Yemen). |

Class statement: **every canonical a capability emits must be a token that capability accepts.** Five paths violate it, from two causes — one missing authority route (`sh`) and one gate that only some lanes honour (`bih`, `bh`, and the mis-filed `bu`/`yd`).

### Why 6,603 tests are green

`tests/property/test_reentry_invariant.py` is fixture-driven: it asserts W→W over canonical values a human listed. `sh`, `bih`, `mm`, `ye` were never listed, and the comment at `:193-198` rationalises the omission with a false premise — *"it is never a canonical value and must never be used as a fixture here"*. `sh` is the **output** of a `SUCCESS`; it is a canonical value. The suite is correct by construction only for the rows it is handed.

### Measured blast radius (2026-10-25, `dev` @ `408a2a6`)

Every token either lane can see (**1,295 tokens**: ISO 639-1 ∪ 639-2 T/B ∪ 639-3 ∪ 639-5 ∪ `DEPRECATED_MAP` ∪ curated IANA, 2–3 letters, plus the literal probes `bu`/`yd`/`bih`/`ber`/`bh`/`sh`), compared before and after the four changes in this plan:

| Contract | Newly accepted | Lost | Canonical changed | New `AMBIGUOUS` |
|---|---|---|---|---|
| default | **1** — `sh` | 0 | **1** — `bh`: `bih` → `bh` | 0 |
| `include_collective=True` | **1** — `sh` | 0 | 0 | 0 |

Those deltas move the accepted-token totals (measured over the 1,295-token universe, `bu`/`yd` applied):

| Contract | `SUCCESS` before | `SUCCESS` after | `AMBIGUOUS` after |
|---|---|---|---|
| default | 1,210 | **1,209** | 0 |
| `include_collective=True` | 1,294 | **1,293** | 0 |

These two totals are the acceptance gate in Final verify — they are pinned, not informational.

Plus the data deletion and the name-lane gate, which the token sweep does not cover:

| Input | Today | After | Contract |
|---|---|---|---|
| `Serbo-Croatian` | `SUCCESS "sh"` | `SUCCESS "sh"` (unchanged) | any |
| `sh` | `INVALID` | `SUCCESS "sh"` | any |
| `sh-Latn` | `SUCCESS "sh-Latn"` | unchanged | any |
| `Bihari` | `SUCCESS "bih"` | **`INVALID`** | default |
| `Bihari` | `SUCCESS "bih"` | `SUCCESS "bih"` (unchanged) | `include_collective=True` |
| `bih` | `INVALID` / `SUCCESS` | unchanged | default / flag |
| `bh` | `SUCCESS "bih"` | `SUCCESS "bh"` | default |
| `bh` | `SUCCESS "bih"` | unchanged | `include_collective=True` |
| `bu` | `SUCCESS "mm"` | **`INVALID`** | any |
| `yd` | `SUCCESS "ye"` | **`INVALID`** | any |

`Bihari` → `INVALID` under the default contract is the one **loss** of a previously-successful resolution. It is deliberate: the capability already refuses the code `bih` under that contract, so emitting it from the name lane was the bug. A user who needs Bihari sets `include_collective=True` and gets `SUCCESS "bih"` back, unchanged.

### Design decisions (locked)

1. **D1 — `include_collective` keeps gating collections.** `bih` and `ber` stay opt-in; `bh` stays accepted as its ISO 639-1 code and resolves to `bih` only with the flag (D4). *Rejected alternative:* make IANA registration sufficient, so `bih`/`ber` resolve unconditionally. Rejected on measurement: the curated IANA table holds exactly 2 collection-scoped subtags (`ber`, `bh`) out of 115 collection registrations and 8,275 total; accepting registry membership unconditionally would flip `ber` to `SUCCESS` while `aav`/`gem`/`sla` stay `INVALID`, i.e. the flag's behaviour would become an artifact of curation rather than of the standard. It would also widen the default contract without a migration story.
2. **D2 — The IANA rule gains bare-code authority, minus collection-scoped subtags.** The bare branch accepts a language subtag iff it is in the curated `IANA_LANGUAGE_SUBTAGS` table **and** neither it nor its `DEPRECATED_MAP` resolution is in `ISO6395_CODES`. Measured: this adds exactly one accepted code (`sh`) — no canonical changes, no `AMBIGUOUS` risers. The exclusion is what keeps D1 true (`ber`, `bh` are in the curated table and would otherwise bypass the gate).
3. **D3 — The name rule must not emit a gated target.** `SectionEnglishNameMapping.matches()` returns `False` when the mapped canonical is collection-scoped and `include_collective` is off, so the notation falls through to `INVALID` (recognised name, no active authority) — the same status the code `bih` already gets. `normalize()` is unchanged; it only runs after `matches()`.
4. **D4 — Deprecated resolution must not cross into a gated lane.** `SectionAlpha2Code.normalize()` keeps the source code when the `DEPRECATED_MAP` target is collection-scoped and `include_collective` is off: `bh` → `bh` (still valid under the rule's own ISO 639-1:2002 provenance) instead of `bh` → `bih`. With the flag on, resolution proceeds as today.
5. **D5 — `bu`/`yd` are deleted, not re-mapped.** They are IANA `Type: region` subtags (`BU` deprecated 1989-12-05 → `MM`; `YD` → `YE`). No language rule should accept them. Deleting the entries makes both `INVALID` (grammar claims the 2-letter shape, no authority accepts it) — the correct status.
6. **D6 — The invariant is enforced over the emittable surface, not a fixture list.** A new property test canonicalizes every value the rule data can emit (`NAME_TO_CANONICAL`, `LOCALIZED_NAME_TO_CANONICAL`, `DEPRECATED_MAP` values and keys) under each flag variant and asserts each `SUCCESS` canonical re-enters under the *same* contract. This is the test that would have caught all five paths, and it is the reason the fixture comment is being replaced rather than extended.
7. **D7 — Dual provenance is accepted, not suppressed.** Once the IANA rule handles bare codes, **209** bare codes are accepted by both an ISO rule and the IANA rule (`en`: `Section 4-alpha-2-code` + `Section-iana-registry`). Both are `LOOKUP_TABLE`, both agree on the canonical (measured: zero value conflicts), and `_determine_status` keys on the value set, not the candidate count — so the result stays `SUCCESS` with one canonical and two provenance records. This matches the established multi-rule provenance pattern (`ISNI`, `LEI`, `GTIN`) and avoids teaching the IANA rule to say "yes, but only when no ISO table says so", which would be a false authority claim and would require importing four ISO tables into it. Pin the two-candidate shape in Task 2 so the intent is explicit.

## File Structure

- Modify: `paxman/capabilities/Language/rules/iana_language_subtag_registry_ed2026.py` — import `ISO6395_CODES`; add `language_code` to `SectionIANARegistry.target_semantics`; add the bare-code branch + `_is_bare_language()` helper; update the class docstring and the module docstring's "Registry Type membership" paragraph.
- Modify: `paxman/capabilities/Language/rules/iso_639_1_ed2002.py` — import `ISO6395_CODES`; gate `SectionEnglishNameMapping.matches()`; gate deprecated resolution in `SectionAlpha2Code.normalize()`; update both class docstrings (rule `name` strings unchanged).
- Modify: `paxman/capabilities/Language/rules/data/iana_deprecated_map.py` — delete the `bu`/`yd` block; extend the module docstring to state that region subtags never belong in this map.
- Modify: `tests/property/test_reentry_invariant.py` — replace the false `:193-198` comment; add `sh`, `sh-Latn`, `bh` rows; add the emittable-surface closure test.
- Modify: `tests/capabilities/language/test_rules.py` — rule-level pins for the three rule changes, plus the `TestIANA.test_metadata` target-semantics pin at `:371` (`frozenset({"bcp47_tag"})` → `frozenset({"bcp47_tag", "language_code"})`).
- Modify: `tests/capabilities/language/test_capability.py` — re-pin the `Section-iana-registry` target semantics at `:173` (`frozenset({"bcp47_tag"})` → `frozenset({"bcp47_tag", "language_code"})`).
- Modify: `tests/integration/test_language_capability.py` — pipeline-level pins; `test_serbo_croatian_resolves_to_sh` stays green unchanged.
- Modify: `docs/user/capabilities/language.md` — recognised-forms row, `include_collective` paragraph, statuses table.
- Modify: `docs/user/migration.md` — behaviour-change entry.
- Modify: `CHANGELOG.md` — `### Fixed` + `### Changed` entries under `[Unreleased]` (the release PR promotes that heading to `[0.6.0] - <tag date>`; do not create a `[0.6.0]` heading on `dev` — see readiness-plan T14d).

No `paxman/core` change. No contract field change. No new data module. No `tools/` generator change (both touched data modules are hand-maintained, not generated).

**Not touched by this PR:** `docs/user/v0.6.0/` does not exist on `dev`; it is regenerated by the release mechanics (readiness-plan T14b) after this merges.

## Tasks

### Task 1: Red — the invariant that would have caught this

**Files:** `tests/property/test_reentry_invariant.py`, `tests/capabilities/language/test_rules.py`, `tests/integration/test_language_capability.py`

**Goal:** Every one of the five paths fails a test before any implementation change.

- [ ] **Fixtures** in `tests/property/test_reentry_invariant.py` — replace the comment at `:193-198` with an accurate one (the name lane emits `sh`; the ghost `serbo-croatian` is a *different* input and is still disqualified per ADR-0012), and add rows:
  - `_row(Language, "sh", "sh")`
  - `_row(Language, "sh-Latn", "sh-Latn")`
  - `_row(Language, "bh", "bh")` — after Task 3; fails at red because it currently resolves `bih`.
  - Keep `_row(Language, "en", "en")` and `_row(Language, "en-US", "en-US")` unchanged.
- [ ] **Closure property** in the same module — `test_every_emittable_canonical_reenters`, parametrised over `pytest.param({}, id="default")`, `{"include_collective": True}`, `{"include_private": True}`, `{"include_localized": True}`. Build the input surface from the rule data (`NAME_TO_CANONICAL` keys *and* values, `LOCALIZED_NAME_TO_CANONICAL` keys *and* values, `DEPRECATED_MAP` keys *and* values) plus the literal probes `sh`, `ber`, `bih`, `bh`, `bu`, `yd`, `qaa`. For each input: canonicalize; when the status is `Resolution.SUCCESS`, canonicalize `canonicalized_value` under the **same** contract and assert `second.status is Resolution.SUCCESS` and `second.canonicalized_value == value` — the same two-assert shape the module's existing tests use at `:319-338`, `:366-383`, and `:392-409` (there is no shared helper to reuse; keep the asserts inline for consistency with them). Docstring must state why the surface is data-derived (D6) and that this is the ADR-0010 Property 2 closure, not a fixture list.
- [ ] **Rule pins** in `tests/capabilities/language/test_rules.py` — re-pin `TestIANA.test_metadata` (`:371`) to `frozenset({"bcp47_tag", "language_code"})`; then `test_iana_registry_bare_language_code_membership` (`sh` accepted; `ber`/`bih`/`bh` refused; `zz` refused; a tag notation still accepted); `test_english_name_mapping_refuses_gated_collection_target` (`bihari` → `False` under the default contract, `True` under `include_collective=True`); `test_alpha2_deprecated_resolution_respects_collective_gate` (`bh` → `"bh"` default, `"bih"` with the flag).
- [ ] **Pipeline pins** in `tests/integration/test_language_capability.py` — `test_bare_macrolanguage_resolves` (`sh` → `SUCCESS "sh"`), `test_bihari_requires_collective` (`Bihari` default `INVALID`, flag `SUCCESS "bih"`), `test_region_codes_are_not_language_codes` (`bu`, `yd` → `INVALID`), `test_deprecated_bihari_code_respects_gate` (`bh` → `"bh"` default, `"bih"` with flag).
- [ ] Run: `uv run pytest tests/property/test_reentry_invariant.py tests/capabilities/language tests/integration/test_language_capability.py -q` → **Expected: FAIL** on the `sh` and `bh` `_row`s (the `sh-Latn` row is already green — it pins the tag lane as unchanged), on the closure test in all four contract variants (`sh`, `bih`, `mm`, `ye` each fail), and on all seven of the new rule/pipeline pins.
- [ ] Commit: `test(language): pin the code-authority closure and the missing re-entry rows (E2)`.

### Task 2: `sh` — give the IANA authority a bare-code route

**Files:** `paxman/capabilities/Language/rules/iana_language_subtag_registry_ed2026.py`, `tests/capabilities/language/test_capability.py`

**Goal:** A bare registered language subtag that is not collection-scoped validates against the same table the tag lane already uses.

- [ ] Add `_is_bare_language(notation)` — true when `notation.language` is set and `extlang`, `script`, `region`, `variant`, `extension`, `privateuse`, `grandfathered` are all empty. Place it next to `_has_no_other_components` (`:139`), whose docstring describes the privateuse-only case, and note the difference in one line.
- [ ] Extend `SectionIANARegistry.target_semantics` to `frozenset({"bcp47_tag", "language_code"})` (`:162`), and re-pin the two tests that assert it: `tests/capabilities/language/test_rules.py:371` (`TestIANA.test_metadata`) and `tests/capabilities/language/test_capability.py:173` currently expect `frozenset({"bcp47_tag"})` — change both to `frozenset({"bcp47_tag", "language_code"})`. Leaving those files untouched makes the Final verify gate unsatisfiable.
- [ ] In `matches()` (`:165`), after the grandfathered and privateuse branches and before the tag-lane language check, add the bare branch — guarded by `_is_bare_language(notation)`; an unguarded early return would short-circuit region/script/variant validation for every tag whose primary is valid (`en-ZZ` would wrongly pass): `return lang in _LANGUAGE_SET and lang not in ISO6395_CODES and _resolve_deprecated(lang) not in ISO6395_CODES`. Import `ISO6395_CODES` from `..data.iso_639_5`. Comment must state *why* collection-scoped is excluded (they belong to the `include_collective`-gated `Section 4-collective-code`; a bare code accepted here would bypass that gate — D1/D2).
- [ ] `normalize()` needs no change: for a bare notation it builds `parts == [lang]`, and `_resolve_deprecated` cannot reach a collection target (the exclusion guarantees it).
- [ ] Update the class docstring (`"IANA Registry — language/script/region/variant membership (non-private)"` → mention the bare-code route) and the module docstring paragraph that currently says membership is tag-only.
- [ ] Run: `uv run pytest tests/capabilities/language/test_rules.py tests/integration/test_language_capability.py -k "iana or bare" -q` → PASS. Add a pin for the dual-provenance shape (D7): `canonicalize("en", default)` yields `SUCCESS "en"` with `len(result.candidates) == 2` and `{c.validation_rule for c in result.candidates} == {"Section 4-alpha-2-code", "Section-iana-registry"}`, while `sh` yields exactly one candidate (`Section-iana-registry`). Then `uv run pytest tests/property/test_reentry_invariant.py -q` → the `sh` rows and the `sh` closure assertion now pass; `bih`/`bh`/`mm`/`ye` still fail (expected).
- [ ] Commit: `fix(language): validate bare macrolanguage subtags against IANA (E2)`.

### Task 3: Gate propagation — name lane and deprecated resolution

**Files:** `paxman/capabilities/Language/rules/iso_639_1_ed2002.py`

**Goal:** No rule emits a canonical whose only lane is gated off.

- [ ] Import `ISO6395_CODES` from `..data.iso_639_5` and add a module-level `_GATED_TARGETS = ISO6395_CODES` alias with a comment naming it the collection authority (keeps the gate reason in one place; do not duplicate the set).
- [ ] `SectionEnglishNameMapping.matches()` (`:76-83`): after the membership check, return `False` when the mapped target is gated and the contract does not opt in — `target not in _GATED_TARGETS or bool(getattr(contract, "include_collective", False))`. Use `getattr` (the `Country/rules/iso_3166_ed2024.py:220` precedent) because the `Contract` protocol is structural and `pinned_rules`/`year` can select this rule under a contract that lacks the field. Update the class docstring: the rule now also refuses targets whose only authority is a gated lane.
- [ ] `SectionAlpha2Code.normalize()` (`:54-58`): compute `target = DEPRECATED_MAP.get(lang, lang)`; return `lang` when `target in _GATED_TARGETS` and `include_collective` is off, else `target`. Add a comment using `bh → bih` as the worked example and stating that the source stays canonical under the rule's own ISO 639-1:2002 provenance.
- [ ] Do **not** touch `iso_639_2_ed1998.py` — its B→T / T→alpha-2 path never crosses into a collection target (verified: no `DEPRECATED_MAP` value reachable from an accepted 3-letter code is in `ISO6395_CODES`).
- [ ] Run: `uv run pytest tests/capabilities/language tests/integration/test_language_capability.py -q` → the `bu`/`yd` pipeline pins added in Task 1 are still expected to be red until Task 4 removes their map entries; everything else passes. `uv run pytest tests/property/test_reentry_invariant.py -q` → only the `bu`/`yd` (`mm`/`ye`) closure assertions still fail (expected).
- [ ] Commit: `fix(language): make name and deprecated lanes honour the collective gate (E2)`.

### Task 4: Data cleanup — region subtags are not language codes

**Files:** `paxman/capabilities/Language/rules/data/iana_deprecated_map.py`

- [ ] `paxman/capabilities/Language/rules/data/iana_deprecated_map.py` — delete the `# Region deprecated: BU→MM …` block and the `"bu": "mm"`, `"yd": "ye"` entries (`:42-44`). Extend the module docstring: the map carries **language** subtags only; ISO 3166 region deprecations (`BU`, `YD`) are the Country capability's authority and must never be mirrored here.
- [ ] Verify no Language-side consumer relied on the entries: `grep -rn '"bu"\|"yd"' paxman/capabilities/Language/` → empty. Do **not** be alarmed by `paxman/capabilities/Country/grammar/data/alpha2_codes.py:54,280` — that is Country's own ISO 3166-3 former-code lexicon (a different capability, a different authority, and a genuine former *country* code); it is not a consumer of this map and must not be touched.
- [ ] Run: `uv run pytest tests/property/test_reentry_invariant.py tests/capabilities/language tests/integration/test_language_capability.py -q` → **PASS** (all five paths closed; the closure test is green in all four contract variants, and Task 2's `test_capability.py` re-pin stays green).
- [ ] Commit: `fix(language): drop region subtags from the language deprecated map (E2)`.

### Task 5: Docs + CHANGELOG

**Files:** `docs/user/capabilities/language.md`, `docs/user/migration.md`, `CHANGELOG.md`

- [ ] `language.md:15` — add to the "Recognizes" cell: bare registered macrolanguages (`sh`), noting that collection-scoped registry subtags still require `include_collective`.
- [ ] `language.md:17` — the English-names row currently advertises `Serbo Croatian` → `sh`, which stays true; add that a name whose only canonical is a collection (`Bihari`) is `INVALID` unless `include_collective=True`.
- [ ] `language.md:79` — extend the gate line: `include_collective` also gates **name and deprecated resolution into a collection** (`Bihari`, `bh → bih`), not just `Section 4-collective-code`.
- [ ] `language.md:95-100` — add status rows: `sh` defaults `SUCCESS "sh"`; `Bihari` defaults `INVALID` / flag `SUCCESS "bih"`; `bh` defaults `SUCCESS "bh"`, flag `SUCCESS "bih"`; `bu`, `yd` any → `INVALID` (region subtags, not languages). Leave the `Serbo-Croatian` row exactly as it is.
- [ ] `language.md` "Known limitations" (or equivalent) — one line recording that `ber-Latn`/`bh-Latn` do not yet honour the collection gate and that this is tracked follow-up, so the tag-lane gap is disclosed rather than silent.
- [ ] `migration.md` — new entry under the current unreleased minor: **"Language — three canonical values changed and two are no longer languages."** `sh` now resolves (`INVALID` → `SUCCESS "sh"`); `bh` returns `bh` under the default contract (was `bih`) and `bih` with `include_collective=True`; `Bihari` is `INVALID` by default (was `SUCCESS "bih"`) and unchanged with the flag; `bu`/`yd` are `INVALID` (were `SUCCESS "mm"`/`"ye"`). State the motive: each was a canonical the capability refused as input, violating ADR-0010 Property 2.
- [ ] `CHANGELOG.md` under `[Unreleased]` (the heading `dev` carries; the release PR promotes it to `[0.6.0] - <tag date>`, readiness-plan T14d) — `### Fixed`: the five re-entry paths, class statement, and a note that the closure is now pinned over the rule-data surface in `tests/property/test_reentry_invariant.py`. `### Changed`: `Bihari` gated, `bh` canonical change, `bu`/`yd` removal (with the region/main-vs-language reason).
- [ ] Verify: `cd docs_site && npm run build` → exit 0.
- [ ] Commit: `docs(language): document the code-authority closure (E2)`.

## Final verify

```bash
uv run ruff check paxman/ tests/
uv run ruff format --check paxman/ tests/
uv run pyright
uv run import-linter lint
uv run pytest -q
uv run pytest --cov=paxman --cov-report=term-missing -q
uv run coverage report --include="paxman/core/*,paxman/capabilities/*,paxman/engine/*,paxman/api/*" --fail-under=95
uv run pytest tests/property/test_grammar_stage_parity.py tests/property/test_kernel_delegation_parity.py tests/property/test_reentry_invariant.py -q
```

All green, coverage ≥ 95. The Ruff commands here match the blocking CI gate in `.github/workflows/ci.yml` (`paxman/ tests/`). Repository-root `uv run ruff check .` / `ruff format --check .` are documented pre-PR guidance, but the root-wide check currently fails on pre-existing `learnings/serve.py` (11 E501/unused imports) and is not a merge blocker for this PR.

Then the acceptance sweep — self-contained, no scratch files, run it as-is. Every expected number below is the measured post-fix value from the § Measured blast radius section:

```bash
uv run python - <<'PY'
"""ADR-0010 closure acceptance sweep over the Language code surface."""
import collections

import paxman
from paxman.capabilities import Language
from paxman.capabilities.Language.rules.data.iso_639_1 import ISO6391_CODES
from paxman.capabilities.Language.rules.data.iso_639_2 import ISO6392_B, ISO6392_T
from paxman.capabilities.Language.rules.data.iso_639_3 import ISO6393_CODES
from paxman.capabilities.Language.rules.data.iso_639_5 import ISO6395_CODES
from paxman.capabilities.Language.rules.data.iana_deprecated_map import DEPRECATED_MAP
from paxman.capabilities.Language.rules.data.iana_language_subtags import (
    IANA_LANGUAGE_SUBTAGS,
)

paxman.register_all_shipped()

# Literal probes keep the universe stable across Task 4's data deletion.
PROBES = {"bu", "yd", "bih", "ber", "bh", "sh"}
UNIVERSE = sorted(
    {
        t.lower()
        for t in (
            set(ISO6391_CODES) | set(ISO6392_T) | set(ISO6392_B) | set(ISO6393_CODES)
            | set(ISO6395_CODES) | set(DEPRECATED_MAP) | set(IANA_LANGUAGE_SUBTAGS)
            | PROBES
        )
        if len(t) in (2, 3)
    }
)
assert len(UNIVERSE) == 1295, len(UNIVERSE)

for label, kwargs, expected_success in (
    ("default", {}, 1209),
    ("collective", {"include_collective": True}, 1293),
):
    contract = Language.create_contract(**kwargs)
    counts = collections.Counter(
        paxman.canonicalize(tok, contract).status.name for tok in UNIVERSE
    )
    assert counts["SUCCESS"] == expected_success, (label, dict(counts))
    assert counts["AMBIGUOUS"] == 0, (label, dict(counts))

default = Language.create_contract()
collective = Language.create_contract(include_collective=True)


def probe(text, contract):
    r = paxman.canonicalize(text, contract)
    return r.status.name, r.canonicalized_value


assert probe("sh", default) == ("SUCCESS", "sh")
assert probe("sh", collective) == ("SUCCESS", "sh")
assert probe("sh-Latn", default) == ("SUCCESS", "sh-Latn")
assert probe("Serbo-Croatian", default) == ("SUCCESS", "sh")
assert probe("ber", default)[0] == "INVALID"
assert probe("ber", collective)[0] == "SUCCESS"
assert probe("bih", default)[0] == "INVALID"
assert probe("bih", collective) == ("SUCCESS", "bih")
assert probe("Bihari", default)[0] == "INVALID"
assert probe("Bihari", collective) == ("SUCCESS", "bih")
assert probe("bh", default) == ("SUCCESS", "bh")
assert probe("bh", collective) == ("SUCCESS", "bih")
for tok in ("bu", "yd", "mm", "ye"):
    assert probe(tok, default)[0] == "INVALID", tok
    assert probe(tok, collective)[0] == "INVALID", tok

print("Language acceptance sweep OK")
PY
```

If any count differs from 1209 / 1293, that difference **is** the finding: enumerate the tokens that moved and explain each in the PR description before touching the number. Do not silently re-pin it.

## Rollback

Four independent commits, one per concern: the IANA route (Task 2), the gate propagation (Task 3), and the data deletion (Task 4) each revert cleanly on their own. Reverting Task 3 alone returns `bih`/`bh` to their current behaviour but re-opens two re-entry violations, so the re-entry rows added in Task 1 must be reverted with it — they are in a separate commit for exactly this reason. No contract field, no engine, no snapshot, and no serialized format changes, so no data migration is involved.

## Risk register

| Risk | Mitigation |
|------|------------|
| Adding `language_code` to `SectionIANARegistry` silently widens the default contract | Measured: exactly one new acceptance (`sh`), zero canonical changes, zero `AMBIGUOUS` risers across all 1,295 tokens both lanes can see. The collection exclusion is what keeps it to one; the closure test is the standing backstop. |
| Two rules now match the same bare code and disagree | Verified zero value conflicts across the whole token set (1,295 tokens, both contracts); the ISNI/LEI/GTIN dual-provenance precedent applies (same value, two rules → one canonical, two provenance records). |
| 209 bare codes gain a second candidate, changing serialized `candidates` output | Intentional per D7 and pinned in Task 2 (`en` → 2 candidates, `sh` → 1). Status and canonical are value-keyed, so no result changes; only the provenance list grows. Disclose in the `CHANGELOG` `### Fixed` entry so consumers diffing provenance know why. |
| `getattr(contract, "include_collective", False)` diverges from `requires_features` semantics | Deliberate: `requires_features` gates the *whole rule*, but `Section-english-name-mapping` serves 60 names of which only `bihari` is gated. Comment the asymmetry in the rule docstring; `Country/rules/iso_3166_ed2024.py:220` is the precedent for the `getattr` form. |
| `Bihari` `SUCCESS` → `INVALID` is read as a regression | It is disclosed in `CHANGELOG` `### Changed` and `migration.md`, with the one-line remedy (`include_collective=True`). The status is already what `bih` returns under the same contract, so name and code now agree. |
| The closure test is slow | Measured surface: 173 inputs × 4 contract variants = 692 pipeline calls; today that sweep raises nothing and yields `SUCCESS`/`INVALID` only (150/23 default, 152/21 collective, 151/22 private, 167/6 localized), so no exception handling is needed. If the run exceeds ~5 s, hoist the contract construction to module scope and keep one pipeline call per input. |
| `bh` → `bh` looks like a non-resolution of a deprecated code | The rule's provenance is ISO 639-1:2002, where `bh` is a valid alpha-2; the IANA deprecation is what points at `bih`, and that target is gated. Documented in `language.md` and the rule comment. |
