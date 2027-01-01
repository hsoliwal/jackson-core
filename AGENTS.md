# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. **LDD (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1):** Start from a chat prompt or TODO as a candidate, not an approved contract. Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior. Atomize and patternize only when behavior, effects and public interfaces are preserved. Fold code and docs upward after independent diff, lint, compile, tests and runtime checks; missing evidence stays NOT_RUN. Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only. No stub, summary, unchecked dependency or model output can approve promotion. This applies to repository, nested project and agent guidance without overriding stricter rules. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code/refactoring/bugs:
   recipe-scaffold missing call-logging stubs or test-only debug probes: WHAT, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES. Driver runs them; reproduce red, drill down to first divergence;
   fill/fix one method or file from logs through a recipe. Unresolved stubs HOLD, never fake success.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Repository agent instructions


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1: donor-first, debug-log-driven scaffolding — all modules
For any bug, doc, enhancement, proposal, test or refactor, compare pinned qualified implementations, forks, recipes, licenses and contracts before inventing. Prefer reuse > composition > bridge > adaptation > fork > typed residue implementation. M3/MOP, FAQDD, SYNEXIA-LDD, knowledge compiler, deterministic CPU-first parsing/dedup and Luhn/Sumy; bounded untrusted CpuLLM only for unresolved typed gaps. Drill project>module>package>class>method>imports/caller/callee; scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation-bound debug statements and trace comparison to find first divergence. Redact secrets, avoid production log bloat; logs are evidence not semantic authority. Preserve behavior, upstream licensing and stricter nested rules. Bottom-up independent diff/lint/compile/test/runtime/privacy/license gates; NOT_RUN!=PASS. Maven-first, OpenAPI-first only for established HTTP. Improve recipes themselves, commit permitted source/fixtures/redacted evidence to GitHub and mirror to Drive; no archives or unverified claims.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

<!-- SYNEXIA-LDD-2026-12-24:BEGIN -->
## Mandatory LDD — Log-Driven Scaffolding Development

Applies to every task, repository, project and agent, including a natural-language chat prompt or TODO. Reconcile existing work and pin the contract, source, task and applicable rules first. LDD extends the existing M3/MOP stub-log-fill invariant (SYNEXIA-MOP-STUB-LOG-FILL-1); it does not replace existing laws.

- **Drill down:** repository → project → module → package → file → class → function/method → resolved imports, symbols and caller/callee contracts. Scaffold progressively and add structured entry/exit/error/effect evidence and documentation at each level, without changing existing signatures or behavior. Atomize and patternize through tested recipes. A new unimplemented stub must fail explicitly; never return fabricated success.
- **Drill up:** verify the leaf and its real callers/callees, then reconcile file → package → module → project → repository and cross-repository consumers. Update documentation and traceable summaries at every boundary. Never widen or promote over failed, missing, stale or untested required evidence.
- Each method packet is self-sufficient: identity, WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES, contract, resolved dependencies, caller assumptions, behavioral evidence, gate requirements and unknowns; one bounded unit per pass. Reuse MOP/M3 CPU-first tools (BLLSE, CAESAR, lexical/AST signals, regex and CPULLM/Luhn summarizers); local model for typed residue only.
- Logs are observations, not proof. Preserve original evidence and source hashes; use digests/redaction, bounded capture and test-only scaffolding; never ship instrumentation or stubs in product postimages. Model outputs remain candidates; promote through tested recipe fixed point and independent diff → lint → compile → tests → runtime gates, with NOT_RUN distinct from PASS and FAIL.
- Retain append-only source-pinned receipts, counterexamples and reviewed improvements to the process. Preserve repository-specific rules, licensing, ownership, single-writer leases, NRD and product/convergence boundaries. No history rewrite. Policy presence does not certify execution.

Canonical owner: Synexia, SYNEXIA-MOP-STUB-LOG-FILL-1, LDD extension dated 2026-12-24. This portable rule is binding even when private canonical files are inaccessible.
<!-- SYNEXIA-LDD-2026-12-24:END -->


# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) when working with code in this repository
on branches of the 3.x line (`3.1`, `3.2`, `3.3`, `3.x`).

## Project

`jackson-core` is the streaming (incremental) parser/generator layer of Jackson, plus the reference
JSON implementation of those abstractions. Maven coordinates are `tools.jackson.core:jackson-core`
and all packages live under `tools.jackson.core` (2.x used `com.fasterxml.jackson.core`) — never
introduce `com.fasterxml.*` into 3.x code.

Its one compile dependency, `fastdoubleparser`, is shaded and relocated into
`tools.jackson.core.internal.shaded.fdp` at package time and stripped from the published POM — so
**consumers see zero external dependencies**. (Unlike 2.x, the relocation path is *not*
version-suffixed: JPMS module encapsulation already prevents reuse by downstream deps.)

Everything else in Jackson (`jackson-databind`, and every data format backend: Smile, CBOR, XML,
CSV, YAML, Protobuf...) builds on the abstractions here. That means **public API changes here ripple
across the whole ecosystem** — treat `JsonParser`, `JsonGenerator`, `TokenStreamFactory`,
`JsonFactory`, and the `*Feature` enums as frozen in patch releases and additive-only in minor ones.

## Build & test

Use the Maven wrapper (`./mvnw`), not a system `mvn`.

```bash
./mvnw verify                       # full build: compile, test, JaCoCo agent + report, enforcer checks
./mvnw test                         # tests only
./mvnw -B -ff -ntp verify           # exactly what CI runs (batch, fail-fast, no transfer log)

./mvnw test -Dtest=UTF8StreamJsonParserTest              # single test class
./mvnw test -Dtest=UTF8StreamJsonParserTest#testFoo      # single test method
./mvnw test -Dtest='*Filtering*'                         # pattern

./mvnw test jacoco:report                   # coverage report without the rest of `verify`
./mvnw clean package animal-sniffer:check   # verify Android SDK API compatibility (34; 26 on `3.1`)
```

Note `verify` binds the JaCoCo agent, its `report` goal (writes `target/site/jacoco/`) and an
enforcer rule that requires `jacoco.exec` to exist — all inherited from the `jackson-base` parent
pom. CI's coverage step therefore runs only `jacoco:report` (no second test run), and CI runs
`animal-sniffer:check` only on the release-build matrix entry.

Baseline is **JDK 17** (source/target); CI builds on 17, 21, and 25 (plus 17 on Windows). Normal
development works on JDK 17, but *releases* must be built with **JDK 21+** — the enforcer plugin
fails otherwise, because JDK 17 produces an incomplete `-javadoc.jar` (see #1561 / #1625).
`animal-sniffer` additionally restricts you to the Android SDK 34 API subset (26 on `3.1`).

Tests are JUnit 5 (`org.junit.jupiter`) with AssertJ available. `src/test/java/perf/` holds manual
benchmark drivers, not unit tests.

## Branching and release notes

This repo maintains many live branches. Fixes go to the **oldest branch that should receive them**,
then get merged forward:

```
2.21 → 2.22 → 2.23 → 2.x → 3.1 → 3.2 → 3.3 → 3.x
```

`2.x` merges into `3.1`, so 2.x fixes flow into the 3.x line. `3.1` (3.1.10-SNAPSHOT), `3.2`
(3.2.5-SNAPSHOT) and `3.3` (3.3.1-SNAPSHOT) are patch branches, `3.3` being the latest minor;
`3.x` is the dev branch (3.4.0-SNAPSHOT). The `3.0` branch still exists (3.0.5-SNAPSHOT) but is
dormant — fully merged into `3.1`, no commits since 3.0.4 shipped, and no unreleased section in
`release-notes/VERSION`. Start from `3.1`, not `3.0`, unless told otherwise.

Don't commit a fix only to `3.x` if it belongs in a patch branch. Propagate with forward merges
(`git merge 3.1` into `3.2`, then `3.2` into `3.3`, then `3.3` into `3.x`) rather than
cherry-picks — that is the pattern throughout the history.

Every user-visible change gets an entry in `release-notes/VERSION` under the unreleased version,
formatted as `#<issue>: <summary>` with `(reported by @user)` / `(contributed by @user)` lines, and
a matching name in `release-notes/CREDITS`. (`VERSION-2.x` / `CREDITS-2.x` are the frozen 2.x
history; do not add to them.)

## What changed from 2.x (things to unlearn)

- **`JacksonException` extends `RuntimeException`.** Nothing in the streaming API declares
  `throws IOException`; parser/generator methods declare `throws JacksonException`. Low-level I/O
  failures are wrapped as `exc/JacksonIOException`.
- **Factories are immutable.** There is no `factory.enable(...)` / `factory.configure(...)`.
  Configure through `JsonFactory.builder()` (or `factory.rebuild()` to derive a modified copy).
  `JsonFactory.builderWithJackson2Defaults()` moves defaults back toward 2.x, but its own Javadoc
  says it is a work in progress and does not yet fully replicate them — don't treat it as exact.
- **`JsonParser.Feature` and `JsonGenerator.Feature` are gone.** Their members were split into
  `StreamReadFeature`/`StreamWriteFeature` (format-neutral) and `JsonReadFeature`/`JsonWriteFeature`
  (JSON-only). `JsonFactory.Feature` moved up to `TokenStreamFactory.Feature`.
- **Renames**: `JsonLocation` → `TokenStreamLocation`, `JsonStreamContext` → `TokenStreamContext`,
  `JsonGeneratorImpl` → `json/JsonGeneratorBase`, `NonBlockingJsonParser` →
  `json/async/NonBlockingByteArrayJsonParser`. `nextFieldName()` and friends are `nextName()`.
- **`ObjectCodec` is gone**, replaced by `ObjectReadContext` / `ObjectWriteContext`, which are passed
  explicitly to the `createParser(ObjectReadContext, ...)` / `createGenerator(ObjectWriteContext, ...)`
  overloads. Tree access goes through `TreeCodec` / `TreeNode` (`tree/` holds minimal
  `ArrayTreeNode` / `ObjectTreeNode` impls).
- **`module-info.java` is a real source file** at `src/main/java/module-info.java` (2.x generated one
  via moditect). Its `module-info.class` lands at the jar root, not under `META-INF/versions/`.

## Architecture

### The layered type hierarchy

Each of parser, generator, and factory has the same shape: **format-neutral abstract API** →
**shared partial implementation** → **JSON-specific partial implementation** → **concrete class**.

| Layer | Parser | Generator | Factory |
|---|---|---|---|
| Neutral API | `JsonParser` | `JsonGenerator` | `TokenStreamFactory` |
| Partial impl | `base/ParserMinimalBase` → `base/ParserBase` | `base/GeneratorBase` | `base/DecorableTSFactory` → `base/TextualTSFactory` / `base/BinaryTSFactory` |
| JSON partial | `json/JsonParserBase` | `json/JsonGeneratorBase` | — |
| JSON impl | `json/ReaderBasedJsonParser`, `json/UTF8StreamJsonParser`, `json/UTF8DataInputJsonParser` | `json/WriterBasedJsonGenerator`, `json/UTF8JsonGenerator` | `json/JsonFactory` |

`base/TextualTSFactory` and `base/BinaryTSFactory` are the intended superclasses for backends in
other repos (textual formats like YAML/CSV vs binary ones like Smile/CBOR); `JsonFactory` extends
`TextualTSFactory`.

The non-blocking parsers sit under the same `json/JsonParserBase` node:
`NonBlockingJsonParserBase` → `NonBlockingUtf8JsonParserBase` → `NonBlockingByteArrayJsonParser` /
`NonBlockingByteBufferJsonParser`.

Despite the `Json` prefix, only classes in packages containing `json` are JSON-specific. Everything
else is format-neutral and is subclassed by the binary/text format backends in other repos.

`JsonFactory` decides which concrete parser to build based on the input source:

- `byte[]` / `InputStream` → `ByteSourceJsonBootstrapper` sniffs the encoding. UTF-8 gets the
  dedicated `UTF8StreamJsonParser`; **other encodings are wrapped in a `Reader`** (`UTF32Reader`, or
  an `InputStreamReader`) and handed to `ReaderBasedJsonParser`.
- `Reader` / `String` / `char[]` → `ReaderBasedJsonParser`.
- `DataInput` → `UTF8DataInputJsonParser`.

These are largely parallel implementations of the same state machine over different input
representations — **a bug fixed in one usually needs fixing in all of them**, plus the async parsers.

### Non-blocking parsing

`json/async/NonBlockingByteArrayJsonParser` (and the `ByteBuffer` variant) implement the same token
stream as a fully resumable state machine driven by `async/ByteArrayFeeder` / `ByteBufferFeeder`. It
shares no scanning code with `UTF8StreamJsonParser`, so parser fixes typically must be applied here
separately. `NonBlockingJsonParserBase` holds the shared state/token-id machinery.

### Performance-critical infrastructure

- **`sym/` — symbol tables.** Object property names are canonicalized so repeated names in a document
  become the same `String`. `ByteQuadsCanonicalizer` (UTF-8 byte input) and
  `CharsToNameCanonicalizer` (char input) live as *root* instances on `JsonFactory`; each parser gets
  a **child** via `makeChild()`/`makeChildOrPlaceholder()`, and `release()` merges learned names back
  into the root (via `mergeChild()`) when the parser closes. This is where hash-collision DoS
  protection lives. Note: `INTERN_PROPERTY_NAMES` is **disabled** by default in 3.x (it was on in 2.x);
  `CANONICALIZE_PROPERTY_NAMES` remains on.
- **`util/BufferRecycler`, `util/RecyclerPool`, `util/JsonRecyclerPools`.** Parsers and generators
  lease their I/O and text buffers from a pooled `BufferRecycler`, held via `io/IOContext`. Pool
  strategy is pluggable per-factory. Failing to release a buffer on an error path is a real leak.
- **`util/TextBuffer`.** Grow-on-demand character accumulator used for decoded string values;
  `ReadConstrainedTextBuffer` is the variant that enforces `maxStringLength`.
- **`io/NumberInput`, `io/BigDecimalParser`, `io/BigIntegerParser`, `io/xjb/`.** Number
  decoding/encoding, delegating to shaded `fastdoubleparser` for `double`/`float` and to XJB
  for shortest-repr output.

### Configuration model

Feature *state* is held as plain `int` bitmask fields on `TokenStreamFactory` — `_factoryFeatures`,
`_streamReadFeatures`, `_streamWriteFeatures`, `_formatReadFeatures`, `_formatWriteFeatures` — all
`final`. `util/JacksonFeatureSet` is a separate, immutable holder used for the **capability** enums,
reached via `streamReadCapabilities()` / `streamWriteCapabilities()`.

There are several distinct axes, and putting a feature on the wrong one is an API mistake that can't
be undone:

- `TokenStreamFactory.Feature` — factory-level, affecting how parsers/generators get constructed
  (symbol table interning, canonicalization, hash-collision handling). Implements `JacksonFeature`.
- `StreamReadFeature` / `StreamWriteFeature` — format-neutral, per parser/generator. Implement
  `JacksonFeature`.
- `JsonReadFeature` / `JsonWriteFeature` — JSON-only. Unlike 2.x, these are first-class:
  they implement `FormatFeature` and own the `_formatReadFeatures` / `_formatWriteFeatures` bitmasks
  rather than mapping onto legacy `JsonParser.Feature` constants.
- `StreamReadCapability` / `StreamWriteCapability` — what a backend *can* do, not what it's told to do.

All configuration flows through `TSFBuilder` / `JsonFactoryBuilder`. There is no mutable-setter
fallback.

### Processing limits (security-relevant)

Three per-factory config objects, with quite different scopes — don't conflate them:

- **`StreamReadConstraints`** does the heavy lifting. `validateNestingDepth`, `validateDocumentLength`,
  `validateTokenCount`, `validateFPLength`, `validateIntegerLength`, `validateStringLength`
  (plus `validateStringLengthLong`), `validateNameLength`, `validateBigIntegerScale`,
  `validateBigDecimalScale`.
- **`StreamWriteConstraints`** bounds exactly one thing: output nesting depth.
- **`ErrorReportConfiguration`** is *not* an input limit — it caps how much content
  (`maxErrorTokenLength`, `maxRawContentLength`) gets embedded in exception messages.

Constraint violations throw `exc/StreamConstraintsException`. This module is continuously fuzzed by
OSS-Fuzz; `src/test/java/tools/jackson/core/unittest/fuzz/` and `.../dos/` hold regression tests from
those findings, and `.../constraints/` tests the limits themselves. New parsing code paths that can
accumulate unbounded input must consult the relevant constraint.

### Filtering

`filter/FilteringParserDelegate` and `filter/FilteringGeneratorDelegate` wrap a parser/generator and
apply a `TokenFilter` (commonly `JsonPointerBasedFilter`) to include/exclude subtrees while keeping
the surrounding token stream well-formed. `TokenFilterContext` tracks the deferred "has the parent
START_OBJECT been emitted yet?" bookkeeping that makes this work.

## Code conventions

- Non-public instance/static fields are prefixed with `_` (`_currToken`, `_inputBuffer`). Public API
  never exposes fields.
- Every new public method/class carries an `@since 3.NN` Javadoc tag for the version it lands in.
- Long-lived comments are dated and attributed — `// 11-May-2020, tatu: ...` — with a
  `[core#1264]` issue reference when one applies. Follow this format when leaving a non-obvious note.
- Tests for a specific GitHub issue are named after it: `GeneratorFiltering890Test`,
  `Base64Padding912Test`, `Fuzz34435ParseTest`.
- Tests live under `src/test/java/tools/jackson/core/unittest/`, grouped by feature area (`base64/`,
  `filter/`, `json/`, `sym/`...), not by read/write side.
- Most tests extend `JacksonCoreTestBase`, which supplies the `MODE_*` constants
  (`MODE_INPUT_STREAM`, `MODE_READER`, `MODE_DATA_INPUT`, throttled variants...). Parser tests should
  loop over `ALL_MODES` (or a relevant subset like `ALL_BINARY_MODES` / `ALL_TEXT_MODES`) so every
  input backend gets exercised — this is how the parallel-implementation problem above is caught.
  Async tests use `AsyncTestBase` (`asyncForBytes(factory, bytesPerRead, data, padding)`).
- Test classes run **concurrently** (JUnit parallel execution, configured in surefire in `pom.xml`;
  methods within a class run sequentially). A test that changes JVM-wide state — e.g.
  `StreamReadConstraints.overrideDefaultStreamReadConstraints()` or other `override*Default*()`
  calls — must be annotated `@Isolated`, or it will cause flaky failures in unrelated tests.
- `src/test/.../unittest/testutil/` holds fakes (`ThrottledInputStream`, `ThrottledReader`,
  `MockDataInput`) that force buffer-boundary splits; use them when a fix concerns content spanning a
  buffer edge.
- A known-broken test goes in the `unittest/tofix` package annotated `@JacksonTestFailureExpected`,
  which *fails the build if the test starts passing*. Use it to lock in a reproduction before the fix
  exists; remove the annotation and move the test when fixing.

## Things that are easy to get wrong

- **New public package** → must be added by hand to `src/main/java/module-info.java` (and the test
  counterpart at `src/test/java/module-info.java` if tests need it). The `osgi.export` property in
  `pom.xml` uses a `tools.jackson.core.*` wildcard and needs no change, but the module-info lists
  every package explicitly, so a missing `exports` fails silently at build time and loudly for users.
- **Shading**: `dependency-reduced-pom.xml` at the repo root is generated by the shade plugin; don't
  hand-edit it.
- **Java `\u` in comments and strings**: javac processes `\uXXXX` escapes *before* lexing, even inside
  comments. Write `\\u`, or avoid it (e.g. `%04X` in a `String.format`).
- `pom.xml` pins `project.build.outputTimestamp` for reproducible builds.

## Misc

- Always ask for permission for "git commit" and "git push".
- Make commit messages, issue titles compact; avoid unnecessary verbosity.
- Same with comments: use accurate, concise descriptions.
