# Paxman 0.6.0 — Release Notes (draft)

> **Draft — not published.** Finalisation, the `CHANGELOG.md` link-block fix and the release date are plan tasks; the "Known limitations" and "Known issues" sections below are still open to change until those tasks close.

**Release date:** 2026-10-22 · **Previous release:** 0.5.0 (2026-09-15) · **Python:** 3.11 – 3.13

---

## Summary

Paxman 0.6.0 adds **ten new canonicalization capabilities** — CreditCard, DOI, Domain, GTIN, ISIN, ISNI, LEI, MinorPlanet, UNSPSC and UUID — bringing the shipped set from 20 to **30**. It also carries one **breaking rename** (`Element` → `ChemicalElement`) and a significant **internal engine restructure** that makes `output_format` provably unable to affect identity or provenance. The library's determinism, provenance and single-value guarantees are unchanged; the release adds surface area, not new semantics.

---

## Highlights

- **Ten new capabilities, each backed by an authoritative specification** — ISO/IEC 7812-1 (Luhn), ISO 26324 (DOI), RFC 1034/1035 + UTS #46 + RFC 5893 + the IANA Root Zone (hostnames), GS1 General Specifications 26.0 (GTIN), ISO 6166 + the ANNA ISIN Guidelines (ISIN), ISO 27729 (ISNI), ISO 17442-1 + the GLEIF LOU list (LEI), the Minor Planet Center DesDoc/PackedDes/HowNamed (minor-planet designations), the UNGM UNSPSC Code Structure and the UNDP codeset (product/service codes), and IETF RFC 9562 (UUID).
- **IDN hostname support** — U-labels, NFD input, fullwidth and mapped-dot forms, and ACE labels all resolve to one A-label canonical; the offered `unicode` output format renders the per-label Punycode decode and re-enters as a fixed point.
- **A breaking rename** — `paxman.capabilities.Element` → `paxman.capabilities.ChemicalElement`, registry name `element` → `chemical_element`. User-visible input syntax is unchanged (`Fe`, `iron`, `element 26` still canonicalize to `Fe`).
- **The format seam is now structural, not incidental** — `output_format` is applied once, after every identity decision (ADR-0012 qualification, single-value invariant, dedup, status) has already read the canonical pre-format value. A rendered format can no longer change which entity a result refers to.

---

## Added

- **CreditCard — Payment card numbers (PANs):** one grammar (`pan_recognition`: compact 12–19-digit runs, space/hyphen groupings including Amex 4-6-5 and the 14-digit Diners grouping, mixed separators, `PAN`/`card number`/`cc` labels, ASCII-only) and two rules backed by ISO/IEC 7812-1:2017 (`Section 5-pan-structure-luhn` — IIN + account-identifier structure plus the Luhn MOD-10 check digit, PARSER) and the brand IIN/length tables (`Section 1-brand-prefix-membership` — eight brands, LOOKUP_TABLE, opt-in via `include_brand_validation=True`, default off; never waives the ISO rule). Canonical form is the compact contiguous ASCII digit string; the offered `grouped` format re-chunks from the left in groups of four and re-enters as a fixed point. Dot/underscore/slash groupings, masked or truncated PANs, token-domain strings and OCR look-alikes are never claimed.
- **DOI — Digital Object Identifiers:** one grammar (`doi_recognition`: bare/case-variant/resolver-URL/`doi:`-label/`urn:doi:`/`info:doi/` carriers, ASCII fold, trailing-punctuation trim) and one structure-only rule backed by ISO 26324:2025 (`Section 4-doi-syntax` — no checksum, no registry). Canonical form is the bare lowercase `10.registrant/suffix` name; the offered `url` format renders the https resolver host.
- **Domain — Hostnames:** two grammars (`ascii_hostname` for LDH shapes, `idn_hostname` for any script with reserved-ASCII excluded) and five rules backed by RFC 1034 (`Section-3.1-name-syntax`), RFC 1035 (`Section-2.3.4-label-length`), UTS #46 (`UTS46-statuses`, STD3 rules, D13 hyphen checks, ACE round-trip), RFC 5893 (`Section-2-bidi-context`) and the IANA Root Zone Database (`root-zone-membership`, LOOKUP_TABLE). Canonical form is the lowercase ASCII A-label dotted name with no trailing dot; the offered `unicode` format renders the per-label Punycode decode.
- **GTIN — Trade item identifiers:** one grammar (`gtin_recognition`: compact GTIN-8/12/13/14 runs, zero-padded 14-digit fields, space/hyphen HRI groupings, fused `GTIN`/`UPC`/`EAN` labels, `(01)`/`AI 01` markers, ASCII-only) and three rules backed by GS1 General Specifications 26.0 (`Section 1-gtin-structure-check-digit` — GS1 Mod-10 check digit, PARSER), the GS1 Prefix allocation registry (`Section 2-gs1-prefix`, LOOKUP_TABLE) and Verified by GS1 (`Section 3-verified-liveness`, opt-in via `include_verified=True`). Canonical form is the 14-digit zero-padded storage form; the offered `native` format preserves the spelled length.
- **ISIN — International Securities Identification Numbers:** one grammar (`isin_recognition`: bare compact 12-char, single-space groupings, `ISIN`-labelled forms, case-folded) and two rules backed by ISO 6166:2021 (`Section 4-isin-structure-check-digit` — structure plus the modulus-10 Double-Add-Double check digit) and the ANNA ISIN Guidelines V25 (`Section 5-country-and-special-prefix` — ISO 3166-1 alpha-2 plus attested special prefixes, LOOKUP_TABLE). Canonical form is the compact uppercase 12-char string; the offered `grouped` format renders `CC NNNNNN NNN C`.
- **ISNI — International Standard Name Identifiers:** one grammar (`isni_recognition`: spaced quads, compact 16-char, hyphenated, `ISNI`-labelled, `isni.org` URI and `urn:isni:` carriers) and two rules backed by ISO 27729:2024 (`Section 4-isni-structure`, `Section A-mod11-2-check-character`). Canonical form is the spaced display `XXXX XXXX XXXX XXXC`; the offered `compact` and `urn` formats both re-enter as fixed points. The hyphenated presentation is ORCID's and is deliberately not offered.
- **LEI — Legal Entity Identifiers:** one grammar (`lei_recognition`: bare compact 20-char, single-space forms, `LEI`-labelled and `urn:lei:`-carried forms) and two rules backed by ISO 17442-1:2020 (`Section 4-lei-structure-mod97-10` — whole-string MOD 97-10 check digits per ISO/IEC 7064:2003) and the GLEIF LOU prefix list (`Section 1-lou-prefix-membership`, LOOKUP_TABLE). Canonical form is the compact uppercase 20-char string; the offered `urn` format renders `urn:lei:<compact>`.
- **MinorPlanet — Minor-planet designations:** one grammar (`minor_planet_recognition`: unpacked provisionals including retrospective and `A/` lanes, case-exact packed 7-char and extended `_` forms, survey designations in either spelling, parenthesized and packed numbers) and five structure-only rules backed by the MPC DesDoc, PackedDes and HowNamed publications. Canonical form is the unpacked designation; the offered `packed` format renders the case-exact wire encoding.
- **UNSPSC — Product/service codes:** one grammar (`unspsc_recognition`: bare 8-digit, zero-padded parents, 6-digit class alias, `UNSPSC`-labelled mentions, `UNSPSC000.` MDM IDs, 10-digit + business-function suffix) and four rules backed by the UNGM UNSPSC Code Structure article, the UNDP codeset (UNGM live export 2026-09-30) and the UNECE Classification Guidelines v2.04 (`Section 4-business-function-suffix`, informative-only, opt-in via `include_business_function=True`). Canonical form is the 8-digit zero-padded wire stem; the offered `labeled` and `native` formats both re-enter as fixed points.
- **UUID — 128-bit identifiers:** one grammar (`uuid_recognition`: hyphenated/bare-32/braced/`urn:uuid:` carriers, case-folded) and one structure-only rule backed by IETF RFC 9562 (`Section 4-uuid-format` — no checksum, no registry; version and variant nibbles are informative). Canonical form is the lowercase hyphenated `8-4-4-4-12`; the offered `compact`, `braced` and `urn` formats all re-enter as fixed points.
- **Timezone — Wave-2 first-cut table expansion:** two legacy Links (`Canada/Eastern` → `America/Toronto`, `US/PACIFIC` → `America/Los_Angeles`) and one fixed zone (`Etc/GMT-8`, POSIX sign kept as authored). Data tables and guide rows only — no grammar, contract, engine or canonical-form change.

---

## Changed

- **BREAKING — `Element` renamed to `ChemicalElement`:** package `paxman.capabilities.Element` → `paxman.capabilities.ChemicalElement`; classes `ElementCapability`/`ElementContract`/`ElementNotation`/`ElementRecognitionGrammar` → `ChemicalElement*`; registry name `element` → `chemical_element`; grammar `element_recognition` → `chemical_element_recognition`. User-visible input syntax is unchanged (`Fe`, `iron`, `element 26` still canonicalize to `Fe`); rule names (`Section IR-3.1-names-and-symbols`, `Section PTOE-element-registry`) are unchanged. **Migration:** update imports, `ChemicalElement.create_contract()`, and the CLI invocation `paxman chemical_element` / `paxman scan -c chemical_element`.
- **Engine — `output_format` can no longer affect identity or provenance (ADR-0011).** `format_value()` now runs once, at result assembly; ADR-0012 candidate qualification, the single-value invariant, dedup and status determination all read the canonical pre-format value. Previously the format was applied during candidate collection, so identity decisions could in principle observe a rendering rather than the entity. No canonical value, provenance record or status changes for the default contract.
- **Kernel — correct source offsets for length-changing folds.** The case-fold and accent-strip views now emit explicit per-character offset maps when a fold changes length (e.g. `İ` U+0130 lowercases to two code points) instead of assuming identity offsets. Observable effect: `İstanbul.tr` previously resolved to `MISSING` and now resolves to `xn--istanbul-o0e.tr` with a correct span.

---

## Fixed

- **LEI — digit-only valid LEIs no longer resolve `INVALID`.** Both rules were gated on `str.isupper()`, which is `False` for the cased-less all-digit strings ISO 17442-1 `[A-Z0-9]` permits (e.g. `11280000000000000002`). The guard was removed; `isascii()` and the uppercase `_LEI_RE` authority were kept.
- **Timezone — `Canada/Eastern` and `US/PACIFIC` now resolve.** Both were previously `MISSING` although the behaviour was honest; the Wave-2 table expansion makes them `SUCCESS America/Toronto` and `SUCCESS America/Los_Angeles`.
- **UNSPSC — the 6-digit class alias resolves.** `441217` now canonicalizes to `44121700` instead of being unclaimed.

---

## Deprecated / Removed

No capability was removed in 0.6.0. The `element` registry name was replaced by `chemical_element` in the `Element` → `ChemicalElement` rename; callers using that registry name or the CLI command must switch to `chemical_element`.

---

## Security

No security advisories, credential-handling changes or authentication-surface changes in this release. The new capabilities are pure parsers over public specifications and hold no state and no network access. One handling note worth repeating from the CreditCard guide: masked, truncated and token-domain strings are **not** recognised as PANs unless their visible digits form a Luhn-valid run of 12–19 digits. With the default contract, such a run is emitted as a CreditCard mention — `scan("100000000008****")` emits a mention with the digits `100000000008` — so a value that has been through a PCI redaction step can still be mentioned when enough valid digits remain. Enable `include_brand_validation` to additionally require a brand-prefix match.

---

## Breaking changes & migration

`0.6.0` is a **pre-1.0** minor release. Under SemVer §4, anything may change before 1.0 — pin accordingly.

**The only API-level breaking change in 0.6.0 is the `Element` → `ChemicalElement` rename.** The Language capability also changes several default-contract results (`bh`, `Bihari`, `bu`, `yd`); upgraders relying on those outcomes should read the Language entry in `docs/user/migration.md`.

```python
# before
from paxman.capabilities import Element
contract = Element.create_contract()

# after
from paxman.capabilities import ChemicalElement
contract = ChemicalElement.create_contract()
```

```bash
# CLI before
paxman element "Fe"
paxman scan -c element "Fe"

# CLI after
paxman chemical_element "Fe"
paxman scan -c chemical_element "Fe"
```

Ten capabilities were **added**, which is additive: no contract keyword or output format was removed or altered. Language default-contract results did change: `bh` now resolves to `bh` (was `bih`), and `Bihari`, `bu` and `yd` are now `INVALID` (were `SUCCESS`); see the Language entry in `docs/user/migration.md`. The `element` registry name was replaced by `chemical_element` in the breaking rename — update references to the old name. The `output_format` restructure described under **Changed** is also non-breaking — it changes *when* the format is applied, not what any format renders.

`docs/user/migration.md` carries the full upgrade guide, including an "Unreleased — toward 0.6.0 (minor)" section covering each new capability.

---

## Quality dashboard

| Metric | 0.6.0 | 0.5.0 |
|--------|--------|-------|
| Shipped capabilities | **30** | 20 |
| Test suite | **6603 passed, 2 skipped** (~197 s) | 5168 passed, 2 skipped |
| Coverage (total) | **95.70%** (floor 95%) | 95.79% |
| Ruff lint + format (`paxman/`, `tests/`) | clean | clean |
| Pyright (strict) | **0 errors, 0 warnings** | 0 errors |
| import-linter | "Capability independence" KEPT | KEPT |
| Docs build | 262 pages, exit 0 | 170 pages |
| Benchmarks | see note | baseline |

**Benchmark note.** `benchmarks/baseline.json` was recorded on a different machine, so a direct comparison reads 4.8×–39.5× slower across **every** scenario — a uniform environmental offset rather than a regression signature. Re-running the same harness on the 0.5.0 tree on the current machine gives a median delta of **+8.8%** over the common scenarios, within run-to-run noise. Registry-freeze cost is 1.36–1.65× the 0.5.0 tree, proportionate to 30 vs 20 capabilities. `benchmarks/baseline.json` should be re-recorded on the CI runner.

---

## Install & upgrade

```bash
pip install paxman==0.6.0
# or
uv add "paxman==0.6.0"
```

Python 3.11, 3.12 and 3.13 are supported. The package has **no runtime dependencies**. Upgrading from 0.5.0 requires no data migration — every new capability's data tables ship inside the package, and no existing capability's snapshot changed.

---

## Known limitations

- **The Country capability over-claims on ordinary English words.** The alpha-2 and alpha-3 lanes recognise any 2- or 3-letter token with a word boundary, and some of those tokens are ISO 3166-1 codes: `and` → AD (Andorra), `can` → CA (Canada), `are` → AE (UAE), `per` → PE (Peru), `car` → CF, `mar` → MA, `ago` → AO, plus the two-letter `as at be by cd co de do et id in is it la me my no pm re so st to` among others. `paxman.scan()` over ordinary prose therefore reports some of these as country mentions. Set `suppress_common_words=True` on the Country contract to suppress them (the whole-input exemption keeps a bare `and`/`can` recognised). This behaviour is pre-existing and unchanged by 0.6.0.
  > **In flight — PR1.** The grammar narrowing that removes this overclaim is scheduled for this release cycle (see the readiness plan, PR1). **On merge, delete this bullet and add a "Changed" entry with the migration note.**
- **Country's numeric lane claims bare two-digit runs** (`50` → BD) as ISO 3166-1 numeric codes; other two-digit runs such as `01` and `15` resolve `MISSING`.
- **Some hyphen-separated and other deferred spellings are not recognised** in the new capabilities. UNSPSC, ISIN and LEI reject hyphen-grouped or dotted-grouped spellings; CreditCard and GTIN accept their standard space/hyphen HRI groupings (e.g. `4716-2210-5188-5662` and `590-1234-12345-7`). The documented extension path for other groupings is a community grammar registered through `extra_grammars`. UPC-E 6-digit symbols, shortDOI, DOI proxy URN-colon forms and comet/satellite minor-planet designations are likewise out of scope for v1.
- **Several capabilities are structure-only** — DOI, UUID and MinorPlanet carry no registry or liveness check, so a well-formed but never-allocated value still resolves as `SUCCESS`. CreditCard's brand table, GTIN's Verified-by-GS1 table and UNSPSC's codeset are snapshot-pinned; a value issued after the pinned snapshot resolves `INVALID`, not `SUCCESS`.
- **Money's bare `$` stays `INVALID`** unless `dollar_sign_currency` is set, and only to a code that is actually one of `$`'s own candidates.
- **Deferred to 1.0.0:** issued/live membership validation for LEI and ISIN; per-subtag engine gating for Language; the hard output-format equality invariant; broader Timezone table coverage.

---

## Known issues

Found during the 0.6.0 readiness audit. Each has a task in the readiness plan; none blocks the tag.

- **`recognition_revision` is not stable across processes.** The value is documented as a pure function of `(spec, snapshot)` and is intended as a same-snapshot diff signal, but it differs between two runs of identical code. The cause is isolated: `CombinatorMatcher.digest` hashes `repr(self.expr)`, which embeds a `frozenset`'s iteration order and the **memory address** of the `emit` callable. **Canonical values are not affected** — only the `VersionStamp` metadata and the byte-reproducibility of a serialised result. Pre-existing.
  > **In flight — PR2.** The stable-digest fix is scheduled for this release cycle (see the readiness plan, PR2). **On merge, delete this bullet and add a "Fixed" entry.**
- **Language re-entry gaps — fixed in this cycle.** Bare `sh` now resolves to `SUCCESS "sh"`, and `Serbo-Croatian` still resolves to `sh`. `Bihari` is `INVALID` under the default contract and `SUCCESS "bih"` with `include_collective=True`; `bih` likewise requires that flag, and `bh` resolves to `bh` by default and `bih` with the flag. `bu`/`yd` are `INVALID`. These were canonical values the capability refused as input, breaking ADR-0010 Property 2.
- **A shipped import example was broken earlier in this cycle.** `from paxman.capabilities.Country import Country` raised `ImportError`; the correct form is `from paxman.capabilities import Country`. The current `docs/user/api-reference.md` and `docs/user/migration.md` already use the package-level import. The broken form remains in the frozen versioned snapshots (`docs/user/v0.3.0/` through `docs/user/v0.5.0/`, in `api-reference.md` and `migration.md`), which record those releases as published; correct them through the versioned-docs publishing process if those pages need updating.
- **Four guide statements are contradicted by the code:** UUID claims label-prefixed prose is `MISSING` (it resolves); Date claims datetimes are not recognised (the date part is); ISBN claims a double separator is `MISSING` (it is `INVALID`); Email claims the local part of an address is lowercased (it is not — the domain is, the local part is case-sensitive per RFC 5321).
- **The source distribution ships non-shipping material.** The sdist currently includes `docs/development/` (120 entries), `tests/` (359), `learnings/`, `docs_site/`, `tools/`, `benchmarks/`, `.github/` and the untracked `.import_linter_cache/`. The wheel is clean and ships only the library plus `py.typed`.
- **An intermittent e2e flake remains open** (`#154`, `test_cli_scan_default_all_json` in combined runs). It has not reproduced across ~59 green combined loops and is not attributable to any code change; it is tracked, not fixed.

---

*Draft generated by the 0.6.0 release-readiness audit (2026-10-22).*

> **Before publishing:** strip this footer and the "Draft — not published" banner. The readiness plan and the audit report live under `docs/development/` and are **not** part of any release artifact — do not link them from the published GitHub Release or from `CHANGELOG.md`.
