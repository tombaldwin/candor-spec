# Changelog

The **spec (contract) version** is bumped on additive changes (a minor: a new optional field, `AS-EFF`
code, or pinned tool surface) or breaking ones (a major: an envelope reshape or a removed field).
Implementations declare the version they implement via the report envelope's `spec` string. The version
moves as a **ladder**: the reference engine (candor-java) leads a new rung, it is written into
[SPEC.md](SPEC.md), then the other code engines implement it in turn and the cross-impl conformance suite
pins the floor. Each rung through ⟨0.29⟩ is **additive** over the last — an older-version consumer that
ignores the newer optional fields is unaffected. **⟨0.30⟩ is the first exception**: it adds no field and
removes none, but it changes what a gate DOES with an existing one, so a tree that passed under ⟨0.29⟩ can
exit 2 under ⟨0.30⟩. Upgrading to it is a decision, not a drop-in.

This file is a one-line-per-rung index. The authoritative, surface-by-surface record is **[SPEC.md §8](SPEC.md#8-changelog)**
(each surface is also tagged inline with the ⟨0.8⟩/⟨0.7⟩/⟨0.6⟩ rung that introduced it); the adversarial
evidence behind the soundness posture is **[SOUNDNESS-LOG.md](SOUNDNESS-LOG.md)**.

**A `## [X.Y.Z]` heading here is a build, not a new GitHub release.** This repo's GitHub release is
tagged at the floor alone (`vX.Y`, no patch component — the spec has no patch axis), so
`release.sh` cuts one release per rung and correctly skips every patch build after it: the tag already
exists. That leaves a real question — where does a patch cycle's own notes get published? — answered by
`scripts/publish-floor-notes.sh`: it folds every `## [X.Y.<patch>]` section for the current floor into
that floor's existing release notes (never a new tag, never touching SPEC.md), so the release stays the
complete record of everything shipped while that floor held, not a snapshot frozen at the day it was cut.
Run it after any patch-cycle commit that adds a section here.

## Unreleased

- **SPEC §2.3 ⟨0.45⟩ DRAFT — compiler-typed producers (S-A `typedBy`, S-B, S-C single-target half, S-D `usr`, S-E `accepted`, S-F `untyped`, S-G no execution).** Draft text only: the declared version stays 0.44 and no engine declares ⟨0.45⟩. Scope: the rung binds a producer that invokes an external typer over a plan it derived (candor-scan, candor-swift); candor-ts and candor-java are not bound. Implements the owner rulings of 2026-11-28: disclosure at the granularity of the failure; S-G names `cargo metadata` and answers `canImport` from the plan's target; a compile planned from the project's manifest and lock may license a removal in principle, the conditions are NOT written and until they are it may only add (⟨0.32⟩ and ⟨0.42⟩ text unchanged); unpinned dependencies follow ⟨0.42⟩ lock-pinned-only and no producer runs a lock-writing command. `typedBy` is one envelope object (no per-unit mark, no `syntactic` value; optional `mode`; `configurations[].declared`). S-C's second half (arms no configuration typed) is deliberately undrafted. 20 new or reworded normative statements are in the MUST ledger. PARTs 111–114: a_acc and f_cause added; ts a_emit removed; a_emit PENDING on rust and swift (TYPED_ARM wiring); g_sw_target is SCORED now that candor-swift 671ab0f closed R2065. Note that while this draft is in SPEC.md, `release-preflight` [12] reports a rung above the declared version.
- **SPEC §2.3 ⟨0.45⟩ DRAFT, amended from the rust T1 and swift T1a merge reviews.** Draft text only. (1) `typedBy.target` moves onto each `configurations[]` element (`{id, target, conditions}`) and the envelope member is gone: a covering set spans several targets and the triple is not recoverable from the conditions; PART 111's shape check follows and is now self-calibrated on every run (six seeded S-A violations, each caught by the check that names it). (2) S-G's `cargo metadata` sentence states the property (neither resolves nor writes a lock; `--locked` is sufficient) and no longer requires offline. (3) S-G property 1: an import beyond the vocabulary brings no name into scope and is not itself refused; a use of a name only it could supply refuses (R2086). (4) `typedBy.dependencies` lists every package whose manifest or sources entered the plan or the compile, not only those compiled against. (5) `origin: checkout` is defined as a recorded, unverified revision, and a third fixed removal condition says a pin is evidence only for content the producer verified (R2092). (6) The scope covers a typer run by a launcher outside the report-writing binary (candor-scan stays `Exec`-free); a new S-A rule requires a hand-off file to prove its typer identity and tree digest or be refused, and S-G's operator-only settings name the hand-off path. S-G's fetch rule also forbids configuration a fetching tool discovers for itself (an ancestor `.cargo/config.toml`, a global gitconfig).
- **SPEC §2.3 ⟨0.45⟩ DRAFT, second amendment (Fable review of the first).** S-A `origin` gains `tree` (content from inside the scanned root: path, `[patch]`, vendor, `[source]` replacement, an in-package checkout) and `pin` now means verified against an authority the tree does not control; the third removal condition is stated by that property, not by naming `checkout`. The hand-off has a shared HEADER in SPEC (`format`, `typer` with the writing binary first, `digest`, per-file `files`, `typedBy`) and a per-engine body; a file the hand-off omits is `untyped:typer-unread` (reserved). `target` is one whitespace-free name, with an optional `sdk`. S-G's third rule now binds every tool the producer runs: admitted tree keys must have a stated property (no execution, credential, relaxed disclosure or unrecorded substitution), and a self-discovered tool configuration must change nothing, shown by seed. A stale lock is the lockless case. `dependencies` is ordered by package then revision.

## [0.44.0] — 2026-11-28

- **⟨0.44⟩ floor.** Every engine declares `0.44`; the Contents version banner moved and its ledger entry was re-anchored.

- **SPEC §4 `dispatchesOn` value: the key names the abstraction that DECLARES the dispatched member** (clarification, no new obligation): not a sub-abstraction that inherits it; where the declaring one cannot be determined the producer keeps its key and discloses. Pinned four-way by PART 92 arm `c14_supertrait_member` (calibrated: candor-scan 0.42.0 reads it ABSENT and fails).

## [0.43.0] — 2026-11-19

- **⟨0.43⟩ floor.** Every engine declares `0.43`; the Contents version banner moved and its ledger entry was re-anchored.

- **PART 110 (`gen_chained_curated.py`): an engine whose binary is not on the runner is SKIPPED, not BROKEN.** The spec CI runner has no
  candor-swift build, and the part read `no candor-swift binary at …` as a failing engine (`1 engine(s) BROKEN`, exit 1). It now uses
  the same absent-engine test as the other generators (`gen_bound_publication`, `gen_co_path`, `gen_dep_override`, `gen_chained_dispatch`,
  `gen_format_dispatch`); an engine that IS present and fails to produce a scan stays BROKEN.

- **⟨0.43⟩ (authored, declared by no engine): a call answered by a chained row AND a curated entry carries their
  UNION — SPEC §2, conformance PART 110 (SOUNDNESS R1815).** The §2 sentence that said one dependency scan
  "replaces" a hand-curated classifier entry read, literally, as a rule in which the row wins, and two candor-scan
  routes were built from it (R1787, R1807); the opposite route, in which a classified call never reads the row, was
  found and fixed by hand in candor-java (R685) and candor-ts (R696). The sentence now says the scan makes the entry
  unnecessary for what it covers, and a new clause states the rule: the consumer carries the classifier's charge and
  the joined entry's contribution, an entry §2.1 downgraded included; neither withdraws the other on any spelling;
  chaining must not remove a curated charge the unchained scan carries; a call that joins no entry adds nothing.
  PART 110 drives one dependency per engine under a curated name with a concrete, an `Unknown`-only (doctored), a
  pure-curated and a pure twin member, in every spelling the language has, chained / chained-and-downgraded /
  unchained, and asserts each consumer row's effect SET; three seeded wrong rules (row-wins, curated-wins,
  hedge-dropped) must each fail the judge; a chained `u` cell must also carry the doctored row's reason, so the
  engine's own untyped-receiver hedge cannot stand in for the row (and that reason may appear on no other cell), an
  `st` cell whose disclosure is identical to its unchained cell's carries nothing from the downgraded entry and fails,
  and an unchained cell no curated term answers must disclose (`Unknown`, or an `invisible` naming the dependency). MEASURED 2026-11-17: java and ts pass; candor-scan main xfails 8 cells on two existing rows, both
  pre-existing on 0.42.0 and DISCLOSED (R1819 — a §2.1-downgraded report; R1820 — no `returns` entry for a pure
  factory type; chaining withdraws the curated `Db` on the untyped and returned-value spellings); candor-swift main xfailed
  24 cells on two new rows, R1865 (SILENT: a classified typed call never reads the chained row, so `deny Fs` passes
  over a member that writes a file) and R1866 (SILENT, unchained: an untyped receiver into an uncovered imported
  package reads `[Env]` with no `Unknown` and no `invisible`); the swift fix passes all 72 cells and those 24 xfails
  are retired, so only the 8 candor-scan xfails remain. **Upgrade:** a gate can go
  0 → 1 on a classified call into a chained dependency, never 1 → 0.

- **PART 95 `p6_deref` / `o15_deref_macro`: the "WrapM unclosed" pin moved again, to a Deref no source reader can see; the judge now
  requires the key PRESENT and kind-only; no behaviour change, no SPEC ruling.** candor-rust I1 stage 3 expands a macro-defined
  macro, so the previous `WrapM` (a macro whose definition another macro produces) was published closed (`supers`, `deref` ->
  InnerM) by that branch. `WrapM`'s `Deref` now lives in a file depb's `build.rs` writes to `OUT_DIR`, pulled in by
  `include!(concat!(env!("OUT_DIR"), …))`: it does not exist until a build runs, candor-rust holds every type of the crate open
  because of it (R145), and depb stays unclosable as a whole, which `t1`–`t7` and `o15` lean on. Two shapes were rejected: an
  attribute macro on the type (its key goes absent) and a `crate::`-path macro invocation (in-crate text the next I1 stage may
  read, and candor-rust reads it silently today). `judge_p6` used to pass when `WrapM`'s key was absent; it now fails there, and
  on a key carrying only `deref`. `--selftest` seeds both. The §2 ⟨0.40⟩ example sentence and its ledger entry are reworded to
  name the new shape; the SPEC sentence is shape-neutral (the fixture names the current spelling) so the clause text stops moving at every retarget.
- **PART 95 `p6_deref` / `o15_deref_macro`: the "WrapM unclosed" pin moved to a Deref candor-rust a1812e43 (I1 stage 1)
  genuinely cannot expand; no behaviour change, no SPEC ruling.** That engine expands a plain local `macro_rules!`, so
  closing the old `WrapM` (kind, `supers`, `deref` -> InnerM) is the SPEC's own rule applied to a now-visible expansion, not a
  defect. `WrapM`'s `Deref` now comes out of a macro whose DEFINITION another macro produces, which the engine leaves
  unclosed; `o15_deref_macro` (disclose) and `p6_deref` (WrapM unclosed) keep their meaning over it. The expanded shape is a new
  rust arm, `r18_deref_macro_expanded` over `dep::WrapX` (a local `macro_rules!` Deref: closed with `deref`, `deny Env` 1), and
  `p6_deref` also requires `WrapX` closed with `deref` -> InnerD. The §2 ⟨0.40⟩ sentence that cited `o15_deref_macro` as a
  macro-generated Deref is reworded to name the shape; it names a fixture, not a behaviour. `--selftest` gains p6 poison cases.

## [0.42.0] — 2026-11-12

- **§3.4: the candor-scan 0.41.3 measurement line is annotated `(measured at spec 0.41, informative)`** so the AGENTS
  drift gate reads it as history rather than a stale envelope; wording otherwise unchanged, ledger entry re-anchored.
  SOUNDNESS R1732–R1734 filed (rust coverage-gate verdicts, two over-charges and one conditional; no silence).

- **SPEC §4 ⟨0.38⟩, clarified for a MIXED arm set — a `#[cfg]`/`#if` BINDING arm beside a `#[cfg]`/`#if` local DECLARATION of the same
  name (SOUNDNESS R1657 stage 2, R1714); no new ruling, no behaviour change a conformant engine did not already owe.** The
  arms of a conditional-binding set need not be the same kind of item: `#[cfg(unix)] pub use crate::a::Tool;` beside
  `#[cfg(not(unix))] pub struct Tool;` (swift: `#if os(macOS) typealias Impl = A.Tool` beside `#else enum Impl { … }`) is one
  arm set and resolves to the union, in either written order. Measured on candor-scan 0.41.3, EXECUTED on macOS: the report
  charged `Fs` alone, the cfg-off declaration picked over the built re-export, so `deny Env` exited 0 over a real `set_var`.
  PART 89 gains `b10cfglocal` and `b11cfglocalrev` (rust, swift): candor-rust main `e412a781` passes both, published 0.41.3
  failed both; **swift fails both and xfails on R1714** (it keeps the declaration and drops the aliased arm; executed ground
  truth: the env var is set, no file written). java stays a declared exclusion (bytecode: only the built arm exists) and ts
  keeps its R439 position (condition maps, one arm picked and `ambiguous:condition-map` disclosed). Must-ledger: the §4
  ruling-premise paragraph's classification re-confirmed after a past-tense edit; the new sentence carries no MUST.

- **SPEC ⟨0.42⟩ second half: RESULT-MOVING SWITCHES (§2 `switches`; §3.4; §3.3 cause (e)), plus conformance PART 109
  (SOUNDNESS R1634). Declared by no engine; every engine fails it today.** Each engine's released binary honours
  undocumented environment variables that restore closed defects or turn on opt-in modes, and none records that one
  was set. MEASURED on candor-scan 0.41.3: `CANDOR_R1608_OFF=1` removes 9 rows and changes 2, leaves every top-level key
  byte-equal and `"spec": "0.41"` unchanged, and takes `deny Fs` from exit 1 to exit 0. The report gains an optional
  top-level `switches` array (names of the switches that were set AND consulted, code-point sorted, omitted when empty,
  so an unswitched report is byte-identical). A report that carries it is not a conforming report of its `spec`, and
  `spec` is unchanged. A gate whose own environment holds a consulted switch, or that is handed a report carrying
  `switches`, is unanswerable: exit 2 and the §3.1 refusal document naming it, the FIFTH §3.3 exit-2 cause (every copy
  of the count moved). A refused scan still writes its report. A gate consuming a CHAINED report that carries `switches` gets the advisory shape plus an additive verdict key `switchedDependencies`, exit untouched. "Consulted" is defined for an evaluator too: `gate --report` in a switched environment over a clean report judges it.
  The class is defined by effect (an environment read that can change any byte of a report or verdict; diagnostics that
  only write stderr are out), never by a name list, and the registration is the read itself. ADDITIVE for `switches`;
  the refusal is NOT additive, but moves only a run that sets a variable no engine documents. The refusal half is
  derived from §3.1 and the engine-pin clause rather than quoted, and the clause says so. PART 109 (tier 1): one real
  switch per engine on a fixture where it moves a result (rust `CANDOR_R1608_OFF`, java `CANDOR_R1304`, ts
  `CANDOR_CT2_OFF`, swift `CANDOR_R1032_OFF`), a no-switch control, an unconsulted-name control, a seeded hand-edited
  report that must fail the (a) check, and a four-way hand-written `gate --report` arm for (d). xfail per engine on
  (a), (c) and the (d) advisory until each port lands.
- **SPEC §3.1 ⟨0.34⟩ carve-out, clarified for PREFIX scopes (SOUNDNESS R1651); no new ruling, no behaviour change.** The
  `zeroMatch` carve-out (Tom's ruling D) names "a function that is pure on both routes". A scope that is a prefix
  binding only such units (`deny Fs m2::`) is the same quadrant, for the same cause: the scan route counts over the
  in-memory unit set and `gate --report` over the persisted `functions`, which omit pure units. The clause now says the
  scope's shape does not move it. PART 83 gains prefix arms in all four engines (`defect-prefix-pure-zeromatch`,
  `control-prefix-effectful-byteequal`, `nomatch-prefix-byteequal`, plus rust's R1651 row fixture), all identical to the
  named-function case. `multiMatch` is rust's stderr disclosure (R301), not a verdict key, and is outside the clause.
- **SPEC ⟨0.42⟩ result-moving switches, amended: THE CLASS BINDS THE EFFECT, NOT THE CHANNEL (§2 `switches`; §3.4,
  SOUNDNESS R1645), plus conformance PART 109's java property arm. Amended before any engine declares ⟨0.42⟩, so no
  floor moves.** The definition said "an environment variable" while the paragraph under it said the class is never
  defined by a list, and a list of channels fails the way a list of names does. candor-java also reads five
  undocumented `-Dcandor.*` JVM system properties (`candor.r1078`, `candor.r1461`, `candor.r1461.wide`,
  `candor.frameworkReach`, `candor.frameworkPure`) that move results, and the same property arrives through the
  launcher's command line, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`, `_JAVA_OPTIONS` or a start script's options, which
  one `System.getProperty` read cannot tell apart. So a property that changes how the engine reasons is a switch
  exactly as a variable is, by whichever route it arrived; it is named in `switches` by the name the engine reads it by
  with no launcher syntax (`candor.r1078`, never `-Dcandor.r1078`); every rule of §3.4 (a)-(d) applies unchanged.
  An engine with no such channel has nothing to name (swift, ts and rust measured: none). The five java properties
  and the java `-D` route are not yet ported: PART 109's `jp_*` arm pins them, xfail citing R1645 until candor-java
  lands the port. No other engine changes.
- **SPEC ⟨0.42⟩ AUTHORED, declared by no engine: CO-PATH UNITS (§2, under the ⟨0.40⟩ `(hash, fn)` bullet; §6.2
  Scope matching), plus conformance PART 107. No floor move; reference-led — candor-java's main conforms
  (`b79597b`, unreleased).** Several separately-written bodies under one fully-qualified path (an overload set; a
  Rust inherent method beside a trait implementation of the same name; one trait implemented with different
  arguments) are several units. EVERY member's `fn` is the bare path plus a disambiguator — a parenthesised group
  that ends the name, engine-natural content, optionally `#<N>` — and none is spelled bare. Every scope matcher
  keeps the disambiguator inside the last segment, so an old `deny E <path>` binds every member and a
  parameter-type token binds nothing (no `only` permission is satisfied through one). A call naming only the bare
  path resolves to the member the consumer proves or to the UNION of every entry with that bare path, never one
  picked by order and never a miss. ⟨0.36⟩'s cfg arms stay one definition. NON-ADDITIVE, flips both ways once
  candor-scan splits. Corrects the ⟨0.32⟩ sentence that called candor-scan's merged pair "two entries sharing
  `fn`" (it is one merged unit printed twice). PART 107: an H arm (one hand-written report, four `gate --report`s)
  and an S arm (rust, java, swift source fixtures, one tree and chained, with a reversed-producer arm, a
  stale-version arm and a seed that deletes the effectful member and must flip the chained cell). java passes every
  cell (jar 0.41.2, before `b79597b`, fails five — the matcher half shown able to fail). SOUNDNESS: R1550 (swift
  `only` false green), R1551 (swift's chained join goes SILENT on a disambiguator naming a qualified type — a
  cardinal sin), R1552 (ts accessor spelling, disclosed); R1537/R1548/R1549 updated (R1549 now includes ts).

- **SPEC ⟨0.42⟩ also gains `dependencySources` (§2; tier-1 additive, optional), plus conformance PART 108.** An engine
  MAY type an unchained dependency's value from the dependency's own source, but only from the version the project's
  lockfile pins and only when that source is present. The reading may only ADD charges. Every source read is recorded
  as a top-level `dependencySources` array of `{package, version, origin}`, omitted when empty. This reconciles the
  rust behaviour with ⟨0.32⟩, whose paragraph gains a cross-reference. PART 108 runs a hermetic Cargo registry and
  path dependency through candor-scan, and checks that every engine's `gate --report` ignores the new key. Its rust
  arm fails on candor-rust main `73a38f0` and passes on the change it pins (SOUNDNESS R1578).

## [0.41.3] — 2026-11-06

- **No change to SPEC.md** — the ⟨0.41⟩ contract is unchanged. SOUNDNESS: R1461 records the hedge candor-java 0.41.3
  ships for the JDK collection owners, its measured price, and that the wider owner set stays off.


## [0.41.2] — 2026-11-05

- **Conformance commands time out by name in CI.** `CONFORMANCE_CMD_TIMEOUT` (1200 s in both differential jobs) bounds every
  generator subprocess; a blocked child is reported with its command line instead of hanging the job silently to its limit.

- **Conformance PART 99 runs with an engine absent.** It built every engine's gate command eagerly, so the weekly
  `released-floor` leg (rust + java only) crashed before any cell ran; it now builds only the engine it calls.

- **No change to SPEC.md** — the ⟨0.41⟩ contract is unchanged. SOUNDNESS: R1461 records its measured reach through the
  R1462 fix (candor-java 0.41.2).


## [0.41.1] — 2026-11-04

- **CI: the weekly `released-floor` job's limit 30 → 60 min** (it took 19, 26, then >30 min and was cancelled).

- **No change to SPEC.md** — the ⟨0.41⟩ contract is unchanged. SOUNDNESS: R1468 and R1469 filed from the field case's
  0.41.0 trial; R1469 closed (candor-java 2dff722), R1468(b) partly resolved.


## [0.41.0] — 2026-11-03

- **CI: conformance job limits 100/110 → 150 min.** ⟨0.41⟩'s PARTs 105 and 106 pushed the differential jobs past
  their limits on slower runners (cancelled, not failed). Moving `probe_check` to its own job remains the real fix.

- **SPEC ⟨0.41⟩ `accepts` follow-ups, PART 106 +6 rows, +4 mutants (40 rows, 31 mutants).** (1) The SOLE refusal is a refusal:
  an unevaluated `forbid`/`only` that leaves the gate nothing established makes the verb exit 2 with no proposal (rust answered
  and narrowed beside the refusal; java, ts and swift refused) — q31, q31b. (2) Lines are numbered as the gate numbers them: LF,
  lone CR, or CRLF as one break (the clause said LF only; all four gates split on a lone CR) — q32. (3) An `Unknown` row with no
  reason class is written nowhere: no proposal for an exceeded entry, no adopted line, never `Unknown[]` (java and ts proposed it)
  — q33, q33b. (4) `gen_accept_refresh.py` calibrates for any single `--engine`: q11b gives `adoptpositional` a row that does
  not need a nested unit (swift has none).

- **SPEC ⟨0.41⟩: the advisory verb `accepts` — refresh `accept` lines after an upgrade, or adopt them — plus
  conformance PART 106 (34 rows, 27 mutants). No floor move; declared by no engine (reference-led, probed SKIP).**
  `accepts [--report] [--policy] [--json] [--adopt --because <reason>]` prints a PROPOSED policy to stdout (the
  plan document with `--json`) and writes no file. Unattended: a stale (AS-EFF-012) entry's line is deleted; an
  accepted entry wider than its rows is narrowed to them (an effect an upgrade stopped charging is not left
  pre-signed); the verb's own `# candor-accepts:` comments are regenerated. Proposed only: an `exceeded` entry is
  kept and a comment after it names the added effects and the wider line. Never: a line for a row no entry names,
  or a stale entry re-keyed onto a renamed function with its old reason. `--adopt --because` appends one line per
  unnamed violation with the operator's reason (never one the engine composes; never for an exceeded row, a twin,
  a positional key or an `allow`/`only` row; an `Unknown` carries the row's classes, not the rule's filter). It
  refuses over an incomplete analysis. PART 106 judges every row through the engine's own gate over the proposed
  text: refresh accepts exactly what the input accepted, adopt adds only the created lines' rows, and a later
  report that regains a narrowed effect stays red. The exceeded comment is worded as a REPLACE so taking it is one
  edit to green; the plan lists `unnamed` (what `--adopt` would write, in both modes), `unjudged` (the `forbid`
  entries the report route cannot judge) and `ignored`; a no-rules refusal names the shell-redirect trap; `accept`
  as a verb is a usage error naming `accepts`; the cross-module twin under `--adopt` is priced and measured.
- **SPEC ⟨0.41⟩ follow-ups: eight loose points of the `accept` rung settled in §6.2/§3.3, pinned by eleven new PART 105
  rows (49 total, 24 mutants).** An exit-1 document that is also incomplete is a verdict and carries `accepted`;
  `unverified` carries `accepted: [fn…]` and omits `ok`, `fix-gate` carries `staleAccepts` and exits 1 under
  `--strict` on a stale entry; a baseline violation over a whole-policy refusal carries no `accepted`; the order of
  an `accept` line's checks is form, then effect vocabulary (a typo refuses even beside another mistake), then the
  rest (ignored); a bracket on a non-`Unknown` effect is ignored, not refused; the nested-unit subset condition now
  has a row. Also: an incomplete exit-2 verdict's `violations` key is optional (a description of all four engines;
  dropping it is open for a ruling). No floor move. Engines to fix: rust (r33), java and ts (r33, r34, r34b).
- **SPEC ⟨0.41⟩ AUTHORED, declared by no engine: `accept` lines for KNOWN policy violations (§6.2), plus conformance
  PART 105. No floor move; reference-led in candor-java.** `accept <fn> [<Effect>…] for <rule tokens…> because
  <reason…>` takes one named verdict row out of `violations` and lists it in a new verdict key, `accepted`. The key
  is the RAW tokens of the `deny`/`pure`/`forbid` line, the unit's exact `fn`, and the accepted effect set (subset
  match; an `Unknown` only under an explicit class filter that contains the row's `reasonClass`). Matching is per
  producing line before de-duplication; entries are independent; `(hash, fn)` twins accept neither; positional keys
  are refused, and a nested positional unit rides its enclosing entry only when this run's rows show the subset.
  `allow`/`only` lines cannot be accepted. A STALE entry (its rule evaluated, `zeroMatch` included, nothing
  accepted) is a new `AS-EFF-012` row at exit 1; a row that outgrew its entry is `exceeded` (red, never also 012);
  an entry on a rule this route left unevaluated is `unjudged`. Accepted rows are never established violations, so
  all-accepted beside a refused rule exits 2. Every malformed line is ignored with a warning and stays red, which is
  also what a pre-rung engine does — measured four-way on all 38 PART 105 rows. PART 105 runs a hand-written-report
  arm and a source arm; the ⟨0.41⟩ expectations are SKIPped (probed) until an engine ships, and each over-accept row
  is shown able to fail against a reference model of the clause and 19 mutants of it.

## [0.40.18] — 2026-10-31

- **Proposal §1.3 records Tom's 2026-10-31 ruling on the site-clause fallback; register rows for call-target round 2.
  No SPEC text.** Option A (disclose at every recognised unresolved site) is DECLINED; option B is the backstop where
  resolution fails, with its class list fixed (iteration; a function value run by the platform; I/O read/write;
  `From`/`Into`/`TryFrom`/`AsRef`/`FromStr`-style conversion; `await`/`then` deferred force; drop/close/finaliser).
  Still PROPOSED. SOUNDNESS: R1444, R1446, R1434, R1435, R1441, R1450, R1452 FIX COMMITTED for 0.40.18; R1408 (J3
  one-tree), R1430, R1248, R1249 partly; new open rows R1448–R1449, R1451, R1453–R1460.
- **Conformance PART 104: four CONTROL cells (call-target round 2). No SPEC text, no floor move.** Each cell is a
  CLEAN program, executed. `deny Fs` must exit 0, and a POSITIVE TWIN arm must reach the caller on every run, so each
  control is shown able to fail. In the twin the effect sits on the body that does run, or the stored value is
  invoked; executed, the effect runs. A silent twin is a FAIL unless `TWIN_SILENT` names the row. The cells:
  `wx_unrelated_override` (an effectful `m` on a class that is not a subtype of the key's abstraction) and
  `wx_exact_producer` (a dispatch on a final/closed receiver beside a consumer subclass of the base) pass four-way;
  the first is VACUOUS on java and ts until [R1317]/[R1417] land. `cb_stored_not_run` (a named function's reference
  stored and never invoked) passes on rust and ts and is xfailed on java ([R1442]) and on swift ([R1447]: swift
  edges a function reference passed as an argument as if it were a call). `wx_sibling_override` is RECORDED, not
  scored: it charges on rust and swift, and ⟨0.39⟩ obligation 3 unions per key, so the SPEC as written requires that
  charge. The scored positive `wx_heldvalue_sibling` pins why the union may not be narrowed by the consumer's call-site
  receiver: the same key is published by a dispatch on a held value, whose sibling RUNS. It charges on rust and swift
  and is xfailed SILENT on java ([R1317]) and ts ([R1417]). `proposals/call-target-site-and-wire.md` gains the minted-body-less sentence (§2), the
  receiver-subtree clarification (§3.1: the consumer MUST NOT narrow) and the sidecar-less chained-report question with each engine's behaviour today
  (§5). All of it stays PROPOSED.

## [0.40.17] — 2026-10-25

- **Conformance PART 104 (skeleton) — the call-target taxonomy, one sample cell per class four-way, plus the [R764] cell. No SPEC text, no floor move.** `conformance/gen_call_target.py` pins, per engine, explicit dispatch (one implementor, past the bound, pure-only control), a consumer-supplied implementor of a dependency's abstraction and a consumer SUBCLASS of a dependency's concrete class, formatting of a local type and through an abstraction lacking the hook member, a user operator, the `invisible`-only cell (the ledger must name an unchained package; `deny Fs` reads 0 by design), and RECORDS — never scores — the implicit sites whose property waits on the PROPOSED site clause. The `r764` cell doctors a chained producer's report with the unchained owner's union entry made pure-only (spelled as the owner's own report spells it) and requires the owner's disclosure to survive; an `fx` arm proves the doctored entry reaches the consumer. xfails: `wx_concrete_subclass` on java (R1317), ts (R1417), swift (R1416); `r764` on ts (R764). Calibrated by `CANDOR_PROBE_FAULT` (probe_check, rust arm). Drafts for the site/disclosure clause (two strictness options), the resolved-means-minted sentence and the wire's member-kind clarification are in `proposals/call-target-site-and-wire.md`, PROPOSED and not normative.

## [0.40.16] — 2026-10-24

- **0.40.16 join (candor-java 8979d87, candor-rust 6b2648d, candor-swift 96f88f0): stale xfails retired.** PART 101's seven java xfails (R1354, R1330, R1338; D1), PART 102's 13 rust (R1324, R1349) and 12 swift (R1357) non-cross-spelling xfails, and PART 103's rust and swift `c_13` (R1367, R1368) now pass and are removed; the rust/swift cross-spelling cells (R1359, R1366), every java and ts PART 102 cell, and ts `c_12` (R1369) still fail and stay. Three rust cross-spelling cells became SILENT once the R1324 hedge was gone (R1359, still LATENT). SOUNDNESS: 28 rows filed from the java, swift and rust 0416 lanes (R1360–R1364, R1371–R1393), 23 status cells corrected to the release that shipped their fix (verified against the remote tags by patch-id), notes on R1304, R1330, R1353, R1357, R1359.
- **SPEC §3.1 ⟨0.40⟩ clarification (SOUNDNESS R1354, R1330, R1338), no floor move: a union MERGED into a real entry at write time brings its reasons with it, and both routes propagate them alike.** It binds only a producer that merges (candor-java; the other three publish the union beside the real entry, measured). Where the merge contributes `Unknown`, the merged entry's `unknownWhy` carries the union's reason classes (its contributors' transitive classes, plus its own hedge), making it the second entry whose `unknownWhy` is not direct-only; the scan route seeds its class fixpoint with them before propagating. The named cost: an exact caller (`I.super.m()`) that carries `Unknown` of its own reads the union's classes on both routes, a superset in place of today's route split; effects stay exact. On candor-java 0.40.15 the merged unit's `deny Unknown[reflect]` reads scan 0 / report REFUSED, a chained consumer reads a false `unresolved` (R1330), and a broad merge's hedge reaches an exact caller on the report route only (R1338). The superset is mandatory (the report route cannot tell the exact edge from a dispatch) and pinned on both routes, so a port that writes the reasons without seeding the scan route fails (calibrated by driving that report-only half-fix through the PART: four route-split FAILs). Pinned by conformance PART 101 (java; rust/ts/swift excluded as non-merging, measured), seven declared xfails.
- **SPEC §4 ⟨0.40⟩ clarification (SOUNDNESS R1324, R1349, R1355, R1356, R1357), no floor move, and it turns gates RED: a narrow `interfaceUnion` entry makes every member its contributors dispatch on reach the consumer, and a consumer that reaches the union joins them.** ⟨0.39⟩ obligation 1 already requires a dispatched member to reach the caller; the union now carries it in either of the two spellings a row has: the transitive members in `dispatchesOn`, or its contributors' direct members plus `calls` naming the contributors. The transitive spelling alone was measured unserialisable on candor-java (jooq-3.19.10: +3.3M member strings, +217 MB on a 41 MB report; avro +43%, spring-core +27%), the direct-plus-`calls` spelling costs a few thousand names, and a producer may choose either while every consumer must follow both, keeping the wire engine-neutral; today each engine's own producer and consumer agree on one (rust/ts/swift transitive, java direct + `calls`), and the cross-spelling reach is zero because no engine chains another engine's report. A hedge in its place (candor-scan 0.40.15's R1324 `dispatch:<Trait>.<member>`) is a disclosure, not a conforming alternative. Measured at the four heads on an executed fixture: no producer carries the members on a union, and every engine fails `deny Fs` on all twelve chained far cells (eight with the abstraction's owner chained, four without); java (7), ts (2), swift (3) and rust (3, at the consumer's own site with the owner unchained, where it also loses the union's own effect, R1349) read SILENT. R1358 filed: ts's foreign union carries `Unknown` with no reasons. A union doctored in the engine's own spelling moves its consumer to `deny Fs` 1 with no consumer change, with two conditions on the java port: close R1328 (its memo goes live once unions carry keys or `calls`), and show §3.1 byte-equality on a (b)-spelled report with a producer-internal caller of the union's key. The cross-spelling half of the consumer duty is pinned by a doctored-producer arm (each engine's own union re-spelled into the other spelling): java follows both; rust, ts and swift do not follow spelling (b), filed as LATENT rows R1359, R1365, R1366 (reach zero today). Pinned by conformance PART 102, four-way, 61 declared xfails; the zero-implementor `*_none` arms record the 0.40.15 disclosure column the port's removals are measured against. Gate moves on porting: `deny E` 0 → 1 (a resolution: audit every new charge), `deny E Unknown` 0 → 1 on the silent cells, and `deny Unknown` 1 → 0 where a hedge stood in for the members (the removing direction, accounted per removal).
- **SPEC §4 ⟨0.40⟩ clarification (SOUNDNESS R1336), no floor move: the bounded-CHA bound counts implementors, pure ones included, for a chained dependency's abstraction too, not its published rows.** A consumer MAY count them from the §2.2 call-graph sidecar PAIRED with the dependency's report; §3.1's no-back-fill rule for `gate --report` is unaffected. The reading only ever moves a site union → hedge, each a concrete-effect removal to account for. Where the count is unanswerable (the paired sidecar absent, unreadable, unpaired or incomplete, or never read), the consumer's verdict MUST be no more resolved than the dependency's own union entry for that member — the producer's in-scan bound verdict, already on the wire — and MAY be exactly it; PART 30's P6 binds the reading. A REQUIRED sidecar for chained dependencies would also satisfy this but is a floor move and is not taken. The premise is now a MUST: a union for a member whose visible implementors exceed the bound is published BROAD, with its hedge, never pure and never omitted. Pinned by new conformance PART 103 (13 pure implementors, four-way): java and ts conform; rust publishes the union pure (R1367) and swift omits it (R1368), both SILENT chained; ts over-hedges the 12-implementor pure control (R1369, NOTSILENT, an instance of R613). Sidecar pairing: a key count differing from `analyzed.count` in either direction disqualifies the sidecar, and `analyzed.digest` equality is the complete within-engine test. The degraded-sidecar PART 30 arm is still owed.

## [0.40.15] — 2026-10-22

- **PART 99 and PART 100 retire candor-java's six held xfails (SOUNDNESS R1223, R1234, R1304).** The fixes ship in candor-java 0.40.15; the cells now agree with EXPECTED on JDK 21, and a passing xfail is a failure, so their lines are removed.
- **`conformance/run.sh` refuses to run on a JDK other than the one CI uses (SOUNDNESS R1335).** candor-java's output depends on the JDK it runs on, and on the 0.40.14 cut the suite failed PART 100 under the default JDK 17 and passed under 21 on the same trees. The pin is read from `.github/workflows/conformance.yml`; `CONFORMANCE_ANY_JDK=1` measures on another runtime knowingly. Preflight [11] and `release.sh` inherit the check.

## [0.40.14] — 2026-10-21

- **SPEC §4 ⟨0.40⟩ clarification (SOUNDNESS R1304, R1308–R1310), no floor move, and it resolves an ambiguity AGAINST the shipped reading:** a formatting, equality, hashing or cloning member called on a receiver typed by a package's OWN abstraction is a ⟨0.39⟩ dispatch. The producer names it under that abstraction (under each, for a composition or several bounds; never under `Object`/`Display`/`CustomStringConvertible`), and the consumer joins every body a visible implementor has under that member name (a Rust `Display::fmt`, `Debug::fmt` and `LowerHex::fmt` all key as `Converter::fmt`). §4's MAY waives a hedge on a receiver that IS the standard-library type, never the name; a collection's own `equals`/`hashCode` on `Object`-typed elements stays under it. The ⟨0.39⟩ cost note's census sentence and candor-java's documented Object-protocol exemption (its README) both read the MAY the other way, so an engine that shipped that reading is non-conforming now, not newly obliged. Pinned by conformance PART 100, formatting only, declared xfails in all four engines.

## [0.40.13] — 2026-10-19

- **SOUNDNESS: v074 (java, recovered) and v075 (rust) joins, and the S5 gate-port spike** (candor-rust `3393538`, candor-java `2c20660`..`f8f168d`). Closed R1204, R1205 (both sides; the S4/S5 Object floor is on by default, a disclosure priced under the band), R1217, R1207 (chained and unchained halves), R1208 and R1209 (both executed SILENT before the fix). R1216 narrowed. Filed R1218-R1224 from the S5 spike, R1225 and R1226 (rust over-charge and over-wide trait-in-scope matching), R1227 (R1207's standalone half, an open silent residual), R1228 (a `corpus-ab.py` memory hazard), R1229 (a java lead) and R1230 (a java over-charge).

- **SOUNDNESS: v069-v072 rounds and candor-rust#10** (candor-rust `1f0bab1`, candor-java `2713406`). Closed R1199 (disclosure floor plus two resolutions), R1200 (disclosure; reach re-measured after its corpus was lost), R1201 (java Object floor), R1202 and its in-crate sibling R1206 (resolution), R1203 (java equality/hashing site table) and the cargo-candor false passes R1213-R1215. Filed R1204, R1205 (a two-sided discontinuity at the CHA bound, decision pending), R1207 and R1217 as open silent residuals; R1208-R1210 as unsettled (named, not executed); R1211 and R1216 (over-charges) and R1212 (spec gap in the ⟨0.40⟩ Rust permission).

## [0.40.12] — 2026-10-16

- **SOUNDNESS: v061/v062 rounds** (candor-rust `45b320f`, candor-java `441dd0e`). Closed R1180 (it was UNSETTLED; it was REAL), R1181, R1182, R1183 (bounded) and R1184 (resolution plus disclosure); filed R1186-R1191.
- **SOUNDNESS: v063/v064 rounds** (candor-rust `356fed4`, candor-java `ceaae07`). Closed R1186 (by disclosure), R1188, R1189 (resolutions), R1190 (declined, charge kept), R1191, and R1193 (java kappa generator floor); filed R1192 and R1194. Open silent residual: `Stream.iterate(..).sorted()`.
- **SOUNDNESS: v065/v066 rounds** (candor-rust `edc23b8`, candor-java `1fc9ce4`). Closed R1195 (resolution plus disclosure) and R1196 (disclosure); filed R1197 and R1198 as open silent residuals.
- **SOUNDNESS: v067/v068 rounds** (candor-rust `7eeb556`, candor-java `646fd34`). Closed R1192 (withholding direction, audited), R1197 (disclosure) and R1198 (resolution plus disclosure); noted the R1195 smear removed by R1198; filed R1199 (java) and R1200 (rust-scan) as open silent residuals.

## [0.40.11] — 2026-10-15

- **SOUNDNESS: v058/v059/v060 rounds** (candor-rust `7cbe4bb`, candor-java `548f3a1`, candor-swift `5cd1c16`). Closed R1171, R1177, R1174 (by disclosure), R1179 (by resolution), R1175, R1176; filed R1180-R1185 (R1185 closed on filing). Tooling trap: `eval/coverage-gate/refresh.sh` runs `git checkout -- covered.tsv open.tsv`, silently discarding an unstaged splice despite its header comment; stage first (the 0.40.10 mysql_async splice `b895a23` was done this way).

## [0.40.10] — 2026-10-14

- **SOUNDNESS: rust v055/r1165/v057, swift r974, java r1166 rounds** (candor-rust `cf752db`, candor-swift `034d852`, candor-java `ab85818`). Closed R1164, R1117, R1165-R1169 and R974 (by disclosure; the resolving rung is Tom-deferred); R1170 resolved as a wrong premise. Filed R1171-R1179, five of them open SILENT (R1171, R1174, R1176, R1177, R1179).

## [0.40.9] — 2026-10-13

- **SOUNDNESS: rust v054 round closed R1160-R1162 and R1164 filed** (candor-rust `ba3f23f`, `ec81547`, `4b93331`). A/B vs `d6f20a0` +532 / -0 / ~791, 0 losses; chained arm 0 losses over 119 pairs. R1164 open SILENT: a dependency's operator impl with a primitive self type reads absent.
- **SOUNDNESS: rust v053 round closed (R1150-R1157) and R1159-R1163 filed** (candor-rust `d6f20a0`, merging `rustagent-v053`). Independent MIR audit 0 regressions and 0 fabrications; A/B +5247 / -27. R1159 closed (cfg-duplicated dependency alias); R1160-R1162 open SILENT, R1163 open not silent. Open sins 9 to 5.

## [0.40.8] — 2026-10-13

- **SOUNDNESS: rust v052 round filed (R1149-R1158) and R1142-R1146 closed** (candor-rust `7dc5fef`, `51260b6`, `0ef4c2d`). Use-map operator traits, block-scoped aliases, expression-position macro expansion, fn-level generics and macro-made or derived operator impls now form edges; three independent MIR-checked audit passes, A/B +18,717 / -11, bucket 3 = 0. Ten new rows (R1149 closed; R1150-R1158 open: seven SILENT, R1150 and R1158 not; R1151 blocks R1150).
- **SOUNDNESS: rust v051 round filed (R1141-R1148) and R1130/R1131/R1136/R1137/R1139/R1140 closed** (candor-rust `b3f93a8`, `04d4555`, `4911cb3`, `a8103a3`, `9130d77`, merged as `0282a87`). Nested-fn parameter typing closes 52 real silences; six new rows record the residuals (R1142-R1147), and R1148 records the `ambiguous:` reason union as a disclosure-adding change.

## [0.40.7] — 2026-10-12

- **CI: the `released-floor` job now runs the published engines against the suite they were RELEASED
  UNDER, not the last contract tag.** It pinned the suite with `git describe --tags`, and this repo is
  tagged only per rung (`v0.40`), so every 0.40.x patch was floor-checked against the 0.40.0 suite and
  failed on fixes that suite predates (run 38253719502: rust 0.40.6 on PART 10 `macrohidden`, expanded
  since R1004 in 0.40.1). New `scripts/released-floor-suite.sh` picks the last first-parent commit at or
  before the build's publish time and refuses unless that commit's newest CHANGELOG section is the
  build's own; `--selftest` reproduces the `v0.40`/`v0.39`/`v0.38`/`v0.37` tags from publish times alone
  and shows five refusals fire. The job also installs the exact versions it resolved, and
  `workflow_dispatch` takes an optional `floor_suite` override for when the script refuses. The suite
  itself is unchanged.
- **Registers only: `SPEC.md` and the conformance suite are unchanged since 0.40.6** (spec stays 0.40). The
  entries below record the candor-rust v048–v050 rounds that 0.40.7 ships.
- **Register: the rust drop-glue v050 round is CLOSED or filed against candor-rust `03a3adc`** (commits `3684f51`, `4944e21`, `f0b83fb`, `379176a`, `03a3adc` on `afd77fa`). CLOSED: R1122 (any shared borrow `&h` in a value position; residuals `Rc::downgrade(&rc)` and `bump(&mut h)`), R1123, R1124 (not specific to `impl Into`), R1125 (plain `Box::leak`, `into_raw` family), R1127 (only awaited async-block tails were fabrications), R1129 (except the generic callee row, permitted by SPEC section 4), R1134 (block-local const/static operands, both sides; the right form was a regression in `3684f51` fixed before merge). RESOLVED: R1126 (permitted; README gap closed). R1128 stays OPEN NOTSILENT: a refusal was tried and withdrawn after an independent MIR auditor found three silences in three passes. FILED OPEN: R1130, R1131, R1136, R1137, R1139, R1140 (silent), R1132, R1133, R1135 (not silent), R1138 (unsettled). Audit: 112 removals over three passes, all C1. A/B vs `afd77fa`: +34 / -2 / ~617 (the 2 audited); vs 0.40.6: +354 / -5 / ~1641. `run_handoff.sh`'s known-open list is now empty.
- **Register: the rust drop-glue hand-off rows are CLOSED or filed against candor-rust `afd77fa`** (branches rustagent-v049, merged `7c1ee54`, and rustagent-v048 `d3273c2`, merged `afd77fa`). CLOSED: R1120 (reference-return fabrication, `fa17c07`), R323 (`4ee0cbb`), R200 caller half (`8a951e9`) and callee half as R1121 (`8242414`, wrapped params; generic and `impl Into` residuals open), R198 try_fold (`7913336`) and collect (`b176f8f`), R1111, R201 and R209 (all `d3273c2`). FILED: R1122-R1124 (silent), R1125, R1127, R1128 (not silent), R1126 (unsettled, needs a SPEC section 4 check). R200's mechanism is corrected: the call's position decides. Decision record: the 2026-10-11 restructure deferral rested on a liveness premise the analysis lane measured false; per-row fixes were decidable, the restructure stays deferred, and the census measured reach, not payoff (6 grid + 6 fixture cells). New scan drop gate `soundness/run_handoff.sh` (120 cells): published 0.40.6 had 23 silent cells, the merged build 6, all registered. A/B vs 0.40.6: v049 over 1,201 Drop crates +0/-3/~102; v048 over 3,233 crates +297/-0/~842; union +297/-3/~944. Open sins 8 to 5.

## [0.40.6] — 2026-10-11

- **Register: the drop-glue per-row set is CLOSED in candor-rust `cf75a6b`** (R297, R195, R300, R829, R1116, R1118; R1119 closed as premise wrong, no change). Corpus A/B vs published 0.40.5 over 3,230 crates: ADDED 298, REMOVED 0, bucket 3 = 0, 70 rows gain a concrete effect, 0 dropped edges (seeded). Open cardinal sins 14 -> 8.

- **Model, Phase 2's first slice: the `Net` destination class** (LEAN-CHECKER-PLAN.md Phase 2(a)). New
  `lean/CandorModel/NetDest.lean` and its Python twin in `reference/policy_model.py` (`deny_rule`,
  `answer_absent`, `net_wf`): the carrier `(S, D, N)` with `N` the entry's `netClass`, `deny` as a whole rule
  (plain tokens, `Net[C]`, `Unknown[C]`), and SPEC §3.1's answer over an absent `netClass`. Proved: Lemma 2
  on the extended carrier, the filter axis monotone, `Net[all]` ≡ bare `Net` on well-formed entries, and the
  absent-`netClass` refusal sound and minimal exactly when the filter omits a class. The Lean↔Python
  differential grows to 459,754 rows (five planted faults each caught). **Conformance PART 97 arm D**: 40
  whole rules over 369 leaves plus 120 absent-`netClass` cells, four-way, all agree; two in-suite model-side
  controls and two engine-side seeds (throwaway candor-ts worktree) shown to turn it red. Found: SPEC §3.1's
  text refuses `Net[<all three classes>]` over a `netClass`-less `Net` although every completion fires (the
  vocabulary is closed) — first recorded in the plan as a wording gap (fail-closed), then ruled the
  intended reading (the §3.1 / §6.2 entry below); the reason-class twin is
  `deny Unknown[<all six>]` → exit 2 vs `deny Unknown[*]` → exit 1 over an inherited `Unknown` with no
  `calls` (corrected after review: the first note said `deny Net Unknown[…]`, which differs only on an entry
  without `Net`).
- **SPEC §3.1 / §6.2 ⟨0.40⟩: a filter is answered as written — the owner's ruling, 2026-10-11 (patch, no
  verdict change, measured four-way).** A class list spelled out in the policy is a PROPER filter even when it
  names every class, and is refused where its datum is absent; `*` (or the bare token) is the spelling for
  "all classes" and is answered. Answering whenever every completion agrees was considered and deferred to a
  future rung, because it ties the answer to the vocabulary's closure. PART 97 arm D2's full-filter cells and
  a new arm B3 pair (`Unknown[<all six>]` → 2, `Unknown[*]` → 1) pin the ruled text; must-ledger updated.
- **Register:** R1109 filed CLOSED (swift `06ee45b`), R1108 ADJUDICATED (70/71 right) and closed, R1098
  CLOSED with its mechanism corrected (rust `4d10f02` + `e72cb19`); R1111, R1116, R1117, R1118 filed OPEN
  SILENT and R1119 OPEN NOTSILENT; the 2026-10-11 drop-glue re-verification and the owner's per-row /
  deferred decision appended to R195/R297/R300/R323/R829/R198/R200/R201/R209.
- **SPEC §3.1 clarification (no verdict change, measured four-way): a `netClass` present and EMPTY on a
  `Net` entry contradicts the producer floor and is read as ABSENT, never as ∅.** Added at the
  ABSENT-OPTIONAL-FIELD bullet with the four engines' sites; must-ledger updated; PART 97 D2 `net_empty`
  pins it.

## [0.40.5] — 2026-10-11

- **Register, swift audit of R1105/R1106.** Filed from candor-swift `234830a` (merged `5e66006`): R1099 (CLOSED, a
  regression of R1105 — the getter view was per binding, not per qualified name), R1100 (CLOSED, `$model.flag`
  projected bindings edged nowhere), R1107 (CLOSED, implicit-self `m()` did not dispatch to subclass overrides),
  and R1108 (OPEN, UNSETTLED: 71 `interfaceUnion` removals the independent audit could not adjudicate). R1105/R1106
  gain the audit result: 2,190/2,212 getter-view and 1,090/1,095 field-shadow removals confirmed, 17 'unexplained'
  invisible losses explained.
- **`scripts/soundness-status.py`: a status cell with an OPEN lettered/numbered part is no longer `closed-with-fix` (SOUNDNESS R1103).** `(a) **CLOSED** `sha` … (b) **OPEN, with Tom**` has no closure head, so the closure word and sha won. Any `(x)`/`x)` part label followed by OPEN / REOPENED / STILL OPEN now files the row `partly-closed` (or `open` with no closure word), in either order. Selftest gains the as-found, reversed, numbered and fully-closed-control cases (3 fail on the old logic). One live row moved: R748 `closed-with-fix` to `partly-closed`.
- **SPEC §6.2 `only` rule 4: the implicit `A -> A` is the set `from` BINDS (SOUNDNESS R1103 (b), decided).** Tom
  kept the prefix reading: `only model -> util` permits `model.go` → `modelx.exfil` because `model` binds `modelx`,
  and the anchored `from` (`only model:: -> util` / `only model. -> util`) is the way to bind `model` alone. The
  item's "not settled here" note is replaced by that rule; zero verdict movement, no engine change. The two declined
  alternatives are recorded in the clause. **SPEC.md changed** (clarification of pinned four-way behaviour — a
  patch). R1103 is closed. Not pinned: PART 49b prints the sibling verdict without asserting it; the debt is
  recorded on rule 4's must-ledger entry. SEMANTICS.md AS-EFF-011's note updated to match.
- **Register, v046 wave.** R1097 CLOSED as a disclosure, resolved when the overriding jar is chained (candor-java
  `08ea428`; residuals `AppenderBase.start()` and protected members stated; the cost is a jackson `getMessage`
  over-disclosure, 996 of 1,145 newly-`Unknown` rows). Filed closed from candor-swift `71d15d7`: R1101 (two scan
  crashes), R1102 (refusal marker went to the default prefix over `--out`; the first framing was wrong — the
  marker is a ⟨0.32⟩ MUST), R1104 (unfetched dependency read silently pure, now `invisible`), R1105/R1106 (a read
  charged a property's observers and setter). R974 gains its benefit census: population ≈ 0, no rung, (a) stays a
  documented §4 named miss with direction SILENT. New R1098 (rust, UNSETTLED, unexecuted): inotify's
  `WatchDescriptor::eq` has no edge to `FdGuard::eq`, so its `invisible: [libc]` is lost.
- **SPEC §6.2 Scope matching names BOTH exact-segment forms (closes SOUNDNESS R681).** The paragraph said a
  listed `only` permitted scope was "the one exception" to the last-segment prefix; the trailing-separator
  anchor (`app::` / `app.`), implemented four-way since a 2026-08-23 field report and pinned by PART 64, is
  the other, and had no clause at all — PART 64 cited a "SPEC §6.2" sentence that did not exist. Both are
  now stated; PART 64's citation resolves. R1103 (b) re-worded: a layering-gate false green, not an effect
  under-report; the anchored `from` (`only model:: -> util`) is the working remedy, executed four-way; the
  BINDS-vs-NAMES question is with Tom.
- **`only`: a LISTED permitted scope matches by EXACT segment (SPEC §6.2 `only` rule 4, SOUNDNESS R1103,
  conformance PART 49b).** SPEC stated no matching rule for a permitted scope, so the general rule — last
  segment a prefix — read literally let `only model -> util` pass a call into `utilities`. All four engines
  already matched exactly, each citing that escape; the clause now says so and PART 49b pins it four-way
  (executed at the 0.40.4 heads; a probe fault reddens all four). **SPEC.md changed.** Open as R1103 (b),
  not decided here: the implicit `A -> A` still uses the prefix matcher four-way, so `model` permits
  `modelx`, which SPEC's own reading puts inside `A`.
- **`unknown-ratchet` is conformance-pinned four-way (PART 15e, SPEC §3.4 sentence updated).** Scan route
  (no `gate --report` baseline route exists): a new or formerly-pure `Unknown` fails under the flag; a
  function already `Unknown` at baseline is grandfathered as its direct reason classes grow (dispatch →
  dispatch+reflect on java, dispatch+callback on rust/ts/swift — the counterexample to the pre-amendment
  Def 35); a new pure function passes; unset, the same tree passes. All four engines pass every cell; a
  probe fault (baseline `held` renamed) reddens 8 cells.
- **Model reconciled with the shipped baseline guard (LEAN-CHECKER-PLAN Phase 1; no SPEC.md change, no
  engine change).** `reference/policy_model.py` carried the PRE-amendment Definition 35 (`D ⊄ D_b`), which
  rejects a grandfathered function every engine passes, and PART 23 printed "every shipped verb" over it.
  It now carries amended Def 35 (`D_b = ∅ ∧ D ≠ ∅`), AS-EFF-005's effect gain (`S ⊄ S_b`), the composed
  baseline guard with ⟨0.40⟩'s absent-function prior ∅ and the ⟨0.16⟩ `Unknown`-only-advisory default,
  and the old reading as an exhibit. Its selftest checks the ratchet upward-closed in `(S,D)` for every
  fixed baseline and ANTI-monotone in `D_b` (with a calibration that it is not monotone), and PART 23
  states and greps for that corrected property. PART 97's rows and verdicts are unchanged (it uses only
  `pure`/`deny`/`deny_unknown`). `only` (AS-EFF-011) is defined in SEMANTICS.md §6 rather than the model:
  its carrier is the call graph. SEMANTICS.md §6's AS-EFF-005 (still exempted new functions), -006 (no
  reason scoping) and -008 (four effects, not five) rows corrected against SPEC.md with line cites, and §1's
  vocabulary gains `Llm`. `lean/README.md` §8 now records that PAPER3 re-witnesses Proposition 6 on
  `({Llm, Net},∅)`. The PAPER3 corrections (P3:801-803, P3:809, Corollary 3's parenthetical) are recorded in
  the plan for the manuscript; `MODEL-DEFINITIONS.md` is unchanged.

## [0.40.4] — 2026-10-10

- **Register: filed the v045 soundness wave (SOUNDNESS).** CLOSED with their fix commits on the pushed mains (rust
  `0b3c67b`, java `0ed15e1`, ts `b1b9e2c`, swift `5ccbf4c`): R1080 (a `Vec` element fixed by any exact push in the
  block, before or after the call; the spec lane re-executed both residual shapes, absent on published 0.40.3 and
  charged at `0b3c67b`), R1071 (a platform-PROTOCOL extension member on a stdlib receiver, through conformances
  derived from the SDK interfaces; wider than the row, since the in-package case was absent too), and R935, which was
  RE-OPENED and widened (20 of 46 executed environment shapes absent on 0.40.3) and closed again, with the location
  model rebuilt as one value-flow graph. R1078's fan-out half is closed (a fabrication) and its name-rule half
  DECLINED (it would drop Kafka `Net`). New and closed: R1083 (as a disclosure), R1084, R1085, R1089, R1090 (an
  over-charge), R1092, R1093, R1094 (the published jar's derived JDK indexes depended on the JDK that built it),
  R1095 (a disclosure floor for an untyped receiver; the spec lane re-executed two shapes), R1096 (κ table override
  union) and **R1086, a REGRESSION SHIPPED IN v0.40.3 by R1081's fix** (a guessed operand type refused a real
  operator overload: executed 1 on v0.40.2, 0 on v0.40.3). New and OPEN, `DIR=SILENT`: **R1097**, R1096's
  cross-jar residual, executed by the spec lane on ktor's `OutgoingContent.getContentLength()` over
  `LocalFileContent` (absent on both binaries over a file stat). The example the queue named for it, spring-rabbit's
  `RabbitMessagingTemplate.receive()`, is disclosed (`dispatch:` `Unknown`), not silent. R1081, R1073 (the fence now
  has a unit fixture), R814 and R1082 carry notes. Open cardinal sins 12 → 11 (`scripts/sin-direction.py`); open
  rows 153 → 151.
- **`LEAN-CHECKER-PLAN.md`: a plan for a per-report verdict checker compiled from the Lean model.** Phases smallest
  first, each with an acceptance property and the control that shows its instrument can fail; re-aimed after review
  at the report→(S,D) projection, where every filed verdict-logic defect lived, plus a route-equality sibling.
  Phase 0 is built as PART 97 and Phase 0b as PART 98 (below); the rest is a plan.
- **`MODEL-DEFINITIONS.md`: the formal model's numbered definitions, in the repo** (Tom's ruling,
  2026-10-10: the definitions, not the paper). A verbatim extract of the unpublished PAPER3's Definitions
  only — all of §6–§7's, plus every one `lean/`, `reference/` and `LEAN-CHECKER-PLAN.md` cite (32), and the
  Definitions 33–35 amendment note — each headed by its PAPER3 line range; no results, remarks, proofs or
  prose. Those files now point at it, and doc-gate `model_citations` (`scripts/model-citations.py`, with a
  selftest) fails if a Definition citation names one the extract lacks.
- **Conformance PART 97: each engine's `gate --report` verdict is judged against the reference model**
  (LEAN-CHECKER-PLAN.md Phase 0, `conformance/gen_model_verdict.py`). Arm A: 1254 reachable `(S, D)` leaves
  (|S|, |D| <= 2) x 100 policies per engine (`pure`, `deny e`, `deny e Unknown` bare / all six / each class),
  asserting the violating fn set, the violation count, and exit 1 iff the model rejects anything, never 2.
  Arm B: the report->(S,D) projection — the three ⟨0.24⟩ repair rows as a multi-function report with
  `calls`, a reasonless direct `Unknown`, and an inherited `Unknown` with no `calls` that must be refused.
  Arm C: §6.2's class map, one leaf per raw token, including `indirect:x` (a class name, so `unresolved`).
  Green four-way on current mains; four in-suite controls and a `probe_check.py` fault; calibrated by hand
  against two one-line faults in a throwaway candor-ts worktree (the shared `evaluatePolicy`, and the
  report route's projection).
- **Conformance PART 98: `scan --policy` and `gate --report` are byte-equal over class-scoped,
  layer-scoped and inherited-`Unknown` rules** (`conformance/gen_route_equality.py`), four-way, 17 policies
  per engine over an idiomatic fixture, with floors requiring a class-scoped hit on an inherited `Unknown`.
  Extends PART 27 R6's three unscoped policies; the R682 merged-union cell remains OWED.
- `lean/README.md` and the PART 23 header no longer say PART 23 runs engines; PART 97 does.

## [0.40.3] — 2026-10-09

- **Conformance PART 92: swift's `c10_unchained_direct` xfail is retired, and the run no longer leaves its workspace
  behind.** candor-swift `31e200a` (SOUNDNESS R1066) attributes `invisible` to a direct dispatch on a receiver that a
  blind dependency's own sources declare, which closes the two-blind-import half of R548 that the xfail pinned. Each
  PART 92 run built a ~830 MB four-engine fixture workspace in `$TMPDIR` and never removed it (94 copies, ~78 GB, had
  piled up by 2026-10-09); it is now removed at exit, and `CANDOR_KEEP_PART92_WS=1` keeps it for debugging.
- **Register: filed the v044 soundness wave (SOUNDNESS).** CLOSED with their fix commits, each re-measured by the
  spec lane on the pushed mains against the published 0.40.2 where the row says so: R529c (two body-local structs
  sharing a name across functions), R1056 (a `Vec<T>`/`String` receiver reaching an `impl for [T]`/`str`, and generic
  `impl<T> for [T]`), R1044 (a nested local generic instantiation), R935 (the environment in a container; the two
  residuals the lane left unexecuted were executed here and are disclosed), R1061 (a NestJS token bound through a
  `const`), R1052 (three leaf over-charges, fixed at the leaf), R548 (the two-import half), and R1066, which is
  RECLASSIFIED: its unchained producer made a downstream consumer silent, so it was a cardinal sin rather than an
  `invisible`-only gap. R1034 records its root (the merged-sibling hedge, now judged after propagation; a first cut
  silenced single-file scans and was fixed before merge), and R119 records the removal of its pinned over-report. New
  and closed: R1067, R1068, R1069, R1070 (a fabrication), R1072, R1073 (an over-hedge), R1074, R1075, R1077 (as a
  disclosure), R1081 and R1082. New and OPEN, `DIR=SILENT`, for a residual the spec lane EXECUTED as silent on both the
  pushed main and 0.40.2: R1071 (a dependency's extension of a platform PROTOCOL, reached from a stdlib receiver, is
  absent even with the dependency's report chained) and R1080 (a `Vec` typed only by a pushed variable, or called
  before its first push). New, not a silence: R1078. R843 is relabelled `DIR=NOTSILENT`: its member half is closed and
  its free half carries `invisible` (the R548/R706 precedent). R1065 is partly resolved by R1072 where dependency
  sources are readable. Open cardinal sins 16 → 12 (`scripts/sin-direction.py`); open rows 158 → 153.

## [0.40.2] — 2026-10-09

- **Register: filed the v043 soundness wave (SOUNDNESS).** CLOSED with their fix commits: R1004 (the impl that a
  local macro generates; the trait-impl path spelling is hedged `macro:`), R1034 (typed receivers of a non-path impl),
  R1027 (redirect-module reasons ordered most specific first; the published v0.40.1 printed 2–4 distinct reports per
  crate over eight runs, differing only in `unknownWhy`, and HEAD printed one), R934 (the divergent half; the residual's
  premise was wrong), R1016, R958 (intra-project assertions closed, the DI arm moved to R1061, and the dependency arm
  is `invisible` rather than a silence), and R1048 (witness arguments aligned by label). New rows closed in the same
  wave: R1050, R1051, R1055, R1060 and R1062 (premise corrected: the type-root leak, not the `@types/node` version).
  R492 is PARTLY CLOSED by candor-java's generated framework table and moves to `DIR=UNSETTLED`: the measured
  silences are closed, and the residue (version-divergent charges, members added by unsurveyed versions) was not
  executed. Kept OPEN for a residual that the spec lane EXECUTED as silent on the pushed mains: R529c (two body-local
  twins sharing a name), R935 (a `Map` holding the environment), R1044 (a nested generic instantiation), and the new
  R1056 (a `Vec<T>` receiver reaching an `impl for [T]`) and R1061 (a NestJS token bound through a `const`). Also new
  and open, not a silence: R1052 (leaf over-charges amplified by the table), R1065 (a dependency's generic type,
  disclosed and awaiting a wire rung) and R1066 (an `invisible`-only coverage gap). Open cardinal sins 20 → 16
  (`scripts/sin-direction.py`).

## [0.40.1] — 2026-10-08

- **Conformance PART 10 and PART 36 follow two engine fixes (SOUNDNESS R1004, R1030).** PART 10: candor-rust now
  expands every `macro_rules!` with ONE definition wherever in the crate it is defined, so `macrohidden` moves to a
  cross-file definition written as two `#[cfg]` twins with different bodies — the shape the engine still declines and
  must hedge `macro:` — and a new `macroxfile` cell pins the cross-file single-definition expansion (`go` carries
  `Exec`). PART 36 gains the `forbid` arm of the zero-match pin: (c8) a `forbid` NEITHER of whose endpoints binds is
  disclosed (`zeroMatch` + the console line, verdict untouched); (c9) one bound through `to` alone is NOT a zero-match.
  Calibrated against candor-agents before its fix: (c8) fails, (c9) passes. Pins only; no SPEC.md text changes.
- **Register: the v042 soundness wave filed (SOUNDNESS).** CLOSED with their fix commits: R1023, R1024 (wider than
  filed), R1025 (mechanism corrected: the alias's own generics), R1028, R1030 (premise corrected: a `forbid` is a
  zero-match only when NEITHER endpoint binds), R246, R241 (as a hedge), R905, R1009, R1010, and the new R1031, R1032,
  R1033, R1035–R1039, R1045–R1047, R1049. PARTLY CLOSED and kept open for a residual the spec lane measured and EXECUTED
  as silent: R1004 (a macro-generated IMPL called by path), R934 (a divergent shared callee), R935 (an
  interface-declared property; an array holding the object), and the new R1034 (fabrication closed; a non-path impl
  with no colliding free fn is still reached by no call), R1044 (a generic type's member return) and R1048 (a labelled
  generic argument). R706 and R548 relabelled as non-gating `invisible` disclosure gaps; R958 and R974 (a) keep
  `DIR=SILENT` with the reason in the row. Open cardinal sins 25 → 20 (`scripts/sin-direction.py`).

- **Conformance PART 36 gains the `allow` arm of the zero-match pin (SOUNDNESS R952).** SPEC §4 ⟨0.27⟩
  covers *a rule whose SCOPE matches no function* without naming a form, but every cell posed `deny`, and
  measured all five engines enrolled only deny-shaped rules: `allow Net in zzz.nomatch h` exited 0 with no
  disclosure. New cells (c5) scoped `allow` binding nothing → `zeroMatch` + the console line, verdict
  untouched; (c6) the same rule binding `entry` → fires, undisclosed; (c7) a scopeless `allow` → exempt.
  Scan route only (`gate --report` refuses every `allow`). candor-scan, candor-ts and candor-java pass
  (their R952 fixes); swift (`56fe1a5`) and agents (`f72850a`) followed and their (c5) xfails are retired, so the
  part is green on all five with no declared xfail. No SPEC.md text changes — a pin, not a rung.
- **Register: the post-0.40.0 soundness wave filed (SOUNDNESS).** CLOSED with their fix commits: R952 (five engines),
  R959, R962, R963, R893 (residual → R1023), R982 (renamed residual fixed; the ungated shape resolved as no
  population), R803, R780, R815, R778, R873, R956, R966, R936, R990–R1000, R791, R792, R773, R533 (now four-way) and
  the new R1011. PARTLY CLOSED and kept open for a measured residual: R1004 (cross-file macro, bare call), R905 (platform
  generics beyond NSCache), R974 (a), R706 (a dependency that judged nothing). New: R1009, R1010, R1016, R1023–R1028,
  R1030. Open cardinal sins 50 → 25 (`scripts/sin-direction.py`). PART 10 now pins `macro:` on a cross-file
  `macro_rules!` and R1004's same-file expansion as a resolution (`macroexpanded`).
- **SPEC §4 clarification, not a rung: the configuration-arm union binds only arms the engine cannot decide.** An arm
  decidable false from the manifest's default features (a declared, non-default Cargo feature) is outside the build
  the engine describes and is not unioned; inside an item the default build compiles out, nested arms still union.
  Writes down the R140/R977/R982 practice; no engine's behaviour changes.

## [0.40.0] — 2026-10-07

- **The floor moves to 0.40.** Every engine declares `0.40` (`bin/spec-bump.sh`); SPEC.md's Contents banner,
  its three envelope fences, README and AGENTS move with it, and the MUST ledger's banner entry is
  re-anchored. The ⟨0.40⟩ narrative and its §8 entry stop saying "declared by no engine" and say the
  type-surface xfails (R843) and the Rust `Deref` rows (candor-scan `61dfea3`) landed before the bump; the
  additivity entry is re-anchored with its classification re-read and unchanged.

- **PART 87's `java-pure-inherited` over-charge control is amended (SOUNDNESS R965).** It used to require a
  `protected` field-bound callback to stay unhedged. That held java LESS disclosed than ts, swift and rust on
  the identical shape, and it left a chained consumer's subclass able to reassign the field silently (executed).
  For that shape only, the cell now accepts a `callback:` `Unknown` BESIDE a binding that still resolves.
  Java's call-graph sidecar must edge `Sub.fire` to the stored lambda and not to the unrelated `Repaint`, and
  the cell never accepts `Fs`. The private `instance`/`static` controls keep the strict rule. Calibrated with two
  candor-java mutants: hedge-every-field reddens the private controls, and hedge-replacing-the-edge reddens the
  amended cell. SOUNDNESS gains R975, the field-keyed join, as a designed precision rung that is not built yet.
  R939 and R965 are closed (candor-java `c4a6926`, merged `2d428c9`; `f99e790`).

- **The 2026-10-07 join: every engine ported ⟨0.40⟩'s second and third halves, and every declared xfail on
  them is retired.** `conformance/run.sh` P15B_XFAIL and P15D_XFAIL are empty (java `f86ac36`, candor-scan
  `cda4555` incl. R933's `n5_new_crate`, ts `59ddfa6`, swift `cd14f9d`) and PART 96's XFAIL table is empty
  (java `89ca454`+`d57a600`, candor-scan `23bc8af`+`a0d4d8e`+`b9547fa`, ts `6d20f06`+`ef48606`, swift
  `ab87646`). `ckgatefns` normalises candor-ts's new stable unit keys (`<kind>@<anchor path>#<k>`, SOUNDNESS
  R944) to `@N` beside the old offset form. §3.1 names the policy subject on both gate routes — a
  function's report entry, including any interface union merged into it (SOUNDNESS R682; no new
  obligation, the input the byte-equality MUST already fixes); §2 records candor-scan's extension key
  `declaration: true` (SOUNDNESS R894). `scripts/soundness-status.py` reads an engine-prefixed CLOSED head
  (`rust — **CLOSED — …`) as a closure, symmetric with the 2026-09-25 OPEN fix: R542, R561, R562, R568 and
  R570 leave the shipping-defect list and nothing else moves.

- **⟨0.40⟩ gains a third half, binding ALL FOUR engines: bind/listen for `Net` (SOUNDNESS R817).** §2 now
  says what the family had been citing as "⟨0.29⟩'s rule" with no sentence behind it: a bind or listen
  address is where the process listens, never a destination, so it MUST NOT enter `hosts`; a bind marks
  nothing (an ephemeral client's own `send_to`/`connect` carries its locator); and a unit that ACCEPTS — a
  Rust `accept`/`incoming`, `ServerSocket.accept`, a node server's `listen`, an `NWListener`, a server
  bootstrap — MUST put `Net` into `incomplete`, so `allow Net <host>` fails closed over it. A review then
  corrected the bind sentence (SOUNDNESS R949): only a LITERAL or already-RESOLVED bind address marks
  nothing, because a bind handed a runtime STRING (`UdpSocket::bind(h)`, `dgram.bind(0, h)`, NIO
  `bind(host: h)`, `new InetSocketAddress(h, 0)`) resolves it — and a resolution of a computed name, by a
  resolver call or a bind, is a `Net` reach whose locator is unseen and MUST carry `incomplete`; a literal
  name resolved enters `hosts` even when discarded. Flips both ways: 0 → 1 over an accept or a bind handed a
  runtime name beside a benign literal (candor-scan, candor-ts) and over a literal NIO bind read as a
  destination (candor-swift, `allow Net 10.0.0.5` exit 0 today); 1 → 0 over a bind over a resolved address
  where the engine hedged it (candor-java; candor-swift's NIO `bind(to:)`). Pinned by the new PART 96 —
  seven arms per engine, fixture reach checked first and a miss scored as a harness fault, never an xfail —
  with eleven DECLARED xfails (seven on R817, four on R949). The review's premise that candor-swift was conformant held
  for its Network.framework spellings only. The part's reach check also caught SOUNDNESS R946 (candor-scan
  drops a `send_to` under `if let Ok(s) = UdpSocket::bind(…)`, so a benign literal certifies a send to a
  caller-chosen address). Folded into the unreleased ⟨0.40⟩, as the baseline-guard half was.
- **⟨0.40⟩ gains a second half, binding ALL FOUR engines: the AS-EFF-005 baseline guard no longer exempts
  a function absent from the baseline.** Its prior is `baseline[key] ?? ∅`, so a new function performing a
  real effect fires (exit 1, never 2), a new pure function passes, and a new `Unknown`-only function stays
  advisory but is now NAMED in the note. Every 005 row of the `--gate-json` verdict carries ⟨0.12⟩'s
  `origin` (`existing`/`new`/`unknown`), so a consumer can tell a regression from new code the baseline was
  not updated for; the ⟨0.16⟩ callgraph sidecar now decides only that label, and its "degrades to
  report-only" branch is superseded in place. candor-scan's per-crate `--out` prefix counts a crate with no
  file under a present prefix as absent. Decided by Tom after a field report (a whole package merged under
  a green gate). Measured: all four engines exit 0 with `violations: []` on a baseline of `keep` (`Fs`)
  plus a new `fresh` (`Net`) today. Key identity is engine-natural and not normalised: on candor-java's own
  source one inserted lambda adds 7 firings beside 4 the old rule already raised, and one added overload
  turns a green gate red — so `origin:"new"` means *absent under this key*. The remedy names
  `candor diff <report> <baseline>` (current first) and then the engine's own record command; the
  dispatcher gains no `snapshot` verb. No flip at upgrade: a different-build baseline already exits 2.
  Folded into the unreleased ⟨0.40⟩ rather than minted as ⟨0.41⟩, on the ⟨0.39⟩ precedent. Pinned by the
  new PART 15d and PART 15b's `absent` arm (0 → 1), DECLARED xfails on SOUNDNESS R932 (and R933,
  candor-scan's prefix) for every engine; calibrated against a ported scratch copy of candor-ts. R811
  closes when candor-rust's dylint lint ports.
- **⟨0.40⟩ fourth pass, after the rust port (`f7f4c08`): a LANGUAGE-SCOPED PERMISSION FOR RUST replaces the
  deviation the port shipped.** `f7f4c08` dropped the structural-miss `Unknown` for source-typed receivers
  (complying as worded marked 58,570 lookups), and a reviewer showed it silent: `w.leak()` through a
  `Deref` — whether `macro_rules!`-generated or hand-written and visible — reads `['Net']`, `deny Env` and
  `deny Env Unknown` both 0, over a body that reads the environment (re-executed here; `ad30e26` is the same).
  The structural-miss rule stays the default. A Rust consumer MAY, for a source-typed receiver only, use
  three rows instead: a chained trait carrying the member in scope joins or discloses; a visible `Deref`
  is FOLLOWED through a new `types` field, `deref`; anything else on the `Deref` chain that is unkeyed or
  kind-only discloses. Known derives (the std set, serde's) are visible and fail safe; any other derive
  unclosed. PART 95 gains `r16_deref`, `o15_deref_macro` and `p6_deref` (rust xfails on R843) and
  `c8_closed_pure`, the cost pin, which passes. **Swift gets no permission, and two swift silences
  surfaced while deciding that:** a platform protocol the dependency extends with a member, and a
  `@dynamicMemberLookup` type, both read `[]` on swift v0.39.3 and `2a3ddc6` over an executed `Env`. The
  clause now requires the former in `supers` and the latter kept kind-only, and states that an exhausted
  closed walk is a purity claim only for a source-typed receiver. The earlier sentence saying the
  platform-extension case "falls to a member miss and is DISCLOSED" was false and is withdrawn in place.
  PART 95: 57 arms, 5 declared xfails (both earlier xfail sets were retired by the ports); its notes now describe both ports and rust's calibration.
- **PART 95: two arms the swift port proved VACUOUS now bite, and PART 18 runs on its own.** The candor-swift
  ⟨0.40⟩ port (`2a3ddc6`) calibrated its own consumer and found `o14_kind_only` and `c7b_kind_only_one_copy`
  passing under the exact bugs they exist for: `HolderK` declared no `m2`, so the singleton-convention
  lookup MISSED and the untyped-receiver disclosure supplied the `Unknown` whatever the walk did; and `c7b`
  sat on `r9`, whose `PM` declares the member itself. Now `HolderK.m2` reads `Fs` (the guess hits and is
  kept, so `r15` also asserts `deny Fs`) and `c7b` runs on `r15`/`PM2`. Re-measured here on `2a3ddc6` and two
  mutants built in scratch worktrees: the `?? []` mutant reddens `o14` (`deny Env Unknown` 0); that mutant
  plus first-copy-wins reddens `c7b` in load order 2; HEAD passes both. On the old fixture both arms passed
  under both mutants. The PART 95 notes and calibration lines now describe the ported swift (the fault
  reddens 9 cells: rust `c5` and swift `r7a`, `r7b`, `c1`, `c5`, `o1b`, `o4`, `g1`, `w1`), and SPEC says
  ⟨0.40⟩ is IMPLEMENTED by swift and declared by none until the floor bump. **`part.sh 18` died with
  `P18_OK: unbound variable`:** PART 18's body had no `[18]` opening header, so `part.sh`'s boundary rule
  handed the body to slice 16 and extracted only the verdict lines; it now has one, and declares the four
  engines it runs.
- **⟨0.40⟩ third review: GO for porting on one condition, now met.** The second revision's KIND-ONLY `types`
  key (kind kept, `supers` dropped) had no arm, and a consumer that parses a missing `supers` as `[]` reads
  it as "complete, no supertypes" — SOUNDNESS R860's defect in the new shape. §2 now says a consumer MUST
  NOT, and PART 95 gains `r15_kind_only` / `o14_kind_only` (`T2: PA2, PM2`, `PM2: PQ2`; executed: `PQ2`'s
  default runs, `Env`; with `PM2` cut to its kind a `[]`-defaulting consumer reads `[Fs]` and both gates
  exit 0) and `c7b_kind_only_one_copy` (full in one copy, kind-only in the other, both load orders). Wording
  only, otherwise: an unrecognised `kind` (Swift `actor`) is unknown; a kind may stay only under expansions
  that ADD to an item, because a Rust attribute macro replaces its item; the "one protocol" markers are the
  named ones, not any requirement-less protocol; and a platform protocol the dependency extends with an
  effectful member, left out of `supers`, falls to a disclosed member miss. 51 arms, 58 declared xfails.
- **⟨0.40⟩ REVISED A SECOND TIME, on a second review that found six new items — the first one introduced by
  the previous revision.** "An unknown kind is an open kind" went SILENT in rust for a protocol target: Rust's
  override set is empty by construction, so `holds` naming `&dyn Sink` with `Sink`'s `types` key missing
  joined the trait's DEFAULT body alone, and rust could then withdraw its disclosure over an implementor's
  override. The rule is now **an unknown kind is never exact**: a `returnsProtocol` target is always a
  protocol, and an unknown-kind `holds` target unions what ⟨0.39⟩'s route yields and ADDS `Unknown`. A
  type whose supertypes cannot be closed now keeps its `kind` and drops only `supers`, so a derive-bearing
  rust crate still publishes `kind: value`. The miss rule binds LOOKUPS — hit or miss — on a guessed owner,
  its owner list is non-exhaustive and names R861's builder chain, and the builtin exemption needs a KNOWN
  receiver type; re-measured with misses included over the swift corpus: 58 rows changed, all already
  `Unknown`, 0 unscoped gate flips, one row gaining a reason class. A `types` key present in one copy and
  absent in the other is read as absent. PART 95 grows from 40 to 48 arms — `r12_holds_dyn` and
  `r13_returns_impl` (rust's first `returnsProtocol` fixture), `r14`/`o13` for a guessed lookup that
  misses, `o11`/`o12` for an unknown protocol kind, `c7_types_one_copy`, and `p5_returns_protocol`, which
  pins that `returns` never names a protocol — and `c6`, `c7`, `o9` now run in both load orders. A new
  calibration (`CAL=guess`) shows the swift `deny Fs` cells on `r1`–`r4` are satisfied by the guess alone.
- **⟨0.40⟩ REVISED after an adversarial review, before any engine ports it.** The review was right on
  every count it made, and two were measured rather than argued. **`returns` is no longer widened to
  protocol values**: handed `returns` naming a protocol, the SHIPPED candor-swift v0.39.3 consumer joins the
  default alone and drops its disclosure (`deny Env Unknown` 1 → 0 over an implementor that reads `Env`), so a
  protocol-valued result now has its own key, `returnsProtocol`. **The miss rule is scoped to JOINS on a
  guessed owner** and measured as written with a probe build over the nine-entry swift chained corpus: 2
  sites, 0 gate flips. Four consumer rules are now stated where the first draft left them implicit: a walk
  reads an absent member as "may be inherited" and a path through an unkeyed type is a MISS; an unknown
  kind is an open kind, whose overrides come from the ⟨0.39⟩ route and never from `types` alone; two copies
  of one report union, and a distrusted copy is a miss that never erases a trusted one; a malformed surface
  may be refused. The non-additivity note now says a half-implementation is NOT bounded by today in rust
  (typing a hop without the miss rule silences a member miss), that the withdrawal moves every gate reading
  the disclosure, and that a wrong `holds` under it is silent. PART 95 grows from 29 to 40 arms: `g1` is now
  a true HIT (a wrong `holds` whose target has the member) and `r1`–`r4` assert the kept guess with `deny Fs`;
  new arms for the walk, unknown and withheld kinds, two copies, a partial `adds`, a computed getter, a
  protocol value, kind accuracy, foreign spelling and wrapper refusals; `o3` accepts the refusal it permits;
  `u1` compares effects and gate exits instead of whole rows; and the withhold arms demand a witness, so they
  no longer pass by absence. Every new arm that needs a producer surface is a declared xfail on R843.
- **⟨0.40⟩ AUTHORED — declared types and the dependency's own hierarchy, for RESOLUTION (SOUNDNESS R843),
  with its PART 95.** Written before any engine ports it; the floor stays 0.39 and no engine declares 0.40
  yet. §2 gains three `typeSurface` keys beside ⟨0.23⟩'s `returns`: `holds` (a static, property, field or
  top-level value → its DECLARED type), `types` (every declared type's kind — protocol, final, class, open,
  value — and its COMPLETE direct supertypes, as a MANIFEST: complete or absent, a type a macro may extend
  omitted) and `adds` (conformances a package adds to a type another package owns). A consumer uses them to
  ADD a resolution and never to remove one: a hit is unioned with the guess it would have made, a class
  target takes its visible overrides, and every miss — an older producer, a malformed, stale or
  judged-nothing report, a hit followed by a member miss — keeps the guess and ADDS `Unknown`. Binds
  candor-scan and candor-swift; java and ts are declared NOT APPLICABLE (bytecode; the type checker).
  **NON-ADDITIVE, and it flips both ways — the downward way only by permission** (a consumer MAY withdraw
  its own untyped-hop `Unknown` where a declared type now resolves the hop). §4 ⟨0.39⟩ gains one sentence
  naming what PART 94 already relied on: a subclass override is an "implementor". PART 95 runs rust and
  swift end-to-end with the engines' own gates, `deny Net` as the carrier on every cell: 22 arms (resolution,
  controls, degraded/old-producer, a bound-equivalence arm, a keep-the-guess arm, producer and withhold
  arms), the resolution arms DECLARED xfails on R843 in both engines, every control green today. Measured
  while writing it: `r8_adds` — a dependency's `extension Tok: PBase` reached from `Tok().pTok()` — is
  SILENT in BOTH engines today (`deny Env` and `deny Env Unknown` 0, executed `Env`). Probe-covered
  (floor 15 → 16).
- **PART 94 — a chained dependency's own subclass overrides, three-way (java, ts, swift), pinning
  SOUNDNESS R867 against SPEC §4 ⟨0.39⟩.** `viaTyped(b: BaseO) { b.m() }`, where the dependency's own
  `SubO` overrides `m` with `Env`: chained, all three engines read `[Fs]` and `deny Env` / `deny Env
  Unknown` both exit 0 — while the SAME source scanned as one package reads `[Env, Fs]` in all three. So
  chaining deletes an effect the engine's own unchained analysis attributes. No new MUST: ⟨0.39⟩'s
  "every implementor visible to the consumer" answers the bounded-CHA paragraph, whose abstraction list
  already names "a JVM interface/supertype, a Swift protocol/class". Three positive arms (typed
  parameter, factory result, factory-bound local) are declared xfails on R867 for all three engines; the
  controls — a `SubO` that does NOT override `m` (both gates must stay 0) and the one-package reference
  (both must fire) — pass everywhere, with `deny Fs` asserted on every cell as the carrier. rust is a
  declared N/A (no class inheritance). Probe-covered (floor 14 → 15): the fault empties the override, and
  all nine reference cells go red.

- **SOUNDNESS: the release's monotone-against-v0.39.3 blockers, filed and closed (R976–R989, R960).** Checking
  0.40.0 against v0.39.3 unit by unit found rows whose gate went 1 → 0 because a resolution removed an
  `Unknown` that had been standing in front of a PRE-EXISTING silence. Each one was resolved or re-hedged
  with a true reason before the cut. **Closed by resolution:** swift R976 (`Optional<T>`/`Array<T>`/
  `Dictionary<K, V>` spellings, swift-nio `channelRead`) and R983 (`extension Outer.Inner` members, nio
  `AddressFamily`) — candor-swift `05a2dc9`, `f811933`; rust-scan R977 (nested feature arms inside a cfg-off
  item, redis), R978 (`type A = Arc<T>` aliases, moka), R979 (generic accessor returning a type parameter,
  mongodb), R980 (`Pin::new(x).poll`, reqwest), R984 (UFCS `Trait::m(&local)`, value-bag), R987, R988, R989
  and R960 (clang-sys `link!`) — candor-rust `58ebaa8`, `e695f27`, `daf9666`, `4840023`. **Re-hedged, still
  open as disclosed:** R981, R985, R986 (candor-rust `daf9666`, `4840023`, `583055f`); R982 is closed for
  external targets and open for crate-local ones. The audits' other pre-existing findings are filed as
  R990–R1008: eleven swift silences (the R976 census's nine absences, implicit member syntax, a metatype
  binding), the rust `macro_rules!`-generated fn, and the disclosure, fabrication and unsettled rows beside
  them. Open cardinal sins 38 → 50.

## [0.39.3] — 2026-09-30

- **R584 FIXED (candor-swift `1edf1ee`/`c40ffc5`)** — the class half of type-receiver dispatch. The ruling:
  a class hierarchy is NOT a protocol conformer set, so the generic/metatype spelling resolves to exactly
  what the LITERAL spelling of the same call resolves to — no ≤12 cap, no hedge, because the literal has
  neither and one program must not answer two ways depending on how its receiver was written. 15
  packages / 33,434 rows: `inferred` 0/0/0, 117 wide rows audited with zero values lost.
- **R577 and R582 FIXED (candor-rust `845cb32`)**; **R573 FIXED (candor-ts `6b55ed6`)**.
- **Three of my rows were wrong and the lanes said so.** R573's scope was five spellings — the real set is
  **fifteen**, and its stated remedy (mine) closes three and structurally cannot close the rest (R587).
  R582's stated mechanism was not the mechanism — the inline `for x in vec![s]` with no binder is equally
  absent, so it is a missing collection-LITERAL arm, not the `let` binder (R586).
- **PART 93's `via_field_qualified` arm was a FALSE xfail** — its `use` sits at FILE scope, which a
  submodule cannot escape, and the judge split a qualified name on `.` alone so
  `noimport::via_field_qualified` never matched at all. It was reporting ABSENT because of my own
  name-matching bug, in the shape of the defect it was written for. Both fixed; xfail retired.
- **R585 (new): a metatype receiver resolves only as a function/initializer PARAMETER** — six other
  binders drop it, in the class half and in R563's protocol half. Its documentation half is closed:
  AGENTS.md asserted the contract holds "however the receiver was bound", true of a value receiver and
  false of a type one — a documented guarantee licenses narrowing, so it converts into a silent
  under-report.

- **R572 FIXED (candor-swift `5b2dc0e`) — a cardinal sin, 8 live violations in Alamofire — and the OBVIOUS
  fix would have introduced a fresh one.** Substituting `matchOverloads` for `resolveQual` is a REMOVAL
  smuggled into an additive change: the signature-suffixing pass skips accessor units, so an overloaded
  base can still have real units under the bare name (45 such in swift-argument-parser). Measured: that
  form lost call edges on 10 corpus rows and took one arm from `[Net]` to `[]`. The landed fix UNIONS.
  A/B over 7 packages / 8,091 rows: ADDED 0, REMOVED 0, CHANGED 184, and **0 rows lost an effect, a call
  edge, or a wire key**; 817 edges and 93 keys gained. The residual over-charge is named, not waved at.
- **R580 FIXED (`42bb6c1`)** — precedence first, filter second. Its 0/0/0 is retired honestly: an
  independent **source census** (1,027 files, 46 generic functions inside generic types) found 0
  instances of the shape, so the zero is a property of the shape and not of the corpus.
- **R584 (new): the CLASS half of type-receiver dispatch is silent** — every protocol spelling resolves,
  all five class spellings are ABSENT with `deny Net` and `pure` both exit 0. R563 closed the protocol
  half and the class half was never asked. Corpus reach could not be established and is reported as that.

- **R574 FIXED (candor-ts `6be1c47`) — and the premise I filed it on was wrong in a load-bearing way.**
  The `Exec` is not peculiar to κ-classified packages: the same consumer against a NON-κ package reads
  `['Exec']` at `d46c098` too. R560 widened the SCOPE of a shipped ⟨0.35⟩ over-approximation, not its
  KIND — and that correction ruled out two fixes I would have accepted. The landed one takes ⟨0.35⟩'s
  other sanctioned branch: where the receiver is demonstrably the package's own product it **hedges**
  (`Unknown` + `dispatch:` + `unresolved`) rather than deleting, so `deny Unknown` goes 0 → **1**.
  Ground-truthed by execution against a runnable `got`, with the residual named and demonstrated.
- **R583 (new, instrument, FIXED `6a639e6`): three reach probes counted branch entries, not joins.**
  Re-derived on the same corpus: **77 branch entries → 0 joins.** So R560's published "182 hits with real
  reach" measured nothing, and on that corpus R560's whole change contributes nothing — as does its fix.
  Found by grepping the MECHANISM rather than the row; the other two figures were not wrong, which is
  why it was latent. All three now key on the join's returned outcome.

- **R571 FIXED (candor-rust `4752644`/`736852b`) — the whole class, and by SUBTRACTION rather than by the
  obvious route.** The body-wide read is narrowed by a per-name denylist derived from two existing
  authorities so it cannot drift, instead of being replaced by the per-receiver walker R575 shows has
  fewer arms. **The safety property is structural: a denylist entry can only REMOVE a receiver from the
  CHA, so a gap keeps today's over-charge and cannot produce a silent under-report** — it fails toward
  the over-report, never toward the sin. `dispatchesOn` is untouched, so the disclosure survives.
  Registry 0/0/0 with **REACH 1, named** (tower's `BoxService::new`, reached but not moved because tower
  has 39 impls against a fan-out bound of 12) — a different claim from a 0/0/0 with no reach.
- **R582 (new, cardinal sin, pre-existing): an unannotated `let` collection built from a `dyn` parameter
  loses the element's dispatch entirely** — no row, no `Unknown`, nothing — while the annotated twin and
  the direct control both read `['Fs']`. Scoped `deny Fs` and `pure` both exit 0 over a body that reads
  a file; blanket `deny Fs` catches it only incidentally.

- **CODE REVIEW of the 2026-09-23 wave — three reviewers, one per engine, ~3,300 lines of engine source.
  Ten rows filed, and the wave introduced an over-charge in THREE engines.**
  - **R571 (rust), R574 (ts), R580 (swift)** — each of yesterday's fixes traded a little precision for the
    disclosure it added, and **all three A/Bs missed it.** rust: a `dyn` binding anywhere in a body
    licenses CHA on unrelated monomorphized receivers. ts: removing `!eff` added a fabricated `Exec` to a
    call κ had already answered precisely. swift: a filter applied before the shadowing precedence.
  - **R577 corrects PART 93 and two of my own rows.** R561/R562 were recorded as "closed for a LOCAL
    abstraction, open for a FOREIGN one". Wrong — the variable is the trait's QUALIFICATION SPELLING, and
    my local fixture happened to use a bare leaf. **PART 93's rust fixture did not even compile** (`E0599`,
    a trait method needs its trait in scope) and was asserting six results off a program rustc rejects.
    Fixed, three stale XFAILs retired, and one arm added that varies the real thing.
  - **R543's four corpus findings ALL have a named mechanism now**: R570 (clap), R576 (serde), R572
    (Alamofire), R578+R579 (swift-argument-parser). Three are separate pre-existing cardinal sins.
  - **R573 (ts)** — five call spellings that provably write a file report `inferred: []`, found only
    because the reviewer measured all four policy forms; blanket `deny` exits 1 on every arm.
  - **R581** — R563 took R550's and R555's corpus reach to ZERO four hours after they were filed, so
    re-running those probes now reads 0 and would call both changes inert. Nothing was lost (LOST 0,
    GAINED 216); the probe counts a BRANCH, and a later fix re-routed the work through another one.

- **R543's two rust corpus findings re-examined at HEAD — they are not one thing.** clap is EXPLAINED and
  split out as **R570**: `OsStringValueParser::parse_ref` calls `TypedValueParser::parse(self, …)`, a
  fully-qualified trait call, and that is a SEVENTH receiver spelling in today's vein — reproduced on a
  minimal fixture where `T::method(self)` reads ABSENT while `self.method()` and a parameter receiver
  both resolve. serde is **NOT** explained by the obvious hypothesis (a `self` receiver in a trait
  default method resolves fine) and stays undiagnosed rather than assumed. Both still live at HEAD.
  Near-miss worth keeping: the `clap` facade crate scans to `analyzed=1`, so reading ABSENT off it would
  have proved nothing — R543 names `clap_builder`, and that distinction is load-bearing.

- **PART 93 — RECEIVER-SPELLING INVARIANCE (new, four-way): one dispatch, six spellings of the receiver,
  and the answer must not depend on which you write.** Built because five rust rows closed today —
  R556/R557/R561/R562/R564 — turned out to be ONE question asked at six declaration sites, and the class
  is not rust's (swift's R550, ts's R558). `via_param` is the control, so every arm differs from it in
  exactly one thing.
- **It reopened R561 and R562 within minutes of existing.** Both fixes are real for a LOCAL abstraction:
  `via_param_field`, `via_return` and `via_closure` all read `[Net]` with the trait declared locally.
  With the SAME six shapes over a FOREIGN (chained-dependency) trait — the case ⟨0.39⟩ exists for — all
  three read **ABSENT**, and the fix's own probe takes zero hits. **A local-only fixture would have
  reported the class fixed**, which is why this part's dep is foreign.
- Probe-covered (coverage floor 13 → 14): the fault is at the fixture — the implementor is rendered pure,
  so the CONTROL stops resolving and the part must fail through its own verdict.

- **R560's under-report half CLOSED (candor-ts `d534b62`)** — the `!eff` guard was the whole of it: κ's
  whole-module rule matched unconditionally and its truthy `eff` then SUPPRESSED the ⟨0.39⟩ obligation-3
  join, while the same report published the union entry carrying the real effect. **The row's scope was
  too narrow** — a declared-member arm loses it identically. **The κ fabrication half is deliberately NOT
  fixed and is now pinned by a control**: withdrawing it is a ruling, not a patch.
- **R558 CLOSED (same commit), and one cell of four in that row was wrong** — the foreign declared-member
  case already resolved, so it became a CONTROL rather than a defect assertion that could not fail.
  **The A/B caught a defect no fixture would have: the first cut published `<pkg>#ArrayConstructor.isArray`
  on 530 typeorm rows — rust's R549 malformed-key class, reproduced in a second engine BY A FIX.**
- **java swept for R558's class and is CLEAN — and now pinned** (`smoke.sh` 547 → 559), calibrated so the
  greens discriminate. Clean because `invokedynamic` names the target in the constant pool, which is
  exactly why it could silently un-clean later with absence as the only symptom.
- **R566 (new): a second implementor of an index-signature interface takes a scoped `deny` from exit 1 to
  exit 0** — disclosed, so not a sin, but a handler map with several implementors is the normal case, so
  R524's resolution effectively only lands with a single implementor.

- **R557, R561 and R562 all CLOSED (candor-rust `36a917d`, `2078e08`, `6985ef2`)**, plus **R564, a new
  cardinal sin found only because R557's carve-out could not be built without hitting it: a purity claim
  decided by the SPELLING of a parameter name.** `fn p_upper(Z: &dyn Q) { Z.fetch() }` reads ABSENT with
  `deny Net` exit 0, while the same function with `Z_A` or `z` reads `['Net']` and exits 1.
- **R562's stated blocker was mine and was wrong** — refuted by a fixture, not an argument: the erasure
  can be asked of the receiver EXPRESSION rather than a crate-wide union, and a fixture carrying a `dyn`
  field, a `dyn` return AND three monomorphized receivers in one crate shows the monomorphized three
  stay `eff=∅`. **Live instance: aws-smithy-http-client's `Connector { adapter: Box<dyn HttpConnector> }`
  — an AWS SDK HTTP dispatch entry point — reported `inferred: []`.**
- **Two of R557's four arms were not static-specific** and are split out as R568 and R569, measured
  against their `let` twins rather than trusted from the arm list.
- Across the wave, 1,598 registry crates / 321,807 rows: ADDED 201, **REMOVED 0**, and **not one added
  row carries a concrete effect** — all disclosure. The single `Unknown` withdrawal is a fabrication
  retired (termwiz's `const CSI: &str` was typed as its same-named `enum CSI`).

- **R565 (new): ⟨0.39⟩ keys by MODULE, §2 chaining keys by PACKAGE, and for a conventional SPM package
  those namespaces never intersect — so the whole chain is a NO-OP and nothing says so.** 0 of 1,051
  foreign dispatch keys across 5 real chained pairs name a chained package; chaining nio-ssl onto
  swift-nio gives a byte-identical report. Verified independently on a fresh two-package fixture, one
  variable: `Package(name: "Iface")` → `['Net']`, `deny Net` exit 1; `name: "iface-pkg"` → `[]`, exit 0.
  Not a cardinal sin — the coverage ledger discloses — but the disclosure is identical to never having
  chained, so a user gets nothing and no warning. **It BLOCKS R533's swift pricing.**
- **R563 CLOSED (candor-swift `6d7fd06`)** — all five spellings, all three syntactic paths in one commit.
  `inferred` ADDED 3 / REMOVED 0 / CHANGED 25, reach 46 across 4 of 11 packages. **The first cut
  regressed the ⟨0.39⟩ wire and the A/B caught it** — it removed the 15 keys R555 had fixed hours before.
- **R567 (new): swift's R549** — the dispatch key takes the OUTER base's type for a member-chain receiver,
  and a bare-leaf key cannot match a producer's arity-suffixed overload. 13 of 18 measured sites; 0 of
  the 18 were R533's actual shape.

- **R555 CLOSED (candor-swift `0c16614`)** — ownership decided where the key is spelled, sharing the
  function the protocol-CHA publish site already used, so the two disagreeing sites became one. The
  removal audit this row demanded, done in full: 11,680 rows, ADDED 0 / REMOVED 0 / CHANGED 29,
  `dispatchesOn` the only field that moved, **no row lost its last key and none left `functions[]`**.
  A chained A/B is byte-identical but its reach is ZERO — stated as safety-only, not read as coverage.
- **R559 (new, FIXED, `52c1668`): a package's own name came from a regex taking the first `name:` in
  `Package.swift`** — swift-nio called itself `Atomics`. The package name is §2 rule 3's coverage key,
  and on a fixture this **inverted the disclosure pairing**. The limitation was documented in two places
  and measured in neither.
- **R563 (new, cardinal sin, NOT fixed): a generic parameter used as a TYPE receiver over a local
  protocol loses the effect entirely** — five spellings absent, `deny Net` exit 0, over a conformer
  reaching `URLSession.dataTask`. Left open deliberately: it widens a protocol CHA (over-charge
  direction, needs its own A/B) and spans three syntactic paths.

- **R556 CLOSED (candor-rust `e82e00f`)** — a new additive index `dyn_local_traits`, one write site, one
  reader. The diagnosis was confirmed by BREAKING it: adding an entirely unused `_x: &dyn Handlers`
  parameter flipped the failing function `inferred:[]` → `['Fs']`. A/B over 1,598 crates / 321,606 rows:
  0/0/0 — and the lane wrote down that this makes the registry arm close to safety-only, with a source
  census explaining why (a registry of self-contained libraries is not this defect's population).
  PART 92's `c11` xfail retired in the same wave.
- **R533's rust price COLLAPSES once R549's malformed keys are discounted: 3.83% → 1.71% → 0.23%.**
  After conjunct 4, 90% of remaining hits sit on keys R549 proved malformed. 0.23% is a quarter of
  java's 0.87% and a tenth of the 2.60% ⟨0.39⟩ declined. **Pricing this rung before today's two engine
  fixes would have overstated it ~7×** — which is what "DO NOT DRAFT IT YET" was protecting against.
- **R549's chain-drift half: the proposed member check is REFUTED on today's wire**, with three proofs —
  it would delete `bytes#Buf::chunk`/`::advance`/`::remaining`, three of which `186e854` restored,
  because absent-from-report is exactly what a REQUIRED trait method looks like. Needs the wire to carry
  each trait's declared member set. A purely local rule cannot cover it either: 15 of 58 malformed keys
  are on a DIRECT receiver no chain rule can see.
- **R557, R561, R562 (new, rust)**: a `static`/`const` item as a method receiver resolves nothing at all
  (not `dyn`-specific — `pure` exits 0 over a body that writes); a closure parameter annotated `&dyn T`
  resolves no trait; and R556's FIELD and RETURN positions remain erased, stated open rather than
  reported closed.

- **R524's ts half CLOSED (candor-ts `d46c098`)** — the foreign index-signature arm now joins to the
  visible implementor rather than hedging. Two corrections to the diagnosed mechanism: the call is
  answered by the CallExpression arm (`scan.mjs:8149`), not the desugared `chargeExternalDecl`, so a fix
  at the named line would not have moved the fixture; and **controls 2 and 4 were in tension at HEAD**,
  which is why the fix had to be precise rather than symmetric. A/B: ADDED 0, REMOVED 0, CHANGED 6 —
  and 15 real third-party repos contributed **zero reach**, stated up front rather than found later.
- **R558 (new, cardinal sin): an interface member passed as a FIRST-CLASS VALUE evaporates** —
  `[n].map(d.roll)` is ABSENT from `functions[]` and `pure` exits 0 over a body that writes to disk,
  while a plain function ref, a class member ref, and the same member CALLED all resolve `['Fs']`.
  **It is the ts spelling of rust's R549 mechanism B, fixed today in `186e854`** — but worse: rust lost
  the key, ts loses the whole row. java and swift are unswept.
- **R560 (new, cardinal sin + fabrication): a κ whole-module rule fires on a call whose only link to the
  package is its TYPE**, dropping the real effect and inventing another — `deny Fs` exits 0 while the
  body writes, `deny Net` exits 1 while nothing dials.

- **PART 92 gains `c11_local_impl_via_binding` — and it replaces a control that could not fail.** An
  implementor the consumer OWNS, reached through a local binding instead of a signature parameter:
  java, swift and ts all carry `['Net']`; **rust is SILENT on it**, neither the effect nor a disclosed
  `Unknown` (R556). Three engines as the control, and `dispatch` — the same implementor through a
  signature parameter — as the one-variable control within the arm. PART 4s, the instrument that
  nominally covered this, passes both spellings by construction.

- **R524's "family-level ruling" DISSOLVED under review, before it was escalated.** The row conflated two
  fixture shapes: one is a port gap against ⟨0.35⟩/⟨0.39⟩ text that already binds (ts + rust, one
  spelling each; java and swift clean), the other is exactly what PART 92 c5/c10 pin and R533 is already
  pricing — a ruling there would have duplicated R533. R133 does not settle it either: the foreign rows
  carry a FALSE `invisible` (the dep has no code, none of it is called), and chaining the dep was
  measured and does not help. PART 4s's control is vacuous for this by construction.
- **R556 (new, rust): a `let`-position `dyn` bypasses the imported-trait local-impl arm and the gate
  flips** (`deny Fs <fn>`, `pure <fn>` 1→0) — because `dyn_sig_trait_leaves` reads signature parameters
  only. **Third occurrence in one day of one root cause: an abstraction index built from a function
  signature, blind to every other spelling of the same bound** (R549/R551 rust, R550 swift, R556 rust).

- **R550 FIXED (candor-swift `92496cb`) — a CARDINAL SIN, and the IDENTICAL root cause as rust's R549 in
  a second engine.** A generic bound written on the ENCLOSING TYPE was invisible to the dispatch
  spelling, so `struct Box<B: Backend> { func boxSize }` read `inferred:[]` and `deny Net` exited 0 over
  a call reaching `URLSession.dataTask`, while the function-level spelling of the same call exited 1.
  In rust the blind index was `sig_trait_quals` missing `impl<T: Buf>`; in swift, `FnInfo.genericBounds`
  missing a type-level bound. A/B over 11 packages incl. swift-nio-ssl/http2 chained onto swift-nio,
  10,210 rows: ADDED 0, REMOVED 0, `inferred` CHANGED 0 — and the reach probe's 15 hits are all
  name-only on that corpus, which the commit states rather than leaves to be found.
- **R532b item (d) reclassified** — it was filed under "keys nobody can answer"; it is a lost key, a lost
  effect and a gate flip.
- **R555 (new): a guard written to exclude LOCAL abstractions is vacuous for nearly every abstraction it
  was written for** — it tests `localTypes`, which protocols are deliberately kept out of.
- **R548 fix built and DELIBERATELY REVERTED**: it made `c10` byte-match `c5` and A/B'd as pure
  disclosure (ADDED 150, REMOVED 0, nothing lost), but candor-swift's own over-disclosure guard went red
  on a platform-module receiver. The `c10_unchained_direct` swift XFAIL stays.

- **R551 FIXED (candor-rust `0cc0b4e`)** — an extension trait's method was keyed to the base trait, which
  does not declare it: 31 of 53 malformed occurrences. A/B over three corpora including a 39-package
  CONTROL printing 0/0/0: ADDED 0, REMOVED 0, `inferred` unchanged; all 43 changed rows audited singly.
  Two near-misses caught by the A/B and not by reasoning — a false soundness proof that would have
  rewritten 11 REAL joinable keys, and a marker supertrait that fabricated a dispatch.
- **R549's A/B split was mis-drawn and its cited example sat on the wrong side** — corrected by
  instrumenting the key-formation site: 31 direct-receiver / 22 chain-drift, and all nine
  `Service::map_err` occurrences are chain drift.
- **R554 (standing hazard): a 1,608-crate corpus cited by a measurement is now 1,608 empty directories.**
  The ⟨0.39⟩ cost numbers are NOT void — a hollow corpus prints 0/0/0 and that paragraph reports
  9,636/0/34,211, so its corpus was populated when measured. The finding is that evidence under a temp
  path decays while a citation to it still reads as evidence.

- **R522 CLOSED (candor-ts `a70e435`)** — an unwritable out-prefix ran a full successful scan and then
  died with an uncaught `EROFS` stack trace: exit 1, no usage error, no refusal marker. R520's control
  never caught it because that arm refuses at argv-parse time, a different code path — a neighbouring
  green control reading as coverage. Portable regression added (`chmod 555`, not macOS SIP).
- **R547's java half CLOSED (candor-java `85cb65c`)**, swift half still open. Written from a first-hand
  three-arm measurement, whose chained arm independently confirms R533's shape in the reference engine.
- **R524 re-verified present at HEAD and deliberately NOT fixed** — the row calls for a family-level
  ruling and prohibits the obvious patch as non-additive for every dependency-typed callback.

- **The open-defect list was under-reporting itself by nine rows (SOUNDNESS R553).**
  `soundness-status.py` substituted a negated closure away before testing, so a cell reading
  `Not fixed. … abc1234` lost its only status word and was filed under "neither clearly — read it"
  because of a commit it merely cites. Nine rows, every one saying "Not fixed" in plain English.
  The first fix was too wide and the selftest caught it: the landed rule is anchored to the head of the
  cell, so a negation scoped to other work still reads as limbo. **460 rows, 65 open.**

- **R549's fn-ref half is FIXED in candor-rust `186e854`** — the half that lost a key. The predicate is a
  new additive index (`bound_trait_leaves`), not `trait_quals`; A/B over six chained pairs shows 0 effect
  rows changed, 12 dispatch keys added, 0 lost. Mechanism A and the chain-drift half stay open.

- **R549 fix attempted and not landed — the attempt found a gap one level down.** Recording a trait
  method named as a function reference built clean and did NOT fire: the reach probe showed 0 hits while
  5 other hits came through the same channel, so the code never ran. Cause: `trait_quals` is built by
  `sig_trait_quals(sig)` from a FUNCTION SIGNATURE's generics only, so a bound written on the IMPL BLOCK
  (`impl<T: Buf> BufList<T>` — what both the fixture and the real http-body-util code use) never reaches
  the trait-name index. Closing that gap comes first; then the fix is small.

- **R549 (new, shipped 0.39.2) — SYSTEMIC: 26 of 75 checkable `dispatchesOn` keys (35%) name members
  their dep does not declare, across four consumers and four dep crates.** Two mechanisms: an
  extension trait's method attributed to the base trait (`ServiceExt::map_err` → `Service::map_err`),
  and the receiver's trait drifting along a method chain onto the wrong link
  (`self.bufs.front().map(Buf::chunk).unwrap_or_default()` → `Buf::map`, `Buf::unwrap_or_default`).
  Mostly additive noise — the real key is published alongside — **but where the trait method is passed
  as a FUNCTION REFERENCE the real key is DROPPED**: `BufList::chunk` publishes only the two bogus
  keys and `bytes#Buf::chunk` appears nowhere in the report, while the row reads `inferred: []`.
  A published key naming a member the trait does not declare — and ⟨0.39⟩ obligation 3 *is* the join. On `tower`, 11 of 19
  distinct keys are `tower_service#Service::<member>` for members `Service` does not have (`map_err`,
  `clone`, `load`, `make_service`…); `Service` declares only `call` and `poll_ready`. The engine already
  filters these keys by OWNER (`scan.rs:3852`, "a key no consumer could ever join is not harmless") and
  never checks the MEMBER.
- **R533 rust re-priced with conjunct 4: 3.68% → 1.93%**, below the 2.60% precedent that was declined.
  Corrects an earlier claim in the same row: tower carries 80 local `impl … Service<` sites, so about
  half its `Service::call` rows have a local answer and are NOT R533's case. R549 makes 1.93% an upper
  bound — rust gets re-priced after that fix, not before.

- **R533 rust A/B: 3.68%, and conjunct 5 turns out to be COMPLEMENTARY to this rung, not a superset.**
  Prototype env-gated behind `CANDOR_R533_PROTO` so both arms are one binary; prototype-OFF verified
  identical to HEAD. 97 of 2,637 analyzed functions gain `Unknown`, zero lose an effect, 118 reach
  probes. Only 5.9% of hits sit on SPEC §4's permitted exclusions, so the cost is real — `poll_ready`,
  `call`, `map_err`. **java's conjunct 5 requires the chained report to hold an effectful body, and
  `tower-service` publishes nothing at all — so java's shipped rule would not catch this row's
  motivating case either.** The two rules are disjoint; the case between them is ⟨0.39⟩'s own toggle.
  Also: `candor-rust/target/release/candor-scan` is stale at `scan-0.39.1` — measure with the debug
  binary or rebuild.

- **R533 rust census — and the finding is about the INSTRUMENT.** Six chained crate pairs in the
  `tower`/`http-body` vein, stock HEAD engine (rust already emits `dispatchesOn` for keys it cannot
  answer, so no prototype was needed): 102 of 2,637 analyzed functions (3.87%) dispatch on a key nothing
  answers and still read pure. **The same census on java gives 5.56% where java's measured A/B cost is
  0.87% — the census overstates the rule by 6.4×.** So it is an upper bound, and the only defensible
  cross-engine claim is like-for-like: rust (3.87%) is CHEAPER than java (5.56%) on the identical
  instrument, not the expensive outlier the ⟨0.39⟩ paragraph predicted. `tower` alone carries 98 rows
  dispatching on `tower_service#Service::call`, every one `inferred: []`, while `tower-service` publishes
  zero union entries — R533's NARROW case, live.

- **R533 (open in java and swift; licensed by §4's defining rule at `SPEC.md:4299` — no ⟨0.40⟩ rung exists) is PRICED on java, and it comes in at one third of the precedent that
  was declined.** Nine chained JVM library pairs, 48,116 analyzed functions, chained via `CANDOR_DEPS`
  and differenced with `bin/corpus-ab.py`: the broad form costs **0.87% of analyzed functions with ZERO
  effect losses**, against the **2.60%** in-crate hedge ⟨0.39⟩ declined and the **2.1%** this same form
  measured in July at ⟨0.23⟩. The narrow form is a strict subset of that. No clause is drafted — rust and
  swift are still owed, and the row's "DO NOT DRAFT IT YET" stands.

- **SPEC §2's cross-package interface dispatch clause asserted the INVERSE of four-way behaviour
  (SOUNDNESS R546).** It read *"the silent-pure form of this miss was candor-ts-specific; the other
  engines already fall to a disclosed `Unknown` here"*. Measured at HEAD on PART 92's
  `c9_consumer_zero_union`: candor-ts is the ONLY engine that discloses; java, rust and swift all read
  `unknown=False invisible=∅`. Corrected in place rather than deleted, and the MUST-ledger entry
  re-anchored by re-reading the clause against its part. This was the sentence a reader would have used
  to conclude the case needed no clause.
- **PART 92 gains `c10_unchained_direct` — the control `c9` never had (SOUNDNESS R548).** `c5_unchained`
  pins "unchained discloses via `invisible`" for a consumer that calls a FREE FUNCTION; `c9` tests a
  consumer that dispatches DIRECTLY on the value. Nothing pinned the direct shape UNCHAINED, so half the
  claim was assumed. swift alone fails it — its consumer row goes ABSENT, an affirmative purity claim —
  while java, rust and ts disclose. Declared in the arm-keyed XFAIL table against R548 and calibrated
  both directions in the same commit.
- **SOUNDNESS R547** — the silence at a foreign-abstraction dispatch is permitted by SPEC §4 only if
  documented as a named miss (§7 item 7), and java and swift document nothing. candor-rust DOES
  (`README.md:181`) and is not in the row; ts flags and owes nothing.

- **The cardinal-sin count is now a gated command** — `scripts/sin-direction.py` (R771). Every OPEN row
  declares `DIR=SILENT`, `DIR=NOTSILENT` or `DIR=UNSETTLED` at the end of its status cell, and
  `doc-gates.sh` fails when one does not; the count had previously cost two failed automated attempts
  (which read 19 and 11) and a manual read of 126 rows (48). `doc-gates.sh` now also counts the gates it
  ran instead of printing a literal (R772), and `scripts/porting-queue.py` (R777) lists closed classes
  nobody recorded asking of the other engines.
- **Conformance, PART 81/82 (candor-ts R782/R785, `d8f5d25`)**: four gate cells move count:1 -> count:2
  on purpose, because `<module>` now inherits class-definition-time effects; each is paired with a `-fns`
  cell naming the violating units, and a CROSS-LAYER cell (`deny Fs src.domain` over a decorator exported
  from `infra`) is added, falsified red on `fc5007e` and green on `d8f5d25`. The shared helper
  `ckgatefns` lives in the suite's setup so `part.sh` can run either part alone.
- **Rows R756–R816** filed or closed this cycle: the LIST-vs-RULE sweep across all four engines (R786–R809),
  its fixes (R786–R789 swift, R794/R795/R799 java, R800/R801/R782/R785 ts, R806–R809 rust), and the
  residue the fixes named (R810–R816).
- `scripts/sha-citations.py`: its selftest fixture repo no longer inherits the user's global git signing
  config, which had made its commits fail silently and the shallow-clone case run against an empty repo.
- **Rows R817–R830, from the v0.39.3 release reviews.** R817/R818 are spec text gaps (no bind/listen
  sentence; ⟨0.39⟩ mis-cited as the zero-implementor licence, which is §4's `:4299`). R718's regression
  (an owned value carrying a borrow lost its drop charge) was found by a release reviewer and fixed in
  candor-rust `8246316`. R794's java fix regressed zero-argument query terminals against 0.39.2; the
  follow-ups R819 (`49d61cd`) and R824 (`5f695f9`) closed what they measured, R822/R823 were shown
  disclosed, and **R825** records that the model under all three fails OPEN — being restructured, not
  patched a fourth time. R826/R827 are two swift regressions against 0.39.2 found by the panel;
  R828–R830 are pre-existing rust-scan silences it measured in both arms.

Register at this writing: 727 rows, 162 open — run `scripts/soundness-status.py` rather than quote this.

## [0.39.2] — 2026-09-22

- **SOUNDNESS register: R544.** The umbrella's `release-preflight.sh` [10] reported a verifiably-pushed
  commit as `NOT PUSHED` — the sibling copy of R505, fixed in `ci-watch.sh` and never ported. Register at
  455 rows, 54 open.

- **PART 55 gains a `deny-unknown-alias` shape — and it found a cardinal sin that had SHIPPED (SOUNDNESS
  R525), plus a second engine (R526).** Every one of the matrix's eleven `Unknown[…]` shapes named a
  BUILTIN reason class, so every arm resolved its filter from a table compiled into the engine and no arm
  had ever needed the project's `.candor/config`. The whole ⟨0.19⟩ alias class was unreachable. In
  candor-scan 0.39.0 the ⟨0.29⟩/⟨0.30⟩ peek parsed the policy alias-LESS while the gate parsed it with the
  vocabulary, so adding an unrelated `deny Unknown[<alias>]` beside `deny Net` took a real violation from
  exit 2 to **exit 0** and erased `outOfScope`/`scannedUnder` entirely. Of 1,593 registry crates, 56 flip
  exit 0 → exit 2 under the fix.

  The new shape aliases to the class the row above names DIRECTLY (`corp = unresolved` against
  `Unknown[unresolved]`), so it cannot pass by hedging, and it is **calibrated**: run against the pre-fix
  binary it reports the exact disagreement.

- **PART 55 gains PART 92's `XFAIL` table**, because the new shape also found `(java,
  deny-unknown-alias)` — exit 2 with an EMPTY `outOfScope`, the same root cause failing in the safe
  direction. A passing xfail is a FAILURE (calibrated by declaring one on a cell that already agrees), and
  every entry names a row. The bar for a line is that the divergence FAILS CLOSED: candor-rust's arm
  exited 0 and got a fix, not an exception.

- **`scripts/check_soundness_tables.py` was VACUOUS against a doubled leading pipe (R524's filing).**
  `|| R524 …` renders as a row with an empty first cell, shifting every column right — the exact
  corruption the cell-count property exists to catch — and `ROW_RE` matched neither the orphan scan nor
  the cell-count loop, so the file printed `OK` over a six-cell row in a five-column table. Rows are now
  identified by their ID in the first NON-EMPTY cell; calibrated against four malformations.


- **⟨0.24⟩ CLARIFIED (SOUNDNESS R444) — an engine may not name an owner it has not verified.** No new
  rung: the contract already answered. ⟨0.24⟩ reserves the dot-free `dispatch:` detail for a dispatch
  whose owner the engine could not form, and `<owner-type>.<member>` is normative — so the DOTTED form
  asserts that the owner declares the member. Picking a supertype off a list without checking does not
  produce an imprecise detail, it produces a FALSE one, and a consumer joining on that key joins on a
  name nothing answers for. Spec text only; no engine behaviour moves and no floor changes.

## [0.39.0] — 2026-09-20

- **⟨0.39⟩ ALSO ADMITS `macro:` AS A SIXTH §4 REASON KIND.** It was absorbed by §6.2's catch-all, so consumers
  classified it `unresolved` — the right answer, reached **by accident** — while any producer emitting it
  was non-conforming. A kind carried on **9,290 entries across 330 of 1,608 crates (20.5%)**, candor-rust's
  fifth-largest, is not "unrecognized", and leaning on the residual to absorb it means the vocabulary no
  longer describes what engines emit. It names what the other five cannot: a body that EXISTS, is
  in-language, and is unreadable without running a compile-time expander — improvable in principle, by an
  expander the analyser declines to run. **Its class stays `unresolved`, so this rung moves NO verdict by
  construction**; a `macro` filter class was considered and REFUSED, because it would withdraw these rows
  from `unresolved` and break every gate written with the broad filter (R270: 30 crates). Pinned by PART
  10's CANON plus a purpose-built `macrohidden` fixture that must carry the kind ON THE CALLER, calibrated
  by removing the macro and confirming the part goes red. SOUNDNESS R489.

- **⟨0.39⟩ THE CHAINED-DISPATCH UNION.** A chained consumer's inherited signature MUST carry the effects
  of every implementor visible to it — its own and any chained report's. Closes a toggle that ran the
  wrong way: a library whose public abstraction had ZERO implementors gave a consumer a disclosed
  `Unknown`, and adding ONE PURE implementor silently certified the consumer pure, so adding a pure
  implementation REMOVED a disclosure from everyone downstream. Measured live on `ratatui`, where
  `deny Ipc` and `pure` both exit 0 over a function that performs `Ipc`. Three inseparable obligations:
  producers name the dispatched member (`dispatchesOn`) transitively and **even on otherwise-pure rows**
  (a deliberate exception to §2 rule 3's "reports omit pure functions"); a package implementing a
  FOREIGN abstraction emits its `interfaceUnion` entry under the abstraction's OWNING package; the
  consumer join unions per key. **`interfaceUnion` is no longer gated** — this is the floor rung the
  ⟨0.23⟩ paragraph was waiting for. Priced over 1,608 crates before the clause was written: producer
  side is wire bytes and no verdict change; consumer verdicts move for **46 crates (2.86%) — roughly one in thirty-five** — and only by
  ADDING a real effect, fail-closed. *The first pricing said 0.8% and was wrong: its census excluded ~70
  trait leaf names §4 forbids excluding.* **A gate that passed on 0.38 can exit 1 on identical bytes.**. SOUNDNESS R475.

## [0.38.3] — 2026-09-16

- **PART 90 — the FOLD-ELEMENT differential, four-way.** A closure parameter that IS the element of a
  collection carries that element's effects. No new SPEC clause — ⟨0.21⟩ already supplies the contract —
  but the defect (R349) was live in TWO engines at once and neither engine's fix was the one its own row
  prescribed. Its `f1short`/`f2named` pair is the point: R349's filed remedy would have passed the named
  spelling and left the shorthand one a live cardinal sin. java and ts were reported clean BY INSPECTION;
  this part measured them (24/24 four-way, first run). Calibrated — `CANDOR_PROBE_FAULT=1` reddens all four.
- `SOUNDNESS.md`: **R390, R415, R432, R439, R441–R454** filed and/or closed. Highlights: R451 (a method
  chain attributed to the base type — `tokio_postgres::Client::cancel_query` opened a TCP connection and
  read pure), R452 (a typed call resolving to no unit, dropped with no `Unknown` at all), R390 (a Bonjour
  app told by `privacy-manifest --verify` that it needed no `NSLocalNetworkUsageDescription`).

## [0.38.2] — 2026-09-15

- No SPEC text change — the spec version stays **0.38** and this is a patch cut.
- `SOUNDNESS.md`: **R439 CLOSED** (candor-ts condition-map imports resolved one arm silently). The row
  records that the remedy originally filed with it was wrong — it planned to disclose via `unanalyzed`,
  but both arm files ARE analyzed, so the defect was a missing call edge — and that the sibling
  value-read route was measured with a control rather than assumed.

## [0.38.0] — 2026-09-14

### Added

- **⟨0.38⟩ — A CONDITIONAL BINDING RESOLVES TO THE UNION OF ITS ARMS**, exactly as a conditional
  definition does, with **PART 89** pinning it on the two engines that have such a construct (rust
  `#[cfg]`, swift `#if`; java and ts are declared exclusions). It WITHDRAWS ⟨0.36⟩'s permission to hedge
  that shape to `{Unknown}` — a permission that contradicted the clause it was written under, three
  paragraphs above it, where this document already establishes that `{Unknown}` alone is not conformant
  for an arm set. Ruled 2026-09-12. The ruling's premise, that the engines already did this, was
  measured FALSE on both of them.
- **PART 89 corrected the clause on its first run**, which is the argument for writing controls with the
  defect arms: the clause said the union carries NO surface and MUST be incomplete, and an engine
  certified a fixture whose two arms reach the SAME literal — rightly, since the reach is that literal
  in every configuration. The clause is now scoped to the real hazard, arms whose destinations DIFFER.

## [0.37.0] — 2026-09-13

### ⟨0.37⟩ — THE STAT-LOCATOR RUNG (NON-ADDITIVE)

**A call's LOCATOR may arrive as an ARGUMENT or as the RECEIVER, and both are the call's own.** §2 gains
the clause; PART 88 (`conformance/gen_stat_locator.py`) pins it four-way. ⟨0.29⟩ said the surface is read
from the position that NAMES the locator and never said where that position may be — all four engines
read it as "an argument", so a path-stat invoked on its path was SILENT and a benign sibling literal
certified a caller-controlled path while the run printed *"nothing hidden"*.

**UPGRADING RAISES REFUSALS, in one direction only.** A tree that passed `allow Fs …` under ⟨0.36⟩ can
exit 1 under ⟨0.37⟩ with no code change on either side of the gate. A verdict can go 0 → 1 and never
1 → 0, so an upgrade can cost you a green gate and can never quietly hand you one. The effect was always
there and always unreported; the remedy is the finding itself.

Two counterparts ship with it and must be read together: a call on an ALREADY-OPENED HANDLE has no
locator of its own and MUST NOT be marked, and *DETERMINED* is a property of the VALUE, not of the syntax.
PART 88 carries both as over-charge controls rather than afterthoughts — and the determined-locator
control caught SOUNDNESS R416 on its FIRST execution, in two engines.

### Also
- **PART 88 is probe-covered**, with its fault at the FIXTURE rather than the comparison (`COVERED_FLOOR`
  8 → 9). Registering it is what the suite demanded: a property nobody has seen fail is untested.
- **R411 — the masking differentials pinned the arm that WORKS.** PART 12 and `gen_masking.py` both built
  their masked path INLINE, the one shape every engine's construction branch already marks, so both were
  green while java's Fs surface was live-broken. New arms hand the write the PARAMETER itself; proven to
  discriminate against the real pre-R409 jar (`fs_param java m→0 c→0 [EVASION]` while the old cell reads
  `[ok]`, same jar, same run).
- **One owner for the fixture-tree writers** — nine near-copies across three generators down to three
  shared writers in `gen_differential.py`, proven byte-identical over 484 generated files.
- **`reanchor_banner.py`** moves the Contents banner's ledger sha after a floor bump and refuses anything
  ambiguous. A review showed the first cut could LAUNDER a conformance classification onto an unrelated
  statement; it now verifies BOTH ends against the previous revision.
- **Two register rows corrected from overstated closures.** R414 said "CLOSED four-way" while swift's
  `Files` receiver shape is silent on 11 of 12 verbs (R418); R409's fix commit was titled "the last
  masking bypass in the reference engine" while the String-operand tail is open (R421). In both cases the
  closure was written from the arms that PASSED and inherited the fixture's boundary rather than the
  class's. **A CLOSED row must name the spellings its pin does not express.**


## [0.36.2] — 2026-09-12

- **`lean/check.sh` exits 3, not 2, when the lean toolchain is absent — SOUNDNESS R389.** An unrunnable
  gate was reading as a FAILING one, which is the third spelling of a class `gate-run.sh` already handles
  twice (an unexpandable `${{ }}` expression; a missing interpreter). Exit 3 is the self-skip convention
  that file states and candor-rust's strace gates adopted on 2026-08-31, so the verdict becomes
  INCOMPLETE — never green over an unrun gate, and never red for a toolchain this box does not have.


## [0.36.1] — 2026-09-11

- **The SPEC did not move; the REGISTER did.** `SPEC.md` is byte-identical to v0.36 — that is why this
  is a patch — but `SOUNDNESS.md` gained nineteen rows this cycle (R370–R388), of which the load-bearing
  ones are five closed GATE BYPASSES: an `allow Net <host>`, `allow Fs <path>` or `allow Db <table>` rule
  that was returning **exit 0** over a destination decided at runtime now fails closed. See the
  candor-rust and candor-swift changelogs for the engine behaviour; this repo carries the evidence.

- **Two rows in the register were corrected against measurement rather than edited away.** R369 claimed
  the type route "loses both arms"; it reports the last-written one, and the total loss it described was
  a different defect (R213) its control could not separate. R383 recorded the sqlite3 masking gap as
  "real but not live", measured on an isolated function — the vein's actual shape is a benign *sibling*
  literal, and it was live (R386). Both original sentences are preserved struck-through, because a row
  that hides its own mistake is worth less than one that shows it.

- **Still open and stated here so the register is not read as complete:** R372 (a cfg-duplicated alias
  used as a TYPE still resolves by source order — a first fix measured *worse* than the defect and was
  reverted), R387 (swift `FileManager.url(for:…, create: true)`, the fourth site of the masking class,
  whose fix needs its over-mask priced first), and the PICK/HEDGE/UNION ruling owed on ⟨0.36⟩'s two
  contradictory sentences.


## [0.36.0] — 2026-09-09

- **⟨0.36⟩ floor declared across all seven engines** (`bin/spec-bump.sh 0.36`), in its own commit per
  repo so the contract axis stays revertible on its own. candor-java carries no engine change in this
  release — its `SPEC_VERSION` constant IS the change, and as the reference engine SPEC §1 requires it
  to declare a new rung first.

- **⟨0.36⟩: the cfg-arm union clause becomes a RUNG, its escape hatch is corrected, and its scope is
  stated.** The clause landed 2026-09-05 described as a clarification; a release review established it is
  a MINOR — a conformant engine became non-conformant on a [TIER 1] part through a text-only change — so
  §8 and the Contents additivity narrative now carry ⟨0.36⟩. **It is the first rung that flips BOTH ways:**
  `deny <Effect> <fn>` can go exit 0 → 1 as the arms' effects appear, and `deny Unknown[dispatch]` can go
  exit 1 → 0 as the hedge it was catching goes away. A gate going GREEN across an upgrade is new.
  Two corrections came with it. The clause ended "an engine that cannot compute the union may still answer
  `Unknown`, since over-disclosure is always allowed" — which contradicts §4.0 written above it, where
  `{Unknown}` is **not** ⊤: answering it in place of determined effects WITHDRAWS them from the set, so
  `deny Fs` stops firing on a call that reaches `Fs`. PART 10 always had this right (it accepts a hedge
  ALONGSIDE the union and fails `{Unknown}` alone); the sentence now says the same. And the clause is
  scoped to DEFINITIONS: a cfg-gated `use … as X` naming two different definitions is SOUNDNESS R287,
  ruled at this cut (the union is the right answer) but deferred to its own rung, because no row pins it.

- **`check_soundness_tables.py` now also checks CELL COUNT — SOUNDNESS R343.** `SOUNDNESS.md` is
  consumed BY COLUMN, and a row containing an unescaped pipe inside a cell (`|h|`, `matches!(a | b)`,
  `|| path.ends_with(..)`) splits it and shifts every column after it one to the right. Nothing errors
  and the table still draws, so it is invisible from the rendered page and fatal to anything indexing
  by position — including the stale-status audit that reads column 3. **22 of 275 rows were malformed**:
  sixteen plain code-span pipes, five with an EXTRA remedy cell appended over time as a new COLUMN
  rather than as more text, and one with no trailing pipe at all, counting as four columns in a
  five-column table since 2026-09-04.

  The check went into the EXISTING script rather than a new one — two tools answering "is the register
  well-formed" is the shape this register keeps recording. The contiguity check that was already there
  is untouched and still runs first: its docstring's warning that "pipe counts were never the failure"
  is about RENDERING and remains true; cell count is a second, independent property about READING, and
  a row that does not render has no cells to count. Each row is checked against the header of the table
  it is IN — the file has five tables with different widths, and an audit that assumed one produced 44
  false positives.

- **conformance PART 4n: the fixtures move below the header — SOUNDNESS R226 closed.** `part.sh` slices
  `run.sh` at the printed `[id]` markers, so anything a part builds ABOVE its own header belongs to the
  PREVIOUS slice. PART 4n built its three extension reports up there, so `part.sh 4n` alone created no
  `$W/ext` and the part's own rows fired three FAILs and a DIVERGE against healthy engines — a false red
  in the direction that reads as an engine defect, which is the expensive direction to be wrong in.

- **Conformance PART 10: the ambiguity fixture is re-pointed to a genuine ambiguity, and the part gains
  the UNION discriminator no row in this suite had.** The old `vocab` fixture was a `#[cfg]` twin, and
  the comment above it called that shape "genuinely ambiguous" — the only place in the family where the
  kind was bound to conditional compilation. It is now two separately-written `helper` definitions in two
  modules, which still owes `ambiguous:` under the clarified §4 and is asserted on the CALLER rather than
  anywhere in the report. Beside it, `armsunion`/`armsswap`: one definition, two `#[cfg]` arms carrying
  DIFFERENT effects (Fs vs Exec), in both source orders. Same-effect arms cannot separate a UNION from a
  PICK, which is why nothing caught this before. **These two rows WERE red against candor-rust `cc05b8c` when this
  entry was written, deliberately** — the clause landed before the port. **They are GREEN as of
  candor-rust `7dfe710`, which carries SOUNDNESS R222's `by_leaf` dedup; the dedup is no longer
  withheld.** That engine commit is on `main` and ships in this release, and a reader of the sentence
  as first written would have believed the suite was knowingly red and the fix held back. The DIVERGE
  text says so, so a red PART 10 is not
  read as an engine defect. Also fixed: PART 10 built its fixtures ABOVE its own `[10]` header, so
  `part.sh 10` never created them and reported a FALSE RED against a healthy engine.

- **SPEC §4: several bodies under ONE qualified name are one definition, and resolve to the UNION of
  their effects — `ambiguous:` is reserved for two DISTINCT definitions.** §4's kind was defined by an
  unformable owner since ⟨0.24⟩ and said nothing about which source shapes meet that condition, so the
  binding of `ambiguous:` to conditional-compilation arms lived only in conformance PART 10's fixture
  and the comment above it. SOUNDNESS R222/R129 measured candor-rust hedging there — `['Unknown']` on a
  call whose arms it had already analysed, 8,710 of 19,607 `unknownWhy` entries in a 1,062-report
  census. A clarification, not a new requirement: the union, the ban on picking an arm and the ban on
  dropping the name are ⟨0.25⟩'s and ⟨0.21⟩'s already. The MUST ledger moves 529 → 530 because the rule
  kernel is a new normative STATEMENT, classified `PART 10` — not because an obligation was added.

- **SPEC §2 `invisible`: say that it arms no policy form BY DESIGN.** The field was already
  documented as "not a purity claim", and the same clause already offers the stronger `Unknown`
  posture for an engine that wants such a call to gate — but nothing said the non-arming was
  deliberate, so SOUNDNESS R133 measured it and asked whether it was a defect. It is not: `invisible`
  is a COVERAGE disclosure, and the ⟨0.21⟩ `unanalyzed` manifest is where an uncovered scan reaches a
  verdict. Documentation only — no requirement added, MUST ledger unchanged at 529 statements.

## [0.35.0] — 2026-09-03

- **`scripts/check_agents_vocabulary.py` — a CI gate that derives the effect vocabulary from SPEC §1 and
  checks every sibling's `AGENTS.md`/`README.md` copy and every embedded `--agents` contract against it
  (SOUNDNESS R155: `Llm` was missing from every agent-facing copy, and the old drift gate pinned the
  copies to EACH OTHER, so they drifted together). Wired into `conformance.yml` with sibling checkouts.
- **Five findings from the 2026-08-30 four-agent review panel on ⟨0.34⟩, closed in conformance/run.sh,
  SPEC.md and SOUNDNESS.md — no spec-version change, all conformance/documentation hardening.**
  - **PART 84's remedy leg had no teeth.** Its `--policy`-names-a-remedy check was `*[Pp]olicy*` — a bare
    substring test that passes on the FLAG'S OWN NAME being echoed back (`unknown flag \`--policy\``
    contains "policy"), so an engine that never wrote a remedy sentence at all could still pass. Now
    strips the literal `--policy` token first and requires "polic" to still appear in what remains — a
    message that only ever said the word as part of the flag has nothing left to match. Falsified against
    a real pre-fix state on both sides: candor-swift `73a2417^` (`path`/`tour` printed the bare
    "unknown flag" shape) reddens, `73a2417` (already committed locally) greens; candor-rust's `diff`/
    `rewire` — unfixed as of this writing — currently redden live, which is the row doing its job, not a
    false alarm.
  - **`conformance/part.sh 85` could not run PART 85** — `P85: unbound variable`. PART 84 prints only an
    opening `[84]` header with no closing `PART 84 —` verdict, so `part.sh`'s "a header-only part owns
    everything up to the next marker" rule swallowed PART 85's own fixture setup (which precedes PART
    85's `[85]` header) into PART 84's slice. Gave PART 84 the closing marker every other TIER-1 part
    already has; `part.sh 85` now runs standalone and `part.sh --check` still resolves all slices to
    exactly one part.
  - **PART 80's header comment was stale in the good direction.** It said candor-rust and candor-swift had
    not yet ported the whitespace-tolerant `spec`-ladder parse; both now have (candor-rust `7401af9`,
    candor-swift's ⟨0.34⟩ CHANGELOG entry) and the row itself already reads `ws=PASS` on all four engines
    — it is probed live, never hard-coded, so the row was never wrong, only the prose above it. Corrected
    to record both the original measurement and the close, dated.
  - **`peek-classpath` had no SPEC clause.** candor-java's declared peek classpath (`--peek-classpath`,
    its `.candor/config` key, `CANDOR_PEEK_CLASSPATH`) is a §3.3.1 INPUT the moment it is declared — a
    sink writing over it once destroyed a real dependency jar at exit 0 (fixed `9a17c4c`) — and nothing
    pinned that cross-engine. Written as an addition to §3.3.1(3)'s open input list, explicitly NOT a
    four-way MUST: rust/ts/swift derive their peek's file set from the project's own manifest and have no
    externally-declared classpath to protect, so a row demanding the same behaviour of all four would be
    vacuous for three of them. New conformance PART 86 pins it candor-java-scoped, the same shape PART 81
    already uses for a mechanism only one engine has; falsified against candor-java `dc1f934` (immediately
    pre-fix): the flag spelling wrote a 576-byte report over a 909-byte dependency jar (MD5 moved) at exit
    0, where HEAD refuses at exit 2 with the jar byte-identical.
  - **SOUNDNESS.md's R21 row had 8 columns where every other row has 6** — an unprotected literal pipe
    inside a code span (`` `\|\| true` ``; a code span does not apply backslash escapes, so the raw `|`
    characters split the table row). Reworded to describe the shell idiom without a literal pipe, pointing
    at SOUNDNESS-LOG.md's 2026-07-09 entry for the exact `|| true` spelling.

- **⟨0.35⟩ — the rung this release cuts. SPEC §4 gains *"A NON-EMPTY CANDIDATE SET IS NOT A COMPLETE ONE"*:**
  at a dispatch site whose visible implementor set includes a **compiler-synthesised or structural
  implementor** — a lambda or closure coerced to an interface/protocol, a method reference, an object
  literal that satisfies a shape structurally — the CALLING function must either carry that implementor's
  own effects or disclose `Unknown` with `unresolved: true` and an `unknownWhy` of kind
  `callback:`/`dispatch:`; it must never resolve silently to the candidates it happened to see. The clause
  binds implementors that ARE visible to resolution and are treated as the whole set; it does NOT reach
  code the scan never opened, which is §2's file-set and `excluded`/`peeked` machinery and answers a
  different question. **PART 87** (tier 1) is where it is pinned, and here is what that is worth TODAY,
  stated per engine rather than as a headline: **candor-java** — instance, static, inherited and
  method-reference field bindings, zero and one implementor each, all GREEN, with an over-charge control
  per shape; the fifth arm, a method reference passed as an ARGUMENT to a JDK higher-order function
  (`ifPresent(Runnable::run)`), was RED when it was written — a published cardinal sin in the reference
  engine (SOUNDNESS **R179**) — and went GREEN the same day on candor-java `c97e1e4`, which discloses it
  as branch (b) with `direct: ['Unknown']`. **candor-ts** — the structural object-literal route, both arms GREEN, with its own
  over-charge control. **candor-swift** — GREEN on all four fixture families: the clause's own toggle on a
  visible-effect conformer takes branch (a) in both arms, a calibration proves branch (b) fires on a
  genuinely incomplete candidate set, a §2 control pins that an INHERITED `Unknown` carries no
  `unknownWhy` while its source does, and an over-charge control holds the other direction. (R180's
  premise was withdrawn — see the PART 87 entry below.)
  **candor-rust** — exempt BY CONSTRUCTION, not unported: it resolves local-trait dispatch as a UNION over
  every visible impl, so an added implementor cannot flip a disclosure into silence, and `impl Fn` is
  impossible on stable, so the defining toggle cannot be built (SOUNDNESS **R72**, three executed attempts,
  all negative). So: the clause is pinned on three engines and, as of `c97e1e4` (java) and `39ad496`
  (swift), GREEN on all three — 24 rows, `-> MATCH`, measured with every engine tree clean. It was not
  green when this entry was first written, and the part's rows, not this sentence, are what say so. Opened in `047363a`; the ts arm and the declared-coverage ledger classification landed
  in `da04869`; the method-reference arm, the swift arm and the ts over-charge control in this release.
- **PART 87 was then hardened four times before it was trusted, and each time the defect was in the
  instrument, not an engine.** `08e557c`: the part and its checker (`cha_completeness_check.py`) could not
  FAIL on a hedging engine — a mutation gate now proves the checker still reddens (replace `verdict()` with
  `return True` → exactly 7 rows red). `56b019a`: it pinned one spelling of the property it asserts.
  `4c89751`: its declared controls named a directory nothing built. `4ebffa5`: its three over-charge
  controls passed over a fixture that never compiled — a liveness guard now diverges loudly when `javac`
  produces no classes or the engine writes no report, rather than judging an absent output as clean.
- **PART 87 pinned two of the three spellings the clause names, on two of four engines, with no
  over-charge control on one of them — a FIFTH hardening round, from the 0.35.0 release panel's spec
  lens.** Three changes, and two of the new arms are committed RED on purpose.
  - **A METHOD-REFERENCE arm, in two forms.** §4 ⟨0.35⟩ says the property reproduces through "a stored
    lambda, a method reference, and … a method-bearing object literal"; the java arms were lambda-only
    and the ts arm carries the object literal, so the one spelling with no arm at all was the method
    reference. `mrefstore` (`this.task = s::write; task.run()`) is the clause's own toggle in
    method-reference form and is GREEN: candor-java HEAD charges `Fs` at both implementor counts, while
    the PUBLISHED 0.34.0 jar discloses at zero and reports the caller **ABSENT** at one — falsified
    against a frozen artifact. `mrefhof` (`Optional.ofNullable(task).ifPresent(Runnable::run)`) was committed
    RED: `Widget.fireRef` absent from `functions[]` on candor-java HEAD **and** on published 0.34.0, at
    both counts, while `ifPresent(r -> r.run())` one line over was disclosed — **SOUNDNESS R179**, a
    published cardinal sin in the reference engine. It ran RED rather than being skipped, because a
    skipped row is unfalsifiable in the direction that matters (PART 39 / PART 37(e)) and a FIXABLE
    silent under-report gets gated, never booked as a residual. **CLOSED the same day, candor-java
    `c97e1e4`**: `Widget.fireRef` now carries `Unknown` + `unresolved: true` +
    `callback:java.lang.Runnable.run` with `direct: ['Unknown']` — branch (b), a genuine source, so
    `deny Unknown app.Widget.fireRef` goes 0 → 1. The arm is probed live and was never hard-coded to
    RED, so the row was never wrong; only prose could have gone stale, so both the original measurement
    and the close are recorded (the PART 80 precedent in this same section).
  - **A swift arm that RUNS, replacing an `exempt` label drawn around the trigger — and the FIRST arm
    written for it was WRONG, withdrawn the same day.** The old declaration said swift was "measured
    exempt from THIS toggle", which is true and was the wrong question. The replacement asked for a SPEC
    VIOLATION: it read ⟨0.35⟩(b)'s third conjunct (an `unknownWhy` of kind `callback:`/`dispatch:`) off
    `Widget.fire` over a closure-carrying-conformer fixture. MEASURED on candor-swift `39ad496`, that
    caller has `direct: []` and `calls: [ClosureTask.go, Repaint.go]` — it RESOLVED the dispatch, to both
    conformers, and its `Unknown` is purely INHERITED from `ClosureTask.go`, which is the real source and
    does carry `dispatch:ClosureTask.f`. **SPEC.md:1381** (`unknownWhy` is *"REQUIRED when this fn
    introduces `Unknown` DIRECTLY (a source); absent if purely inherited"*, restated SPEC.md:4855 and in
    §3.1's `blindspots` definition) forbids the field there, so the arm could only have gone green on an
    engine that broke §2 — and `blindspots`, whose job is separating the few real sources from the smear,
    is what "fixing" it would have broken. The transferable error: the row read `unresolved: true` +
    no `unknownWhy` as an incomplete disclosure without asking whether the caller was the SOURCE.
    `unresolved: true` says there is a hole in the entry's reach; `direct` says whether it is this unit's
    hole. **SOUNDNESS R180's premise is therefore withdrawn** — candor-swift's own
    `ChaCompletenessDisclosureProcessTests` (`33e0343`) pins the correct behaviour so a future "fix" reds
    a test. Four swift fixture families now run, all GREEN, each naming its branch: `sw-vis-{zero,one}` —
    the clause's OWN toggle on a conformer with a VISIBLE concrete effect, branch **(a)**, `Widget.fire`
    and `Widget.fireIfLet` carrying `['Fs']` in both arms with `calls` growing as a UNION, ABSENCE=FAIL;
    `sw-calib` — the CALIBRATION, a protocol requirement satisfied by an inherited superclass method, so
    the candidate set is genuinely incomplete and the engine must take branch **(b)**: `['Unknown']`,
    `unresolved: true`, `unknownWhy: [dispatch:Task.go]` **and** `direct: ['Unknown']`, which is what
    licenses the reason (without this row the branch-(a) arms are evidence about nothing — an engine that
    answered `Fs` to everything would pass them); `sw-proto-{zero,one}` — the **§2 CONTROL** built from
    the fixture the withdrawn arm got wrong, failing in BOTH directions (a reason appearing on the
    inheriting caller, or the reason vanishing from the source that owes it); `sw-pure` — the
    over-charge control, with a `beacon` liveness anchor because with only a pure conformer the caller is
    legitimately absent.
  - **The java and ts arms were audited for the same misapplication and are clean.** Stated per arm,
    because "we checked" is not a measurement: on HEAD every java arm and both ts arms read branch
    **(a)** — `app.Widget.fire` / `Sub.fire` / `invoke` carry `Fs`, with `direct: []` (effects inherited
    from the lambda or `<structural>` unit, which §2's rule does not restrict — it restricts
    `unknownWhy`, not effects). The only cells that read (b)'s conjunct at all are the PUBLISHED-0.34.0
    falsification cells, where `app.Widget.fire` has `direct: ['Unknown']` and
    `unknownWhy: ['callback:java.lang.Runnable.run']` — a genuine source, §2-compliant. The
    misapplication was swift-only.
  - **`cha_completeness_check.py:74` is left as it is, deliberately, and the reasoning is recorded rather
    than left to be rediscovered.** It encodes branch (a) as *the named concrete effect appears*, so a
    candidate set that WAS completed but whose implementor's own effect is itself `Unknown` fails (a),
    falls to (b), and demands the field §2 forbids — the two branches are jointly unsatisfiable for that
    shape. It is NOT fixed by loosening (a) to "the implementor's own effects, whatever they are": that
    accepts a caller carrying the WRONG effect name, and accepts an inherited `Unknown` with no reason
    anywhere in the chain — route (b) with its disclosure deleted, which is the cardinal-sin direction,
    inside the checker built to catch it. It is not fixed at all because no arm needs it: the branch-(a)
    arms use a conformer with a concrete effect, and the inherited-Unknown shape is judged by the §2
    control's own reader. The residual is an OVER-STRICT shared checker on one shape — it fails toward
    telling you, which is the safe direction.
  - **A ts OVER-CHARGE control (`ts-pure`), mirroring java's three.** Without it, a candor-ts fix that
    hedged every object-literal dispatch into `Unknown` + `unresolved: true` passes both ts arms (their
    disjunction accepts route (b) unconditionally) and nothing in the part says so — on the engine whose
    structural typing makes blanket hedging the cheapest wrong fix available. Its liveness anchor is a
    plain `fs.writeFileSync` beacon, NOT java's `Repaint`: MEASURED, candor-ts does not charge a
    static-field write, so `Repaint.go` is pure and absent, and copying java's anchor would have made
    the control vacuous on the day it was written.
  - `# ENGINES:` now reads `java ts swift` with rust's exemption-by-construction (SOUNDNESS R72) stated
    in full; `# CONTROLS:` gains `ts-pure`. `part_declarations.py` and `part.sh --check` pass.
    Measured with `conformance/part.sh 87` with **all four engine trees clean and committed**
    (candor-rust `7ac50f2`, candor-java `5dae0ca`, candor-ts `12b939a`, candor-swift `39ad496`) — so the
    suite printed no PROVISIONAL qualifier and the result is about what those engines ship: **24 rows,
    all OK, `-> MATCH`**. java 10 (five shapes × two arms) + 3 over-charge controls; ts 2 + 1 control;
    swift 4 toggle + calibration + 2 §2 controls + 1 over-charge control. The four
    `skip-ratchet: baseline tally key(s) missing` lines a filtered part-87 run prints are PRE-EXISTING
    and filter-induced — A/B'd against an unmodified `run.sh` with the same filter and the same engine
    trees, byte-identical — because the skip-ratchet block sits inside PART 87's slice and PART 40's
    tallies are never in a filtered log.
- **`scripts/check_soundness_tables.py` is a CI gate: every SOUNDNESS row must render as a table row.**
  Measured with a GFM lexer, **32 rows** — the entire R108–R133 register plus six older ones — were
  rendering as raw paragraphs, split from their tables by a prose block and three stray blank lines. A
  prior fix had counted PIPES, which were never the failure, and reported success while 26 rows stayed
  orphaned. The gate tests CONTIGUITY, and is proven in both directions: rc 0 on the fixed file, rc 1
  naming all 35 orphans on the pre-fix one (`30d0799`).
- **`conformance/run.sh` now reads the swift build's exit status (SOUNDNESS R149).** It ran
  `swift build` in a subshell, discarded the status, and proceeded on the mere existence of
  `.build/debug/candor-swift` — so a failed build silently measured whatever binary the previous run had
  left. A present-but-unbuildable swift is now a hard FAIL, exit 2, never a skip and never a pass; the
  guard is proven to fire against a non-existent tree (`4b84f2b`).
- **SOUNDNESS.md rows R117–R157 record this round.** Five regressions the wave's own fixes introduced (all
  closed before push), published cardinal sins found and closed in all four engines while fixing them
  (rust R122/R123/R128/R130/R139, swift R125/R130/R135, java R130, ts R130/R137/R138), and the open rows
  that remain. Each row marks what was MEASURED and what was taken on report.
- **SPEC.md's versioning narrative had no ⟨0.35⟩ paragraph, and §8 stopped at 0.30 — so the document's
  own claim that "the changelog lists every rung's contents" was FALSE for five rungs.** Found by the
  0.35.0 release panel's spec lens. Two fixes, both in SPEC.md: the [Versioning policy](SPEC.md#versioning-policy)
  narrative gains its ⟨0.35⟩ paragraph in the same form as ⟨0.30⟩–⟨0.34⟩ — NON-ADDITIVE, fail-closed, and
  the first whose flip comes not from a field but from a caller APPEARING in `functions[]` where it was
  absent, so `deny Unknown` / `deny <Effect> <fn>` / `pure <fn>` can go exit 0 → 1 on identical bytes with
  no upgrade note, because the finding is the remedy; and §8 is BACKFILLED with 0.31, 0.32, 0.33, 0.34 and
  0.35, one entry each, naming the conformance parts that pin each rung. Backfill rather than a
  "see the narrative paragraphs" pointer at §8's head, because only the backfill makes "§8 is
  authoritative" (CHANGELOG.md's own claim, and SPEC.md's) TRUE.
- **The §3.3.1 declared-peek-classpath clause is tagged ⟨0.34⟩ but was written AFTER the `v0.34` spec
  tag — now dated in place.** candor-spec `1969559` (2026-08-31 21:21) is not an ancestor of `v0.34`
  (`2d004b6`, 19:34 the same evening), so the clause and PART 86 first ship here. NOT retagged ⟨0.35⟩,
  and that was checked rather than assumed: its MUST-ledger entry classifies it under **PART 86**, not
  under the ⟨0.35⟩ rung, and it moves no floor and adds no four-way MUST. A dating aside now says so at
  the clause, in the house single-star-italic form for a historical note — which leaves the normative
  text byte-identical, so the MUST ledger neither moved nor needed silencing (529/529, unchanged). The
  reason it matters: a reader dating the behaviour from its marker would conclude the PUBLISHED 0.34.0
  engines implement it, and they do not — candor-java `9a17c4c` ships in this release. §8's new 0.34
  entry carries the same note.
- **The MUST ledger's classification for the versioning block was RE-CONFIRMED, not re-hashed.** The whole
  narrative is one block (`must_ledger.py` extracts at paragraph granularity), so adding the ⟨0.35⟩
  paragraph moved its sha `df8fa25c43ee6913` → `6f4cf68741907c21` and failed the gate, which is the gate
  working as designed. It stays `unenforced`, and the reason now records WHY no row is possible rather than
  only that none exists: each paragraph asserts what an UPGRADE does — a verdict that moves BETWEEN two
  engine versions on identical bytes — and every conformance row measures one build. The remedy is named
  (the "released floor" conformance job already holds a published binary beside HEAD's), so the debt is
  recorded rather than left as a silence. Ledger still 529/529 classified, 12 unenforced.

## [0.34.0] — 2026-08-31

- **UPGRADING FROM 0.33.1 — re-baselining is not review.** ⟨0.34⟩ is NON-ADDITIVE and this wave
  corrects the classifier in BOTH directions. After regenerating a baseline, **diff it against the
  old one**: effects this release REMOVES will never trip any gate, because `gains` and the baseline
  guard alarm only on effects appearing. A scoped `deny` that went quiet needs eyes, not a re-run.
  Full note, with the measured per-engine numbers and the loud-vs-quiet split, is in the
  [umbrella changelog](https://github.com/tombaldwin/candor/blob/main/CHANGELOG.md).

- **⟨0.33⟩ era markers on permanent prior-floor literals.** `release-preflight [2]` hunts the prior
  floor to catch a bump-miss, and a rung's own ladder comparisons (`spec_predates(spec, "0.33")`)
  reference 0.33 FOREVER by design — so [2] could never go green by fixing anything. Those sites now
  carry a `⟨0.33⟩` marker saying the literal is the RUNG this code names, not a version that bumps.
  Comment-only; no behaviour change.
  **SPEC.md itself was deliberately NOT marked.** Adding the marker there edited the body of a
  normative statement, which moved its ledger SHA and correctly failed the MUST LEDGER — and the
  flag turned out to be a FALSE POSITIVE: `[2b]` applied its `spec` word test to grep's
  `path:line:content` output, so `candor-spec/SPEC.md` matched on the FILENAME and every line in
  this file carrying the prior floor was flagged whatever it said. Marker reverted, gate fixed in
  the umbrella. SPEC.md is byte-unchanged by this cut's era-marker work, and the ledger reports
  521 statements classified.


- **PART 63, PART 62, PART 70 and PART 65 hardened in `conformance/mutation-gate.sh` — the three
  highest-severity parts the 2026-08-30 embedded-parts survey left with no backstop, a fourth that came
  along free behind them, a new attack shape, and a correction to the survey's own reasoning.** The survey's residue named 24 confirmed-defeatable parts and
  singled out these three, deferring them because *"their comparison is a single inline `if` over exit
  codes from several REAL per-engine invocations … not one reusable function called five times."* Checked
  rather than inherited (AGENT-CORPUS-BRIEF.md rule 12), that is right for 63 and 62 and **WRONG for 70**:
  PART 70's verdict runs through `w70` (the per-cell checker — the same `name() { python3 -c '` shape
  `extract_oneline_func` was built for at PART 72) and `p70` (the aggregator), both already extractable,
  and `w70` takes JSON documents and exit-code strings as argv so it needs no engine at all. Three parts
  were deferred on a property that had been measured on two of them.
  - **The new shape: `run_ifblock_sweep`.** Where a part's verdict IS an inline
    `if [ "$a" = X ] && [ "$b" = Y ]; then <OK row> else <FAIL row>; FLAG=1; rc=1; fi` written out once per
    engine, the block is extracted from `run.sh` live (same "never a frozen copy" discipline as every other
    runner) and re-executed in a scratch shell with the per-engine exit-code variables bound to poison
    values. **The near-miss legs are GENERATED, not listed**: one per conjunct, each holding every other
    conjunct at its passing value, plus the accept-known-good — which is this file's own stated mitigation
    for four rounds of hand-authored poison closing exactly the mutant its author imagined. An **arity
    ratchet** hard-stops the gate if a future rung adds a conjunct without its leg, so "already swept"
    becomes structural instead of remembered. Both new hard stops were probed rather than assumed: adding
    a fourth conjunct to a swept chain printed `ARITY DRIFT … holds 3 test(s) but 2 expectation(s)`, and
    giving a conjunct a passing value the near-miss table does not know printed `NO NEAR-MISS DEFINED`,
    each exit 1 without reaching a PASS/BROKEN row.
  - **Both the part's flag AND `rc` must move.** `rc` is the suite's exit code; the part's own `_BAD` flag
    only picks MATCH vs DIVERGE. Deleting `rc=1` from PART 63's ambiguous-callee arm while leaving
    `P63_BAD=1` makes the part print DIVERGE while `conformance/run.sh` **exits 0** — reproduced, and
    caught only because both are asserted.
  - **Coverage: 12 if-blocks (76 conjuncts) across PART 63, PART 62 and PART 65, 21 `w70` legs and 8
    `p70` aggregator legs for PART 70** — 117 new rows (88 if-block: 76 near-miss + 12 accept-known-good;
    21 `w70`; 8 `p70`), every one falsified. **PART 65 is the evidence that a SHAPE beats a fixture**: once
    `run_ifblock_sweep` existed it cost two call lines and ten legs with no new harness — ⟨0.32⟩'s other
    side (a derived file set may certify, and must not certify past a FAILED derivation), whose own header
    warns that *"the certify row is the one that can go silent: it asserts exit 0, so an engine that
    quietly stopped peeking would still pass it."* PART 63 is the MEASURED candor-query
    0.31.0 false green (gate a member beside an unrelated sibling and a refusal becomes `policy ✓`); PART
    62's conjuncts each name a distinct measured mechanism, including candor-java's Gson `getAsBoolean`
    reading `"peeked": "true"` as true and carving an unread class out silently; PART 70's
    `ctl-violating(ok-absent)` leg is the over-charge control that stops an engine passing all three cause
    cells by withdrawing `ok` unconditionally, i.e. by deleting the verb.
  - **Falsified exhaustively, not spot-checked.** A harness that SOURCES the shipped runner functions out
    of `mutation-gate.sh` (never a reimplementation) and re-issues the shipped call lines against a
    scratch-degraded `run.sh`: **76/76 conjuncts** neutered in turn (`[ "$v" = X ]` -> `[ "$v" = "$v" ]`, and
    `-ge` likewise, which keeps arity so the ratchet does not short-circuit it) each flipped **exactly**
    its own leg;
    **17/17 `w70` branches** degraded across the full comparison vocabulary (identity->truthiness,
    `isinstance` dropped, emptiness dropped, each presence/exit-code branch neutered) each flipped exactly
    the intended leg(s); **3/3 `p70` aggregator mutations** likewise. Two findings came out of the sweep
    itself: the anchors now name a VARIABLE and never its expected value, because with the value in the
    anchor one conjunct per block was covered by the anchor guard rather than by a leg of its own; and a
    whole-file substitution meant to degrade `w70` silently hit `CHAN_PY`'s identically spelled line ~5,000
    lines earlier, producing a "no change" that reads exactly like "the leg does not discriminate".
  - **Extraction is now memoised per run.** `--extract-var` parses all ~16,000 lines of `run.sh` through
    `check_nested_quotes.py`'s quote-aware scanner, once per leg — measured at **29 seconds for a single
    extraction** on a loaded machine, with the gate unfinished after seven minutes. The cache lives in the
    run's own `$W` (fresh per invocation, deleted on exit), so the source is still read live from `run.sh`,
    just once per name per run; a failed extraction still caches empty and still hard-stops.
  - **NOT reached, named rather than left silent:** the other 20 confirmed-defeatable embedded parts (4l,
    7, 8, 13, 13b, 15b, 15c, 18, 23, 27, 32, 33, 35, 40, 43, 47, 55, 60, 64, 84) and PART 9's structural
    gap. PART 64 and the `cfg_probe`/`check_polfail`/`check_agents`/`p64_row` family among them are the
    same two shapes this wave built, so they are where the next session starts. Also not attacked here: PART 70's `ck70` instrument check, and PART 62's `mut62`/
    `mut62p` mutation helpers with their own vacuity guards.

- **THE 2026-08-30 REVERT-TEST DAY: candor-spec's own conformance/mutation machinery, revert-tested for
  the first time.** Every other family repo has run the "revert the fix, does a test go red" attack
  (engines 24/24 protected, the umbrella 3/9 gaps now closed) — the repo where the machinery itself lives
  never had. Thirteen same-day fixes to `conformance/run.sh`/`conformance/mutation-gate.sh` (7cddc1b,
  e1ce567, 357ace7, 746a42c, 90cee30, d268537, 6b38130, d3ca815, 9c1b6fb, 01c7fd5, 292d8f9, 0b015d3,
  d202f42) were revert-tested. Method note first: most of these fixes are hardenings to the GATE's OWN
  poison generation, not to a checker under test — reverting a poison-hardening commit and re-running
  `mutation-gate.sh` against the CURRENT (already-correct) checkers is GUARANTEED green regardless, since
  a correct checker rejects weak and strong poison alike. The real test (matching what each commit's own
  message already claimed) is: degrade a COPY of the real checker exactly as the commit describes, and
  confirm the OLD poison set wrongly accepted it while the NEW one catches it — done directly (seconds
  each, via `extract_pyvar`/`extract_func` against the live `run.sh`) rather than through the full 8-minute
  scripts for every one of the ~20 individual bypasses this surfaced. RESULT: every fix checked came back
  GREEN — genuinely defended, not decorative — with two additionally checked against real pre-fix engine
  binaries in throwaway clones: candor-rust `27f4beb^` (PART 85, peek scope-match) read DIVERGE against
  the fixed java/ts/swift's MATCH, and candor-spec's own `probe_check.py` genuinely fails naming a stubbed
  `gen_trust_monotonicity.py` (7cddc1b's own claimed repro, reproduced independently). Full detail —
  including the retro_test.py 15/15 calibration run and the direct A1-A5/S1-S6/B1-B3 bypass reproductions
  — is in the session record; nothing required a code fix, because nothing was found undefended.
  Standing controls reconfirmed on a clean tree throughout: `conformance/run.sh` OK, `mutation-gate.sh` OK,
  `must_ledger.py` 521/521 classified, `retro_test.py` 15/15, skip-ratchet unrisen.

- **THE 46-UNRESOLVED EMBEDDED-PARTS BUCKET, corrected.** e1ce567's 2026-08-29 survey left 46 of
  `run.sh`'s 68 embedded parts UNRESOLVED by its mechanical neuter (a different `sys.exit` spelling or a
  bash `[ ]`/`-eq` chain). That bucket was never 46 uniform unknowns: 5 (the gen_*.py-driven PARTs
  25/26/28/29/31) are now genuinely backstopped by `probe_check.py`'s COVERED wiring (90cee30/7cddc1b);
  12 more (PART 67/69/71/73/74/75/76/77/78/79/81/82) share one bash-equality/AND-chain shape the neuter
  missed only on formatting, and hand-generalising it to them reproduced the SAME defeat the original
  15/16 showed — CONFIRMED DEFEATABLE, not hardened; and PART 85 was independently RESOLVED via the
  pre-fix-binary method above. 18 of 46 resolved this session (numbers and per-part detail in
  `conformance/mutation-gate.sh`'s EMBEDDED-PARTS SURVEY comment); 27 remain genuinely unattacked. An
  unresolved part is not a passing part, and neither is a merely-confirmed-defeatable one — both buckets
  are now named rather than folded into one count.

- **THE 27 UNRESOLVED EMBEDDED PARTS, ATTACKED: 27 of 27 have no working backstop, 2 now hardened.**
  The 2026-08-29 survey's mechanical AND-chain neuter — and the follow-on hand-generalised sweep that
  closed 12 more the same day — could not locate a comparison at all for 27 parts: 4l, 7, 8, 9, 13, 13b,
  15b, 15c, 18, 23, 27, 32, 33, 35, 40, 43, 47, 55, 60, 61, 62, 63, 64, 65, 68, 70, 84. Applied the
  unconditional-pass test to each BY HAND: find the verdict-controlling comparison (almost always one
  bash function — `p61_row`, `cfg_probe`, `vocab_probe`, `ep_probe`, `dp_probe`, `zm_probe`, `perow`,
  `peurow`, `p18fail`, `check_agents`, `check_polfail`, `p64_row` — or a small number of inline
  `if [ COND ]; then OK else BAD=1; rc=1; fi` blocks sharing one aggregator variable, or a delegated
  `python3 gen_*.py || VAR=1` call for PART 27/43/55), force it to the pass branch in a throwaway
  mutation of `run.sh`, and confirm via a REAL `part.sh <id>` run that the part still prints its own
  MATCH/OK line with nothing else reacting. **26 of 27 are CONFIRMED DEFEATABLE this way, each
  reproduced, not asserted** (13/13b/32/33/35/40/84 needed the unmarked PART 10 slice as a named
  co-dependency for `$GDIR`; 15b/15c needed `10 14 15`; 18 needed `16` — several of those runs' overall
  exit code stayed nonzero even after the neuter, confirmed via an UNMUTATED run to be PART 10's own
  vocab-arm drift and PART 16's java containment discovery form, both pre-existing on this checkout and
  unrelated to the part under test, the same "live drift in a sibling checkout" class the 2026-08-29
  survey named for 4k/16/34/4n). **PART 9 is the 27th, and it is not a test failure**: its own header
  already says "CONTROLS: none — advisory rows print WARN and set nothing", and a grep of its body
  confirms zero `rc=1`/`_OK=1`/`_BAD=1` anywhere in it — there is no comparison to invert because PART 9
  never controls the verdict, so it is EQUIVALENT to an unconditional pass by design rather than merely
  defeatable as one. The honest numerator: 27 of 27.

  **Two of the 26 are hardened in `conformance/mutation-gate.sh`**, chosen for severity the same way
  earlier waves did — verdict/disclosure and refusal, both with a measured real-engine history. **PART
  68** (a verdict row must carry the unit it is about, SPEC §2 ⟨0.32⟩ — the exact "two byte-identical
  rows a reader cannot tell apart" defect measured live on candor-ts/java/swift 2026-08-24) gets THREE
  independent near-miss poisons for its three distinct failure branches — byte-identical rows (the
  historical defect itself), same hash with distinct text (isolates hash-UNIQUENESS from whole-row
  equality), and correct-but-out-of-order hashes (isolates the sort-key clause PART 63 cannot see) —
  each poison's `rev` arm pinned to the SAME (rule,hash) pairs as its `twin` so the independent REV check
  cannot mask which branch actually caught it (an earlier draft's poisons tripped on REV by coincidence
  before this was fixed). Extracted via the EXISTING `extract_heredoc` — PART 68's `check.py` is written
  to disk via `cat > file <<'PYEOF'` rather than piped via `python3 - <<'DELIM'`, but `extract_heredoc`
  is delimiter-driven, not preamble-driven, so no new extraction code was needed. **PART 61** (a typo'd
  effect name must be refused, exit 2, never silently answered, SPEC §3.1 — measured on all four engines)
  is the exact `extract_func` shape already used for `ck83_defect`/`ck83_control`, but `p61_row` shells
  out to a real query binary for its three probes rather than reading a JSON document, so it is poisoned
  via a tiny STUB command keyed on the effect name (never a built engine) rather than a document, with a
  near-miss per historically-load-bearing exit code: the typo answering 0 instead of 2 (the defect
  itself) and the known-absent effect ALSO refusing at 2 (indistinguishable from "path always refuses",
  the exact failure mode PART 61's own header says its control exists to rule out). **Both falsified
  against a plausible regression** in a scratch copy of the relevant function/script (dropping PART 68's
  byte-identity-and-hash-uniqueness checks; dropping PART 61's `$absent = 0` clause): the poisons built to
  isolate each dropped check flip from CAUGHT to WRONGLY-ACCEPTED, and the others are unaffected — proof
  the near-misses test the branch they claim to, not merely trip a neighbour by coincidence.

  **Not hardened, named rather than left silent**: the other 24 confirmed-defeatable parts, and PART 9's
  structural gap. The highest-severity of those — **PART 63** (a sibling report cannot answer for another
  member, SPEC §2.2/§3.3.1 ⟨0.32⟩ — MEASURED as a real false-green on candor-query 0.31.0) and PART
  62/70 (completeness/refusal) — are not function-shaped: their comparison is a single inline `if` over
  exit codes from several REAL per-engine invocations computed earlier in the same `run.sh` slice (PART
  63's AND-chain alone spans five separate un-parameterised call sites, one per engine, not one reusable
  function called five times), which is real per-part fixture-and-stub engineering rather than a
  mechanical follow-on from what PART 68/61 needed. Left for the next session rather than rushed, per
  BACKLOG.md's own per-part table.

  Controls held throughout: `conformance/run.sh` OK, `mutation-gate.sh` OK (the 7 new PASS lines plus the
  canary's own `BROKEN canary cannot-fail` line), `must_ledger.py` 521/521 classified (12 unenforced,
  unchanged), `retro_test.py` 15/15, `probe_check.py` 8/8 properties, skip-ratchet baseline unrisen (3
  skips over 7 keys, 6 fell, none risen).

- **PART 79 gains a fourth cell: a `dlopen`/`dlsym`-resolved (or `transmute`-of-a-raw-pointer)
  function pointer, INVOKED, must disclose `Unknown`/`callback:*`, never `"functions": []`.** Closes
  two BACKLOG.md OWED items with one fixture, because the shapes coincide (both are "a function
  pointer this engine cannot see the definition of, invoked"): (1) PART 79 pinned `ec3e50f`'s
  mechanisms 1 (`@_silgen_name` bodyless linkage) and 3 (the raw-syscall allowlist) but had no
  fixture for its THIRD swift mechanism, `dlsym`/`unsafeBitCast` — added as `swift-defect-bitcast`
  (`unsafeBitCast(raw, to: (@convention(c) () -> Void).self); fn()` → `Unknown`/`callback:fn`) plus
  its over-charge control `swift-ctrl-bitcast-uncalled` (the same cast, never invoked, must carry only
  its own `dlopen`'s `native:dlopen` and nothing more). (2) `grep "callback:fn-pointer" candor-spec`
  returned nothing — rust-deep's own correct disclosure for a runtime-resolved fn-pointer invocation
  (`callback:fn-pointer / closure`, verified against candor-rust's own multi-spelling test suite) had
  no conformance row, sound but unguarded against regression. Added as `rust-deep-ctrl-dlsym`/
  `rust-deep-ctrl-dlsym-uncalled`, sharing the SAME new rust fixture functions (`dlsym_call`/
  `dlsym_uncalled`, a `std::mem::transmute::<_, unsafe extern "C" fn(i32) -> i32>` of an opaque
  pointer — the libc-primitive twin of `libloading::Symbol<T>`) as `rust-scan-defect-dlsym`, which
  pins candor-rust `defe53d`'s OWN fix: rust-scan silently dropped this exact call shape until today.
  **Falsified against pre-fix binaries, both built in throwaway clones:** candor-rust `defe53d^` reads
  `dlsym_call` absent from `functions` entirely (HEAD: `["Unknown"]|["callback:unresolved call"]|-`);
  candor-swift `ec3e50f^` reads BOTH the bitcast defect and its control absent (HEAD:
  `["Unknown"]|["callback:fn"]|-` and `["Unknown"]|["native:dlopen"]|-`). rust-deep's cell is
  **explicitly a PIN of pre-existing correct behaviour, not a regression fixture** — `defe53d` touched
  only rust-scan's source, and rust-deep already read the correct value on the `defe53d^` binary;
  stated as such rather than implying a falsification that does not exist.

- **`conformance/mutation-gate.sh` gains two new checker shapes and two new PARTs, from the
  2026-08-29 EMBEDDED-PARTS SURVEY (see below): `extract_heredoc`/`run_exitcode_heredoc[_accept]` for
  a `python3 - ARGS <<'DELIM'` differential (PART 46, a caller of a body-less local declaration must
  not be certified pure), and `extract_oneline_func`/`run_stdout_oneline_func` for a same-line-close
  `name() { python3 -c '<PY>' ARGS; }` function (PART 72's `eq72`, the byte-equality primitive behind
  SPEC §3.1 ⟨0.24⟩'s route-equality MUST) — the latter is a genuinely new extraction shape,
  unreachable by `extract_func`'s existing own-line-`}` assumption. Both new extractors live in
  `scripts/check_nested_quotes.py` (`--extract-heredoc`, `--extract-oneline-func`) rather than as
  inline `python3 -c` calls inside `mutation-gate.sh` itself, deliberately avoiding the exact
  nested-single-quote hazard this whole file exists to police.

- **THE 2026-08-29 EMBEDDED-PARTS SURVEY.** `mutation-gate.sh` covered PARTs 36/37/38/39/83 plus the
  14 standalone `conformance/*.py` checkers; the other ~66 PARTs whose comparison is written directly
  into `run.sh` had never been attacked (BACKLOG.md "THE BIGGEST STRUCTURAL FINDING"). Measured: **68
  of `run.sh`'s 86 `part.sh --list`-addressable PARTs are embedded and outside both gates.** For each,
  its verdict-controlling comparison was replaced with an unconditional pass and the part re-run via
  `part.sh <id>` against the CURRENT, otherwise-unmodified fixtures: **15 of 68 were confirmed
  mechanically defeatable** (the row's own success line survived neutering with zero other row
  reacting — structurally inevitable, since none of the 68 touches this file's extraction machinery,
  but reproduced with real exit codes rather than asserted); **46 of 68 are UNRESOLVED** by the
  mechanical neuter (a different `sys.exit` spelling, a bash `[ ]`/`-eq` chain, or a THIRD,
  previously-unnamed class this survey also found — external `gen_*.py` property generators, e.g.
  `gen_chain_idempotence.py`/`gen_trust_monotonicity.py`/`gen_signature_monotonicity.py`/
  `gen_incomplete_dominance.py`/`gen_fs_kind.py`, driving PARTs 25/26/28/29/31, none of them in
  BACKLOG's 14-item standalone list and none attacked here either); **7 of 68 read STILL-RED after
  neutering, but every one was CONFIRMED — by re-running the same part on an unmutated `run.sh` — to
  fail IDENTICALLY with no mutation applied at all**, so none demonstrates a real backstop: 3
  (PART 15/12b/12c) hit `part.sh`'s own documented cross-slice isolation limit, and 4 (PART 16/34/4k/
  4n) reflect an unrelated, pre-existing divergence live in the candor-rust/candor-java checkouts
  beside this repo at survey time (both repos were under concurrent, unrelated edits during the
  survey). Two of the 15 confirmed-defeatable are hardened in `mutation-gate.sh` above (PART 46,
  verdict/soundness; PART 72, route-equality — SPEC §3.1 ⟨0.24⟩'s MUST, whose own header states no row
  anywhere in this suite had ever asked it before today). **Not hardened, stated explicitly rather
  than silently:** the other 13 confirmed-defeatable parts (10, 14, 19, 20, 21, 22, 45, 4h, 56, 57,
  58, 59, 5b, 80 — disclosure/completeness/refusal properties among them), the 46 UNRESOLVED parts,
  and the 7 INCONCLUSIVE ones. This is a survey boundary, not a claim the rest are safe.

- **`conformance/mutation_poison_gen.py` (new) + `mutation_poison_configs.py` + `retro_test.py` +
  `generator_canary.py`: THE GENERATOR mutation-gate.sh's own header judged owed on a fourth
  same-shape round (see the entry below) is built.** It walks a checker's OWN Python source via
  `ast` — never a maintained list of past bypasses — classifies every comparison into one of the
  four historical shapes (`is True`/`is False` identity, exact `==`/`!=` including numeric/string,
  exact list/set equality, an `isinstance` guard, plus bare key/element PRESENCE), resolves each one
  to a concrete field of a human-supplied accept-known-good baseline document (the one piece of
  domain knowledge no source-reader can derive — "what does a real report look like" — kept separate
  from the poison, which is 100% mechanical), and emits the matching near-miss family named in the
  brief (truthy-not-True, falsy-but-present, genuinely-absent-key, wrong-type, superset, subset,
  substring) by perturbing ONLY that one field and holding the baseline's other fields constant — the
  same per-condition-isolation discipline "B1" forced into every hand-authored fixture. **Reaches BOTH
  checker shapes named in the task**, via extraction paths that stay bug-for-bug with the ones
  `mutation-gate.sh` already trusts: `--extract-var` for a bash-variable checker (`VD_PY`), a small
  same-convention brace-matcher for a bash-function-wrapping-`python3 -c` checker (`ck83_defect`/
  `ck83_control`), and direct file reads for standalone `conformance/*.py` files (never a frozen
  copy). **An unclassifiable comparison is reported LOUDLY, per file/line/source-text, and is either
  waived in `mutation_poison_configs.py`'s `WAIVERS` with a stated reason (the same convention
  `clause_check.py`'s citations and `must_ledger.py`'s `unenforced` already use) or left FAILING the
  run — never silently dropped.**

  **Retro-test (`retro_test.py`), the calibration control** (`[[candor-oracle-disclosure-recall]]`
  applied to the generator itself): the eleven historical comparison-shape bypasses (A1-A5, S1-S6)
  were originally reproduced by degrading `mutation-gate.sh`'s OWN fixtures, never the checkers —
  confirmed unaffected in `git log -- conformance/run.sh` across those dates. The generative mirror
  of "a fixture too weak to catch this" is "a CHECKER degraded to this shape would slip past the
  poison": each bypass's exact textual degradation (e.g. `d.get("ok") is not False` → `d.get("ok")`)
  is applied to a COPY of the real, correct checker source, and the SAME mechanically-generated
  poison (derived from the real source, never re-tuned per bypass) is asserted to flip from correctly
  REJECTED (real checker) to wrongly ACCEPTED (mutant). **15/15 attempted rediscovered** (ten named
  A/S items plus the CHAN_PY identity-degrade the header names in prose without a letter); A5 (`VD_PY`
  `unev`, a list-comprehension projection) is a documented, waived generalisation gap, not silently
  passed over; B1-B3 are a different finding shape (absence-based fixtures, not a checker
  degradation) and are named as not-attempted rather than force-fit.

  **Its own canary (`generator_canary.py`), both directions, across all three invocation shapes**
  (embedded/pyvar, embedded/bashfunc, standalone/extfile): an unconditional-accept mutant of a real
  checker (body replaced with `sys.exit(0)`/`return 0` regardless of input) is FOUND (never silently
  absent from the report — evaluate_checker always returns rows) and FOUND BROKEN (every poison-
  rejection row flips to BROKEN; the accept-known-good row correctly stays PASS, since accepting a
  valid document is not itself wrong for an unconditional-accept checker). A second canary — a
  checker that raises on every input, including its own accept-known-good document — is BROKEN with
  explicit crash evidence in every row, never silently read as a correct rejection (mirrors
  `mutation-gate.sh`'s own "a checker crash must not masquerade as an engine disagreement"). Caught
  live while building this: the "extfile" invocation path (`run_checker`) executed the checker's REAL
  path on disk directly rather than routing through `source_fn()`, so every mutation test against a
  standalone file silently ran the UNMUTATED checker and reported its ordinary, correct behaviour —
  fixed by writing `source_fn()`'s content to a scratch file (in the checker's own directory, so
  `HERE`-relative sibling lookups still resolve) and executing that instead; in ordinary,
  non-mutated operation this is behaviourally identical to running the file in place.

  **Run against the six previously-confirmed-defeatable, unhardened checkers** (`incomplete_check`,
  `fs_position_check`, `clause_check`, `probe_check`, `must_ledger`, `part_declarations`) — its first
  real test, not a demo on checkers already known to be clean:
  - **`incomplete_check.py` and `fs_position_check.py` fit the generator's document-via-argv shape
    directly and are now FULLY mechanically covered** — every comparison the classifier can resolve
    (7 of 9, 7 of 8 respectively; the remainder are argc guards and one inline comprehension-loop-
    variable filter, both waived with reasons) correctly rejects its generated near-miss and accepts
    the known-good baseline. `fs_position_check.py` needed two real classifier extensions built
    against it: (1) a "select" key-path step — resolving a helper like `paths(fns["exfil"])` back to
    "the `functions` entry whose leaf name is `exfil`, then its `paths` field" by COMPILING the
    checker's own comprehension filter (`str(f.get("fn","")).replace("::",".").split(".")[-1]==leaf`)
    into a real callable via `ast.unparse`+`compile`, never reimplementing the leaf-matching
    convention by hand; (2) runtime disambiguation of a bare `"X" in Y"` between dict-key PRESENCE and
    LIST-ELEMENT membership from the baseline's actual type at that position, since both parse to an
    identical `ast.Compare` and only the DATA distinguishes them (a checker that tests
    `"incomplete" not in resolves`, a list, is a different mutation shape from `"ok" in d`, a dict).
  - **`clause_check.py`, `probe_check.py`, `must_ledger.py`, `part_declarations.py` are OUT OF REACH
    for this generator's design, and it says so rather than shipping a partial pass over them.**
    Measured, not assumed: classifying all four found ZERO comparisons resolving to an injectable
    document (`clause_check`: 1 comparison, a deliberate substring test with no equality to degrade;
    `probe_check`: 2, plain-scalar/subprocess-exit-code checks with no document at all — this
    checker's entire JOB is running OTHER scripts under an env var, there is nothing to poison;
    `part_declarations`: 4, all cardinality/count guards over locally-parsed text; `must_ledger`: 5,
    all over ledger-entry dicts loaded from a file path bound through a MANUAL `while args: ... pop(0)`
    flag parser (`--spec`/`--ledger`), a materially different CLI shape from every `sys.argv[N]`
    checker this generator's argv-tracer already handles, compounded by a real cross-document sha256
    binding a poison would need to preserve to look like anything other than "unreadable input"). The
    common cause: these four read SPEC.md/run.sh/part.sh's own OUTPUT directly, hardcoded relative to
    `HERE`, with no CLI seam a poison document could occupy — the SAME structural boundary this
    session's own survey already named ("a different, larger mutation-testing project"). Extending
    reach to them would mean modelling manual argv-flag parsing and, for two of the four, mutating
    real SPEC.md/run.sh content in a mirrored scratch directory rather than swapping one JSON field —
    named as the concrete next step, not silently assumed impossible forever.
  - Two REAL, pre-existing generalisation gaps were found and waived with reasons rather than forced:
    `VD_PY`'s `unev` mode and `ck83_control`'s AS-EFF-006 membership both feed a list/set-equality or
    membership check through a per-item PROJECTION (`[u.get("rule") for u in ...]` /
    `sorted(v.get("rule") for v in ...)`) one level before the comparison — reconstructing the object
    shape a superset/subset poison would need means inverting the projection, which this generator
    declines rather than guesses at. Both conditions are independently covered elsewhere (`unev` by
    mutation-gate.sh's own hand-authored A5 fixture; ck83_control's OWN byte-equality check, a
    structurally different whole-document comparison with no single key path, is the row that already
    catches the case AS-EFF-006 membership would otherwise miss on its own).

  **Controls:** the over-charge control — the unmodified tree still passes `mutation_poison_gen.py`
  cleanly across all ten registered checkers (0 broken, 0 unresolved after every waiver) — was
  falsified against itself repeatedly while building this: three real generator bugs were caught by
  its OWN output before being trusted (a presence-shape poison direction that ignored which state the
  baseline was already in, silently mutating an already-absent key to itself; a "subset of an
  already-empty expected collection" no-op; a cross-document byte-equality check tripping as a side
  effect of poisoning only one of two documents that must stay byte-identical for `ck83_control`'s
  OTHER conditions to be isolated at all). `bash conformance/mutation-gate.sh` and
  `bash conformance/run.sh` both pass, run serially in the foreground, unaffected by these additions
  (no existing checker body touched). `must_ledger.py`: unaffected (no SPEC.md clause touched — these
  are new tooling files, not a spec surface). **Filed, not fixed, in the umbrella `candor` repo's
  BACKLOG.md** (out of this repo's ownership): the "generator now owed" entry there should be updated
  to reflect this closure and its stated residual (the four meta-checkers, `must_ledger.py`, and the
  two waived projection gaps).

- **`conformance/mutation-gate.sh`: a survey of all 85 addressable PARTs found `mutation-gate.sh` had only ever attacked 5 of them (36/37/38/39/83), and found a WHOLE UNCOVERED CLASS — 14 standalone external checker scripts (`conformance/*.py`, invoked by `run.sh` with report paths/exit codes/output strings as plain argv) that `mutation-gate.sh`'s extraction machinery (`extract_pyvar`/`extract_func`) structurally cannot reach, because it only pastes code out of `run.sh` itself and these are separate files.** The universal test this file's own header recommends trying first — replace the checker's body with an unconditional `sys.exit(0)`, see whether any row goes red — was executed (not reasoned about) against all 14 via `conformance/part.sh <id>`; 13 gave a conclusive result (the 14th, `skip_ratchet.py`/PART 84, reads a skip-tally log the full suite accumulates, so `part.sh 84` alone is INCONCLUSIVE by its own unbound-variable guard regardless of the checker — not tested standalone). **All 13 tested SURVIVED it: `check_honesty.py` (PART 1c), `file_set_check.py` (48), `only_check.py` (49), `incomplete_check.py` (50), `fs_position_check.py` (51), `peek_completeness_check.py` (52), `refused_peek_check.py` (53), `peek_route_equality_check.py` (54), `exec_capability_check.py` (66), `clause_check.py`, `probe_check.py`, `must_ledger.py`, `part_declarations.py`.** `check_honesty.py` is the starkest: it is candor's ONE machine-verifiable check for the family's cardinal sin (a silent under-report), and its own CONTROLS comment in `run.sh` reads "none — every row asserts document CONTENT" — a `check_honesty.py` silently degenerated to `sys.exit(0)` would be caught by NOTHING in the ~15,800-line suite. **Seven of the 13 are now hardened** — chosen for severity, matching "verdict, route-equality, disclosure, refusal, completeness": `check_honesty.py` (2 conditions: the DIRECT form and the PROPAGATION form of the honesty invariant), `file_set_check.py` (the effect-membership filter and the reason-substring check), `peek_completeness_check.py` (all three `is not False`/`is not True` identity checks, attacked with the SAME truthy/falsy-but-wrong-type near-miss that broke VD_PY/ck83_defect/ck83_control previously — `peeked: 0`/`peeked: 1` instead of JSON `false`/`true`), `refused_peek_check.py` (the `"outOfScope" in docs["A"]` PRESENCE check, attacked with a present-but-empty value a truthy-degraded mutant would misread as absent), `peek_route_equality_check.py` (the flagship route-equality checker: byte-equality degraded to a LENGTH check — same shape as `ck83_control`'s fix, a same-length space-for-tab swap — plus the `ok`/`incomplete` identity checks), `exec_capability_check.py` (the `"Exec" not in got` effect-membership check on both the must-be-Exec and must-not-be-Exec arms), and `only_check.py` (the AS-EFF-011/AS-EFF-009 collision check — NOT a hypothetical: this checker's own header documents candor-rust and candor-java SHIPPING exactly that defect, a rule disclosed as unanswerable and evaluated anyway). Every poison/accept fixture was individually validated by direct invocation against the live, unmodified checker before being wired into the gate (`run_ext_reject`/`run_ext_accept`, a third runner shape alongside the existing `run_failline_bashfunc`/`run_exitcode_pyvar` — no extraction needed, since these files already ARE their own current source). **Six remain confirmed-defeatable and NOT yet hardened, stated as an open boundary rather than silently assumed safe:** `incomplete_check.py` (PART 50), `fs_position_check.py` (PART 51), `clause_check.py`, `probe_check.py`, `must_ledger.py`, `part_declarations.py`. **The other ~66 of the 85 addressable PARTs decide pass/fail via checker logic embedded DIRECTLY in `run.sh`** (a bash `[ "$a" = "$b" ]`, an inline `python3 -c` snippet, or a literal `diff`) rather than a separately-invokable unit, and were NOT executed against in this survey — spot-reading three of them (PART 33's engine-pin exit-code equalities, PART 59's shared `p59` refusal checker, PART 84's `skip_ratchet` caller) found the same nameable-checker shape recurs, which is evidence the technique likely generalizes, not proof it does; this is INFERRED, not measured, and stated as such. **The four comparison shapes behind every bypass in this file's history — identity-to-truthiness, exact-equality-to-membership/subset, a dropped `isinstance` guard, absent-key blindness — recurred YET AGAIN today, for a fourth independent round, this time across an entirely new class of checker (standalone files, not `run.sh`-embedded ones) that had never been attacked at all.** This file's own header already named the threshold for building a generator that derives poison mechanically from a checker's own comparison shape rather than hand-authoring it ("a FOURTH round finding a same-shape gap should flip that trade, given this is already the third") — today's round clears that threshold, on a new surface, and the generator is now judged worth building rather than continuing to hand-author against a fixed checklist. **Controls:** every new poison fixture reproduced with real output against the live, unmodified checker before being added (rejects the poison, accepts the known-good document); `bash conformance/mutation-gate.sh` and `bash conformance/run.sh` both pass (`mutation-gate: OK`, `conformance: OK`), run serially in the foreground. `must_ledger.py`: unaffected (no SPEC.md clause touched).

- **`conformance/mutation-gate.sh` + `scripts/check_nested_quotes.py`: three more defects in the SAME-DAY mutation gate (`73173de`/B1), all found by an adversarial review and reproduced before touching anything.** (1) **A3, the sharpest — the canary's self-proof was DEFEATABLE.** `extract_func` matches only the exact literal `^fn() {` on one line; reformatting the canary's opening brace onto its own line (`cannot_fail_check()\n{`) makes extraction fail, and a failed extraction was recorded as a BROKEN row with the SAME text (`BROKEN  canary  cannot-fail`) the outermost check greps for as proof the intended NameError fired — so an extraction failure was indistinguishable from catching the real bug, and the gate printed `mutation-gate: OK` either way. Reproduced live: the reformatted-brace canary passed `mutation-gate: OK` on the pre-fix gate. Fixed two ways: `require_extracted` turns ANY extraction failure (canary or real checker) into an immediate hard FAIL distinct from a BROKEN row, and the outermost check now additionally requires the canary's actual captured output to contain the specific `NameError`/`zeroMatch` text its own header documents, not merely the word BROKEN in a status line built independently of it. (2) **A2 — the gate proved rejection, never acceptance.** A checker degenerated to unconditional "always reject" (e.g. RS_PY_FAILCLOSED's body loosened to `ok = False`) passed every poison leg while being dead. Reproduced live: mutating `RS_PY_FAILCLOSED` this way left all three isolated poison legs reading PASS and the gate still printing `mutation-gate: OK`. Fixed with `run_failline_bashfunc_accept`/`run_exitcode_pyvar_accept`: one genuinely valid, checker-specific document per checker/mode (17 new accept-known-good assertions across PART 36/37/38/39/83), required to be ACCEPTED, run under the same `real` KIND so a regression trips the same outermost check. (3) **A4 — the nested-quote lint protected only itself.** `conformance/run.sh`'s standing lint scanned `"$HERE/run.sh"` alone, so `mutation-gate.sh`, `canary/cannot-fail.sh`, `part.sh`, `publish-floor-notes.sh`, and `lean/check.sh` — every one a real bash script capable of the identical `python3 -c '...'` corruption — were never checked. Widened to every `*.sh` file in the repo, discovered fresh each run (`find`, not a hand-list), excluding `conformance/canary/` (its one file deliberately carries this exact bug as the gate's own liveness control and must never be "fixed"). Deliberately NOT widened to `*.py`: tried it first — pointing the lint at the `.py` generators produced 93 findings, none real, because this lint implements BASH quote-removal grammar and a plain `.py` file has no shell-quoting layer for this bug class to live in at all (e.g. a Python dict literal `'rust=pub fn entry() {{ ... }}'` reads exactly like a bash `NAME='...'` assignment to a parser that doesn't know it's looking at Python) — attacking the brief's literal "every shell and python checker" phrasing rather than implementing it as stated, confirmed by grepping every `conformance/*.py`/`scripts/*.py` for a self-shelling `python3 -c '...'` shape and finding none. Also fixed in the same lint: a false positive on the `'...'$'\n''...'` ANSI-C splice idiom (used to embed a literal newline between two ordinary single-quoted script pieces) — the lint had no notion of `$'...'` at all and misread it as the same multi-segment corruption shape as a real bareword split; added `scan_ansic_quoted` and an `ansic` segment kind, proved both directions in `--selftest` (`ansic-splice`: clean; `ansic-splice-plus-real-bug`: the splice stays silent AND a genuine corruption in the SAME file is still caught). **Controls, falsified against the pre-fix files before touching anything and re-confirmed after:** A3 — the reformatted-brace canary now makes the gate FAIL (was `OK`); A2 — the `ok = False` degenerate checker is now caught via its accept-known-good row going BROKEN (was `OK`); A4 — a real corruption planted in a file other than `run.sh` (`conformance/`, non-canary) is now caught by the exact widened-scan command (was invisible to it); over-charge control — the unmodified tree still passes `mutation-gate: OK` (canary aside) and `check_nested_quotes.py --selftest` passes all 8 cases. `must_ledger.py`: unaffected (no SPEC.md clause touched). `conformance/run.sh`: OK. `conformance/mutation-gate.sh`: OK.

- **`conformance/mutation-gate.sh`: three MORE bypasses, in the SAME gate the previous entry just hardened, all reproduced with real mutated output before touching anything.** The A2/A3/A4 fixes above closed the holes they targeted but not the one this entry closes — THE ROOT CAUSE, one sentence: poison documents and accept-known-good documents differed in key PRESENCE, not key VALUE, so a checker degraded to presence-only testing passed both halves. (1) **VD_PY, worst — up to 8 of 9 modes.** `vd_empty.json` (`{}`) poisoned seven modes by total key absence, and each mode's accept-known-good document carried the same key with its correct value. Mutating the `ok0` arm to `if want=="ok0" and "ok" not in d: bad.append(...)` — dropping the value comparison — still rejected `{}` (key genuinely absent) and still accepted `{"ok": false}` (key present): PASS on both legs, `mutation-gate: OK`, reproduced live. Fixed by rewriting every affected poison as a near-miss (same shape, every key present, exactly one field's value wrong); `nozm` is left as an absence poison because it is genuinely a presence rule (a fully-binding verdict must carry no `zeroMatch` at all), verified rather than assumed. (2) **ZR_PY_HAS_OK/ZR_PY_NO_OK (PART 38), two distinct bypasses.** `ZR_PY_HAS_OK` mutated to `sys.exit(0 if len(d)==2 else 1)` — dropping the isinstance and key checks — passed every leg because the fixtures in play (lengths 1, 1, 2) happened to land on the side of `==2` that matched the real verdict; fixed by padding the length-1 fixtures to match, closing off length as a distinguishing signal. Separately, `ZR_PY_NO_OK`'s 4-key marker OR narrowed to a single `"incomplete" in d` also passed every leg, because the only accept-known-good document ever exercised carried `incomplete`; fixed by adding one accept-known-good document per remaining marker (`judgedNothing`, `noManifest`, `unanalyzed`). (3) **The canary's "positive evidence" check was a substring grep.** A `cannot_fail_check` body of nothing but `echo "Traceback...="; echo "NameError: name 'zeroMatch' is not defined"; exit 1` — no nested-quote construct anywhere in it — satisfied the BROKEN row and the NameError/zeroMatch grep alike, and made the gate print `mutation-gate: OK`, reproduced live against the pre-fix file. Fixed by tying the evidence to the canary's SOURCE: the extracted `cannot_fail_check` function body is now also run through `scripts/check_nested_quotes.py` (the same independently-validated, shfmt-cross-checked parser this gate already trusts for extraction), and the gate hard-fails unless that lint finds the real corruption INSIDE the extracted function text — an echo-only fake has zero such findings by construction, and extracting only the named function means a decoy elsewhere in the file can't satisfy this on the real function's behalf. **The same counter-attack applied to the four checkers a first pass could not break** (`RS_PY_FAILCLOSED`/`STREAM`, `CHAN_PY`, `ck83_defect`/`ck83_control`) found three more real gaps and one clean negative: `RS_PY_STREAM_FAILCLOSED`'s `if not b: sys.exit(2)` empty-stdin guard had no fixture at all (added one); `CHAN_PY`'s `is not True` on `incomplete` degrades to `not x` undetected because no fixture ever set a truthy-non-`True` value (added `incomplete: 1`); `ck83_control`'s byte-equality poison differed by length as well as content, so `len(sb)!=len(rb)` catches it by accident (replaced with a same-length space-for-tab swap, verified equal `wc -c`); `ck83_defect`'s `is not True` on `ok` was attacked the same way and did NOT break, because every fixture sets a JSON boolean and identity/truthiness agree for booleans — verified clean, left unchanged. **Controls, falsified against the pre-fix file before touching anything and re-confirmed after:** all three reproduced bypasses (VD_PY presence-only, ZR_PY_HAS_OK cardinality, canary fabrication) now make the gate FAIL; the unmodified tree still passes `mutation-gate: OK` (canary aside); `check_nested_quotes.py --selftest` and `conformance/run.sh`'s standing lint both still pass over the rewritten file. `must_ledger.py`: unaffected (no SPEC.md clause touched). `conformance/run.sh`: OK. `conformance/mutation-gate.sh`: OK.

- **`conformance/mutation-gate.sh`: FIVE more bypasses in the SAME gate the previous two entries hardened, all reproduced with real mutated output before touching anything, plus SIX more found by sweeping every remaining checker/mode instead of stopping at the five handed in — including one found only on a SECOND sweep pass, after the first pass's own "clean" note turned out to be wrong.** THE ROOT CAUSE, one sentence: every near-miss and accept-known-good document the prior two rounds introduced still puts a JSON BOOLEAN behind every `is True`/`is False` check, a genuine SUBSET (never a superset) behind every list/set-equality check, and a wholly-wrong STRING behind every string-equality check, so a checker degraded from IDENTITY to TRUTHINESS, from exact EQUALITY to MEMBERSHIP/SUBSET, or from equality to SUBSTRING agrees with the real checker on every existing fixture for accidental reasons and only diverges on a shape no one had tried yet — the third same-day round to close exactly its target and leave the adjacent same-shape gap open. The five assigned: (1) **VD_PY `ok0`/`okt`** — `is not False`/`is not True` degraded to plain truthiness passes every existing near-miss; fixed with a falsy-but-not-`False` value (`ok: 0`) and a truthy-but-not-`True` value (`ok: 1`). (2) **RS_PY_FAILCLOSED/STREAM** — `== []`/`== 0` degraded to a falsy check passes every leg because both existing poisons are present-and-truthy wrong values; fixed with the key genuinely ABSENT (`None` is falsy but not `[]`/`0`), for both the file and stream variant. (3) **CHAN_PY `caveat`** — dropping the `isinstance(...,list)` guard passes every leg because all existing fixtures are either a real list or also-falsy; fixed with a truthy non-list value (`judgedNothing: "x"`). (4) **ck83_defect `r_zm`** — exact list-equality degraded to membership passes the existing wrong-scope poison (absent either way) but wrongly accepts a superset (correct scope plus one extra element); fixed with that superset fixture. (5) **VD_PY `unev`** — exact set-equality degraded to a subset check (`set(exp)<=set(got)`) passes the existing missing-rule poison (a subset either way) but wrongly accepts a superset (both required rules plus one extra); fixed with that superset fixture. **Sweeping the same question — truthy/falsy/wrong-type/superset/subset/substring missing? — across every remaining mode of all eight checkers (not stopping at the five handed in) found six more:** VD_PY's other `is True` leg, `refused`, had the identical unhanded gap (fixed with `refused: 1`); VD_PY's other exact list-equality leg, `zm`, had the identical superset gap as `unev` (fixed the same way); and, most notably, **this file's own prior "verified clean" claim about `ck83_defect`'s `s_ok`/`r_ok` was WRONG** — it reasoned "every fixture in play sets a JSON boolean... there is no third value in play," which is a claim about the fixtures on hand, not about the checker, and re-attacking it with the missing truthy-not-`True` fixture (`ok: 1`) broke it immediately, live. The same shape, never previously attacked, also broke `ck83_defect`'s `s_viol`/`r_viol` (`!= []` degraded to truthiness, closed with a falsy-but-not-`[]` value, `violations: ""`) and `ck83_control`'s `d_ok is not False` (closed with `ok: 0`). **A sixth sweep find turned up only on a SECOND pass through this very entry's own reasoning:** VD_PY's `v005` was first written off as clean ("a string-equality membership test with no boolean/list-equality shape for this class to hide behind") — true as far as it went, but incomplete, because exact STRING equality (`v.get("rule")=="AS-EFF-005"`) degrading to substring membership (`"AS-EFF-005" in v.get("rule","")`) is the identical class one shape over: the existing wrong-rule poison (`"OTHER"`) contains no substring match either way, but `"AS-EFF-0050"` — which CONTAINS the wanted string without equalling it — is wrongly accepted; fixed with `vd_v005_substr.json`. The lesson inside the lesson: "already swept" is a claim about which shapes were tried, not a proof no shape remains. **Verified genuinely clean, not merely untested:** `ZR_PY_HAS_OK`/`ZR_PY_NO_OK`'s `isinstance(d,dict)` guards were attacked the same way as CHAN_PY's (drop the guard, feed a non-dict poison) and did not break — the existing not-a-dict poison already fails with the wrong exit code (0 instead of 1, and 3 instead of 1) the moment the guard is dropped, reproduced live rather than assumed; VD_PY's `viol`/`norefused`/`nozm` are deliberately presence/truthiness checks with no identity/equality to degrade in the first place. **Controls:** all eleven reproduced bypasses now make the gate FAIL against the pre-fix file and pass against the fixed one; the unmodified tree still passes `mutation-gate: OK` (canary aside). **The structural question this raises, not just eleven more fixtures:** every fixture in this file's history has been hand-authored against a specific reproduced bypass rather than derived from the checker's own comparison shape (`is True`/`is False`, `==` over a bool/number/string, list/set-equality, `isinstance`) — a generative approach that mechanically emits the canonical near-miss family (truthy-not-True, falsy-not-False, wrong-type, absent-key, superset, subset, substring) for each shape found in a checker's extracted source would have produced this round's fixtures and the prior two rounds' in one pass each, including the `v005` finding this round's own first sweep pass missed, because those four shapes are the entire vocabulary every bypass in this file's history has used and a mechanical walk cannot forget to check one. Not built here — eight checkers, changing rarely, kept hand-authoring cheaper than trusting a new code-reading tool — but recorded as a checklist in the gate's own header so a future addition to any of the eight is checked against the shape list by hand rather than reinvented, and as the point at which a fourth round finding a same-shape gap should flip that trade, given this is already the third. `must_ledger.py`: unaffected (no SPEC.md clause touched). `conformance/run.sh`: OK. `conformance/mutation-gate.sh`: OK.

- **Declare `0.34`** (`bin/spec-bump.sh 0.34`): all seven declarations now read `0.34`. The MUST ledger
  flagged the versioning-narrative paragraph (SPEC.md Contents, "**Version 0.33** — all code engines
  declare `0.33`...") as changed, since its sha is content-keyed and the bump touched two digits in it.
  Compared word-for-word against the prior `0.33` text: the ONLY difference is the version literal in the
  bold lead-in and the backticked declare-string — every ⟨0.30⟩/⟨0.31⟩/⟨0.32⟩/⟨0.33⟩ rung marker inside the
  paragraph's own reasoning is untouched, because those name specific historical rungs, not the current
  declared version, and the paragraph gained no new rung sentence this time (unlike the 0.31/0.32/0.33
  bumps, each of which added one). Re-hashed and carried the existing `unenforced` classification forward
  with that comparison recorded in `conformance/must-ledger.json` rather than assumed from "it's a version
  bump". Checked candor-spec (SPEC.md, `conformance/`) for the adjacent hazard the family flagged on this
  rung — a `spec-bump.sh` literal rewrite landing on a *semantic* reference to ⟨0.33⟩ (e.g. "a report
  produced before ⟨0.33⟩") rather than a version declaration: none found — every `0.33` left untouched by
  the bump is a rung marker or a version-floor comparison (PART 80's `cur`/`ws` control values, the
  `skip-baseline.json` dated notes), and every occurrence the bump touched (`spec": "0.33"` envelope
  examples, `shipped (spec 0.33)` status cells, the Contents header) was a genuine current-version
  declaration. `must_ledger.py`: 517/517 classified, 12 unenforced. `conformance/run.sh`: OK.
  `conformance/mutation-gate.sh`: OK.

- **`conformance/mutation-gate.sh`: poison documents rebuilt ONE PER CONDITION, not one per checker — BACKLOG.md "B1", reproduced then closed.** The gate built the same day (`73173de`) caught only TOTAL breaks: a poison document that violates every condition a checker enforces at once cannot tell you which one did the rejecting. Reproduced live before touching anything: (1) VD_PY's `ok0` branch loosened to `d.get("ok") is True` (accepting a MISSING `ok` key as satisfying "ok is false") still printed `mutation-gate: OK` — the only VD_PY poison in scope drove the `norefused` mode, never `ok0`, though `vd_doc` calls `ok0` 37 times across PART 36; (2) RS_PY_FAILCLOSED's `bool(d.get("unanalyzed"))` loosened to `"unanalyzed" in d` (accepting a forged all-clear `"unanalyzed": []` as fail-closed) also passed unnoticed — the single poison document violated the other two ANDed legs (`functions != []`, `analyzed.count != 0`) at the same time, so the exit code stayed rejecting regardless of what the third leg's logic did. Rebuilt every checker in scope (PART 36/37/38/39/83, 8 checkers, 36 conditions total) with one poison per condition, each valid in every OTHER respect the checker checks — VD_PY's 9 modes (all covered, none left out) are isolated for free since the checker only evaluates the modes named in its own argv; the ANDed checkers (RS_PY_FAILCLOSED/STREAM, ZR_PY_HAS_OK) get a poison per leg holding the other legs at their PASSING value; ck83_defect/control (8 + 4 conditions, independently `bad.append()`-ing) get a baseline passing scan/report pair perturbed one field at a time. Both reproduced mutations are now caught and pinpointed to the exact condition (`PART36/VD_PY(ok0)`, `PART37/RS_PY_FAILCLOSED(unanalyzed)`) while every sibling condition on the same checker still reads PASS — falsified both directions against the pre-fix gate (prints `OK` on both mutations, reproduced in a scratch copy) and the post-fix gate (fails on exactly the mutated leg, clean otherwise). Over-charge control: the unmodified tree still passes with `mutation-gate: OK`, canary aside. Canary control re-verified both ways: the deliberately-broken canary still reads `BROKEN` (required for a PASS), and a canary whose quoting is "fixed" makes the whole gate FAIL rather than silently reading as one more passing checker. `run_exitcode_pyvar`'s `--stdin` form now takes an explicit poison-file argument instead of one shared global, so each leg of `RS_PY_STREAM_FAILCLOSED` can carry its own document.

- **RETAG: the two clauses added at `3601c04` are ⟨0.34⟩, not ⟨0.35⟩ — there was no 0.34 release to close it against.** `git tag -l`/`gh release list` show v0.33 is latest; ⟨0.34⟩ Item 1 (the refusal-cause wording fix, `0b015d3`) was written into SPEC.md but never cut, so it was still the OPEN rung per the family's own precedent (`eaab823`: "do not open a new rung while the previous one is unreleased"). The `zeroMatch` §3.1 carve-out and the twelve-verb `--policy` rule are now both tagged ⟨0.34⟩ alongside Item 1. Re-classified in the MUST ledger (two statements re-hashed, sha moved, same PART 83/PART 84 classification — the underlying rule didn't change, only its tag) and corrected in `conformance/run.sh`'s PART 84 header comment and `skip-baseline.json`'s ratchet log. `must_ledger.py`: 517/517 classified. `conformance/run.sh`: OK.

- **The `zeroMatch` §3.1 carve-out (Tom's ruling: option D) — BACKLOG "CURRENT QUEUE" item 1, CLOSED.**
  A policy rule scoped to a REAL function that is pure on both the `scan --policy` and `gate --report`
  routes counts as bound on the scan route (silent, correctly) and as unbound on the report route
  (`zeroMatch` fires, incorrectly), because §2.1's report omits pure functions entirely and the report
  route has nothing else to consult — a FALSE DISCLOSURE, never a hidden effect, and advisory-only per
  ⟨0.27⟩'s own MUST NOT (it cannot change `ok` or the exit code). SPEC §3.1 ⟨0.34⟩ now states a NARROW
  carve-out on §3.1's byte-equality MUST, scoped exactly to `zeroMatch` under this one condition, modelled
  on the ⟨0.24⟩ "manifest does not travel" precedent: the scan route's silence is the trustworthy answer,
  the report route's `zeroMatch` entry is evidence of the artifact's limitation, not of a typo'd rule. An
  advisory keyed on `analyzed.count > |functions|` was considered and explicitly REJECTED — that
  comparison is already-known noise (the same `count − |functions|` arithmetic the ⟨0.24⟩ manifest clause
  names as the report's pure-function count, positive on nearly every real report), not a signal scoped to
  the false-`zeroMatch` case. No new wire key. Conformance **PART 83** is rewritten from "records the
  measured divergence, unruled" to asserting the carve-out as SPEC'd behaviour, keeping its
  effectful-sibling control (byte-equal on both routes, proving the divergence stays confined to the
  pure-matched quadrant).

- **The `--policy` usage-error rule, extended from `gains` alone to the full twelve-verb set with no
  policy-derived field, and its conformance loop.** BACKLOG "`--policy` accept-and-drop is THREE engines,
  not one" fixed today (java `37c9b10`, rust `e4bc419`, ts `2c2147e`; swift already conformant) had no
  SPEC clause and no conformance row — the exact gap that let rust and ts drift on ⟨0.34⟩ this morning.
  SPEC §3.3.1 ⟨0.34⟩ now names the full set — `show`/`where`/`callers`/`map`/`diff`/`containment`/
  `reachable`/`path`/`impact`/`blindspots`/`tour`/`rewire` — checked individually against each verb's own
  pinned §3.1/§3.2 JSON shape (not assumed): none carries a policy-derived field, so `--policy` there MUST
  be a usage error (exit 2) naming `gate --report`/`whatif`/`fix`/`fix-gate`/`unverified` as the
  policy-relative alternative, exactly as `gains` already required. Verified per-engine exposure rather
  than copied from BACKLOG's table: candor-java exposes all twelve, candor-rust all twelve (`diff`/`rewire`
  already rejected `--policy` pre-existing, through their own bespoke parsers, untouched by today's fix),
  candor-ts eleven (no `rewire` verb), candor-swift three (`path`/`tour`/`gains` — the other nine/ten
  confirmed structurally absent, not assumed). New conformance **PART 84** (`verb_reject`) mirrors the
  existing `gains_reject` battery with a differential check (a bare-form run vs. a `--policy` run for the
  identical command, so no fixture needs to be independently correct for every verb's own query
  semantics) and was falsified against the pre-fix commits (java `802efe4`, rust `caca530`, ts `b4c3a22`)
  in throwaway clones: every one of the fixed cells silently accepted and dropped `--policy` there (exit
  0/1 unchanged, no diagnostic), and the pre-existing controls (rust `diff`/`rewire`; all four engines'
  `gains`) already correctly rejected it, unmoved.

- **SOUNDNESS.md R64 (ts decorator-argument shapes): two of three closed, verified independently, and the
  third's rejection rationale is now MEASURED rather than folklore.** candor-ts `b4c3a22` mints a
  `<decorator-arg>@<pos>` unit for a raw effect or closure embedded directly in a decorator's own ARGUMENT
  DATA (`@Decorate(fs.readFileSync(...))`; `@Factory({ init: () => { fs.readFileSync(...) } })`, the real
  TypeORM `@Column({ default: () => … })` idiom) — shapes R57's own fix (`0a5d493`) left uncovered because
  it only reached the decorator VALUE, never its arguments. RE-VERIFIED HERE, not taken on the commit or its
  suite: built candor-ts `9a8a5c7` (immediately pre-fix) and `b4c3a22` in a throwaway clone, ran both fixed
  shapes, the still-open third shape (an external body-less decorator reference), and two over-charge
  controls (a literal decorator argument; an argument calling a genuinely pure local function) against both
  binaries. Pre-fix: all five read `functions: []`/`ok:true`/no violations. Post-fix: the two fixed shapes
  disclose `Fs` and fail `deny Fs` (AS-EFF-006); the third shape and both controls are UNCHANGED. The third
  shape's rejection is no longer an unmeasured assumption: `b4c3a22`'s own experiment found a blanket
  variant simulating the rejected fix byte-identical to the shipped fix on 2 of 3 real corpora (a real
  NestJS+TypeORM app, TypeORM's own 513-file functional suite) but **+42 report rows on a base of 80
  (+52%)** on a real Angular app — every bare `@Injectable()`/`@Component()`/`@Pipe()` gained its own row.
  PART 82 (conformance/run.sh) pins both fixed shapes, both over-charge controls, and the third shape as a
  DOCUMENTED-OPEN cell (asserts the CURRENT silent value, not a wanted one — a conformance row pins wanted
  behaviour, not a sin). Cross-engine: structurally ts-only — rust's attribute-macro arguments are
  unevaluated token streams, swift's compiler-plugin macro arguments are compile-time AST, and java
  requires annotation element values to be compile-time constants (JLS 9.7.1), so none of the three permits
  an arbitrary runtime call inside a decorator/attribute argument for an effect to hide inside.

- **The four-way byte-equality blind spot: every family suite tested the wrong kind of miss, never the
  wrong kind of hit — and the missing quadrant does not pass cleanly.** Verified independently before
  acting on it: this suite's own PART 32/36 scope their zero-match fixtures to `zzz_no_such_layer`/
  `zzz.nomatch`; java's `GateReportVerbTest` uses `pure app.Nothing`; ts's `POLICIES` corpus has
  `scoped_none` (`pure ZzzNoSuchScope`) beside `scoped` (`deny Fs src.app.readIt`, a real but EFFECTFUL
  function); swift's `testGateJsonIsByteEqualToTheScanRoute` uses `pure ZzzNoSuchScope` only — four
  independent suites, all exercising a rule that binds NOTHING ANYWHERE, none exercising a rule that binds
  a REAL function that is genuinely pure on both routes. PART 83 (conformance/run.sh) adds that quadrant,
  built fresh in throwaway clones of all four engines rather than against whatever binary happened to be on
  disk, and it does NOT pass cleanly: the persisted report's `functions` array omits pure entries entirely
  (§2.1's purity-by-absence design), so `gate --report`'s `zeroMatch` computation — built from that array
  alone — cannot tell "bound a real, pure function" from "bound nothing", and wrongly emits
  `zeroMatch: ["<rule>"]` for a rule the SCAN route (which sees the full in-memory analysed-function set
  before pure entries are dropped) correctly reads as bound. Measured, fresh, in all four engines; `ok`,
  `violations` and `analyzed.count` never move, so this is a FALSE DISCLOSURE, never an under-report. PART
  83 records this as the CURRENT measured state rather than resolving it — the §3.1 ruling on how to treat
  it is Tom's, open in BACKLOG.md's "CURRENT QUEUE" item 1 — and pairs each defect cell with a control
  scoped to the sibling EFFECTFUL function, proving the divergence stays confined to the pure-matched
  quadrant (both routes byte-equal, `AS-EFF-006`, no `zeroMatch`) rather than a general scan/report split.
  Not gated behind the pending ruling and not scoped away from the quadrant — either would recreate the
  exact blind spot this row exists to close.

- **⟨0.34⟩ ITEM 1 gets its SPEC clause and its conformance PART, after shipping four-way with neither.**
  candor-rust `f10bb82`, candor-ts `9a8a5c7`, candor-swift `fd704b5` and candor-java `fee92bd` all cited
  "SPEC §2 ⟨0.34⟩" in comments the same day `grep -c '0\.34' SPEC.md` returned 0 — the port ran ahead of the
  row, inverting the family's own rule that conformance ROWS beat review panels. That gap had ALREADY
  produced a divergence: candor-rust's `parse_spec_ladder` does not strip surrounding ASCII whitespace
  before parsing the envelope `spec`; candor-ts's does. SPEC §2 now states, normatively, what all four
  engines DO for the ⟨0.33⟩ cross-policy refusal's human-channel message when every report contributing to
  it predates ⟨0.33⟩ — name that cause and remedy ("re-scan with a 0.33+ engine under THE SAME policy")
  instead of the ⟨0.33⟩ "peeked under a different deny set" sentence, which is false of a report that never
  had `scannedUnder` to hold ANY deny set in. Message-only: mints no wire key, moves neither the verdict nor
  the exit code, and `--gate-json`/`whatif --json` MUST be byte-identical between the two sentences — the
  property most at risk from a later well-meaning edit.

  **THE WHITESPACE RULING.** Surrounding ASCII whitespace around the `spec` value MUST be stripped before
  the unparseable test — the same rule §3.4 already states for a config version token ("a trailing `\r` is
  whitespace, not part of the version"). `" 0.33"` is the version 0.33 with incidental padding, not a
  corrupt value; refusing to strip it manufactures the exact false "predates ⟨0.33⟩" diagnosis this rung
  exists to retire, on a report that is not, in fact, old — and this key is explicitly outside the general
  present-but-unparseable-is-a-refusal rule (it is not a verdict input), so a garbled value falls back to
  "cannot answer ⇒ predates" rather than impeaching the document. **candor-java and candor-ts already
  conform (measured); candor-rust and candor-swift do not** (`" 0".parse::<u32>()` errs; Swift's
  `Int(" 0")` is `nil` — neither trims by itself) — filed against each, not fixed here.

  PART 80 (conformance/run.sh): one tree per engine, a genuine ⟨0.33⟩ cross-policy mismatch, and the
  envelope `spec` mutated to five values (`"0.33"` unmodified — the OVER-CHARGE CONTROL — `absent`, `"0.32"`,
  the `"0.9"` lexicographic-ladder trap, and `" 0.33"` for the whitespace ruling) across otherwise-identical
  bytes. Asserts the two sentences, the unchanged verdict/exit code, `--gate-json` byte-equality across all
  five, and PROBES (never hard-codes) the whitespace cell so a currently-unported engine SKIPs, reference-led,
  rather than reddening the suite for a divergence this repo does not own the fix for. Falsified against the
  pre-⟨0.34⟩ commits (candor-rust `3a32fdf`, candor-ts `0a5d493`, candor-swift `ec3e50f`, candor-java
  `802efe4`, built in throwaway clones): all four read `old` on every mutated `spec` value, confirming the
  row measures the fix rather than passing vacuously.

- **SOUNDNESS.md's FFI/extern scorecard row had the same "—"-pasted-across-non-rust-cells shape the macro
  row was just corrected for, and it was NOT the same verdict on every cell.** Measured per engine against
  live fixtures and published/HEAD binaries rather than reasoned from the row's prose: rust-scan's direct
  `extern "C"` handling is genuinely sound (`native:extern fn`), but a `libc`/`nix`/`rustix` call the
  syscall-name table deliberately leaves unclassified silently vanishes with zero disclosure when no
  classified sibling call is nearby (R59, open). rust-deep's prior "verified by construction" claim was
  **false** — its own callgraph proves it visits a local `extern "C"` declaration, but the effect layer
  attaches nothing to it (R60, open) — worse than rust-scan on the identical seam, in the engine positioned
  as the soundness backstop. swift's "—" was as false as the macro row's: raw `import Darwin`/`Glibc`
  free-function calls, `@_silgen_name`, and `dlopen`/`dlsym` + a function-pointer call all read silent-pure,
  `deny Exec`/`deny Fs` passing at exit 0 over code that performs the effect (R61, open). java and ts were
  independently re-measured across native methods / JNA-style zero-impl dispatch / Panama (java) and native
  addons (untyped + `.d.ts`-typed) / WASM / `process.binding` (ts) and are genuinely CLOSED. None of
  R59/R60/R61 is fixed here — candor-spec doesn't own candor-rust or candor-swift; filed against each.
  Full prose: SOUNDNESS-LOG.md, 2026-08-27 FFI-row entry.

- **§4.0's own vocabulary section had gone stale one rung after the FFI row above did.** "Swift's
  syntactic model produces neither `reflect:` nor `native:`" (SPEC.md, the conformance-binding/per-language
  split) was falsified by the SAME candor-swift fix (`ec3e50f`) that closed R61: swift now emits
  `native:<symbol>` for `@_silgen_name`/`@_extern` C-symbol-linkage declarations and an allowlisted set of
  raw C free-function calls. Corrected to state what swift emits instead of what it doesn't, without
  weakening the surrounding MUST — a consumer still cannot assume all four kinds appear in every report,
  since ts folding `native:` into `reflect:` and swift still emitting no bare `reflect:` (its dynamic-member
  access mints its own off-vocabulary `dynamicMemberLookup:` kind instead) both remain true. The must-ledger
  entry for this block was re-hashed by hand after re-reading it (`sha` `0787bc89cdd78787` ->
  `27156e1361006c42`; classification unchanged, `pre-ledger`).

- **R59/R60/R61 all closed the day after this file's audit recorded them open** — verified against the
  fix commits rather than carried over from the prior entry's summary. R59/R60 together in candor-rust
  `3cb1906` (rust-scan's `CALIBRATED_BUT_PARTIAL_CRATES` carve-out for libc/nix/rustix's generic fd verbs;
  rust-deep's unconditional `Unknown`/`native:extern fn` on `is_foreign_item()`, deliberately mirroring
  rust-scan's mechanism rather than the crate-name-keyed `invisible` machinery, so the two engines' answers
  for this seam are byte-identical, not just equivalent). R61 in candor-swift `ec3e50f` (raw Darwin/Glibc
  free-function calls and `@_silgen_name`/`@_extern` disclose `native:<symbol>` via a deliberately
  incomplete allowlist, `dlsym`+`unsafeBitCast` reuses the existing opaque-closure `callback:` path). A
  same-day follow-on audit of the ~79 other `CALIBRATED_CRATES` R59's own fix had left unaudited
  (candor-rust `2feb264`) found three further real gaps, none of them FFI (`clap::Arg::env` -> `Env`,
  `console::Term`'s raw I/O -> `Ipc`, `arboard::file_list`/`Clear::default` -> `Clipboard`) — closed as R62,
  with one low-severity item filed rather than fixed (`wild::ArgsOs`'s Windows-only `Fs` leak, R63). New
  conformance PART 79 pins the R59/R60 byte-parity shape across rust-scan and rust-deep (rust-deep's leg
  SKIPs loudly on a runner without the pinned nightly + `cargo-dylint`, never silently) plus swift's two
  allowlisted mechanisms, falsified against the pre-fix commits (candor-rust `763e51a`, candor-swift
  `52d24b9`) before landing. SOUNDNESS.md's FFI scorecard cells move ⚫->🟡 (closed, regression +
  conformance-gated; not a cross-engine SEAM-matrix cell, matching java/ts's existing convention). None of
  the three fixes claims general closure — each fix's stated limit is recorded beside it.

- **R57 (SOUNDNESS.md) closed and pinned, re-verified independently rather than taken on the fix's own
  commit message or test suite.** candor-ts `0a5d493` mints a position-keyed `<decorator>@<offset>` unit
  for an anonymous decorator function/arrow value before `enclosing()`'s `ts.isDecorator` guard stops the
  climb dead — the guard is correct for a NAMED decorator factory (its effects already land on its own
  unit) but previously dropped an anonymous one's effects with nothing behind it: `deny Fs` over a real
  `fs.readFileSync` sitting directly in an anonymous decorator's body read `ok:true` at exit 0. Rebuilt the
  pre-fix commit (`fbb9ea2`) and HEAD in a throwaway clone and ran the filed repro plus two controls against
  both: the defect cell flips from silent to a caught `AS-EFF-006` violation; a named-factory control is
  byte-identical between the two binaries (the already-sound path is untouched); a genuinely pure anonymous
  decorator stays `ok:true`/`violations: []` on both (the over-charge control — the fix mints a unit without
  fabricating an effect). Ts-only, structurally: a TS/JS decorator is a function the language runtime calls
  at class-definition time, which none of rust's attribute macros, swift's compiler-plugin macros (R56), or
  java's reflection-read annotations have an equivalent of. New conformance PART 81 pins the three cells,
  falsified against the pre-fix binary (two cells move, four do not). **Residual found live-reproducing this
  row, filed as R64, not fixed**: the identical guard still drops a raw effect evaluated directly as a
  decorator argument, a closure nested in a named factory's argument data, and a call through an external
  bodyless decorator reference — all three deliberately left uncovered by `0a5d493`'s own commit message (a
  blanket fix would mint an entry for nearly every decorated declaration in real Angular/NestJS/TypeORM
  code). PART 81 does not assert these stay silent; a conformance row pins wanted behaviour, not a sin.

- **The R55 "ride the documented channel" principle is written down once, non-normatively, at the end of
  SPEC.md §3.1.** Tom's ruling on R55 (candor/BACKLOG.md, option (a): closed rust-local, no SPEC change, no
  MUST, no PART, no four-engine port) asked for the reasoning behind ⟨0.21⟩'s and ⟨0.27⟩'s stderr-to-JSON
  moves to be recorded once as a rationale note, because it had already been re-derived from scratch three
  times (most recently R55's own `receipt` TSV fix). Added as a plain-prose paragraph — no MUST, no
  REQUIRED, no bold kernel — so `must_ledger.py` does not pick it up as a new normative statement needing a
  row (confirmed: 511 statements classified before and after). States what ⟨0.21⟩/⟨0.27⟩ already do inside
  the JSON envelope as description, not as a new obligation over arbitrary formats, and names the promotion
  condition the ruling set: a second non-JSON consumer surface, with a row.

- **PART 78 pins candor-ts's dynamic-re-export disclosure fix (`2365827`), the fifth "neither voice
  fired" instance.** `Object.keys(impl).forEach(k => exports[k] = impl[k])` (and its
  `Object.defineProperty` descriptor twin) binds an export name to a runtime string no static matcher
  can read, so three individually-correct decisions — the alias join finds no match, the covered-package
  arm (SPEC §2 rule 3) declines because the package IS chained, and `unanswerableKey` correctly says the
  key is answerable — compounded into total silence: a real `fs.writeFileSync` reachable only through the
  forwarded name read `policy ✓` at exit 0. Fixed by naming the pattern in the producer's own report
  (`dynamicReexport.count`, never a fabricated per-name entry) and disclosing `Unknown`
  (`reflect:dynamic-reexport:<pkg>`) on every consumer call into a package that set it, at
  `disclosureTail`. Falsified against candor-ts `73100d9` (immediately before the fix, built in a
  throwaway clone): the producer's own `dynamicReexport` key and both consumer calls (`defect-run`,
  `defect-runOther`) all read `absent` where HEAD discloses. THE OVER-CHARGE CONTROL IS HALF THE ROW: the
  genuinely pure `other()`, forwarded through the identical loop, gains the same `Unknown` and never a
  fabricated `Fs`. Three further controls travel both binaries UNCHANGED: an ordinary CJS export gains no
  `dynamicReexport` key, a `Symbol.toStringTag` ESM-interop stamp (a MEASURED real false-positive source
  on a published bundle) is never mistaken for a dynamic forward, and ordinary (non-dynamic) dep-chaining
  stays concrete end-to-end. TS-only — no module-object export surface exists to mutate this way in
  rust/java/swift, structurally absent rather than unaudited.

- **PART 77 pins candor-swift's macro-disclosure fix (`dc27915`) and, with it, corrects a FALSE immunity
  claim in SOUNDNESS.md.** The "macro / codegen reach" scorecard row had read "—" (immune by
  construction) for swift since its first commit, reasoned about only for rust's `macro_rules!`; Swift's
  own compiler-plugin macro system (`@Observable`, `#Preview`, Swift Testing, any `#freestanding`/
  `#attached` macro) was never examined. A freestanding macro with no trailing closure and any attached
  macro attribute (func or type) scanned clean under `deny Net`: exit 0, `functions: []` — no visitor
  existed for `MacroExpansionExprSyntax` at all. Fixed by routing both forms into the existing
  `Unknown`/`unknownWhy` vocabulary (`macro:<name>` / `macro:@<Attr>`); a trailing-closure macro is
  unaffected (already caught concretely). Falsified against candor-swift `70274c3` (immediately before
  the fix): all three defect cells (freestanding, attached-func, attached-type) read `absent` where HEAD
  discloses `Unknown`. Five controls travel both binaries UNCHANGED, incl. the over-charge control that
  mattered most in practice — the compiler-builtin freestanding-literal denylist (`#file`/`#fileID`/
  `#isolation`/…) and a local `@resultBuilder`/`@globalActor` gain nothing; the first denylist cut had
  missed `fileID`/`isolation` and produced 101 hits of noise across swift-nio and Nimble before that gap
  was closed. SOUNDNESS.md's row is corrected to reflect all four non-rust engines were re-audited, not
  assumed clean: swift's cell moves `—` → `🟡` (fixed, R56 closed); ts's own macro-adjacent mechanism
  (an anonymous decorator minting no unit) is a DIFFERENT, still-open finding (R57, `—` → `⚫`, filed
  against candor-ts, not fixed here); java's bytecode-based construction holds for Lombok but is
  UNMEASURED for annotation-processor-generated separate-file codegen (R58, `—` → `🔴`). Full prose:
  SOUNDNESS-LOG.md, 2026-08-27 entry.

- **`conformance/part_declarations.py`'s `# ENGINES:` parser had a silent-misparse trap: a reason
  containing its own `;` could mint a bogus exclusion clause with zero errors.** The parser splits an
  `# ENGINES:` line's exclusions on `;`, so a reason needing its own semicolon for ordinary prose
  ("...macro path; java has no macro system") got cut there — and if the accidental tail happened to
  start with a real engine name followed by `:` (an easy coincidence: "rust"/"java"/"ts"/"swift" are all
  ordinary English words), the tail silently parsed as its OWN, unintended exclusion clause. PLANTED AND
  CONFIRMED: `rust swift; ts: ...macro path; java: has no macro system` parsed with ZERO errors to
  `listed={rust,swift} excluded={ts,java}` — a fully-accounted-for, checker-green declaration nobody
  wrote, the exact "green row asserting less than it claims" shape this project has found four times
  before, now living in the tool that checks for it. Fixed by requiring a literal `;` inside a reason to
  be escaped as `\;`; the parser now splits only on an UN-escaped `;`, so a bare `;` is unambiguously
  always a new clause. Checked every existing `# ENGINES:`/`# CONTROLS:` declaration in `run.sh` (78 at
  the time) for the coincidence: none is currently misparsing — the two agents who hit this while writing
  PARTs 74-76 restructured around it (an em dash for the aside) rather than shipping the ambiguous form.

- **The patch-cycle notes above had nowhere to be announced, and now do.** This section's six
  conformance rows (PARTs 71-76) were the first CHANGELOG content added after `release.sh` cut
  `v0.33` — a patch build for a repo whose GitHub release is tagged at the floor alone, so the cut
  correctly SKIPPED candor-spec (`v0.33` already released) and this section sat written but
  unpublished. Added `scripts/publish-floor-notes.sh`: it folds every `## [0.33.<patch>]` section into
  the existing `v0.33` release's notes (`gh release edit -F`, body only — no tag, title, or SPEC.md
  touched), so the release becomes the running record of everything shipped under the floor rather than
  a snapshot of the day it was cut. Run once against this repo's real `v0.33` release as part of this
  change: the notes above are now live at
  https://github.com/tombaldwin/candor-spec/releases/tag/v0.33. Considered and rejected: a decoupled
  build tag on candor-spec (`v0.33+build.1`) puts a patch-shaped axis on the one tag this repo
  deliberately has none of, and needs the umbrella's `release.sh`/`release-verify.sh` to learn a second
  tag scheme for one repo out of seven; rolling the notes into the next contract rung's release instead
  would publish them, whenever that rung lands, described as work done under a version they were not
  shipped with. Same gap does NOT exist for candor-agents or any other family repo — every other repo's
  GitHub release is tagged at the family build version (`vX.Y.Z`, e.g. candor-agents' `v0.33.1`), which
  moves on every cut, so `release.sh` never skips them for this reason. Filed for the umbrella: `rel
  candor-spec "v$SPEC"` in `bin/release.sh` could call this script right after its skip branch, so the
  fold-in happens automatically on every cut instead of by hand; not done here since that file is
  umbrella-owned.

- **PART 76 pins candor-ts's own-`.d.ts`-shadow fix (the got@15.1.0 corpus find).** npm ships
  `dist/foo.js` beside `dist/foo.d.ts`, and TypeScript's module resolution treats the co-located
  `.d.ts` as authoritative for every CROSS-FILE importer of `foo.js` — even one this scan
  (`--allow-js`) is analysing as its own project source. `declModule` correctly called that `.d.ts`
  foreign, and `crossesPackageBoundary` correctly called it the scan's own package, so neither
  disclosure fired and the call vanished with no edge and no `Unknown`. Fixed by asking the sibling
  IMPLEMENTATION file for its own module symbol and redirecting an unambiguous match onto the real
  declaration; an ambiguous or unminted match still discloses `Unknown` rather than dropping.
  Falsified against candor-ts `965a521` (immediately before the fix): the unambiguous-resolution cell
  and the disclose-rather-than-guess cell both read `absent` where HEAD reads `["Rand"]` and
  `["Unknown"]` respectively. Two controls travel both binaries UNCHANGED: a `.js` with no co-located
  `.d.ts` was never broken, and a same-file reference (never crossing the module boundary) is
  unaffected. TS-only in this pass — java/rust/swift have no comparable declaration-vs-implementation
  split for their OWN source (reasoning recorded, not exhaustively audited); filed to BACKLOG.md.
- **PART 75 pins candor-swift's overloaded-protocol-extension-provided-member fix, a sibling of PART
  73 from the same fix wave but a different code path.** A concrete (non-protocol-typed) receiver
  reaching a protocol extension's provided member called bare `resolveQual` with no `overloadedBases`
  check, unlike its own sibling dispatch arms — so a protocol extension declaring a SECOND, unrelated
  overload of the same member name made the lookup ambiguous and the call's only edge vanished, not
  even `Unknown`. Fixed by routing the same branch through `matchOverloads`: an arity-discriminated
  call resolves precisely, and a genuinely ambiguous one (this engine does not model argument labels)
  gets the sound UNION rather than a drop. Falsified against candor-swift `a9ab1a6` (immediately
  before the fix): the defect cell and a genuinely-ambiguous-pair cell both read `absent` where HEAD
  reads `["Exec"]` and `["Env", "Exec"]` respectively. Two controls travel both binaries UNCHANGED: a
  genuine local override still wins over both provided overloads, and the non-overloaded case (a
  single provided member, no sibling) is unmoved. Swift-only in this pass — an analogous shape in the
  other three engines' own overload-resolution-through-a-default-member code paths is UNAUDITED, filed
  to BACKLOG.md rather than assumed unique to swift.
- **PART 74 pins candor-rust's WalkDir construction-site charging fix.** `walkdir::WalkDir`'s lazy
  disk read happens in `IntoIter::next`, but candor-scan's receiver-typing hard-blocks the
  `.into_iter()` verb everywhere (a guard against fabricating onto a different std type, with no
  per-crate exception for a same-crate return) — so no idiomatic usage (a for-loop, `.count()`, an
  untyped `.next()`) ever reached a typed `IntoIter` receiver, and `deny Fs` exited 0 over code that
  walks the filesystem. Fixed by charging at `WalkDir::new` (construction) instead, mirroring the
  already-modeled `ignore::WalkBuilder::build`/`glob::glob`. Falsified against candor-rust `8734b87`
  (immediately before the fix): three independently-idiomatic silent forms (for-loop, `.count()`,
  untyped `.next()`) all read `absent` where HEAD reads `["Fs"]`. Three controls travel both binaries
  UNCHANGED: the narrower typed-annotation shape the old rule already caught, the sibling `ignore`
  crate's already-modeled construction charge, and the std-`Vec` iterator the receiver-typing
  blocklist exists to protect. Rust-only — java's bytecode charges the producing call directly so the
  mechanism does not apply there; ts resolves through a real type-checker rather than a syntactic verb
  blocklist; swift's third-party-package analogue is UNAUDITED, filed to BACKLOG.md.
- **PART 72 pins §3.1's byte-level route-equality MUST — unclassified in must-ledger.json since the
  ledger was frozen, and unexercised by any row despite PART 48/62/69 already driving `scan --policy`
  against `gate --report` exhaustively.** None of those puts a REAL violation in the analysed code at
  the same time as a peeked, matching-policy exclusion and then compares the two routes' `--gate-json`
  documents BYTE-FOR-BYTE rather than by exit code alone — exactly the gap the SPEC paragraph names and
  a corpus round would hit first (one real crossing, one class it could not fully read). MEASURED: the
  property already holds at HEAD and on each engine's own pre-⟨0.32⟩ route-split commit, so this row is
  MUTANT-FALSIFIED rather than pre-fix-binary-falsified — two independent corruptions of an otherwise
  genuine two-step report (stripping the violation; emptying `outOfScope`/`excluded`) both change the
  verdict document, one of them (`outOfScope`/`excluded`) WITHOUT changing the exit code, which is the
  concrete reason this row asserts document equality and not exit parity. Four-way; the clean tree is
  the over-charge control.
- **PART 73 pins candor-swift's `#if`-gated free-function shadow fix (the ifhedge-A corpus find).** A
  same-module `#if os(Windows) func getenv(_:) { … } #endif` with no `#else` permanently shadowed the
  `Env` heuristic for every build, including the one that never contains the stub — `deny Env` exited 0
  over code that reaches `Env` on every real platform. Fixed by tracking conditionally-compiled
  declarations separately, so a name shadowed ONLY by a conditional declaration unions the heuristic's
  charge with the declaration's own effects instead of suppressing it. Falsified against candor-swift
  `bcb4bc8` (immediately before the fix): the defect cell read `absent` where HEAD reads `["Env"]`, and
  a fourth cell (the conditional stub performing a real `Log` effect of its own) read `["Log"]` where
  HEAD unions to `["Env", "Log"]`. Two controls travel the same pre/post-fix binaries UNCHANGED: an
  unconditional same-module `getenv` still shadows exactly as before, and the same call with no `#if`
  block at all is unmoved. Swift-only — candor-rust's `#[cfg(...)]` analogue is UNAUDITED, filed to
  BACKLOG.md rather than assumed clean; java and ts have no compile-time conditional-declaration
  construct.
- **PART 71 pins the ⟨0.30⟩/⟨0.33⟩ emission rule that two engines contradicted on day one.**
  `outOfScope` and `scannedUnder` are present **iff a policy was CONFIGURED and HONOURED** — and
  present-and-empty is a claim ("asked and clear"), which must not collapse into the ⟨0.26⟩ *cannot
  answer* an ABSENT key means. Measured over a policy-scanned tree with NO exclusions: java and rust
  emitted both keys; **candor-ts and candor-swift emitted neither.** Both were code defects, not
  fixture gaps — each gated its emission block on an extra clause with no basis in SPEC (`policyPath
  && excludedFiles.length`, `!peekRules.isEmpty && !peekable.isEmpty`), so "nothing to exclude" was
  read as "nobody asked". Fixed in candor-ts `a34b273` and candor-swift `5f5240b`. The row's controls
  are the deliverable: NO policy → both keys ABSENT, and a REFUSED policy → both ABSENT, because
  emitting `[]` there would be a fresh false claim in the opposite direction. Falsified against
  pre-fix worktrees of both engines rather than against already-fixed code.
- **A checker that cannot fail is the same defect one layer up — closed with a standing lint plus a
  mutation gate, both proven able to fail.** Measured twice in one day (PART 80 and PART 83's first
  drafts, both already fixed before landing): a bash single quote has no escape, so a Python dict-key
  literal (`d.get('ok')`) nested inside a `python3 -c '...'` body (or a `NAME='...'` variable later fed
  to one) silently truncates the script at that apostrophe, and the damage is invisible on the PASSING
  path because the corrupted line is usually the message-building/failure branch, which only runs on a
  real divergence — a checker built this way prints a clean OK forever and cannot report FAIL.
  `scripts/check_nested_quotes.py` is a standing lint for the class: it implements bash's real
  single/double-quote and heredoc rules (not an approximation — its own build caught itself on three
  separate real bugs, including one that hung the lint outright on `conformance/run.sh`'s own
  `HERE="$(cd "$(dirname …)" …)"` line before the fix), tells the corruption shape apart from the one
  deliberate, correct use of the same quote-splitting idiom already in this file (`$HERE` spliced into
  PART 23's `sys.path.insert`), and is cross-checked against `shfmt -tojson` (a real, independent bash
  parser) rather than trusted on its own say-so. Swept `conformance/run.sh` (the only checker script in
  this repo using inline interpreters): **zero live instances of the bug** — both known cases had
  already been fixed same-session, per SOUNDNESS-LOG — and 2 correctly-recognised safe interpolations,
  matching shfmt's AST exactly. Wired into `conformance/run.sh` itself, ahead of any engine build, so a
  future regression fails the whole suite before ~8 minutes of engine builds are spent on it.
  `conformance/mutation-gate.sh` goes one level further: for the release-gating checkers (PART 36
  verdict-document cells, PART 37 report-sink fail-closed shape, PART 38 zero-rule-policy refusal, PART
  39 report-consuming-verb re-disclosure, PART 83 byte-equality quadrant — 9 checkers total, pulled LIVE
  out of `run.sh` rather than a frozen copy), it feeds a poison document each checker MUST reject and
  requires a clean rejection (a literal `FAIL:` line where that is the checker's own contract, a specific
  nonzero exit code with no traceback where it is not) — never a crash, never silence, never an accepted
  poison. `conformance/canary/cannot-fail.sh` carries the REAL bug (not a synthetic stand-in) as the
  gate's own liveness proof: the gate's outermost check is the single readable assertion that its output
  contains the line `BROKEN  canary  cannot-fail`, in BOTH directions — missing OR the canary reading
  PASS are both treated as the gate having gone dark. Falsified before shipping: a real checker
  (`RS_PY_FAILCLOSED`) was deliberately given the same bug shape and the gate caught it (then the file
  was restored); the unmodified tree passes with only the canary showing broken; the canary's own crash
  (a `NameError`, not a `FAIL:` line) is reported as broken, not as a pass. NOT covered, stated rather
  than assumed: PART 2/3/12 and PART 29/32/34/47/57/59/60/61/62/67/68/69/70/72 — those rows drive real
  engine binaries over source fixtures rather than taking a JSON document directly, so "feed it a poison
  document" does not apply the same way; extending the gate to them is future work.

- **The versioning-narrative paragraph gains its ⟨0.34⟩ sentence — the gap `bin/spec-bump.sh 0.34`
  left behind, closed.** The bare declare-bump above landed the version literal but, unlike the
  ⟨0.31⟩/⟨0.32⟩/⟨0.33⟩ bumps, added no sentence saying ⟨0.34⟩ is non-additive, even though it genuinely
  is. Added, checked word-for-word against ⟨0.34⟩'s own SPEC clauses and against PART 80/83/84 rather
  than assumed from its own wording: two of ⟨0.34⟩'s three parts cost a consumer nothing (the ⟨0.33⟩
  cross-policy refusal's cause-naming fix for a report predating ⟨0.33⟩ is message-only — verdict, exit
  code and the gate document stay byte-identical; the `zeroMatch` §3.1 carve-out RELAXES byte-equality
  rather than tightening it), and the third breaks: `--policy` on any of the twelve verbs with no
  policy-derived field is now an exit-2 usage error where it was silently accepted before, bounded to
  invocations that pass the flag. The first draft of this insertion added a blank line before the
  following `**0.23 is a tier-1...**` block, splitting what has always been ONE continuous
  versioning-narrative paragraph (every ⟨0.30⟩–⟨0.33⟩ sentence was appended with no blank line) into
  two — which orphaned the existing MUST-ledger entry AND left the `0.23...` rung-history block
  unclassified for the first time, three findings from one formatting slip. Fixed by removing the
  blank line (restoring the single block, matching every prior rung's own shape) rather than writing a
  second classification entry for a split that should never have existed; `conformance/must-ledger.json`
  re-hashed to the merged block's new sha, with PART 80/83/84 added to the entry's exercised-by list
  for ⟨0.34⟩'s three parts. Also corrected PART 83's own header comment and its two `echo`/`print`
  lines in `conformance/run.sh`, which still read "records the divergence rather than resolving it" /
  "the §3.1 ruling is Tom's, open" / "unruled" — stale since `3601c04` landed the ruling itself, despite
  that commit's own message claiming the rewrite had happened. `must_ledger.py`: 517/517 classified, 12
  unenforced. `conformance/run.sh`: OK. `conformance/mutation-gate.sh`: OK.

- **⟨0.34⟩ gains its fourth part, and the OWED row for it: the PEEK SCOPE-MATCH PROPERTY, plus the
  conditional `dispatch-widened` fallback — SPEC §2/§6.2, conformance PART 85, four-way.** Closes the
  FOUR-WAY CARDINAL SIN found 2026-08-29 and fixed same-day with four genuinely different mechanisms
  (swift `7378f4f`, rust `27f4beb`, java `a034371`, ts `8584572`), which had landed in all four engines
  with no SPEC clause and no conformance row under it — exactly the ⟨0.34⟩ mistake ("ports ahead of
  rows") CLAUDE.md now names, at three times the scale that cost the first two follow-up fixes.

  **The property**, stated so the fix does not re-narrow to the instance that found it: a peek finding
  MUST be scope-matched against, or attributed to, any in-scope caller whose own analysis over the union
  of context and excluded material reaches the effect — not only the excluded declaration's own
  qualified name. §6.2's `<scope>` test now runs against the finding's attributed name AND against every
  in-scope function the peek's own resolution shows reaching it. Attribution (which declaration a finding
  NAMES) is unchanged; only the scope test widens.

  **`dispatch-widened`** is the conditional fallback where the responsible excluded declaration cannot be
  named with confidence: the finding is disclosed against the in-scope call site, as an `outOfScope[].class`
  value (never `excluded[].class` — the two `class` fields stay independent vocabularies), rather than
  dropped. It is CONDITIONAL, not mandatory four-way: only an engine whose peek unions in-scope and
  excluded material can ever reach the ambiguous case it exists for. candor-rust's peek never re-analyses
  in-scope files — it cross-references facts the primary scan already computed — so its attribution is
  never ambiguous and it MUST NOT be required to emit the class; swift, java and ts DO union and DO need
  it. An engine MUST NOT emit `dispatch-widened` where the declaration COULD be named with confidence
  (the over-charge direction).

  **PART 85** pins both, four-way, with the fixture shape all four fix commits share (an in-scope
  dispatcher through a shared interface/protocol/trait, a pure visible implementer, and a SEPARATE excluded
  conformer performing the denied effect, reached only through that dispatcher): a `deny Net Runner`-shaped
  scoped rule now catches it (the defect, closed); the unscoped form of the same rule stays a single
  finding (the pre-existing control, unaffected); a scope matching neither the declaration nor any reaching
  caller stays silent (the over-charge control). Each engine's cell also asserts `dispatch-widened` does
  NOT fire in this unambiguous fixture — the BACKLOG's own over-charge requirement — and a separate ts-only
  arm proves the class genuinely fires when attribution is truly unresolvable (an unattributable
  `paths`-mapped interface reference, reusing ts's own regression fixture shape). **Falsified against each
  engine's own pre-fix commit** in throwaway worktrees before being trusted: rust, java and swift all
  reproduce the exact silent exit-0 shape on `27f4beb^`/`a034371^`/`7378f4f^`; ts required `npm install` in
  its pre-fix worktree to run at all, then reproduced identically. The java fixture uses a FLAT
  compiled-output layout rather than a nested one, deliberately: a nested `classes/` subdirectory trips an
  unrelated, ancillary classpath-resolution bug the same fix commit also happens to close, which would
  have conflated two different defects in one row.

  MUST ledger: 4 new part-named entries (the property clause, the fallback clause, and the conditional
  clause, all PART 85) plus a re-hash of the ⟨0.34⟩ versioning-narrative block for its now-FOUR parts;
  521/521 classified, 12 unenforced (unchanged). `conformance/run.sh`: OK (see the run log). No existing
  row weakened; the skip-ratchet baseline is untouched.

- **SOUNDNESS.md and SOUNDNESS-LOG.md: seven entries for 2026-08-29's cardinal sins**, each with its
  commit and its measured evidence — the four-way peek scope-match sin above; rust-deep's `Drop` in
  move-captured closures and `drop(x)` container walking (`3e9848c`); swift's R33 deinit-glue binder-shape
  gap (`10dc79e`); java's record `ObjectMethods` contract-method reentry, falsified on 388 real jars
  (`3a84522`); candor-agents' `deny Unknown` compiling to nothing (`69e9e98`), the first time that repo had
  been attacked; the consumer-refusal class across `integrations/` (candor `0d483a8`/`ac4a71b`), the most
  consequential class found this session because it sits downstream of every completeness rung ever
  shipped; and the 13-of-13 standalone-checker survey (`90cee30`), the third "instrument that cannot fail"
  found in overlapping investigations the same week.

- **`conformance/gen_differential.py`: the multi-caller callback row, now unblocked** (ts `d5f6c0c`, swift
  `7a89dbc` both fixed the underlying fabrication first, per the BACKLOG's own ordering — "fix the engines
  before extending the generator here, or the generator will bless it"). A new compound shape,
  `callback_multi` (two entry fns sharing ONE HOF: one caller's callback performs the effect, the sibling's
  is pure), built directly in `build_cells()` since a single name/single accept-set cell cannot express two
  entry points sharing one declaration. **The acceptance rule is split, deliberately, because reusing the
  existing single-caller `acc_callback` tolerance here would rubber-stamp the exact fabrication this row
  exists to catch**: the effectful caller keeps the existing tolerance ({effect} | {Unknown} |
  {effect,Unknown}), but the pure sibling's accept set EXCLUDES the effect entirely ({} | {Unknown} only) —
  reporting the sibling's effect, with or without an `Unknown` alongside it, can only mean the engine
  inherited its neighbour's resolved target rather than resolving its own call site. Verified against the
  current (fixed) engines: all 4 agree on all 117 cells including the 9 new multi-caller ones, matching the
  BACKLOG's own measured table (rust hedges `Unknown` on both callers; java resolves per call site
  precisely; ts/swift now correctly answer pure on the sibling). **Falsified against the pre-fix binaries**
  in throwaway worktrees (`d5f6c0c^`, `7a89dbc^`): every sibling cell reddens as FABRICATION on both ts and
  swift, while the effectful-caller cells and the pre-existing single-caller `callback` cells stay in the
  accepted band — proving the new row would have caught the original bug without touching any existing one.

## [0.33.0] — 2026-08-26
- **SOUNDNESS.md closes R54 and R55, and a MUST-ledger sentence that was false is corrected.**
  R54 (`diff`) and R55 (`receipt`) still read `SILENT (open)` while four commits had closed them.
  The ledger entry for ⟨0.33⟩'s strictly-absent `scannedUnder` case claimed it was "pinned in the
  engines' own suites" — true of rust, java and swift, and not of candor-ts, which had no such test.
  A register that reads as considered is worse than one that reads as open.

- **MIGRATING TO ⟨0.33⟩ — who it breaks, what it costs, and the one command that discharges it.**
  ⟨0.33⟩ is NOT ADDITIVE. The cost was measured before the cut rather than estimated: **32 real
  third-party projects, 67 reports, 402 report×policy pairs, all four engines**, published **0.32.1**
  binaries as the producer against **0.33** HEAD as the consumer.

  **WHO IS AFFECTED.** Anyone gating a **STORED** report that a pre-0.33 engine produced — a report
  committed to a repo, cached between CI jobs, or published by a dependency and gated downstream. A
  pipeline that scans and gates in ONE run under ONE policy is **unaffected**: producer and consumer
  are the same run, so the recorded deny set IS the gate's, `P ⊆ P` holds by construction, and §3.1
  route equality means the scan route's verdict is byte-unchanged.

  **THE COST.** Of the 265 pairs that exit 0 under 0.32.1, **202 — 76.2% — become exit 2** under 0.33
  with the policy unchanged. That is not a rate to sample against; it is decided by one bit in the
  report. A report carrying any `peeked: true` class refuses **202 of 202**. A report carrying none
  passes **63 of 63**. **26 of the 32 projects** have at least one such class, so most repositories
  with a stored report will meet this on their first 0.33 gate.

  **THE REMEDY, and it discharges the cost in full.** Re-scan with a 0.33 engine **under the SAME
  policy the gate applies** — not merely *a* policy. That loose wording is the reading this rung
  exists to close: it is what let a peek bounded by `deny Net` be read as an answer about `Exec`.
  All **265 of 265** pairs green under 0.32.1 are green again after the re-scan. No residual tax, no
  permanently-refusing configuration, nothing to suppress or waive.

  **AND THE UNCOMFORTABLE PART, stated rather than softened.** The operators this hits are precisely
  the ones who followed ⟨0.32⟩'s own remedy — *scan with the policy* — because that is what puts a
  `peeked: true` class into a report in the first place. They migrated one rung ago and are being
  asked to migrate again, for a hole that remedy did not close. The wording was the defect and the
  wording is the fix: the rule is now the SAME policy, and `scannedUnder` is what makes it checkable
  instead of advisory.

  **WHICH WAY IT FAILS: CLOSED.** An absent `scannedUnder` is the EMPTY SET for the subset test, so a
  pre-⟨0.33⟩ report beside a `peeked: true` class refuses rather than certifies. Two controls say the
  refusal is not indiscriminate: **62 pairs** whose producer's deny set genuinely covers the gate's
  produced **0 refusals** — legitimate narrowing is not over-charged — and over the full cross-policy
  sweep of **918 gates**, **529 refuse correctly and none fails open**.

- **⟨0.33⟩ THE CROSS-POLICY HOLE — `scannedUnder`, and a gate that refuses a peek it did not
  commission.** `excluded[].peeked: true` was only ever true *relative to the deny set the producer
  held* — ⟨0.29⟩ bounds the peek to effects that policy DENIES — and the report never recorded what that
  set was. A consumer gating with a different deny set therefore got a definite answer to a question
  nobody asked, and it failed OPEN on `gate --report`, the supply-chain route, past every ⟨0.32⟩
  control, because the class really was read. Measured on candor-java 0.32.1 over a tree whose excluded
  source runs `Runtime.exec("id")`: `scan --policy 'deny Net'` exits 0 with `peeked: true` and
  `outOfScope: []`; `scan --policy 'deny Exec'` over the same tree exits 2; and
  `gate --report <the first report> --policy 'deny Exec'` answered exit 0, `no violations`.

  The envelope gains **`scannedUnder: { "deny": [ "<expanded rule>", … ] }`** under exactly
  `outOfScope`'s emission rule — present iff a policy was CONFIGURED and HONOURED, absent when none was
  configured, absent over a policy the engine REFUSED. The rules are recorded in the **expanded form the
  matcher used**, one element per rule, deduplicated and sorted: effect NAMES would reintroduce the
  flattening defect ⟨0.30⟩ closed one layer down (`pure` names nothing), and raw policy text fails OPEN —
  two configs defining `unknown-alias corp` differently give the identical line `deny Unknown[corp]` two
  meanings, so comparing raw text reads a producer that asked the weaker question as having answered the
  stronger one. A gate whose own expanded deny set is not a
  subset of it, over a report carrying any `peeked: true` class, answers `ok: false`, `incomplete: true`,
  exit 2, names the rules that went unasked, and points at re-scanning under **the SAME** policy. The
  ⟨0.24⟩ advisory verbs follow, as ⟨0.30⟩ and ⟨0.32⟩ each had to be amended to say.

  **NOT ADDITIVE, in the ⟨0.32⟩ direction and for the same reason.** An absent `scannedUnder` is the
  EMPTY SET for the subset test, so a pre-⟨0.33⟩ report carrying `peeked: true` fails closed — the
  producer's silence about the QUESTION must not be read as an answer about the CODE. It identifies a
  pre-rung producer precisely (under the ⟨0.29⟩ bound a class reaches `peeked: true` only when the
  producing scan held a deny rule) and the remedy is exact. §3.1 route equality holds BY CONSTRUCTION:
  on `scan --policy P` the producer and the consumer are one run, so `P ⊆ P` and the rule cannot fire.
  Conformance PART 69, reference-led — candor-java shipped it first, and candor-scan, candor-ts and
  candor-swift have since ported it. Each row PROBES that engine's own policy-scanned report for
  `scannedUnder` rather than reading a list here, so every one started asserting on its porting commit
  with no edit to `run.sh`; the three baseline entries were then deleted one at a time, each with the
  measurement that attributed the fall. **The DECLARATION has moved and the FLOOR has not.** SPEC.md's
  header now reads `**Version 0.33**` and all four code engines print `spec 0.33`; the released floor
  stays 0.32, because the spec repo tags `vX.Y` when the floor rises and there is no `v0.33`. *These two
  sentences said the opposite through the declaration bump — that the rung was reference-led and that
  the header still read 0.32 — which is the same sequencing error the bump made in the MUST ledger: a
  claim about the current state, written before the commit that changed it, and not re-read after.*

- **`check_agents_drift.py` now sweeps README.md and AGENTS.md for prose spec claims.** Checks 2 and 3
  read one JSON envelope in AGENTS.md and every JSON fence in SPEC.md; nothing ever read README.md, whose
  family table states the contract FIVE times as `**shipped (spec X.Y)**` and which is the first document
  a reader of the spec meets. Each of the four code engines gained a sweep of its own README at ⟨0.32⟩;
  the repo that DEFINES the version was the one left without one. The floor is derived from SPEC.md's
  `**Version X.Y**` line, the `(spec X.Y, informative)` marker is the escape hatch for a deliberate
  historical note, and a control fixture runs first so a silent sweep cannot be read as a clean one.
  SPEC.md itself stays JSON-only, for the reason check 3 already states: its prose is dense with true
  statements about past rungs.

- **The claim grammar's own example carries the `, informative)` marker.** The comment explaining why the
  grammar takes one to EIGHT separators quotes SPEC.md's aligned `"spec":    "0.32"` as the six-separator
  case — a historical illustration, not a claim about this repo's floor. `release-preflight` [2b] cannot
  tell the two apart, and from 0.33 onward it read that line as a bare-literal spec assertion left behind
  by the bump. The family's escape hatch is the marker this very file implements, so it is applied here:
  the illustration keeps its concrete version (which spellings were live in shipped documents at 0.32 is
  the point of the sentence) without becoming a release-day false positive at every rung.

## [0.32.1] — 2026-08-25

- **No contract change — the floor stays 0.32, and a patch is a build id rather than a rung.**
  `git diff v0.32..HEAD -- SPEC.md` is empty, which is how this family decides a patch mechanically, and
  the conformance suite pins the same floor on both sides of it. An engine declaring `spec 0.32` is
  conformant across 0.32.1 in either direction; no consumer needs to do anything.

  The tag exists because the family line carries ONE number. candor-java's v0.32.0 native binaries were
  never published — `native.yml`'s parity gate failed the build after the image reported `0 functions`
  over a tree the jar found 210 in — and `ENGINE_PIN`, which `candor update` and the Homebrew formula
  resolve for every engine at once, cannot move for one repo alone. So the family moves together, and the
  contract sits still while it does.

## [0.32.0] — 2026-08-25

- **The ⟨0.32⟩ bump left `spec 0.31` in five README rows and three SPEC.md envelope examples.** The rows
  described what was *published*, which is why they read as correct — but they move with the cut, like
  every other staged version string. The three envelope fences sat under a `**Version 0.32**` header:
  the drift gate holds AGENTS.md *against* SPEC.md and never read SPEC.md back, so the document defining
  the contract was internally inconsistent and no gate could see it. `check_agents_drift.py` now sweeps
  SPEC.md's own `"spec": "X.Y"` fences against its declared floor, with a control proving the
  `, informative)` exemption discriminates.

- **⟨0.32⟩ THE DESCRIPTIVE HEDGE NAMES `callers`, `impact` AND `path` — AND THE PIN THAT WAS MISSING IS
  THE ONE THAT CATCHES A REVERT.** §2 Rung A's ⟨0.32⟩ narrowing shipped for `show`/`map`, which OVER-hedged
  (the caveat replaced the answer). These three are the same clause read from the other side: they answered
  FLAT at exit 0 with no caveat on either channel over a report declaring an unread `excluded` class, in
  candor-rust, candor-ts and candor-java alike — an empty `direct` saying *nothing calls this*, an
  `affectedCount: 0` saying *safe to edit*, an empty `path` saying *this function does not reach that
  effect*, each asserted over code nobody read. That is the cardinal-sin direction, and §2 now says so
  beside the over-hedge one rather than filing it as more of the same. Their root key sets are already
  fixed, so nothing nests and the caveat keys join them at the root; candor-swift ships only `path` of the
  three and already hedged on both the populated and the EMPTY arm.

  **Conformance now fails BOTH reverts, and neither guard covers the other.** PART 40's oracle scored any
  document carrying a live disclosure key as `PASS hedged` before looking at anything else, so a hedge that
  ATE the answer was invisible; the two-entry `_rk` map that closed that for `show`/`map` is now
  `DESCRIPTIVE_RESULT`, derived from the oracle's own result-key table so the two cannot drift, with
  `whatif` the single deliberate omission because it answers `ok`. The OPPOSITE revert — back to a flat
  answer — never reaches that guard at all: carrying no disclosure key, the document falls through to
  `SKIP answers-from-the-stale-half`, and at the old baseline of 1/1/3/0 a full revert would have scored
  EXACTLY THE BASELINE and passed. Those four PART 40 tallies are now 0 (the 5 skips were precisely these
  cells), so a rise reddens the run. Both directions were falsified with a mutant engine rather than
  asserted: one shim produced `FAIL … descriptive-hedge-substituted-for-the-result` with PART 40 the only
  red part in the suite; the other left PART 40 GREEN and reddened the skip ratchet instead.

  **Filed, measured, and NOT fixed** (SOUNDNESS.md R54/R55): `diff` has no completeness reader in any of
  the three engines that ship it, and needs `gains`' PREFIXED dual-locator shape rather than this one —
  a bare `incomplete` cannot say WHICH of its two reports was partial. rust's `receipt` has none either,
  and TSV has nowhere a caveat has been *ruled* to go; the three candidate shapes and their costs are in
  the register, to be ruled in SPEC before any engine moves.

- **⚠ PART 68 SCORED A CRASHED ENGINE ON THE PREVIOUS ENGINE'S LEFTOVER BYTES.** Its rust, java and ts
  legs ran SEQUENTIALLY into the same four verdict paths, never deleted between engines, with every
  engine's stderr discarded. An engine emitting WRONG rows was caught, because it overwrote; an engine
  that CRASHED BEFORE WRITING was scored on whatever its predecessor had left there. MEASURED 2026-08-25:
  with the java leg pointed at a nonexistent jar, the part printed `java … OK` and the suite exited 0.
  The swift leg was immune only by accident — it lays its reports under its own `sw-` spelling for
  PART 63's reason, and so happened to write its own sinks.

  This is the false all-clear the suite exists to prevent, arriving inside the suite. A green cell has to
  mean *this engine answered*; here it could mean *some engine answered, once*.

  The sinks are now per-engine and deleted before each run, an absent or empty document FAILS THE CELL
  NAMING THE ENGINE instead of falling through, and the engine's stderr is kept so the failure quotes the
  reason rather than sending the reader back to re-run the suite by hand. **Falsified in both directions**:
  with a nonexistent jar the java cell reads `FAIL — wrote no verdict document for: twin rev one nohash …
  Error: Unable to access jarfile`, the part prints `-> DIVERGE` and the run exits 1; with the jar
  restored all four engines are green again. The swift leg now goes through the SAME runner, with its
  report-dir spelling as an argument rather than a private copy of the loop — a discipline an engine can
  be added without is one the next engine WILL be added without, which is exactly how this leg came to be
  the only safe one and to be so by accident.

  **The class was swept, and PART 68 was the only instance.** Everywhere else that drives several engines
  into a sink either derives the path from the engine label, uses a per-engine scratch directory, or
  already does delete-then-assert-non-empty (`zr_probe`, `ign_probe`, `vd_gate_probe`, `lr_probe`). That
  last is the harness's house pattern; PART 68 was the one place carrying neither half of it.

- **⟨0.32⟩ THE VERDICT-ROW IDENTITY MUST NOW HAS AN ARM — PART 68 — AND THE MUST LEDGER HAD BEEN
  OVERSTATING ITS COVERAGE.** §2 ⟨0.32⟩ states TWO MUSTs in one block: a multi-report verdict must be
  computed over `hash`-keyed units, AND *"a verdict row MUST carry enough identity for a consumer to
  tell two units apart… the sort key MUST include that identity."* The ledger classified the whole block
  as `"part": "PART 63"` — and PART 63 drives EXIT CODES only; it never opens the verdict document. The
  row half was recorded as exercised by a part that structurally cannot see it, which is the shape this
  ledger exists to make unwritable, arriving inside the ledger itself.

  MEASURED 2026-08-24, the row half was live in ONE engine: `gate --report` over two reports whose
  members both declare `go` and both violate `deny Exec` gave candor-java, candor-ts and candor-swift two
  BYTE-IDENTICAL rows (candor-rust had closed it the day before). All three have since shipped `hash`
  beside `fn`. PART 68 drives four engines over four cells — TWIN (two rows, DISTINCT, each carrying a
  non-empty identity, in identity order), REV, ONE and NOHASH. `rev` re-lays the SAME two bodies under
  SWAPPED file stems, which is what separates *the sort key includes the identity* from *the discovery
  walk happened to be alphabetical*; `one` pins a single-unit row's key set EXACTLY; `nohash` requires a
  producer with no identity to OMIT the field, without which the cheapest way to pass is to synthesise
  one from the name — the §2.2 join the clause forbids, wearing the new key's clothes. The instrument was
  proven with three mutants over a PASSING document before it was believed. The ledger now names both
  parts and says why the old value was wrong.

- **PART 5's ts fixture had drifted into incompleteness, and the ⟨0.32⟩ descriptive hedge found it.** The
  same day's four-way ruling made the descriptive verbs hedge over an `excluded` class the scan never
  opened. candor-ts's fixture is scanned IN PLACE inside its own checkout, so a scan of the single file
  `Cases.ts` publishes `excluded: [{class: "not-a-parsed-source", count: 29, peeked: false}]` — 29 sibling
  files this run never opened, which is TRUE and is what the key is for. `show` and `map` then correctly
  answered with §2 Rung A's CAVEAT DOCUMENT instead of their result document, and PART 5 — which
  compares the HEALTHY shapes — died with `KeyError: 0`. (⟨0.32⟩ has since NARROWED Rung A: those two now
  answer their result AND the caveat, so the shape PART 5 refuses is `{"functions"|"modules": …,
  "incomplete": true}` rather than the caveat alone. The root is an object either way, so the fixture
  finding and both halves of the fix below are unchanged.) The fixture is now scanned from a copy under
  `$W/tsfx`, exactly as the rust and java fixtures already are, carrying a `package.json` that keeps the
  report's `package` (and every entry `hash`) byte-identical; measured, the only difference is
  `excluded: []`. And PART 5's loader now recognises the Rung A shape and FAILS with a sentence naming
  the cause, because a fixture drifting into incompleteness is a recurring event and `KeyError: 0` says
  nothing about it.

- **⟨0.32⟩ UPGRADE IN THIS ORDER — POLICY FIRST, ENGINE SECOND.** ⟨0.32⟩ is not additive, and the shape
  that flips is the commonest CI layout there is: a SCAN step that produces a report and a LATER GATE step
  that judges it. The order below is the difference between a zero-red upgrade and a pipeline that goes
  red on artifacts nobody can repair.

  1. **FIRST, while still on 0.31**, add your policy to the SCAN step — `--policy <file>`, or
     `CANDOR_POLICY` — the SAME policy the gate step already uses. This is safe on 0.31: the peek runs, the
     excluded classes come back `peeked: true`, and if anything DOES go red it is a real finding in code
     the scan was previously not asked about. Nothing about it depends on the new engine.
  2. **THEN bump the engine pin.** Nothing new goes red: the reports your scan step now produces already
     carry the evidence ⟨0.32⟩ asks for.

  **Upgrading the engine FIRST instead** makes `gate --report` exit 2 (INCOMPLETE) over any report produced
  without a policy on a tree that has tests, build scripts, `.d.ts` files or a `dist/` — because the report
  says, correctly, that the scan never opened them. That INCLUDES reports ARCHIVED BEFORE the upgrade, and
  **no consumer can repair one**: the remedy is to re-produce it with the policy, which needs the sources.

  Measured end to end on candor-ts, with the control beside it — a tree carrying a `.d.ts` and a test file,
  under `deny Exec`:

      0.31 scan WITH the policy   -> exit 0, `peeked: true`  ->  gate at ⟨0.32⟩ -> exit 0   ← the ordered path
      0.31 scan with NO policy    -> exit 0, `peeked: false` ->  gate at ⟨0.32⟩ -> exit 2   ← the control

  **Scan and gate with the SAME policy.** A report produced under one policy does not answer another: the
  peek reads a class only as far as the PRODUCER'S deny set required, and the report does not record what
  that set was, so `peeked: true` earned under `deny Net` can certify nothing about `Exec`. That hole is
  FILED, not implemented — `FILE-SET-DESIGN.md` §8 — and until it is closed the same-policy discipline is
  the only thing standing in for it.

  **candor-ts carries one extra caveat, and it reaches ONE-STEP pipelines too.** ⟨0.32⟩ widened its
  excluded census to walk what the analysis walk walks: `dist`, `build`, `out`, `coverage`, `.next` and
  dot-directories used to be skipped by the census alone, so the two halves of one report disagreed about
  which files exist. Those files now appear in `excluded` (as `not-a-parsed-source`, or
  `outside-the-tsconfig-program` when a tsconfig is in play), and the peek reads them. Measured, byte-
  identical `child_process` code under `deny Exec` in one `candor-ts <dir> --policy` invocation:
  `candor-ts@0.31.0` answered exit 0 `policy ✓`; ⟨0.32⟩ answers exit 2 naming `dist/shipped.js`. So do NOT
  read "one-step pipelines are untouched" as covering ts — a shipped `dist/` that performs a denied effect
  was invisible and now is not. That is the rung working, and it is still a new red.

- **⟨0.32⟩ CODE THE SCAN DID NOT READ MAKES THE VERDICT INCOMPLETE (§2, §3.3).** ⟨0.30⟩'s arm keys on what
  the peek FOUND, and a peek that cannot open a file finds nothing — byte-identical to finding it clean.
  Measured: an unreadable `build.rs` holding `Command::new("curl")` answered exit 0 under `deny Exec`. A
  class the scan did not read now refuses on BOTH routes with byte-equal documents. Bounded to policies
  that carry a DENY rule: `peeked: false` also means "never asked", and reading that as unread code
  refused trees nobody had put a question to. PART 62, with the never-asked control on both engine rows.

- **⟨0.32⟩ THE CARVE-OUT IS THE QUESTION BEING ASKED NOW, NEVER THE PRODUCER'S HISTORY (§2, §3.1).** The
  clause above says the rule fires only under a policy holding a deny rule; it did not say how that is
  DECIDED, and two engines decided it by asking whether the producing scan had emitted `outOfScope`. That
  spelling deletes the rule in exactly the case it exists for: `excluded` is MANDATORY from ⟨0.29⟩ while
  `outOfScope` is omitted when nothing was asked, so a no-policy report over a tree with exclusions
  carries `peeked: false` with no `outOfScope` beside it. Measured 2026-08-24 — candor-rust and candor-ts
  refused it, candor-java and candor-swift certified it, on identical evidence; candor-rust's own A/B over
  795 crate×policy pairs found 90 that went scan=2 → gate=0. Such reports now fail closed, and that is the
  rung rather than collateral: the remedy is to SCAN WITH THE POLICY, which no consumer can do for itself.
  ⟨0.32⟩ is therefore **not additive**, and reaches further than ⟨0.30⟩ did. `pure` counts as a deny rule
  (empty effect list). The fail direction of the carve-out is stated in §2 and is a real limitation: an
  excluded file can hold a forbidden EDGE, and the peek is deny-only, so refusing `forbid`/`only` policies
  would be permanent with no remedy — a disclosure obligation is written in its place, and measured as
  implemented by NO engine today. PART 62 gains the arm four-way, plus `judgedElsewhere: true` ⇒ 0, a
  non-boolean `judgedElsewhere` ⇒ 2, and `pure` over a no-policy report ⇒ 2.

- **PART 67 — THE ADVISORY VERBS REFUSE WHEREVER THE GATE DOES (§3.1 ⟨0.24⟩), four-way.** ⟨0.32⟩ shipped
  its new verdict cause into `gate --report` on all four engines and into NEITHER of the two advisory
  verbs that answer `ok` over the identical bytes: `fix-gate --strict` exited 0 printing *"no deny/pure
  boundary crossings ✓"* and `unverified --strict` exited 0 printing *"every function … PROVABLY clean ✓"*
  over reports the gate beside them refused. Fixed four-way the same day (candor-rust `9bf3f2f`,
  candor-swift `2bf8de7`, candor-java `3682835`, candor-ts `9f22581`) with **nothing asserting it** — PART
  62 pins the CAUSE and drives the gate route only. The part is named for the RELATION rather than for
  ⟨0.32⟩ because this is the third time a new verdict cause reached the gate and not these two verbs
  (⟨0.24⟩ `unanalyzed`, ⟨0.30⟩ `outOfScope`, ⟨0.32⟩ `excluded[].peeked`), so the fourth needs a fixture
  here and not a rewrite. One tree per engine scanned TWICE — once with `deny Exec`, once with no policy —
  so the only difference between the two reports is whether the peek was ever put the question; the
  excluded file is CLEAN in both, which is what makes the refusal attributable to the document rather than
  to content. Six cells per engine: 2/2/2 over the unread report, 0/0/0 over the peeked control, the
  control being half the row because an engine that refuses everything scores a perfect 2/2/2. Falsified
  against binaries built from the commits BEFORE the fixes (rust `9bf3f2f^` reddens at 2/0/0, java
  `3682835^` at 0/0/0), and guarded by an instrument check that FAILS a fixture carrying any `Unknown` —
  `unverified --strict` has its own exit 1 there, which is neither 2 nor 0 and reads as the verb handling
  the case. Two §3.1 statements move from `pre-ledger` to part-named in the MUST ledger. Two further
  routes are pinned in the same part: candor-java's `--parallel`, which cannot gate and is therefore
  asserted on the DOCUMENT it writes (`excluded` byte-equal to a standalone scan, all three verbs
  refusing over it), and candor-ts's MCP `candor_gate`, measured rather than assumed to inherit from the
  reader it shares with the CLI.

- **PART 54's absent-key arm was measuring the opposite of ⟨0.32⟩, and the FIXTURE was what was wrong.**
  It scanned PART 48's DIRTY tree with no policy and asserted the gate stays green — `policy ✓` over the
  rung's own central case — so it went red the day the four engines closed their route split. The two
  rules never collided: an ABSENT `outOfScope` means *never asked* and triggers nothing (⟨0.30⟩), while a
  PRESENT `excluded[].peeked == false` triggers ⟨0.32⟩, and that clause needs an ENTRY. The arm now runs
  on the CONTROL trees, whose `excluded` is `[]`, with an INSTRUMENT CHECK asserting that before it gates —
  without one the arm silently degrades back into measuring ⟨0.32⟩. The original error was mapping ⟨0.26⟩
  *cannot answer* onto exit 0: in this family cannot-answer at VERDICT level is exit 2 INCOMPLETE.

- **FILED — the CROSS-POLICY hole (`FILE-SET-DESIGN.md` §8).** `peeked: true` is true only relative to the
  deny set the PRODUCER held, and the report does not record what that was. Scan with `deny Net` (the peek
  reads the class in full, `peeked: true`), gate with `deny Exec`: the `Exec` in the excluded file was seen
  and discarded as outside the producer's question, and the gate exits 0 where `scan --policy 'deny Exec'`
  exits 2. Undetectable from the document, and it survives every ⟨0.32⟩ control because the class really
  was read. Proposed fix: record the scan policy's deny set, or a digest, in the report.

- **⟨0.32⟩ A CONSUMER JOINS REPORTS BY `hash`, NEVER BY BARE `fn` (§2.2).** Measured in every engine:
  `gate --report` over one member refused a scoped rule at exit 2, and the SAME member gated beside an
  unrelated sibling exited 0 with `policy ✓` — adding a report, strictly more information, turned a red
  verdict green. Union is safe for EFFECTS and not for REASON CLASSES: a reason set is what makes an
  `Unknown` answerable, so borrowing one from an unrelated same-named function converts a refusal into an
  answer. The call graph needs the same treatment — `calls` names callees by bare `fn` — and an ambiguous
  callee CONTRIBUTES `Unknown[dispatch]` rather than vanishing. PART 63, four-way.

- **⟨0.32⟩ A PEEK MAY DERIVE THE FILE SET IT READS, AND CERTIFY FROM IT (§2).** An engine that reads
  compiled artifacts cannot otherwise answer for a tree that has not been built. Compiling a source and
  analysing the RESULT satisfies ⟨0.29⟩'s one-judgement-path MUST exactly — one classifier, resolved
  receivers. Two conditions: every file's derivation succeeds (a compiler that recovers from an error
  emits a body that throws where the untranslatable code was, so effects VANISH), and the derivation runs
  no code from the tree (this is the tool that certifies `deny Exec`; a scan must not become an
  execution). candor-java implements it; the source-reading engines have no case. PART 65.

- **⟨0.32⟩ `Exec` REACHES THE SUBPROCESS CAPABILITY, NOT ONLY THE LAUNCH (§1).** An invocation object
  carries its own payload — program, argv, environment — and travels fully armed, so constructing or
  configuring one is `Exec` exactly as spawning it is. Measured on candor-java, the family's lone
  launch-verb allowlist: `ProcessBuilder arm(String[] argv) { return new ProcessBuilder(argv); }` reported
  `inferred: []` and passed `deny Exec` at exit 0 — a fully-armed invocation assembled from caller-supplied
  argv, certified clean, because splitting build from launch across two functions left nobody holding the
  effect. Stated as a DENYLIST (read-backs like `get_program`/`command()` carved out) with an explicit MUST
  NOT on the allowlist form, which under-reports every verb it forgets. Bounded to invocation objects:
  option-builders for other effects (`OpenOptions`, request builders) stay pure, their resource arriving at
  a terminal verb charged at its own call site. PART 66, whose `readBack` and `lookalike` over-charge
  controls are what an engine that answers `Exec` for everything fails. Corpus A/B on candor-java: 933 JVM
  jars, 0 verdict flips and 0 functions losing an effect.

- **⟨0.32⟩ …AND THE CLASSPATH IT DERIVED AGAINST IS PART OF THE CLAIM (§2).** A compile that succeeds
  against the wrong version of a dependency emits bytecode the project does not build: a `static final`
  guard folds to `false`, javac deletes the branch as unreachable, and the effect disappears. So the
  classpath MUST come from the scanned root or an operator declaration — never from the tree's own build
  metadata, which would let the artifact being scanned choose the inputs that shape its own derived
  bytecode. candor-java adds `--peek-classpath`, the `peek-classpath` config key, and
  `CANDOR_PEEK_CLASSPATH`; a declared jar registering an annotation processor withdraws certification
  exactly as one under the root does. PART 65's dependency-outside-the-root row.

- **⟨0.32⟩ A CLASS OLDER THAN ITS SOURCE IS DISCLOSED (candor-java).** Compiled is not the same question
  as current. Measured as a live false all-clear: edit a file to add `Runtime.exec`, do not rebuild, scan
  under `deny Exec` — exit 0, certified, because every disclosure in the report was true of the bytes
  that were read and only which bytes those were was wrong. Rides `excluded` as `source-newer-than-class`.
  Claimed against the NEWEST copy of a class, never the last one read: a real project's exploded war held
  a second copy of nearly every class 14 months older, and last-one-wins reported 374 current sources
  stale against stale copies of their own classes.

- **⟨0.32⟩ A REFUSAL IS RECORDED BESIDE THE REPORTS IT WOULD HAVE WRITTEN (§3.3.1).** §3.3.1's arming
  rules cover a prefix the operator NAMED. A run given no `--out` still writes reports — to its default
  prefix — and a refusal leaves whatever the last successful run put there, readable as current. Measured
  in all four engines: scan a tree green, change it so it now violates, refuse for any reason, and
  `gate --report <tree>` answers `policy ✓` at exit 0 off the previous run's bytes. The only thing
  separating that from the covered case is whether a flag was typed.

  **Arming the default prefix is NOT the answer, and the clause records why, because it was tried:** a
  run that died in argv parsing replaced a COMMITTED report in candor-rust's own repository. Naming a
  prefix is a declaration; a default is a convention, and a convention does not license destroying a file
  the operator may be keeping. So the refusal is written BESIDE the reports, at `<prefix>.refused.json`,
  and overwrites nothing. `refused` joins §2.2's family-wide reserved segment set.

  Because it destroys nothing it can be written at the EARLIEST moment the prefix is known — during argv
  parsing — which is what lets it cover the argv-death case arming structurally cannot. The earliest safe
  moment and the earliest useful moment turn out to be the same moment.

  The marker carries its own `prefix` so §3.3.1's DIRECT-FILE locator is answerable: that form accepts any
  `.json` name whatever its dot-segments, so a consumer handed one file cannot recover the prefix from the
  filename and reads it out of the marker instead.

  **Failure direction, deliberately:** a lost marker fails OPEN (the status quo, so this is never worse
  than what it replaces); a stale one fails CLOSED, which is correct — the reports under it are from a
  scan whose successor refused. Pinned by PART 60, whose two controls are a completing run CLEARING the
  marker (or every later gate refuses off it for ever — the permanent-red mirror) and a normal answer when
  none is present (or "refuse always" passes every other row while deleting the tool).

  **Complete across the family.** candor-rust, candor-ts and candor-swift ship it and assert. **candor-java
  is N/A, measured rather than assumed:** a bare `candor-java <target>` persists NO report, so it has no
  default prefix for a refusal to leave stale, and its `--json <file>` sink is a NAMED one already armed
  under §3.3.1 — verified by seeding a green report there and watching a refusal replace it. A marker
  would record a hazard that engine does not have. Both obsolete skip-baseline entries were removed with
  it: a skip that is really an N/A erodes the ratchet exactly as a stale one does.

- **A RUNNER-ABSENCE SKIP IS NOT A RUNG, and PARTs 63 and 68 spelled it as though it were.** Both new
  ⟨0.32⟩ rows printed `swift SKIP — engine absent`, which is the ratchet's COUNTED form. The ubuntu leg
  carries three engines by design (no swift toolchain on those runners), so it reddened at
  `line:swift SKIP — engine absent` skipped 2, baseline 0 — while the macOS leg scored all four cells of
  both parts OK. The coverage had not dropped; the wording had.

  **Re-baselining would have been the wrong fix, and this is the argument.** There is one baseline file
  and two legs, so a count of swift's absence is true on one and false on the other — a runner condition
  filed where rungs live, and one that would need raising again for every future part that gains a swift
  row. That is the number "drifting upward one unremarkable commit at a time" `skip_ratchet.py`'s own
  header warns about. **Nothing is lost by declining to count it, because absence is already ratcheted
  harder:** `[6]`/`[6c]` FAIL outright when an engine is PRESENT but produced no report (the
  `TS_PRESENT`-vs-`TS_OK` split), and `CONFORMANCE_REQUIRE_ALL=1` on the macOS leg FAILs when one is
  absent at all. A row's `if [ -n "$SW_OK" ]` can only fall through when the engine is structurally absent
  on this leg, or the suite is already red.

  So the four rows move to the PARENTHESISED `-> SKIP     (…)` form the other fifteen absence sites (PART
  47's rows, PART 67's) have always used, which the LOOSE pattern does not match — still loud in the log,
  no longer a rung. The distinction is now written where the next person classifying a skip will be:
  reference-led ("this engine has not shipped the rung") takes the em dash and is COUNTED; runner-absence
  takes the parentheses and is not. **The ratchet keeps its teeth** — measured on a run with `CANDOR_TS`
  and `CANDOR_SWIFT` pointed at nonexistent paths: both rows print, the suite's own "not present on this
  runner" declaration is picked up, and the counted set is EMPTY where it was 2, while a reference-led
  `candor-scan (a) SKIP — …` line still keys and counts unchanged.

- **The drift gate held AGENTS.md against SPEC.md and never read SPEC.md back, so three of this file's own
  envelope examples still said `"spec": "0.31"` under a `**Version 0.32**` header.** Those fences are what
  an implementer copies, so a stale one teaches the wrong contract from the document that defines it — and
  this is the second bump it has happened on: at 0.30 candor-java's release preflight caught
  `"spec":    "0.30"` by hand, whose alignment padding had also defeated a sweep for the exact string.

  `check_agents_drift.py` now sweeps SPEC.md's own `"spec": "X.Y"` fences against the floor SPEC.md
  declares. Deliberately JSON-only, unlike the sweep the engines now run over their READMEs: this file is
  dense with prose rung references that are true about the past and must not move, so a prose sweep here
  would be a false-positive machine — while `"spec": "X.Y"` inside a fence is always a CURRENT-contract
  claim. Historical illustrations keep the `(measured at spec X.Y, informative)` marker §3.3.1 already
  uses, exempted per LINE because that is where this document puts it. A CONTROL exercises both halves on
  a fixture first: the check reads clean when the document is clean, when the pattern has stopped
  matching, and when the exemption swallows everything, and those three must not be one output.

## [0.31.0] — 2026-08-20

- **PART 59 — what a refusal owes its reader.** PART 56 scores the exit code and the absence of a NEW
  report. A four-lens release panel found three things it therefore could not see, all in the staged 0.31
  build: a single-FILE target of the wrong kind (PART 56 only ever passes a directory) certified green on
  one engine; the refusal document's `reason` misdescribed the cause on three of four (one said the gate
  config failed to load when the config loaded fine; two left the arming stub, which says the run
  crashed); and a PREVIOUS run's report survived the refusal at a named prefix, so `gate --report`
  certified it — PART 56 checks that no new report appears and cannot see an old one surviving, which was
  the whole defect.

  Row D is the control and is not decoration: every other row is satisfied by an engine that refuses
  EVERYTHING, so D scans a real target of each engine's kind and requires a real report with no
  placeholder. Calibrated against both original defects.

  The first version of row C seeded ts and swift at their DEFAULT prefix while seeding rust at a named
  one, and duly reported a divergence that does not exist — rust leaves a stale report at its default
  prefix too. §3.3.1 says "every prefix NAMED", so the row now compares like with like and the
  default-prefix question is filed rather than asserted here. A part that asserts behaviour the spec does
  not require is how a suite starts inventing the contract.

- The §2 envelope example declared `spec: "0.30"`. It is written with alignment padding, so the floor
  bump's sweep — which matched a single space — walked past it; `release-preflight [2]`'s separate
  bare-literal check is what caught it.

- **PART 57 arm E — the ⟨0.30⟩ peek must not feed `netPartners`.** The peek re-enters the scanner over
  the files a scan EXCLUDED, and `netPartners` is not policy-derived: it comes from the participating
  hosts plus the discovered config, and the peek walks the same target. An engine accumulating into
  shared state therefore files the excluded set's partner into the verdict, where the report cannot carry
  it and `gate --report` can only answer null. Measured in candor-rust the day the key landed.

  Two traps this row walked into, both of which produced a green that meant nothing. It first used the
  part's `deny Net[unknown-host]`, but once a partner is declared the host classifies as known-partner,
  so nothing matched and the policy-bounded peek stayed silent — arm E uses a bare `deny Net` and carries
  its own setup control. It then checked the REPORT, and had no teeth at all: rebuilding candor-scan with
  the guard deleted left the part green, because the report was always the correct half. The defect is in
  the verdict, and both documents are compared now.

- **PART 58 — an `outOfScope` entry names the file its function is in.** Found in candor-ts: two excluded
  files sharing a basename, and one function disclosed at the other's path. It gets its own part
  precisely because it is not a silent under-report — both functions were disclosed with the right
  effects and class, and every existing assertion passed. What was wrong was a locator, and a disclosure
  nobody can act on is worth little more than none. The control row requires both functions still
  present, since naming each function's own file is trivially satisfied by disclosing nothing. ts, rust
  and swift assert; java is excluded with a reason (its locator is the jar, so it has no per-source-file
  locator to get wrong).

- **PART 57 asserts ALL FOUR ENGINES — the ⟨0.31⟩ `netPartners` rung is complete.** Every engine names
  the config and the participating host, agrees byte-for-byte across `scan --policy` and `gate --report`,
  omits the key when no partner was declared, and omits it when a declared partner never matched. No
  engine skips this row.

- **PART 57 now asserts candor-java too**, and **conformance no longer runs on doc-only pushes.** Three
  CHANGELOG-only commits each bought a full 15-minute four-way suite tonight; the workflow now ignores
  root `CHANGELOG.md`/`README.md`/`BACKLOG.md` — the same licensed set `release-preflight [11]` already
  reasons about. Deliberately narrow: `conformance/README.md` is NOT ignored, because the ledger resolves
  `part` references out of files under `conformance/` and a README edit there can break it. An omission
  costs a run, never a false green.

- **PART 57 now asserts candor-rust too.** Two engines score all four properties; java and swift still
  SKIP with a stated reason and stay ratchet-counted, so the rung cannot un-ship unnoticed.

- **⟨0.31⟩ — `netPartners`: the ambient config that moved a verdict is named in it (§2 + §3.1).**
  MEASURED in candor-ts and candor-rust alike: under `deny Net[unknown-host]` a call to `partner.example`
  exits 1; adding `net-partner partner.example` to an ambient `.candor/config` exits 0 with `ok: true`,
  and no key names the file, its path, or the host. §3.1 already refuses that for `unknown-alias` —
  *"an operator reading a verdict changed by an ambient definition needs to see what the definition was"*
  — and its reasoning reaches this key while its MUST did not.

  The report envelope carries `netPartners: { config, hosts }`; the verdict carries the list of those
  records on both routes. **`hosts` is what PARTICIPATED, not what was declared** — a config listing
  twenty partners of which one matched discloses the one, because a list of everything declared buries
  the line that moved the verdict.

  **It is recorded in the REPORT, which is what makes it emittable at all.** `net-partner` anchors at the
  target and `gate --report` has no target; re-classifying through the consumer's own config would make a
  verdict depend on the reader's working directory. A verdict-only disclosure is therefore computable on
  one route and not the other — this was implemented that way once and reverted, the producing engine's
  own suite reporting *"pure: NOT byte-equal"*. The producer records it, both routes copy it, and they
  agree by construction.

  Separate key from `policyVocabulary` because the two ANCHOR differently (policy directory vs target),
  so one `config` field naming one source would be false about one of them. And the match must be the
  classifier's own: the first attempt normalised differently and `partner.example:443` never equalled the
  declared `partner.example`, so the disclosure was silently empty on every real run while the verdicts it
  reported on had flipped.

  **PART 57** asserts four properties on candor-ts — named, byte-equal across routes, additive, and a
  declared-but-unmatched partner disclosed nowhere. rust, java and swift SKIP with a stated reason and are
  ratchet-counted; the ports are open work.

- **⟨0.31⟩ — AN UNEVALUABLE TARGET IS THE FOURTH EXIT-2 CAUSE (§3.3).** A target that exists but holds no
  file the engine can read is a REFUSAL, not a clean scan: *"I found nothing to open"* and *"I opened
  everything and judged it"* are different claims, and exit 0 makes the second. ts, swift and java already
  refused this shape **without it being enumerated** — by ⟨0.24⟩'s own doctrine that is an engine minting
  a cause — and candor-rust answered `policy ✓`. The clause writes the cause down and brings rust into
  line.

  **It supersedes ⟨0.24⟩'s judged-nothing ruling for the SCAN ROUTE'S OWN TARGET, and only there.** A
  judged-nothing report presented to a verb, or chained as a dependency, stays verdict-preserving — the
  facade table in §2 depends on it. The distinction is **the walk versus the report**, and it is
  load-bearing: a produced `count: 0` report travels into the gate route, so a refusal keyed on it splits
  the verb (measured — an attempt keyed that way answered `scan --policy` 2 against `gate --report` 0 on
  its first run); a refusal keyed on the walk never reaches that route, because §3.1's byte-equality is
  quantified over *any report a scan produced* and this refusal produces none.

  Three boundaries in the clause, each of which a naive form gets wrong: a project of the engine's kind
  yielding ZERO UNITS is still an ANSWER (⟨0.24⟩'s premise, unchanged); the cause is PER-INVOCATION, never
  per-member (a scaffolded workspace member must not redden a real workspace, and swift `binary` targets,
  maven aggregators and ts solution roots all carry zero sources legitimately); and the ⟨0.30⟩ peek runs
  FIRST, so an effect in an unread file is named rather than silenced by the target being unreadable.

  Five locations moved together — the cause, the ⟨0.28⟩ carve-out it reconciles with, §3.1's lean on the
  enumeration, and the exit-2 **count**, whose own footnote records that a stale count has shipped three
  times. Seven statements classified in the MUST ledger; one recorded as unenforced with its reason (no
  row asserts remedy TEXT, and pinning prose is something this suite deliberately does not do).

- **PART 56 pins REFUSE-BEFORE-ENVELOPE.** §3.1's byte-equality is quantified over "any report a scan
  produced", so an engine that refuses at exit 2 must leave no report — once one exists, the scan route
  owns the gate route's answer over it. Measured the same day: the first ts/swift fix exited 2 from an arm
  after the verdict was written, leaving `--gate-json` saying `ok: true` and a report `gate --report`
  answered 0 over. Both directions are asserted (a dirty run MUST leave a report for its findings; a
  refusing run MUST NOT), and the row was calibrated by inverting the assertion.

- **PART 56 — a target with no analyzable source still reads what it excluded.** Found by corpus-testing
  the PUBLISHED 0.30.0 hours after it shipped: a declarations-only package whose `.js` performs the denied
  effect answered `no TypeScript sources`, exit 2, and named nothing, where candor-rust over the analogous
  shape named the function. Fixed in candor-ts and candor-swift; this pins it. Two shapes, and the second
  is the point: the IDENTICAL tree with a CLEAN excluded sibling must still exit 2 and name nothing —
  without it, a fix that merely stops refusing passes shape A while answering `policy ✓` at exit 0 over a
  tree with zero analyzed files, which is exactly what candor-ts's first attempt did. That control then
  caught the same false green in **candor-rust**, which is NAMED as a divergence every run and filed in
  candor/BACKLOG.md rather than asserted away. java is excluded with a reason: its class-directory/jar
  target has nothing beside it to peek.
  **Correction, same day:** the row first called candor-rust's exit 0 here a filed defect. It is the
  spec's ruling — §⟨0.24⟩ makes `analyzed.count == 0` a DISCLOSURE obligation, "verdict-preserving, exit
  unchanged", and candor-rust's own `gate-equivalence` row `judged-nothing` pins it. A fix was written
  before the contract was read and broke §3.1 route equality on its first run (scan 2 vs gate 0), which is
  how the ruling surfaced. The row now names the ts/swift-vs-rust split as an open SPEC question — which
  convention the family wants — rather than as an engine defect.

- **The self-differential generators run their four engines concurrently.** Profiling the suite by its
  silent gaps (rather than by part headers — see below) put 168s of 386s in five generators, each
  driving four engines in sequence over workspaces that share nothing. PART 55's matrix, P3
  trust-monotonicity and P2 chain-idempotence now run theirs in a thread pool: **386s → 351s** locally,
  output byte-identical, and both probed generators still fail under their own injected fault, which is
  the only thing that makes a faster gate worth having.
- **A faster version of this was written and thrown away, correctly.** Launching all five generators from
  the top of run.sh gave 234s — and 20 `DECLARED COVERAGE` violations, because a part's slice must name
  the engines it declares and hoisting the invocations out left five parts claiming four engines they no
  longer mentioned. The regex could have been satisfied with a comment naming `$JAR`; that is gaming an
  honesty check. The audit is worth more than the 117 seconds.
- **Two profiling methods were wrong before one was right.** Timestamping between `[NN]` headers
  attributes a part's cost to its neighbour (work happens before the header prints), and `part.sh`
  slices do not reproduce it — `part.sh 32` runs in 2s where the profile claimed 154s. Measuring the
  raw silent gaps and naming the section each precedes is what actually located the cost.

## [0.30.0] — 2026-08-19

- **PART 55 — the generated policy matrix.** The peek must reach the GATE's own judgement over identical
  code, placed in scope and out. No cell carries a hand-written expected value, so a policy form nobody
  anticipated is covered the moment it is added. It found three defects on its first run (swift and java
  dropping a rule's class filters; java's peek running with an empty config, so `net-partner` was never
  seen) and then the ts/swift corrupt-key hole in the advisory verbs.
- **§2 now states what conformance pins**: `pure` denies every effect except `Unknown`; a rule's class
  filters and scope narrow the peek exactly as they narrow the gate, matched against a project-relative
  qualifier rather than an absolute path; and the advisory verbs follow the gate's incompleteness. §3.3(c)
  states the no-`violations`-key property explicitly, as (a) already did for its own shape.
- **PART 55 declared four engines and had never asked the fourth.** run.sh passed the generator
  `$(dirname "$SW_BIN")/../..` — correct under the shell's LOGICAL `..`, wrong under the kernel's
  physical one, because SwiftPM makes `.build/debug` a symlink to `.build/<triple>/debug`. It resolved
  to `.build`, the generator probed one level too deep, found nothing and printed `swift -> SKIP (engine
  not built)` on every run, including full runs on a machine with swift built and passing. Swift's peek
  is a hand-mirror of the gate rather than shared code, so it is the engine the matrix most exists to
  hold. Fixed to pass the package directory, and the generator now **exits** when `CANDOR_SWIFT` names an
  engine whose binary is absent, rather than dropping the column — run.sh's own SW_PRESENT/SW_OK note
  makes that distinction and this file did not honour it. Now 40 cells over 4 engines, 0 disagreements.
- **A new shape and a vacuity ledger.** `deny Net Unknown[unresolved]` pins the reason-scoped-Unknown
  form, unpinned until now and most consequential in the two engines whose peek is a hand-mirror. And
  the matrix now reports how many shapes are **load-bearing** (6/10) and names the inert ones: a cell
  whose GATE answers 0 is satisfied by a peek that also answers 0, including a peek that does nothing,
  so a cell count alone overstates what the matrix knows. The four inert shapes are inert by design;
  the point is that a shape going inert by ACCIDENT can no longer read as coverage.

- **PART 55 answers under its own fault, and the probe registry now enumerates from disk.**
  `gen_policy_matrix.py` grew a fault hook, so `probe_check.py` can force its peek verdict to 0 and
  watch the matrix go red — a generated matrix that cannot be seen to fail is a green with no evidence
  behind it. `probe_check.py` also lists `gen_*.py` from the directory instead of from its own two
  tables, which immediately surfaced two generators filed in neither; both now carry a stated reason.
  Every workflow here declares `timeout-minutes` (release-preflight [7b]).
- FILE-SET-DESIGN.md opens with the ⟨0.30⟩ reversal — it described the ⟨0.29⟩ design in present tense
  under a "not yet built" header, and SPEC.md sends readers to it. README.md's engine table claimed spec
  0.8. AGENTS.md gains the peek.

- **Spec floor 0.30.** The declaration this build emits as `candor.spec` moves with the family; see
  candor-spec's changelog for the rung.

### ⟨0.30⟩ — a non-empty `outOfScope` makes the verdict INCOMPLETE (exit 2)

The **first non-additive rung**: no field is added or removed, but a tree that passed under ⟨0.29⟩ can
exit 2 under ⟨0.30⟩, so upgrading is a decision rather than a drop-in. §2's peek block is unchanged in
shape and in emission rule; what changes is what a gate DOES with it.

⟨0.29⟩ required that an out-of-scope finding MUST NOT move the verdict, on the assumption that the peek
surfaces uncertainty. Measured on published 0.29.1 it resolves a CONCRETE denied effect and names the
function — `axios` 37 functions `performs Net` at exit 0 with `policy ✓`, plus `node-fetch` 15, `ky` 9,
`execa` 9, `zx` 3, `ofetch` 1. The reversal is that measurement, not a preference.

Exit 2 rather than exit 1: the findings are never `violations` and never `functions`, because the gate
did not judge those units. §3.3 gains **(c) an INCOMPLETE SCOPE** as a third exit-2 cause — neither a
broken gate CONFIG nor an unreadable file, but files that were readable and deliberately not opened —
and §3.1's clause that leaned on there being exactly two is updated with it.

Bounded by the ⟨0.29⟩ rule that `outOfScope` carries only effects the policy DENIES: across 27 real
packages the rung flips 6 and leaves 14 green. Present-and-empty stays exit 0; an ABSENT key is ⟨0.26⟩
*cannot answer* and does not trigger, so pre-⟨0.30⟩ and no-policy reports are unaffected.

Conformance: **PART 48**'s verdict arm amended (the exit-code half reverses; the membership half stands,
and a new arm asserts the finding is never reported as a violation), **PART 53**'s controls now assert
the split (a peek that finds the denied effect answers 2, an asked-and-clear peek answers 0), and
**PART 54** is new — both routes reach the same exit with byte-equal verdict documents, a corrupt key
fails closed in both positions, `pure` answers 2, and `unverified --strict` follows the gate.

### Backfilled — the changelog was missing two rungs

§8 jumped from 0.30 to 0.27 while the header promised it "lists every rung's contents", so the ⟨0.29⟩
rule this release reverses had no entry to reverse. **0.28** (the REPORT-sink arming: the report sink is
armed on exit-2 exactly as the verdict sink is, so a fail-closed manifest-carrying empty replaces the
previous run's report; plus §6.2's `ignored` disclosure for policy lines the parse dropped) and **0.29**
(the FILE SET: `excluded`/`outOfScope`/`peeked`, the per-function `incomplete` surface, and the rule
that a class is `peeked` only if every file of it was read) are now recorded.

## [0.29.1] — 2026-08-18

- **The generative differential asks about `argv`.** It did not, and that absence is why the four engines
  answered one question two ways without a green run ever noticing: candor-rust charged
  `std::env::args()` as `Env` from the start, while candor-ts's `process.argv`, candor-swift's
  `CommandLine.arguments` and candor-java's `ProcessHandle.Info.arguments()` all read PURE until a
  cross-engine parity sweep asked directly. §1 already decides it — `Env` is "reading environment
  variables / **the process environment**", and argv is process-startup state delivered by the same
  `exec` as envp, which is how a secret reaches a program as `--token=…`. So the engines were moved to
  §1's existing wording; **SPEC.md is unchanged, and this stays a within-spec patch.** The new case
  generates four shapes per engine, and is calibrated: removing ts's arm prints `(pure)!D` for ts on all
  four while the others say `Env`.

## [0.29.0] — 2026-08-17

- **§3.3.1's sink-arming transcript is marked `informative`.** The `spec 0.28` inside it is a
  MEASURED capture, not a template: rewriting it at each floor bump would falsify the record of what
  was observed. The marker is `release-preflight [2]`'s own, so the string can stay honest and the
  bump-miss detector stays sharp.

- **⟨0.29⟩ PART 51 gained `twoLit`: both path positions literal, both published.** The row shipped with
  three functions and could not see the case where a two-path op's positions are BOTH literal —
  candor-rust and candor-ts published position 0, observed that every position was a literal, and
  therefore called the surface COMPLETE, so `allow Fs /tmp/lit` certified a copy into `/tmp/dst` at exit
  0. A false all-clear assembled from two correct-looking halves: the right completeness verdict computed
  over more positions than the surface lists. Found by generating a case per `fs` export in each engine
  and diffing the four — which is exactly what a hand-written row cannot do, and what the row itself was
  written from.
- **⟨0.29⟩ two conformance instruments that could not fail, and a verdict line that ran its own words.**
  PART 47 asserted `unverified:fix-gate --strict` == 2:2 over a `forbid` policy with nothing showing those
  verbs ever exit otherwise — an engine refusing UNCONDITIONALLY satisfied it while answering nothing, and
  2 is the CAUTIOUS value, so the failure would have looked like rigour. The same verbs now also run over
  the answerable deny-only policy: 0:0, four-way. `only_check.py`'s report-route arm grepped `AS-EFF-009`
  — `forbid`'s code — for a form that emits `AS-EFF-011`, i.e. it was aimed one identifier to the left of
  the leak it exists to catch. And the three summary fragments added for PARTs 51–53 carried unescaped
  backticks inside a double-quoted `echo`, so bash ran `Fs`, `peeked` and `ok` as commands and the words
  vanished from the line the suite prints as its verdict.

- **⟨0.29⟩ §2 a literal surface is read from the LOCATOR POSITION.** §4 already stated it for the `Exec`
  head — argv[0] is the program, and `spawn(tool, "curl")` with a dynamic head must not refine — and the
  same rule was never written for the other three surfaces. MEASURED: `write(userPath, "/tmp/lit")`
  published `paths: ["/tmp/lit"]`, the BYTES, so `allow Fs /tmp/lit` certified a write to a
  runtime-controlled destination at exit 0 in two engines while the other two failed closed. Where an
  operation takes several locator positions the surface is complete only when EVERY one is a literal.
  Conformance PART 51, over-charge control included: a fully-literal write must still certify, or the
  rule is satisfied by giving up the surface.
- **⟨0.29⟩ §2 `peeked: true` means every file of the class was READ.** The rung made the flag an outcome
  and stopped one level short: the peek runs the engine's ordinary path, so it writes its own ⟨0.21⟩
  `unanalyzed` manifest, and every engine discarded it — an excluded file that failed to parse inside the
  peek published `peeked: true` beside `outOfScope: []`. A producer publishing a claim it holds the
  disproof of. Withdrawn PER CLASS; an unattributable unread file withdraws all. Conformance PART 52.
- **⟨0.29⟩ §2's refused-policy clause had one implementation.** "Over a policy the engine REFUSES, the
  key is ABSENT" shipped WITH the rung; three of four engines published `outOfScope` at exit 2 anyway.
  A MUST can exist in the spec and in one engine. Conformance PART 53 — and the §2 statement's MUST-ledger
  entry now names PART 48 + PART 53, because PART 48 owned the clause and could not see this half of it.
- **⟨0.29⟩ §6 `AS-EFF-011` — `only` gets its own code.** It charged `AS-EFF-009` for one commit, on the
  reasoning that the code already means "calls into a layer a declared dependency rule forbids" and an
  `only` is one — true about the ENGINE, wrong about the CONSUMER. A code is what a CI suppression, a
  dashboard link and an alert filter key on, and the two forms are opposite constructs with opposite
  remedies. **Decisive argument: timing.** An existing `AS-EFF-009` suppression means "I accepted a
  `forbid` crossing"; shipping `only` under it would make that suppression silently begin muting a class
  its author never accepted — a fail-open change to an operator's config, made by us and invisible to
  them. Free before release, breaking after. PART 49 asserts both halves (011 present, 009 absent).
- **⟨0.29⟩ §3.1's answerability list was a CLOSED ENUMERATION and `only` had nowhere to join it.** It
  read "exactly three refusals", so §6.2's `only` clause pointed back at a list that did not contain the
  rule it was pointing about. *A rule stated as a COUNT of its members stops being true the next time the
  domain grows* — the count is gone and the members carry it. `only` is now the fourth entry, with the
  stricter reason it is unanswerable for.
- **⟨0.29⟩ PART 4 could not see a new rule kind.** The four-way grammar differential — the part that
  exists to catch exactly the divergence where two engines omitted `only` from `parsepolicy` — read three
  keys and stopped, over a battery containing no `only` line. Both fixed: the battery gained well-formed
  AND malformed `only` lines (every engine must DROP the same lines, not just accept the same ones), and
  the comparison a fourth key, read with `.get` so an engine that has not shipped the kind DIVERGES rather
  than crashing the differential.
- **⟨0.29⟩ §2.1 `resolves` names `incomplete`.** The rung that closed an overloaded absence INSIDE a
  report (`paths` absent = "no path" or "a path I could not see") left an overloaded absence ABOUT the
  report: a consumer could not tell a producer that computes undetermined locators and found none from one
  that never computes them. That is what `resolves` is for, and the `fs` clause beside it makes the same
  argument. All four declare it; PART 50 asserts the declaration before reading any absence as meaningful.
- **⟨0.29⟩ §2 `incomplete` — STATED OVER THE CONDITION, not over one use of it**, and pinned four-way by
  **PART 50**. The field was named only in §2's chained-JOIN clause ("a join that carries the effect and
  drops `incomplete` lets a benign literal in the consumer certify what the dependency declared
  uncertifiable"), and nothing said a PRODUCER had to emit it — so candor-ts and candor-java computed it
  internally and published nothing, the join had nothing to carry, and the rule about the join was vacuous
  for half the family. **A rule written over the instance that was measured rather than over the condition
  that produces it, for the fourth time in this document.**
  The harm is a FALSE ALL-CLEAR on a configured gate, and only across a boundary: a dependency whose `Fs`
  path is a runtime value published nothing to say so, and a consumer that ALSO wrote one allowed literal
  joined `paths: ["/tmp/lit"]` with no marker — `allow Fs /tmp/lit` answered `policy ✓` in two engines and
  AS-EFF-008 in the other two, on identical code. `Net` was already covered because ⟨0.20⟩ gave it a wire
  form of its own (`netClass ∋ unknown-host`); `Fs`/`Exec`/`Db` had none. **PART 50's row is the CHAINED
  VERDICT, not the field**: in one package every engine already fails closed (AS-EFF-008 keys on "no
  visible literal"), so a single-crate row passes on all four and proves nothing. Falsified two ways —
  not emitting the field, and emitting it without joining, fail with different diagnoses.
- **⟨0.29⟩ §6.2 `only <A> -> <B> [<C> …]` — the PERMISSION form** (AS-EFF-009), pinned four-way by
  **PART 49**. `forbid` can state a prohibition but not a permission, and it **fails OPEN**: the
  dependency you forgot to prohibit is silently permitted, so "this package is a leaf" could only be
  spelled as an enumeration that does not cover a package added tomorrow and says nothing about it — the
  allowlist hazard this document refuses throughout the ANALYSIS, sitting in the POLICY LANGUAGE. `only`
  fails SAFE. Found by pointing candor's own architecture gate at candor, where the natural
  `forbid <pkg>.model -> <pkg>` self-fires because a scope matches a contiguous run of segments.
  Three rulings an implementation MUST follow, each of which could plausibly have gone the other way:
  `A -> A` is IMPLICIT; the walk STOPS at a permitted scope and DESCENDS THROUGH `from`; and zero-match is
  measured on `from` ALONE, unlike `forbid`'s either-endpoint count. `only` is unanswerable from a report
  for a stricter reason than `forbid` — it asks whether EVERYTHING reached is on a list, so an omitted
  crossing turns a green into a claim of COMPLETENESS — and a route that discloses it MUST also REMOVE it.
  **That last sentence is in the clause because two engines failed it.** candor-rust and candor-java each
  disclosed the rule and evaluated it anyway, printing a violation beside their own statement that the
  rule could not be evaluated; both had the removal site fifty lines from where the kind was added.
  **PART 49 found the rust one, but only after the row was falsified and rebuilt twice**: with an
  `only`-only policy every engine refuses before evaluating anything, and over a wholly pure fixture the
  report carries no graph to walk — so the row needed an answerable rule beside it AND an effect in the
  tree before a leak could show itself. Its checker records that the ts arm still cannot fail (that
  engine passes an empty call graph on the report route, a second structural guarantee), because a reader
  must not take four MATCHes for four equally strong arms.
- **⟨0.29⟩ PART 47's naming row STRENGTHENED — from "the word `forbid` appears" to the RULE TEXT.** The
  weaker form carried a comment saying it was weaker than it looked and why: two engines could not
  satisfy the stronger one. Re-measured before changing anything, and the filing was half wrong — rust,
  java **and candor-ts** all printed `forbid model -> model`; only candor-swift printed a bare count. A
  two-engine item was a one-engine item. Both engines' messages now carry the rule in `why` itself rather
  than relying on a caller's prefix, because three ts callers print `why` alone (including the MCP agent
  channel). Falsified: reverting swift to the count-only message fires the new arm, with a diagnosis
  distinct from the never-says-`forbid` one.
- **⟨0.29⟩ §2 THE FILE SET — what a report says about code it never opened** (FILE-SET-DESIGN.md, rung 2
  of 4: *disclose + peek*), pinned four-way by **PART 48**. ⟨0.21⟩'s `unanalyzed` names files an engine
  OPENED and could not read; nothing named files it never opened at all, and a consumer cannot tell the
  two apart because `analyzed.count` is a NUMERATOR whose denominator — the file selector — is invisible.
  Measured 2026-08-15/16, one fixture shape per engine (a same-language `Exec` outside the selector, under
  `deny Exec`): **all four answered `policy ✓` / `no violations` at exit 0**, with no stderr note, no key
  and no exit code. A false all-clear under an explicit deny, in every engine — and the four AGREED, which
  by this project's own rule is the weakest evidence available: common-mode, and here common-mode wrong.
  - `excluded: [{class, count, peeked, reason}]` — the scope, ALWAYS emitted including `[]` (⟨0.27⟩'s
    zero-match rule; under ⟨0.26⟩ an absent key means *cannot answer*). Counts, never file lists.
  - `outOfScope: [{fn, path, effects, class, reason}]` — the peek. **MUST NOT move the verdict**: never a
    `violation`, never in `functions`, exit code unchanged. Emitted only when a policy is configured AND
    honoured, and only for effects it DENIES.
  - `peeked` is load-bearing, not descriptive: an empty `outOfScope` is a claim about the classes marked
    `true` and no others. candor-java cannot read an uncompiled `.java`; candor-swift will not read
    `.build/`. Without the flag their `[]` certifies files nobody opened.
  - `class` tokens are **engine-chosen and not interchange vocabulary** — the selectors differ per
    language, and a shared enumeration would force one engine to file its exclusion under another's name.

  **PART 48's rows are the BOUNDS, not the finding**, because a part asserting only "the warning fires"
  passes against an engine that reports every file it ever skipped: policy-bounded (`deny Net` says
  nothing about the same `Exec`), policy-scoped (no policy ⇒ the key is ABSENT, since `[]` would be a
  claim), verdict-unmoved, and the CONTROL — a project with nothing to exclude still emits `excluded: []`,
  without which the part passes against an engine that fails everything. **Falsified five ways on the real
  harness before it was trusted**, each perturbation producing its own diagnosis.

  **The TWIN arm is how the "never a second analysis path" MUST became observable at all.** No row can
  read which code path produced a finding, and a MUST no row exercises is what the ledger exists to stop
  accumulating — so each engine is asked the same question twice, through the peek and by scanning that
  code as an ordinary target, and the two effect sets must agree. It does not prove one path; it fails
  exactly when two have diverged.

  *Not covered, and recorded as a decision rather than left to be discovered: a file in no language the
  engine reads. A project whose `Exec` lives in `scripts/deploy.sh` is still one where "candor says no
  Exec" is a dangerous sentence (FILE-SET-DESIGN §3, N3).*
- **PART 47 now binds the ADVISORY siblings of the report route, not the gate alone.** §3.1's
  answerability MUST covers every verb reading a §2 report; the part pinned `gate --report`, so the
  siblings drifted in silence. Measured over a `forbid`-only policy: `unverified` and `fix-gate` emitted
  `{"ok": true, …}` at exit 0 in rust, ts and swift — rust in prose, *"no deny/pure boundary crossings in
  this report ✓"* — while candor-java, the reference engine, disclosed and withheld `ok`. All four now
  reach exit 2 under `--strict`, which is the form where the exit IS the answer, and the row asserts it.

- **RETRACTED, one commit after it landed: the §6.2 `forbid`-on-a-report clause.** It was wrong in three
  ways a review found and the commit that wrote it did not. (1) It said the behaviour was "specified
  nowhere" — §3.1's ⟨0.24⟩ ANSWERABILITY rule had specified it since 0.24 and names `forbid A -> B` in its
  own list, so the register briefly held two entries for one MUST, one pinned and one not: a drift channel
  dressed as a pin. (2) Its stated ground was FALSE and had already been retracted one section up — it
  claimed a report's `calls` graph is effect-relevant so a crossing into a pure unit is invisible, but
  §2.2 requires the SIDECAR to carry every project function's edges including pure ones, and PART 1b pins
  that; §3.1's `allow` bullet had already corrected exactly this reasoning ("Uniform refusal is the
  requirement; the wire's contents are not the reason"). (3) It stated the refusal UNCONDITIONALLY, which
  contradicts §3.1's precedence ruling — where a certain violation stands beside the refused rule the gate
  exits 1 with the rule disclosed as `unevaluated`, and all four engines do exactly that. A rule stated
  over the INSTANCE that was measured rather than over the CONDITION, for the fourth time in this
  document, in the section whose own commentary names that hazard. §6.2 now POINTS at §3.1, and the
  retraction note stays in place: a wrong clause deleted without its reason is a clause somebody rewrites.
- The descriptive scope-matching paragraph went with it. It described matching as a segment-prefix; the
  normative rule is a CONTIGUOUS RUN of segments anywhere in the FQN, exact but for a prefix-matching last
  segment — an infix rule. Its conclusion was right and its mechanism was not, and the mechanism is what a
  reader generalises from. The limitation it described lives in the umbrella backlog as the ⟨0.29⟩ `only`
  proposal, which is where the fix is.
- **PART 47 hardened, after a review showed its report-route assertion could pass for two unrelated
  reasons.** It asserted one integer. Now: the report must EXIST and be non-empty (an absent or empty
  `--report` path also exits 2 in all four engines, so an `ls` glob that missed would have printed MATCH);
  the SAME report under a deny-only policy must exit 0 (otherwise a broken report route refuses everything
  and the row proves nothing); a `deny Fs` + `forbid` policy must still exit 2, which is the row that
  separates REFUSED from SILENTLY DROPPED — a one-rule policy could not, because dropping the only rule
  trips the ⟨0.28⟩ zero-rule refusal at the same exit code. Calibrated rather than reasoned: an unknown
  rule kind every engine really does drop exits 0 beside the same deny, where `forbid` exits 2. Plus the
  refusal must say `forbid`, and an absent engine now prints SKIP instead of being counted silently in a
  summary that said "every engine".
- The ledger binds PART 47 to §3.1's statement, which was `pre-ledger` and unbound — the statement the
  part actually exercises.


- **§6.2: a `forbid` rule MUST NOT be evaluated from a REPORT, and conformance PART 47 pins it.** A
  report's `calls` sidecar is EFFECT-RELEVANT — an engine keeps the edges that carry an effect — while
  `forbid` matches on NAME, so a crossing into a wholly PURE unit is absent from the graph and the rule
  reads GREEN where a scan fails. An engine given `forbid` on a report route must refuse at exit 2 and
  name the rule, never evaluate it and never drop it silently.

  **This records behaviour all four engines had already converged on independently**, each naming the
  effect-relevant call graph as the reason, and which nothing specified or pinned. Written down because
  unanimous good judgement is not a contract: a refactor of any of the four could regress it to a silent
  green with no row to notice — the "a pinned clause with no row still drifts" lesson from PART 39, one
  level earlier. PART 47 carries the SCAN route as its control, so a refusal cannot pass on an engine
  with no layering support at all, and both directions were falsified.

- **§6.2 also states a consequence of scope matching** that writing a real layering policy hits at once:
  a scope is a segment-prefix, so it contains its own sub-scopes, and `forbid a.b.model -> a.b`
  self-fires on every call inside `a.b.model`. "This package may depend on nothing outside itself" is
  not directly expressible; a leaf can only be protected by enumerating what it may not reach, and that
  list does not cover a package added later.

  Both found by pointing candor's own architecture gate at candor for the first time.
## [0.28.2] — 2026-08-15


- **`conformance/.gitignore` covers the preflight's reuse stamp.** A local cache of which SHAs were
  green, so `release-preflight` [11] can tell whether anything that could change the answer moved.
  It has to be ignored or it defeats itself: an untracked file makes the tree dirty, and a dirty tree
  correctly forbids reuse — so the stamp would have forbidden reuse on its own first write.
## [0.28.0] — 2026-08-14

- **SPEC §2 envelope example** carried the previous floor in one spelling the bump's pattern missed.

- **Conformance PART 46 — a caller of a body-less local declaration is not pure, four-way.** candor-ts
  certified callers of declarations it had never seen a body for and nothing here could see it: the same
  shape crossing a PACKAGE boundary has been pinned since the scan-boundary work (PART 21), while the
  LOCAL case was never asked. The row asserts on the CALLER's transitive set — what a gate reads — because
  the engines legitimately differ on where the disclosure lands (java charges the declaration, rust and
  swift the edge) and §4 makes the reason class per-language. Calibrated: with the candor-ts fix reverted
  it reddens on ts alone.
- **PART 38 (`ignored`) and PART 39 (the caveat's channel)** — two ⟨0.28⟩ clauses that were ruled, written
  down, implemented four-way, and asserted by nobody. PART 39's first draft was wrong twice in one day.
- **The skip ratchet** — a reference-led SKIP means "this engine has not shipped the rung", so a rung that
  UN-SHIPS looks identical to one that never shipped. Deleting a whole rung left the suite green; the
  ratchet caught three parts, not the one it was built for. An engine the runner does not HAVE is not a
  missing tally.

- **⟨0.28⟩ `--json` beside `--gate-json -` on the SCAN route is refused.** On the gate verbs `--json` IS
  `--gate-json -` (one artifact, named twice); on a scan `--json` writes the REPORT to stdout, so asking
  for both puts a report and a verdict on one stream. Measured: four engines concatenated them, so
  `json.load()` on stdout over violating code returned `Extra data` and no verdict at all; the fifth
  refused but only after the report had gone out. Now exit 2 with the fail-closed document as the stream's
  only content, decided before the report is written. `--json <file>` beside `--gate-json -` is unaffected
  — two artifacts in two places is what the operator asked for.

- **⚠ ⟨0.28⟩ The artifact rule was implemented in the COMPARISON and not in the WRITE.** With a SINGLE
  `--gate-json` pointed at a symlink — one `artifacts/verdict.json` linked into a shared directory, an
  ordinary CI layout — two engines published by temp-and-rename, replacing the link instead of following
  it, so the real artifact kept a previous run's `{"ok": true}` while the gate FIRED. A stale green with
  no duplicate and no operator mistake. The sink is now resolved to its final artifact before writing.
- **⟨0.28⟩ Device+inode is not optional where the platform offers it.** Two HARDLINKS to one inode were
  refused as two sinks by three engines and gated as one by the fourth; a dangling symlink beside its
  target split the other way. Both are one artifact, so refusing is a FALSE refusal of a legal command —
  the mirror of the stale green.

- **Conformance: PART 36 grows (b18)/(b19)/(b20), PART 4l pins the CAUSE, and the agents shim runs the
  entry users run.** (b18) an extra positional after an armed stream sink — the first row here that came
  out of a GENERATED argv sweep rather than a hand-written cause list. (b19) the same unreadable-config
  cause on the `gate` VERB route, which had no cell for any refusal cause at all. (b20a–d) the ⟨0.28⟩
  two-sink rung. PART 4l had pinned the Unknown COUNTS but never the cause sentence, which is exactly
  where all four engines drifted for four engine-versions. And the candor-agents shim imported
  `scan.main` while the CLI runs a wrapper around it — so those rows were exercising a different program
  than anyone ships.
- **`conformance/part.sh`** — run ONE part in ~6s instead of the suite's 476s (measured: the shared
  preamble is 8s and each part builds its own fixtures). Boundaries come from the markers the suite
  PRINTS, not from its comment headers, which are not a grammar; every slice is checked to carry exactly
  one part and to parse (`--check`, ~10s). A filtered run refuses to print `conformance: OK`, and a part
  that dies on state an earlier part built exits 2 as INCONCLUSIVE — a filtered run can manufacture a
  false RED as easily as a vacuous green.


- **⟨0.28⟩ One run names one sink: a repeated `--gate-json` is refused, and every path named gets the
  refusal** (§3.3.1). `--gate-json A --gate-json B` is a broken gate configuration — the operator has said
  where the verdict goes, twice, and both statements cannot be honoured — so the run exits 2 and the
  refusal document is written to *each* path given.

  Writing to each is the load-bearing half. Measured across all four code engines before this rung: **every
  one took the last path, wrote the verdict there, and left the first exactly as it found it**. (An earlier
  draft said one engine refused; that came from a contaminated measurement — it had been handed a second
  POSITIONAL, and its extra-argument refusal was recorded as a duplicate-sink one. Re-measured against a
  pre-rung build.) The rung binds EVERY route that accepts `--gate-json`, and the (2) input exemption
  covers the offending PATH, not the run. Pre-seed `A` with a previous run's `{"ok": true}`, run a gate that fires, and `A`
  still reports the code clean — the ⟨0.27⟩ stale green reached by a spelling nobody had considered, and
  worse than the case that motivated it: the run did not fail, the gate *did* fire, and the operator's own
  command named the path that lies. A CI wrapper appending `--gate-json artifacts/verdict.json` to an
  already-configured command produces it on every run.

  Two identical spellings of one path are ONE sink and are not refused — the §3.3.1 artifact rule applies
  here too. Conformance PART 36; no report-schema change, so a 0.27 consumer is unaffected.
## 0.27 — current floor (the engine pin, the zero-match rule, and a producer's declared refinements)










- **PART 36 (b16)/(b17): an engine pin the build does not satisfy, and an empty scan.** Both are
  ordinary CI accidents and §3.1 exempts no cause; neither had a row, and both left the stream empty in
  at least one engine. (b16) also caught a fix that emitted TWO documents where one was intended — a
  byte count had made it look right.
- **PART 36 (b15): the FILE sink's form of the config cause.** Every stream row poses stdout; the file
  sink has a different property — arming leaves a placeholder and the refusal must REPLACE it — and an
  engine can satisfy one form while failing the other. One did: it streamed the refusal for an
  unreadable config and left a previous run's `ok: true` on disk.
- **PART 36 (b14): a sink inside a dep DIRECTORY.** The guard registered the directory token; the loader
  reads the files inside it. No row posed the directory spelling, so all four engines destroyed the
  operator's dep report and exited 0 with `ok: true` over it, while the FILE spelling of the same
  channel had been guarded for a release. The row asserts both the refusal AND that nothing was written
  — a refusal that arrives after the input is already gone is not a refusal.
- **PART 36 (b13): a gate-adjacent flag with NO VALUE.** §3.1 names this cause beside the unknown flag,
  and (b1) posed only the unknown one — so an engine could route that and leave this raw. One had.
- **PART 36 (b12): the nonexistent-target cause, posed at last.** It was written once, found unposeable
  with the shared probe's calling convention — the slice removed the OUT-DIR for two engines, which then
  scanned a VALID tree and "passed" at exit 0 — removed, and named as uncovered in a comment. `VD_BAD`
  poses it properly: the engine's own invocation, supplied by the caller who knows its argument shape.
  An engine that supplies none now says so AT RUN TIME rather than in a source comment, because a cause
  disclosed only to someone reading the generator is disclosed to nobody running the suite. Green
  four-way.
- **PART 36 rows (b9)/(b10)/(b11) — the cells every earlier stream row skipped.** (b1)/(b2)/(b5)/(b6)/(b8)
  all pose REFUSAL causes, so an engine could dedupe its refusal writer and leave the VERDICT writer
  writing per-flag: one did, for a round, and a refusal-path row cannot see it. (b9) poses a CLEAN
  verdict and (b10) a FIRING one, both with `--json --gate-json -` — one artifact named twice, which
  §3.1 says must still be exactly one document. (b11) poses an UNREADABLE CONFIG, the earliest exit-2
  cause and the one the sink is least likely to be armed for; it found the last engine still leaving
  that stream empty. All three were written BEFORE the fixes they now hold.
- **PART 36 rows (b5)/(b6)/(b8), and a cause named as UNCOVERED rather than left green.** (b5) poses a
  post-parse refusal on the `gate` verb — (b4)'s unknown flag dies inside the flag loop, a different path,
  and the difference caught a DOUBLE document. (b6) poses `--json --gate-json -`, one artifact named
  twice. (b8) poses the configured-dep cause on the machine channel, and found three engines refusing
  correctly while leaving the stream empty. A row for a nonexistent TARGET path was written, found
  unposeable with this probe's calling convention — it sliced the OUT-DIR for two engines, which then
  scanned a valid tree and passed at exit 0 — and removed in favour of a comment naming the gap. A row
  that cannot pose its condition is worse than no row.
- **PART 35 rows (d)/(e) and PART 36 rows (b4)-(b6) — the cells that were missing.** PART 35s title
  is "a configured dep that cannot be read" and its rows only ever tested a dep that was NOT THERE; two
  engines shipped the wrong answer for the other clause of §2s disjunction, straight through a green
  suite. PART 36s stream rows all ran the SCAN route, so three engines left stdout empty on the `gate`
  verb and passed; row (b5) then caught a DOUBLE document that (b4) could not see, because an unknown
  flag dies before the second sink registration, and (b6) caught `--json --gate-json -` naming one sink
  twice. Every row was written after the defect it catches was measured.
- **The conformance suite was dirtying the repo it lives in — and my first fix was to the wrong arm.**
  An engine arm that runs a scan with no `--out` writes its report into the CURRENT directory, which is
  this repo when the suite is run the documented way. Not untidy: `bin/release.sh` step 0 refuses a dirty
  tree, so the suite you MUST run before a release was making the release refuse to start.

  I put `--out` on PART 32's candor-agents arm, saw a clean run, and moved on. The files came back on the
  next run: the real site was PART 34's, which I had not looked for because I fixed the instance I had
  rather than sweeping for the class. PART 34 resisted `--out` — its probe drives several invocations and
  some read the report back from its DEFAULT location, so redirecting the output made four assertions
  vacuous. Moving the WORKING DIRECTORY instead leaves every default intact and simply stops "the current
  directory" being this repo.

  **The durable part is that the suite now checks ITSELF**: it snapshots `git status --porcelain` at the
  start, compares at exit, and FAILS naming any new entry. Grepping for the class does not work — every
  engine invocation looks alike — and I could not have found the second site by reading. Validated the
  only way an instrument can be: a deliberate stray write planted right after the snapshot, which it
  caught and named. A tree that was already dirty when you started stays your business.
- **§4's zeroMatch clause claimed too much.** "Byte-identical to a pre-⟨0.27⟩ verdict" is not true — the
  envelope's `spec` moves with the floor either way. The claim worth making is that no input where every
  rule bound something gains a field, and that is what it now says.

- **§3.1/§4 ⟨0.27⟩ THREE VERDICT-DOCUMENT CELLS PINNED, five-way (conformance PART 36).** A cross-engine
  review found three cells where the engines agreed on the exit code and diverged on the `--gate-json`
  DOCUMENT — the artifact a CI wrapper actually reads. (1) **The composed document** (a certain
  AS-EFF-005 regression beside an unhonourable policy) had FOUR spellings; ruled: it is a VERDICT —
  `refused`/`reason` are the refusal document's discriminator and MUST NOT ride beside `violations`; the
  refusal travels as `unevaluated`, one entry PER RULE of the refused policy (an unreadable policy gets
  one entry naming the whole file). (2) **The stream sink**: `--gate-json -` cannot be armed, so the
  fail-closed document is written to stdout on EVERY exit-2 cause — measured, engines answered or left
  the stream EMPTY according to which early exit fired. (3) **`zeroMatch`**: §4's zero-match list was
  stderr-only in all five engines; it now rides the verdict document (raw lines, code-point sorted,
  deduplicated, omitted when empty, both routes), never the refusal document. PART 36 carries four
  vacuity floors; run against the pre-fix engines it fails on every group.

- **§2 ⟨0.27⟩ RULING: a configured dep that cannot be read is UNEVALUABLE, not reduced coverage.** java
  and swift refused; rust and ts continued at exit 0. Both postures were internally coherent, which is
  why it needed a ruling — and one `.candor/config` meaning two things is the defect whichever way it
  goes. What decides it is where the answer LANDS: with the dep chained a caller reads
  `inferred: ["Fs"]`; with the same config and the report missing, a continuing run publishes
  `inferred: []` — a ⟨0.21⟩ purity claim, in the artifact, about a function whose dependency the operator
  configured precisely so it would not be one. The coverage note travels on stderr, which the consumer
  does not read. Pinned by new conformance **PART 35**, whose (b) and (c) rows keep it about the DEP
  rather than the key: absence of `deps` is still a complete answer about what was seen.

- **PARTs 32 and 34 cover candor-agents now, and it failed both on the first run.** Each part ran four
  engines while candor-agents declares the same `spec 0.27` and exposes the same `--policy` and
  `--gate-json` — so it shipped the ⟨0.27⟩ rung's own false all-clear (`--policy P --gate-json P`
  destroyed the policy and the next run went green on a violating fleet) and scored a zero-match rule as
  satisfied. A part that covers four engines covers four engines; the fifth's claim to the contract was
  taken on trust.
- **The shared probes now take the FIRING rule as a parameter.** They hardcoded `deny Fs`, which binds
  nothing in a fleet whose units are agents — so the agents arm's vacuity floors fired correctly and said
  so, rather than passing over a rule that could never match. And the zero-match assertion accepts
  "matched NO function" or "matched NO unit": the property is that the zero match is DISCLOSED, and
  making a domain engine describe agents in another engine's nouns would cost accuracy for nothing.


- **Conformance PART 34 gains the config×gate cell, and it was empty and defective.** The scan group's
  row (f) pinned the config channel on the scan route; the gate group pinned the FLAG channel on the gate
  route; the cell where they cross had no row — and `gate --report R --gate-json <config-declared
  policy>` overwrote the policy at exit 0 in rust, ts and swift, while java refused for the opposite
  reason (its gate verb never read the config at all — a 3-vs-1 split). "A part that pins a rule on one
  route pins it on one route" recursed once. The new row asserts the config-declared policy GATES before
  asserting anything about the sink, and that control is what caught java.
- **The suite now cleans up after itself on an interrupt.** PART 34 row (f) must write a `.candor/config`
  INTO the scan target — the point of the row is that the engine discovers it — and the target for three
  engines is the TRACKED `conformance/gate/` tree. A review measured what an interrupt in that window
  costs: a leftover config declaring a dangling policy makes a later run's flagless rows exit 2 for the
  wrong reason, so a defective engine passes them. Now an `EXIT INT TERM` trap, not a tidy-up line that
  only runs when nothing goes wrong.
- **`conformance/differential/` (new): generative grammar differentials.** Every config-layer defect
  found this week was found by hand, one spelling at a time, and they are all instances of one property:
  the engines must read the same config the same way. 2546 generated configs and 61 generated policies,
  compared on exit code with no expected-value table. Both are CALIBRATED against real regressions — a
  pre-fix candor-agents (27 rows light up) and a candor-ts with its unrecognised-token error swallowed
  (14 rows) — because a differential that has never failed is not evidence. The README records the two
  traps the harness itself fell into: a shared target directory measures the harness, and a differential
  is only about the thing you vary.

- **Conformance PART 34 grows the rows that would have caught this round.** As shipped it probed the four
  SCAN CLIs with a `--policy` FLAG, and a review then found two cardinal sins it was blind to by
  construction: the reference engine's `gate` VERB had none of the guard (`gate --report R --policy P
  --gate-json P` → exit 0, `"ok": true`, policy destroyed), and in ALL FOUR engines a policy declared by
  `.candor/config` — the checked-in form CI uses — was invisible to a guard that keyed on the flag. Two
  new row groups: the config-declared-policy channel with its own control, and the `gate` verb on four
  engines, including the sink naming the `--report` (which §3.3.1 lists as an input and no engine
  checked). The report rows immediately failed rust and ts. Row (c) now also asserts the EXIT CODE on the
  relative-spelling retry, not just the policy's bytes.

- **Conformance PART 33 gains an ASCII-digit row.** `Character.isNumber` (Swift) and `str.isdigit()`
  (Python) are Unicode-wide, so `engine ٣.٣` NORMALISED as a version in two engines — a MISMATCH rather
  than MALFORMED, which is the difference that decides whether the "unreadable unqualified line is not
  hidden by a qualified pin" rule fires. Beside a good qualified pin the run passed at exit 0 while three
  engines exited 2. ALONE it was already refused everywhere, so only the PAIRED shape is diagnostic —
  the row uses it.

- **§3.3.1 — WHEN the gate sink is armed, and the one thing never written to it.** The refusal rule said
  WHAT to write and never said WHEN, and every engine got the timing wrong differently. Two MUSTs now:
  arm at the instant `--gate-json <path>` is accepted and before any other exit (engines armed after the
  config load, after pin resolution, and — in the reference engine — mid-flag-loop, which made the
  contract depend on argv ORDER); and refuse, writing nothing, a sink that names an INPUT of this run.
  `--policy P --gate-json P` armed over the policy, which then parsed as zero rules, and a gate that
  exits 1 exited 0 with `"ok": true`. That refusal is the only exempt cause and it is not a carve-out:
  the path was never a sink, so no verdict at it can go stale. Sameness is resolved as ARTIFACTS, not
  strings — the engine that already had this guard was defeated by `./P` against an absolute `--policy`.
- **The §3.3 flag table still carried a reading ⟨0.24⟩ superseded** — "on exit 2 it writes a verdict only
  for an INCOMPLETE analysis, never for a broken gate config" — 2000 lines from the note recording the
  supersession, so the stale rule was still there to be implemented, and one engine implemented it. The
  paragraph making that correction observes the defect class had "now been produced three times"; this
  was the fourth, in the table the first three were about.
- **Conformance PART 34 (new): the gate sink is armed, and never armed over an input.** A release review
  found a machine-readable false all-clear in four engines and this suite would have passed every one —
  nothing in it had ever seeded a stale document or pointed `--gate-json` at a file the run reads. Five
  rows, every one seeding a green document first, plus the control that stops an engine passing by
  arming and never disarming.
- **Conformance PART 33 gains a Unicode-whitespace row.** Two of five engines split config lines on
  ASCII space/tab only, so a NO-BREAK SPACE between `engine` and its version made the line an unknown
  key: a false disclosure over a silently unenforced pin, with a MISMATCHED version passing at exit 0.
  The part's own comment says a row that pins one spelling pins one spelling.


- **PART 33 pinned one spelling of its own rule.** The malformed-unqualified row used a two-token junk
  value, which every engine catches by arity — so it was green five-way while the one-token spelling
  split the family four-against-java, silently. Both spellings run now. The candor-agents checkout also
  went to one of two differential legs, turning the strict one red.

- **PART 33's candor-agents row certified what CI never ran.** candor-spec's conformance workflow never
  checked the engine out, and the row was guarded by a bare `if` that vanished when the repo was absent —
  so CI printed "the engine pin is enforced identically in EVERY engine" over four. The checkout is now
  fatal like the other three, and an absent repo is reported rather than skipped. A new row also pins the
  malformed-unqualified case the reference engine was getting wrong.

- **Conformance PART 33 now probes candor-agents.** Its headline said "every engine" and the changelog
  said "ALL FIVE now enforce it (PART 33 pins that)" while it tested four — and agents was one of the two
  engines whose normaliser accepted `vv0.27.0`, so the row written about that defect never ran for one of
  the engines that had it.

- **Panel review: SPEC §3.4 gains the ruling for a collision two MUSTs created.** "Ignore a pin
  qualified for another implementation" and "an unreadable pin exits 2" disagree on
  `engine swift 0.99.0 junk`, and a differential found the family split three ways on it. The skip is
  now WHOLE-LINE and takes precedence: read the qualifier first, and a malformed line naming another
  engine is that engine's problem. Also stated: a version carries AT MOST ONE leading `v`, and config
  parsing must tolerate CRLF. **Conformance PART 33 gains a row for each — plus the VACUITY FLOOR it
  lacked**: every row compared against the no-pin baseline, so an engine that always exited 2 would
  have passed the whole part. PART 32 had a floor; this one did not until a review said so.


⟨0.27, 2026-08-06⟩ **§3.4 — `engine [<impl>] <version>`: the engine↔baseline coupling becomes
a tool-enforced invariant.** Engines already refuse a baseline whose §2.1 provenance BUILD ID differs
from the running one — but a build hash is not something a consumer can DECLARE, so the version lived
in CI configuration, decoupled from the baseline it is married to, and a mismatch was found only after
running the wrong engine. A pin is declarative (so tooling can also read it to FETCH the right engine)
and it reaches the case the existing refusal cannot: a run with NO baseline configured, since that
refusal lives inside the baseline comparison. Scope is stated: this binds a producer that ANALYSES
code, never a verb that merely reads an existing report, where the running engine is an evaluator and
its version says nothing about the artifact.
A mismatch now exits **2** (unevaluable, never 1 — a machine consumer must not read "I could not trust
this" as "your code broke a rule"), as does an unreadable pin: this is the one place §6.2's warn-and-skip
inverts, because skipping a PIN hands the operator a guard they believe is on. **Two answers must NOT
change the exit code** — an absent pin (opt-in by construction) and a pin a SOURCE BUILD cannot check,
which is §3.1's unanswerable-condition rule applied to configuration: disclosed, never scored, including
as satisfied. The qualified form exists because the family versions as a ladder, so a bare pin in a
polyglot repo would fail whichever engine had not yet caught up. No `CANDOR_ENGINE` env var and no
`--ignore` escape: an assertion an ambient environment can switch off is not one. Implemented and enforced identically by ALL FIVE engines,
pinned by conformance **PART 33**; **PART 13b** separately pins that the key is recognized rather than
reported unknown — a key this spec defines must never be called unknown, which would tell an operator
their pin was ignored while a sibling engine enforced it.

⟨0.27, 2026-08-06⟩ **§4 — a policy rule whose SCOPE matches no function is UNANSWERABLE, and
MUST be disclosed rather than scored as satisfied.** A `deny`/`forbid` naming a layer that binds nothing
was evaluated and bound nothing, so it cannot have caught anything — yet every engine scored it as
passing, which makes a one-character typo in a layer name a permanently green gate. Measured in three
engines: `deny Net orders` exits 1 on a real violation, `deny Net ordrs` exits 0 with `policy ✓`, and
`unverified` then calls the layer *"PROVABLY clean"*. The asymmetry is the tell — a typo'd **effect**
token already exits 2 naming the accepted vocabulary, while a typo'd **layer** token passes. The remedy
is disclosure, not refusal: a zero-match rule is legitimate when one policy is shared across repositories
and a layer exists in only some. Implemented FOUR-WAY (candor-swift led it; java, rust and ts
followed) and pinned by conformance **PART 32**, which pins the disclosure, that the verdict and exit
code are unchanged by it, and that a scopeless `deny` is exempt — it binds every function by
construction, so it can never be this kind of typo.

**Conformance PART 13b ran no engine, for its entire existence.** It located the scan target by shifting
the other arguments away, so the probe executed the target DIRECTORY instead of the engine, got
`env: /path: Permission denied`, and matched that against `unknown config key '<k>'` — which it can never
contain. Both checks passed unconditionally and all four engines were reported clean, always. This is the
part written *after* the `net-partner` false disclosure, and it could not have caught it. Repaired; the
repair then reported seven failures that were all false (an engine *honouring* `policy` says `policy ✓`,
which the bare-name match read as a malformed disclosure), so it now matches the quoted `config key '<k>'`
form that every engine uses for a diagnostic about a key. Verified able to fail before being believed.
`engine` is pinned there in the asymmetric state it ships.

Repo tooling in this cut, both about gates that could not fail:

- **`scripts/check_agents_vs_engine.py`** — the AGENTS.md drift direction nothing covered. The existing
  gate compares A DOCUMENT TO A DOCUMENT, so a claim stale in the file is stale in the embedded copy too
  and the two agree perfectly while both are wrong. This one RUNS each engine on a fixture and reads the
  facts the engine states about itself: `spec`, `extensions`, `resolves`. Found by hand first —
  candor-swift's contract taught `privacy/1` while the engine had emitted `privacy/2` for weeks. An
  earlier design comparing DOCUMENTED FLAGS against accepted ones is kept in the header as a rejected
  one: it reported 20 phantoms, of which zero were real and two were `git`'s.
- **Its own spec row was vacuous on the first run**, and the amendment sweep before it printed a clean
  bill after reading no files. A bare `\b0.27\b` search matched the build version `candor-swift-0.27.0`
  carried by every contract, so the row could not fail however stale the claim was.

⟨0.27, 2026-08-05⟩ **§2.1 — `resolves`: a top-level envelope array naming the optional per-function
refinement surfaces this producer actually computes.** §2's optional fields are omitted when the answer
is undetermined, so absence carried two meanings a consumer could not separate — *"I looked, and it is
undetermined"* versus *"I do not compute this at all"* — and only the first licenses reading the absence
as an answer. A producer MUST NOT list a surface it does not compute; a consumer MUST NOT read an absent
field as "undetermined" unless the surface is declared. Same construction as `extensions`, different
scope: `extensions` declares an ecosystem surface, `resolves` declares a refinement of a floor field.

Also in this rung: **§2 `fs` kinds now TRAVEL the call graph**, with an undetermined contributor
suppressing the whole field rather than emitting a partial one (a partial `fs` reads as the positive
claim "reads but never writes"). Pinned four-way by conformance **PART 31**, which found all four engines
wrong on its first run.

## 0.26 (a sidecar's KEY SET is its manifest)

⟨0.26, 2026-08-02⟩ **§2.2 — an absent type in the hierarchy sidecar is UNANSWERABLE, never "has no
supertypes".** A producer MUST emit a key for every type it indexed, `[]` included; a consumer MUST read
the key set as the closed set of types it can answer for, and a type absent from a present sidecar MUST
disclose rather than drop. Adds the optional `@unanalyzed` diagnostic key beside it.

**Why a rung and not a clarification: absence carried two meanings and the format could not tell them
apart.** A type with no supertypes was omitted, and so was a type the pass never looked at. A consumer
asking `isSubtypeOf(t, owner)` about an unindexed `t` got `false` — indistinguishable from a true
negative, and a positive claim about a type nobody analysed.

**The measurement that made it a format change.** On a real scan with only the sidecar doctored, removing
ONE entry dropped the dispatching function from `callers --include-unknown` (`[]` where the control gives
it), while removing the sidecar ENTIRELY left the answer correct. A PARTIAL sidecar was worse than an
ABSENT one — and no consumer can patch around that alone, because without a manifest it cannot tell a
producer's silence from its answer. java and ts behaved identically, which is evidence about the format
rather than either engine: neither had a third answer available.

**Engine work in all four**, unlike 0.25. java `78aad6d`, ts `caeda66`, swift `ea3de21`, rust `4cae735`.
swift's half was larger than filed — protocols were absent from its sidecar entirely, as keys AND as
edges, so every `Impl: Mid` / `Mid: Base` chain dead-ended at the middle. rust is consumer-only
(candor-scan writes no sidecar), which is precisely why its tri-state matters: every hierarchy it walks
was produced by another engine.

Pinned by conformance **PART 30 (P6, sidecar manifest fidelity)** — the property the self-differential
family was missing, since P2 and P3 degrade the chained dep REPORT and nothing degraded a SIDECAR.

## 0.25 — (an ambiguous join key is UNIONED, not dropped)

⟨0.25, 2026-08-02⟩ **§2 chaining rule 1 is REVERSED, and this is a correction rather than a preference.**
Through 0.24 the rule read: *"An ambiguous key (two dep functions sharing it) is dropped, not picked
from — §4's under-report-don't-fabricate rule, applied at the join."* All four engines now UNION such a
key, and conformance PARTs 25/26 pin the union — so an engine conforming to the 0.24 TEXT would fail the
suite, and a third party implementing to it would build the cardinal sin deliberately.

**What the old rule cost.** A dropped key resolves to nothing, so the CALLING function leaves `functions`
entirely — and under ⟨0.21⟩ an absent entry is a *positive claim of purity*. It prescribed silence over a
call whose target the engine had just declared itself unable to name, and cited §4 to license the one
thing §4 forbids. Named live instance, on one of the most-depended-upon crates there is:
`hyper#client::conn::http1::Builder::handshake` = `['Log']` @0.14.32 vs `[]` @1.9.0 — both in the build,
key withdrawn, consumer reads it absent = pure.

**The union is measured, not argued.** Across candor-rust/pgman/ebman every one of the 123 colliding keys
whose entries disagreed is one function at two VERSIONS of one package. Cost: 7 effect-items to close 123
purity claims; on the consumer side 11 functions recovered, 0 lost, 0 narrowed, and **every one of the 65
added effect-items was `Unknown`** — no concrete effect charged to a function that did not have it.

**Also normative:** trust levels do NOT rank at the join (a §2.1-downgraded entry joins the union rather
than being discarded under a trusted one — the distrusted report is the only evidence a second,
unverifiable version is present), and the observable invariant is **order-independence**, which
withdrawal and trust-ranking both fail.

**The prohibition on PICKING is unchanged.** Only the prescription to DROP is reversed.

**No engine work.** All four already ship the rung; 0.25 is the contract catching up with the
implementations, so adoption is a floor bump and nothing else.

## 0.24 — current floor (contributes, ambiguity, and a gate that can now go red)

⟨0.24, added 2026-08-01⟩ **CONTRIBUTES**, **`ambiguous:` as a fifth reason kind**, the frontier's
**unanswerable-condition rule**, **`gate --report`**, **locale-independent ordering**, and **`--class`
semantics**. Pinned four-way by conformance **PARTs 24–27**.

**This is the first rung that can turn a GREEN GATE RED.** A `--strict` step on `unverified` or `fix-gate`
that read green over a report `gate --report` refuses now exits 2. That green was the defect, not the fix:
the advisory verb was reporting a cleaner answer than the gate would have given over the same evidence.
Measured at 0 flips against trusted dependency reports and 36% against stale ones — so a green that flips
red here is telling you the reports it read were stale, which is the thing it was always supposed to say.

The governing law, §3.2: **an advisory verb may be LESS certain than the gate, never MORE.** It is stated as
a containment (`U_clear ⊆ G_clear`) rather than a behaviour because the three defects that produced it
differed entirely in mechanism and shared only the direction of the error.

Also in this rung: an **unanswerable condition must be DISCLOSED, never scored as a failed one** — extended
from PART 21's three-row rule to query outputs, after the `callers` dispatch frontier was found silently
dropping every dot-free `dispatch:` reason, which is rust's dominant form.

**Conformance additions:** PART 24 is the first **SELF-differential** — each engine against itself across a
package split, so common-mode failure is excluded by construction. 320 live cells, zero vacuous. It found 5
defects on its first run that 44 hand-written fixtures could not see, because every one of those fixtures had
picked a single spelling.

## 0.23 — current floor (cross-package interface dispatch)

⟨0.23, added 2026-07-27, restated the same day⟩ **The type-hierarchy sidecar's extension point is a
constraint on WRITERS: every value in the file is an ARRAY of strings, metadata goes under a key beginning
`@`, and a metadata key is never the file's only key.** It was first written as a requirement on READERS —
"skip any entry whose value is not an array" — and that framing is the mistake the rung now records: it
obliges every already-deployed reader to have been updated, which is exactly what did not happen, twice
over, for the one key it was written for. candor-java's own *second* reader threw on the object value and
discarded the whole hierarchy (539 tests green through it); its *third*, candor-rust's
`candor-query::load_hierarchy`, deserializes the file as `BTreeMap<String, Vec<String>>` in one typed call
and cannot skip anything at all — **0 of 18 sidecars parsed there** on a real chained JVM corpus. And
writing the key unconditionally turned `{}` into `{"@superclass":{}}`, which flipped candor-ts's and
candor-rust's non-empty gate off the safe over-listing frontier fallback. Both failures are impossible
under the writer-side rule and neither was prevented by the reader-side one. The first such key is
candor-java's `"@superclass"`, now a **flat array** `[type, superclass, …]`: without it a consumer walking
a *dependency's* own chain cannot apply "the class wins at any depth" (JLS 15.12.2.5 / 8.4.8), and an
interface `default` shadows the superclass body the runtime actually executes. Its PRESENCE licenses the
split; a sidecar without it MUST keep the reader's previous order rather than guess. Additive and
version-gate-free in both directions. See **SPEC.md §2.2**.

The **cross-package interface-dispatch** rung — the optional `interfaceUnion` report entry (a synthetic
`pkg#Iface.method` union over a package's local implementers) + the `--workspace`/`--deps` auto-discovery
convention, so a CHAINED consumer's cross-package interface/protocol/trait dispatch resolves to the impl's
effect instead of reading pure. Gated behind `CANDOR_WORKSPACE_CHAIN` (a default report is byte-identical),
**four-way** conformance-pinned (PART 18: candor-java + candor-scan + candor-ts + candor-swift). See
**SPEC.md §2** + **WORKSPACE-CHAINING-DESIGN.md**. candor-java was recorded N/A here at first ("whole-classpath
bytecode resolves cross-module dispatch natively") — true of an UNCHAINED scan and false at the boundary; its
consumer needed no change (it keys entries by `owner.name+desc`, which is the INVOKEINTERFACE key), only the
producer, which landed 2026-07-26.

The 0.23 floor also carries two soundness-increasing, report-shape-neutral additions (contract unchanged):
the **synchronous-callback-invoker** rung — an opaque callback handed to a sync higher-order invoker
(`forEach`/`for_each`) discloses `Unknown`, machine-pinned FOUR-way (PART 1 `sync_callback_opaque`); and the
verify oracle's **coverage crediting** — transitive attribution stops at an unanalyzed frame, so it honours
the coverage envelope (§7.1) rather than false-positiving on a library's unmodelled-dependency effects. Both
are documented in **SOUNDNESS-LOG.md** (the 2026-07-18/20 reconcile-against-reality arc + value provenance).

## 0.22 — the `verify` oracle

The **`verify` oracle** rung — candor's dynamic honesty check (`observed(f) ⊆ inferred(f) ∪ {Unknown}` per
executed function), shipped per-engine as `candor verify` with a fail-closed exit-2 incomplete-attribution
verdict; the report and verdict schema are unchanged from 0.21. See **SPEC.md §8** for the authoritative,
full changelog (this file summarizes).

## 0.18 — the trust-trio

A pinned-tool-surface rung (no report-schema or verdict change; a 0.17 report and gate verdict are
byte-identical under 0.18). Two TIER-2 required additions, both enforcing §4 "never a false all-clear" at the
tool surface: **(1)** the `--strict` advisory-verb CI gate (§3.3.1) — `fix-gate`/`gains`/`unverified` advisory
at exit 0, `--strict` → exit 1 while a finding remains; a typo'd/not-applicable flag is an exit-2 error (never
a silent swallow), and `gains` has no `--policy` (a passed one names the `deny <E> gained` scan gate); **(2)**
the surface/`tour` mostly-Unknown disclosure — never "nothing hidden" (nor a `tour --json` `{"reaches":[]}`)
over a ≥⅓-Unknown graph. Pinned four-way by conformance PARTs 4l, 5b, 12b, 12c. (Rungs 0.16/0.17 are recorded
in [SPEC.md §8](SPEC.md#8-changelog).)

## 0.15

All code engines declare `0.15`; the floor is conformance-pinned (PARTs 4q/4r/4s). A **tier-1 additive**
rung, wire-compatible with 0.14. Three groups, all found/driven by real-world corpus testing:

- The **`coverage` envelope field** (§2) — the κ-coverage ledger travels WITH the report
  (`{"uncovered": [{"name", "calls"}]}`, omitted when empty — a fully-covered report is byte-identical),
  the per-function **`invisible`** field formalized, and **verb conditionality**: every engine's
  `--gate-json` re-discloses coverage as a verdict-preserving advisory, `gains --json` carries the ledger
  + `coverageDelta {nowUncovered, noLongerUncovered}`, and candor-swift's `privacy-manifest` marks its
  verdict `conditional: true` with a human ⚠ when uncovered modules could hide sensor usage (the
  wikipedia-ios false-confidence fix). Design: [COVERAGE-DESIGN.md](COVERAGE-DESIGN.md). **PART 4s** pins
  it four-way (+ the omitted-when-covered byte-compat leg).
- **Host-resolution recall** (§1, "a statically-known request") — a model/Db/Net host that is statically
  knowable but not a bare literal now resolves like an inline literal, both halves: a CONST-anchored head
  (`const API_BASE = "…"; fetch(`${API_BASE}/x`)`; java was already sound via static-final inlining) and
  a LITERAL-COMPLETE head with an interpolated path (`https://api.openai.com/v1/${p}`, `format!`, runtime
  concat from bytecode — all four engines). Sound boundaries pinned: a split authority, an interpolated
  port, and a non-model (CDN) host stay bare `Net`. **PARTs 4q + 4r**.
- **Soundness fixes** (candor-scan: cross-crate glob-reexport/use-rebind silent drop — sqlx-postgres's
  TCP-to-Postgres read pure; cfg_if! macro arms now expanded; block-nested `use` resolved. candor-ts:
  `process.env` via bracket/alias/destructure/`in` now classifies Env). Zero fabrication across the
  1337-crate realworld-oracle.

## 0.14

All code engines declare `0.14`; the floor is conformance-pinned (PART 4p). A **tier-1 additive**
rung, wire-compatible with 0.13 — a **soundness fix** for the cardinal sin (silent under-report).

- The **top-level / initializer unit** (§2 `unitKind`) — a module whose **top-level executable code**
  performs an effect is now attributed to an INITIALIZER unit (`unitKind:"initializer"`), never a
  false-`"pure"` empty report. A module-load-time model call — top-level `await fetch("…api.openai.com…")`,
  an IIFE, a bare `readFileSync`, a JVM static initializer — was **silently dropped** by candor-ts and
  candor-swift (a `deny Llm`/`deny Net`/`deny Fs` gate passed it). Found by dogfooding a real OSS LLM app.
  candor-java's `<clinit>` was already sound (the reference); rust is **N/A** (no top-level executable
  code — a `const`/`static` is const-evaluated). Each engine's unit NAME differs (java `<clinit>`, ts
  `<module>`, swift `<main>`); the effect model is identical. Conformance **PART 4p** pins it. Report bytes
  change where a previously-empty top-level module now carries a unit.

## 0.13

All code engines declare `0.13`; the floor is conformance-pinned (PARTs 4m/4n). A **tier-1 additive**
rung (a new §1 effect + a new envelope field), wire- and invocation-compatible with 0.12 (a consumer
already tolerates unknown effect names, so a pre-0.13 report/policy is unaffected). Two additions:

- The **`Llm` effect** (§1) — a machine-learning model-provider call (chat/completion/embedding/
  moderation), a **boundary effect refining `Net`** the way `Db` does. Classified from a known
  **model-host literal** (`api.openai.com`, `api.anthropic.com`, Bedrock runtime, a loopback Ollama
  `:11434`, …) OR a curated **model-SDK surface** per ecosystem; an unknown host/SDK stays bare `Net`,
  never guessed. Gate-able (`deny Llm ai/`), the sharpest `gains`/`origin` supply-chain alarm ("a
  dependency bump added an `Llm` call"), high surprising-reach salience. Conformance **PART 4m** pins it
  four-way including negative fabrication cases (an S3 bucket named "bedrock", a remote `:11434`).
- The **`extensions` envelope field** (§2) — an engine classifying effects from a **spec extension**
  discloses `"extensions": ["<name>/<version>"]`; omitted when inactive. The first extension is
  candor-swift's **`privacy/1`** — six Apple privacy-sensor effects (Location/Camera/Mic/Contacts/Photos/
  Notify) + the **`privacy-manifest`** verb (verify an app's Info.plist against its code-level sensor
  reach). Its contract lives in candor-swift/SPEC-EXTENSION-privacy.md; **PART 4n** pins that every other
  engine TOLERATES an extension report.

## 0.12

All code engines declare `0.12`; conformance-pinned (PART 5b). A **tier-2
(pinned-tool-surface)** rung, additive over 0.11 and invocation-compatible with it. The **§3.1 `gains`
`origin` field**: each `byFunction` entry separates the supply-chain *attack* signal (`existing` — a fn
that shipped pure at the baseline now performs the effect) from a feature (`new`) and from the
undecidable case (`unknown` — the baseline callgraph is absent OR partial: a corrupt sidecar must never
downgrade the alarm). Existence keys on the baseline callgraph because reports omit pure functions;
`gains --json` also carries `baseline_version`/`engine_version` + the §2.1 producing-build mismatch
disclosure in every engine. Alongside the rung: the corrupt-report loudness rule completed across the
comparative verbs and the MCP surface (the 0.11 rule applied engine × verb × surface), and candor-swift
gained the `gains` verb (its first). Conformance **PART 5b** pins the differential four-way, including
the partial-sidecar and no-baseline cases.

## 0.11

All code engines declare `0.11`; conformance-pinned (PARTs 4f–4k). Another **tier-2
(pinned-tool-surface)** rung, additive over 0.10 and invocation-compatible with it. The **§3.1
surprising-reach surface**: the scan-time opener (the single most surprising transitive reach — a
mundane-named function inheriting a boundary effect from hops away — with a ready-to-run `path`
command), the **`tour [<N>]`** verb (the same ranking on demand, top-N, + a pinned JSON shape), and
`path`'s human-readable default. One deterministic shared heuristic (salience × benignity × hops ×
crossing) with a **salience floor** (`Clock`/`Log`/`Rand` never surface), **module-segment test
exclusion** (never the leaf name), and the explicit "nothing hidden" fallback over a manufactured
surprise. Also ⟨0.11⟩: **found-but-corrupt loudness** — a located report yielding no trustworthy
functions fails loudly, syntactic and semantic corruption alike (a well-formed `functions: []` stays a
valid pure report); the coverage-ledger marker de-jargoned (**`classifier doesn't cover`**, was `κ
doesn't know` — a consumer grepping the old marker must update); and the plural-`packages` tour-header
label. Design: candor-rust SURFACE-BEST-FIND-DESIGN.md.

## 0.10

All code engines declare `0.10`; conformance-pinned (PART 17). Another **tier-2
(pinned-tool-surface)** rung, additive over 0.9 and invocation-compatible with it. The
**§3.3.1 canonical query grammar**: for every §3.1 query verb an engine exposes, one invocation shape in
every language — the report **discovered** from `.candor/` (walk-up, §3.4) with a `--report <locator>`
override, `--json` selecting JSON, `--policy <file>` a flag never a positional. Pre-0.10 positional forms (a
leading report, the `0|1` JSON sentinel, a positional policy) stay accepted as **deprecated aliases** with a
stderr note, removed no earlier than the next major. Conformance **PART 17** pins it four-way. Design +
per-engine impact: [CLI-GRAMMAR-DESIGN.md](CLI-GRAMMAR-DESIGN.md).

## 0.9

All code engines declare `0.9`; conformance-pinned (PART 12b/12c/12d). A **tier-2
(pinned-tool-surface)** rung, additive and wire-compatible with 0.8 (a 0.8 report and `--gate-json` verdict
are byte-identical under 0.9). It promotes the **remedial tool loop** into the pinned §3.1/§3.3 surface:
`fix`/`fix-gate` (compute the boundary hoist-refactor), `unverified` (the provable-purity disclosure), and
the gate's provable-purity **auto-disclosure** (a verdict-preserving advisory note on a `--policy` scan).
Full surface-by-surface record in [SPEC.md §8](SPEC.md#8-changelog).

## 0.8

All four code engines declare `0.8`; conformance-pinned (PART 12, the gate-verdict
differential). Additive and wire-compatible with 0.7.

- **The structured gate verdict** (§3.3) — `--gate-json` emits `{ spec, ok, violations:[{rule, fn, effects,
  detail?}] }` from the same check that sets the exit code, so a consumer can never see a verdict that
  disagrees with the gate. Powers the PR-native SARIF surface.
- **The `.candor/config` file** (§3.4, amendment) — a checked-in alternative to the `CANDOR_*` env wiring:
  shared key vocabulary, target-anchored discovery, fail-closed when configured-but-unusable, unknown keys
  warn. Relative values anchor to the config's home directory; recognized-but-unimplemented keys are
  disclosed.
- **The stale-baseline posture** (§2.1, amendment) — a baseline *guard* given a baseline from a different
  (or absent) producing build MUST fail closed without evaluating; a comparison *query* discloses and still
  answers.
- **AS-EFF-008 reconciled** to the machine-checked contract (§6) — the rule fails closed on an
  uncertifiable masked/opaque literal surface, as every engine implements and the masking + gate-verdict
  differentials pin.

## 0.7

Additive, wire-compatible with 0.6; all four engines implement it, two conformance differentials pin it.

- The canonical **`unknownWhy` vocabulary** (§4) — four kinds `reflect:`/`native:`/`dispatch:`/`callback:`,
  superseding the divergent per-engine prefixes.
- A compact **type-hierarchy sidecar** (§2.2) and the **`callers --include-unknown`** modifier (§3.1) — the
  disclosed unresolved-dispatch frontier, resolved precisely against the hierarchy.
- The **required command-line surface** (§3.3) pinned across engines.

## 0.6 and earlier

The report envelope, the effect vocabulary, the `AS-EFF-00x` diagnostics, the §6.2 policy DSL, the §3.1
query shapes (including `gains`), and the §5.1 effect manifest landed across the 0.4–0.6 rungs. See
**[SPEC.md §8](SPEC.md#8-changelog)** for the full per-rung surface list and the ⟨rung⟩ inline tags, and the
repo's git tags (`v0.4`, `v0.4.1`, `v0.5`, `v0.8`) for the contract snapshots.
