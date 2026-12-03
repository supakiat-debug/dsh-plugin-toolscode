# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.3] - 2026-12-02

### Fixed

- `statsFile` on dsh >= 0.2 (`executor: wrap`) recorded the wire as nothing: `wireServedChars: 0`,
  `wireSchemaChars: [0, 0]`, `wireShrunk: 0`, `wireDropped: []`, on every line — the accounting read
  `result.tools`, the array 0.2 moved out of the assembly carrier and into the tool executor that
  contributes it *after* the waterfall. Worse than wrong: the gate asking whether this assembly
  changed anything (`picked > 0 || sdkBefore > 0 || …`) only ever saw the prompt half, so a
  deployment whose only shrink is the wire wrote no line at all. The executor wrapper now reports
  the served wire from `describe()` — where those bytes are actually counted, and the moment they
  go out — and the mount appends one merged line once both halves exist, deduplicated on content,
  so a wire-only change lands and an unchanged request still does not repeat itself. The record
  keeps its key order, and on dsh 0.1 the waterfall writes exactly the line it always wrote.

### Added

- A test for the shape the bug needed: a wire-only deployment (no SDK section, no prose override)
  is accounted through the executor, with the tool count and the served size asserted. It is gated
  on the executor contract — skipped before dsh 0.2, asserted on it. The assertion that went red in
  CI lived in a test the 0.1 suite skips, which is how this shipped once already; now the blind
  spot is a gate that says so out loud instead of a hole in the numbers.

### Documented

- Where the wire half comes from on 0.2, why a line now follows a presented request rather than
  an assembly, and the one caveat that comes with it: the halves are paired per mount, not per
  agent, because `describe()` is never told which scope it presents.
## [0.6.2] - 2026-12-02

### Added

- `statsDumpRaw` (default `false`) — with `statsFile` armed, also keep the `tools:sdk` section
  exactly as DSH rendered it, before any of this plugin's stages, in `<statsFile>.raw.txt` (latest
  assembly wins). The sidecar line says how many characters the un-shrunk declaration block cost;
  this is the text that number was measured on, so the cost can be split per MCP server afterwards
  instead of surviving as one number. `TOOLSCODE_STATS_RAW=1` arms it for one boot. With no
  `statsFile` path there is no name to give the dump, so nothing is written.

### Documented

- The deployed shape's headline numbers are measured now, not scaled: on the 10-server PTC mount
  `tools:sdk` costs 281,441c unshrunk and 76,813c served (−72.7%), the whole prompt 299,056c →
  94,428c (60.0% of a 128k window before the first user message down to 19.0%, 53.8k tokens a
  step), and one MCP server accounts for 46.6% of the section on its own. Re-applying the
  deployed rows to the raw dump reproduces the section the session log holds, byte for byte.

## [0.6.1] - 2026-12-01

### Added

- `statsFile` (default `null`) — append one JSON line per *changed* assembly to a JSONL
  sidecar, so the accounting this plugin already does survives reaching a terminal nobody can
  read. The record carries the SDK section's true endpoints (`sdkRawChars` before any of its
  three stages, `sdkServedChars` after all of them, `sdkSavedChars`), the log line's per-stage
  pair as `sdkStageChars`, `promptChars`, declaration counts split core/MCP, the served wire
  bytes, and the drop lists. `TOOLSCODE_STATS_FILE` overrides the key at mount, which arms it
  for a single boot with no config edit.

### Documented

- The console line's `SDK section A -> B` pair is per stage, not endpoints: a section touched
  by two stages is counted twice on the left, and `B` is the text before `sdkSlimMarker` appends
  its note, so the delta overstates the saving by exactly that note. Both facts are now asserted
  by the integration suite, and the sidecar is the number to measure from.

## [0.6.0] - 2026-11-25

The shrink was a dsh plugin with dsh plumbing. This lifts the part that decides
what to cut into a module that walks a **provider request payload** instead of a
section registry, and mounts it on two more harnesses: **pi**
(`@earendil-works/pi-coding-agent`) and **Hermes Agent** (`hermes-agent`). Every
harness-specific rule the two adapters follow was read out of the installed
source, not out of documentation prose.

### Added

- `lib/wire.js` — `shrinkWirePayload(payload, config)`, exported as `…/wire`. It
  detects the shape from where a tool keeps its fields (`tools[].function` →
  OpenAI chat, flat with `input_schema` → Anthropic, flat with `parameters` →
  OpenAI Responses) and reads the system prompt out of whichever of five homes it
  is in: a `system` string, a `system` list of text blocks, `instructions`, a
  `role: system` message's string content, or its list of parts. Same two
  contracts as the section shrink — pure and byte-stable (a rewriter that wobbled
  would break prompt caching, which is the point), and never invent (a
  `systemSections` key matching nothing lands in `report.systemMissing`, never in
  the prompt). `systemSections` is what a payload has instead of `sectionText`: a
  payload has no section registry, only text, so headings are matched by glob and
  `""` removes a block. `systemCap` is the blunt tail cut, with a marker.
- `test/fixtures/wire-payloads.json` + `test/wire.test.mjs` — one tool universe in
  four shapes, with the truncated strings pinned as exact text (`"Locate files by
  glob pattern. Searches recursively from the…"`) because a count can be satisfied
  by shrinking the wrong thing. 18 tests.
- `extensions/toolscode.mjs` — the pi adapter, advertised under `pi.extensions` so
  `pi install github:supakiat-debug/dsh-plugin-toolscode` finds it. pi has no
  pre-request hook that can replace `tools[]`, so it uses the two it does have:
  `prepareLoadout` on a carrier tool (a no-argument `toolscode` tool whose
  `execute` prints what the shrink cost, because a shrink you cannot interrogate
  is a shrink you cannot tune), and `before_agent_start`, which caps pi's *prompt
  inputs* — `toolSnippets`, `toolGuidelines`, `promptGuidelines` — the ones pi
  turns into its `tools` and `rules` sections. `before_provider_request` is wired
  to `shrinkWirePayload` behind `wire: false`. 14 tests against a stubbed
  `ExtensionAPI` and `ToolLoadout`, no pi install needed.
- `adapters/hermes/` — a Hermes dir plugin (`plugin.yaml` + `__init__.py`) that
  registers the one hook whose return value replaces the request,
  `ctx.register_middleware("llm_request", …)`, and returns
  `{"request", "source": "toolscode", "reason"}` so the rewrite shows up in Hermes'
  middleware trace. `toolscode_core.py` is a standard-library port of
  `lib/shrink.js` + `lib/wire.js`; `test_wire.py` asserts the same fixture in
  Python (26 tests) and `adapters/hermes/README.md` covers install, config, and
  what Hermes already does better itself.
- `tools/parity.mjs` + `tools/parity.py` (`npm run test:parity`) — each side shrinks
  every fixture payload from its own copy of the fixture and writes its own output;
  the Node script diffs them as text. Currently **4 payloads, 218 lines, identical**.
  Exits 3, not 1, when no Python interpreter exists: a missing interpreter is a
  skipped check, not a broken build.

### Rules the adapters follow because the harnesses were read, not guessed

- **pi: no descriptions are written when `codemode` is in the loadout.** pi's PTC
  is `codemode`, and its own `prepareLoadout` rewrites every callable tool's
  description to append the `tools.x(args)` call form; pi collects those hooks only
  from *active* tools and merges them into a single `descriptions` map, last writer
  wins. Two shrinkers in one loadout is a coin toss on which prose the model reads,
  and `loadout.declared` is pre-patch, so a carrier cannot even see what codemode
  wrote, let alone compose it. `drop` still hides declarations (hiding is not
  prose), and the carrier reports `skipped for codemode; use codemode.inlineBudget`.
- **pi: a section can be overwritten but not blanked** — pi copies a custom section
  only `if (content)`, so `docsCap: 0` writes a single space, not `''`.
- **Hermes: never duplicate what the harness already collapses.** `tools.tool_search`
  defers tools with a real fetch-back path, `skills.index_desc_limit` caps the skill
  index, compression prunes turns, prompt caching is automatic. And the
  `tool_search` / `tool_describe` / `tool_call` bridge tools plus `execute_code`
  carry a *generated tool list inside their own description*, so they are excluded
  by default — cutting one at a character budget would not save prose, it would
  leave the model holding half a list of the tools it was told to reach for.
- **Hermes: nothing is mutated.** `model_tools.get_tool_definitions` memoizes and
  hands the same dicts to every request; the core copies every container it changes,
  and rewrites a block while keeping its siblings — including `cache_control`, so a
  shrink does not cost the Anthropic cache write it was supposed to pay for.
- **Hermes: `kind: standalone` is declared in `plugin.yaml`**, because when `kind`
  is absent Hermes reads the first 8 KB of `__init__.py` and coerces a plugin that
  mentions `register_provider` or `MemoryProvider` into another kind. Pinning it
  beats trusting a substring test over a docstring.

### Fixed

- `writeSystem()` had no `instructions` branch, so any OpenAI Responses payload —
  which keeps its system prompt in `instructions` — threw `undefined is not
  iterable` the moment a `systemSections` key matched.
- A **named** hosted tool (`{"type": "web_search_20250305", "name": "web_search"}`,
  which is how Anthropic sends its server tools) had an empty `description` written
  onto it and was reported as shrunk: `readTool` saw the name and never checked
  whether there was any prose or schema to cap. Such entries now pass through
  byte-identical. Both languages have the assertion.
- `headingBlocks` documented level-aware nesting it did not implement. The
  behaviour is kept and the doc corrected: splitting at *any* heading level is more
  predictable across harnesses, because level-aware nesting would make one config
  key mean different things in two harnesses that structure their prompts
  differently.
- The pi report tool joined an array containing `null` for its conditional lines, so
  a session without codemode printed the literal word `null` to the model — and the
  assertions around it used regexes that matched straight past the line. The join
  filters, and the test now counts the printed lines.
- `docsCap: <number>` ignored its own budget and wrote a fixed sentence; the
  replacement is capped like everything else, with the `toolscode:` marker first so
  a small cap cannot amputate the only part a reader has to attribute.

### Changed

- **`test:unit` is gone, and the reason is a CI crash, not tidiness.** The script
  named `test:unit` had, since before this release, run the *pure* sdk-slim suite —
  the tests that need no dsh — which is why the no-install CI job could call it.
  Making `test:unit` mean `test/unit.test.mjs` (what the name suggests) turned that
  job into `Error: @deepseek-ai/dsh not found`, because that file imports cordis
  from a real install and rightly refuses to load without one. The scripts are now
  `test:pure` (wire + sdk-slim + pi, no harness) and `test:integration` (the real
  thing), and the CI job calls the first by name.

- `scripts.test` runs the pi suite too (82 tests: 37 integration, 18 wire, 13
  sdk-slim, 14 pi), plus `test:pure`, `test:integration`, `test:pi`, `test:hermes`,
  `test:parity`. `files` ships `test/fixtures` so those tests can run from an
  installed copy.
- All three dsh peers are `peerDependenciesMeta.optional`: the pi and Hermes
  adapters import neither cordis nor `dsh-tools`, and a package manager warning
  about a missing peer the plugin does not need is a lie about a dependency.

### Not done here

Neither pi nor Hermes was run live — no API keys — so this release contains no
token claims for either harness, only character counts and pinned bytes. Whether
every Hermes transport builds its payload through the same path (the codex
Responses preflight runs before middleware; a MoA fan-out is several requests,
each shrunk once) is documented as unverified in the adapter README.



## [0.5.1] - 2026-11-22

CI caught a real bug on the newer harness: a **native** dsh 0.2 deployment that serves the SDK
was having its per-tool guidance deleted. Released as a patch, because the config surface did
not move.

### Fixed

- `isPtcAssembly()` no longer reads PTC out of a missing `tools[]` array. The 0.5 rule was "the
  SDK is being served *and* nothing but the transport is on the wire", where the second half
  accepted an absent array — a clause added because dsh ≥ 0.2 moved `tools[]` into a mountable
  executor that contributes it *after* the `system-prompt/assemble` waterfall, so inside this
  hook the carrier never carries it. Measured on 0.2.2-rc.5: the carrier's `tools` is
  `undefined` for every assembly there, native included, while the caller still sees the wire —
  so the clause was not merely weak evidence, it was always true, and any 0.2 deployment serving
  the SDK counted as PTC. With `ptcDropSections` set, that stripped a native agent's guidance:
  bisected to one config key, `ptcDropSections: ['tool:grep']` alone removed `tool:grep` from a
  native assembly on rc.5 and left it alone on 0.1.7-rc.2.
- PTC is now detected from the harness's own statement: the `tools:ptc-only` section, with text
  in it. `dsh-tools` registers it with the sentence in PTC, registers it with an **empty** text
  in mode `both` — where the declarations are served *and* a native call still works, the one
  mode the old rule could not tell apart — and registers no such section in `native`; on 0.2 the
  same section belongs to the selected PTC executor. Where a harness registers neither, the wire
  decides, and only when the carrier really carries one: an absent array is not an empty array,
  and an empty wire is no statement about the mode either. Exported as `PTC_ONLY_SECTION`.
- Tests: `isPtcAssembly()` gained the shapes that were missing — rule present, rule empty with a
  `run_code`-only wire, no rule with a real wire, no array at all — and the PTC integration test
  now registers the rule section the way the harness does, beside a `both` universe that serves
  the same declarations and must keep every paragraph. 50 tests, green on 0.1.7-rc.2 (4 skipped,
  the executor contract not existing yet) and on 0.2.2-rc.5 (0 skipped).
- The measured win is unchanged, because the deployed preset really does say it: PTC guidance
  6,032 → 3,271 (−46%), `tools:sdk` 140,694 → 73,147 (−48%), byte-stable across assemblies.
  `research/prompt-shrink/measure-ptc.mjs` now produces the condition by registering that rule
  section, which is what the harness does, instead of by leaving the wire empty.


PTC mode was being told two opposite things at once. This teaches the plugin to notice which
presentation it is serving, and to fix the half of the prompt that PTC broke.

### Added

- `ptcDropSections` config key (globs, empty default). Removes the per-tool guidance sections
  — `tool:read`, `tool:grep`, `tool:doc_read`, `tool:subagent`, … — on an assembly that is
  presenting the SDK, and only there. The reason is not the size, it is the contradiction:
  `dsh-tools` registers one 180-char sentence at order 800 saying `run_code` is the only tool
  the model may call, and the tool packages then register ~4,600 chars of imperative guidance
  at orders 1010–2900 telling it to "use the read tool", "use the grep tool", "call present".
  Over one captured assembly, **19 of its 30 prompt blocks — 7,677 characters — name a tool
  that cannot be called**, 43:1 against the rule and ordered after it; a model that follows
  the newest, most specific sentence emits `read` and is answered with `UNKNOWN_TOOL`, because
  PTC `collapses()` denies the native name rather than rescuing it.
- `ptcSectionText`, the same override over those sections, for the rules that still hold from
  inside a program. Applied after `ptcDropSections`, and like every other override it can
  never invent a section, so the consolidated paragraph goes on a surviving carrier name.
- PTC detection is derived from the assembly, never from config: `isPtcAssembly()` is true
  when the `tools:sdk` section is being served *and* nothing callable but the transport (or,
  on dsh 0.2, nothing at all — an executor-owned `tools[]` never reaches the assembly) is on
  the wire. Presentation is per scope, so a native agent beside a PTC one under one mount
  keeps every paragraph it was given.
- `drop` now also cuts the dropped tools' **declarations** out of the generated SDK, through a
  new exported `dropDeclarations()` in `lib/sdk-slim.js`: it removes both `ToolArgsMap` /
  `ToolOutputMap` entries and the JSDoc block above the first of them, walks back over
  annotation lines, keeps brace balance, is idempotent, and leaves every other byte of the
  section alone. One key now means "off the wire" in both presentations, which in PTC is the
  same object. The tool stays registered, so a call written from memory still resolves.
- The unmatched-name warning now prints the section and context names that assembly really
  serves. A guessed name (`file-reference` where the harness registers
  `context:file-reference`) used to be a silent no-op that looked like a saving in the diff.

### Measured

With the deployed row, replayed over the captured live prompt and the captured 140,694-char
`tools:sdk` (`research/prompt-shrink/measure-ptc.mjs`):

- tool-guidance surface **6,032 → 3,271 chars (−46%)** on a PTC assembly — nine sections
  removed, eight reworded, their surviving rules landing in one 631-char carrier paragraph;
- the same surface **6,032 → 4,328 (−28%)** on the native assembly, where only the v0.4
  rewrites apply, which is the proof that the PTC half stays off where it should;
- `tools:sdk` **140,694 → 73,147 chars (−48%)**, of which 1,742 is the new declaration cut;
- byte-stable across two assemblies of an unchanged state, so `toolsChanged()` still sees no
  churn and the prompt/KV cache stays warm.

### Tests

- 49 tests, 0 failures (4 skipped, executor-gated): `dropDeclarations` losing both interfaces
  and the doc while the rest of the section stays byte-identical, idempotent, glob-driven and
  identity when nothing matches; `isPtcAssembly` over seven assembly shapes; and a PTC test
  that runs three universes — PTC, native control, and an SDK-less assembly — asserting the
  guidance disappears only in the first, that a typo'd name is never invented, and that the
  whole rewrite is byte-stable across re-assembly.
- Config validation covers `ptcDropSections` / `ptcSectionText`, and PTC keys are only checked
  for misses when the assembly is in PTC mode: on a native one they are meant to match nothing.

## [0.4.0] - 2026-11-19

Making the prompt smaller, not just cheaper per paragraph: `drop`, `sectionText`, `contextText`.

### Added

- `drop` config key (globs, empty default). Matched tools are taken off the wire entirely —
  the model stops seeing a definition for a tool this deployment does not want used, which is
  how redundant search tools stop costing a description each. The registry is untouched:
  dispatch, validation and presentation all still work, so a call the model makes anyway is
  answered rather than refused. Implemented on both paths (assembly `tools[]` and the
  executor `describe()`), so one config behaves the same on dsh 0.1 and 0.2; `knownNames`
  deliberately keeps the dropped names.
- `sectionText` config key (section name → text). Serves this deployment's own summary in
  place of a harness-owned paragraph, `''` removes it, and a name that is not registered is
  skipped and named in a warning — an upstream rename must cost nothing, not serve a stale
  paragraph under a heading nobody has any more. Applied post-order like the shrink, so the
  bytes replaced are exactly the bytes that would have been served, and byte-stable, so the
  prompt/KV cache stays warm.
- `contextText`, the same over the runtime-context snapshot entries. Documented as the option
  to reach for last: those entries re-render when a policy changes, and hand-written prose
  freezes the old policy into every prompt.
- One log line now covers all of it (shrunk schemas, dropped definitions, rewritten entries,
  with before/after chars), and a configured-but-unmatched override name warns once per change.

### Tests

- 46 tests, 0 failures: drop leaves the wire but still dispatches, drop parity through the
  executor wrapper, replace/remove/never-invent for sections with position and byte-stability
  kept, context rewording in order, and config validation for the three new keys.

## [0.3.0] - 2026-11-18

Full support for the dsh 0.2 tool-executor contract: the wire shrink is back.

### Added

- `executor` config key (`off` default, `wrap`). From dsh 0.2 the tool executor — not the
  assembly waterfall — presents `tools[]`, so the plugin now registers a wrapper over the
  executor the mount scope selects: `describe()` runs the same `shrinkToolSchema` pass over
  what the inner executor returns, `execute()` delegates untouched, and the self-heal stash
  is armed from there instead of from the assembly. The wrapper owns no prompt sections,
  which is what makes shadowing safe to reason about — and why it refuses to shadow an
  executor that does own sections.
- Every refusal is a warning naming the executor and the reason, never a throw: no executor
  contract on this harness, no executor in the composition, an executor presenting its own
  sections (a PTC one), a scope already carrying a wrapper, a `setExecutor` that rejects the
  scope. A plugin that throws at mount takes the whole agent down with it.
- The wrapper announces itself once per scope at mount; the shrink summary now shares one
  `percentCut()` helper and stays silent when nothing was shrunk.

### Fixed

- **Correction to the 0.2.1 note below:** `tools/post-execute` *does* see a harness-raised
  `ToolArgsError` on dsh 0.2. That claim came from a self-heal case that failed for another
  reason — on 0.2 nothing shrank, so the real-schema stash stayed empty and the listener had
  nothing to attach. Verified against 0.2.2-rc.1: the normalized rejection arrives with
  `isError: true`, `error.info.name === 'ToolArgsError'` and the original call arguments, so
  the rescue works exactly as on 0.1 once `describe()` arms the stash.
- The assembly log no longer reports "shrunk 0 tool schemas" on a 0.2 mount, where the wire
  is handled by the executor.

### Changed

- The integration suite runs with **zero skips on dsh 0.2** (28 tests; only the three
  executor-contract cases skip on 0.1). The test universe grows a profile layer between the
  root and the presets, so the ancestor-mount tests keep their meaning while the executor
  stays at the root — the topology a real profile-level patch mounts into.
- New coverage: the wrapper shrinks the presented schemas while the registry stays full
  (`parameters` are projected by reference, so a wrapper must never mutate what it returns);
  `describe()` is byte-stable across assemblies; a fake section-owning executor is declined
  and its `tools:sdk` text still renders; a missing executor and a second row in one scope
  are survived; `executor` values are validated.
- README: a "The executor contract (dsh 0.2)" section, the `executor` key in the config
  reference, and the Limitations / Tests / Requirements wording rewritten around it.

## [0.2.1] - 2026-11-18

A compatibility fix for dsh 0.2.x, driven by the `latest` entry of the CI matrix going red.

### Fixed

- The assembly shrink pass no longer aborts when the `system-prompt/assemble` carrier has no
  `tools` array. dsh 0.2 moved tool presentation into a mountable tool executor
  (`ctx.tools.setExecutor`; `tools.mode` became `z.never()`), so the array is gone from the
  carrier and `result.tools.map` threw — the catch swallowed it and the section work was lost
  with it. `tools[]` is now handled only when present, so on 0.2+ the `mcp:*` instruction
  truncation, the SDK prose caps and the whole declaration slim keep shrinking (the bigger
  half of the win), and self-heal of a slimmed tool rejected by a server still fires.

### Changed

- The integration suite speaks both harness contracts. It feature-detects
  `ToolRuntime.prototype.setExecutor`, mounts `@deepseek-ai/dsh-tool-executor-native` when
  the harness refuses to assemble without one, dispatches through the batch form of
  `tools.execute()` (`{calls: [{id, name, arguments}]}` returning `{results: [{callId, result}]}`),
  and reads the registry through `definitions()` instead of the removed
  `resolveExecution()` / `sdkSchemas()`. Six tests that assert the moved mechanisms skip with an
  explicit reason instead of failing: the wire `tools[]` shrink (needs an executor wrapper)
  and the harness-side `ToolArgsError` rescue (0.2 validates inside the pipeline, before
  dispatch, so `tools/post-execute` never sees it).
- `.github/workflows/ci.yml`: the `latest` harness run is a hard gate again
  (`continue-on-error` removed) now that both matrix entries pass.

### Known gap

- On dsh >= 0.2 the wire shrink is inert until the plugin can wrap the executor. Documented
  in README Limitations; the section-shaped features above are what the deployed win depends on.
  (Closed in 0.3.0 by `executor: wrap`. Two claims in this release — this gap being permanent
  for the time being, and post-execute never seeing a harness-side `ToolArgsError` — were
  wrong; see the correction under 0.3.0.)

## [0.2.0] - 2026-11-13

The release that matters once MCP servers are attached: the **declarations** themselves,
not just their prose. In PTC mode the generated `tools:sdk` section is where the schemas
hide, and with 349 MCP tools it is 109k of a 157k character prompt before the first user
message.

### Added

- `lib/sdk-slim.js` — pure, idempotent declaration slimming:
  `slimEntries()` rewrites matched entries one per line (`table`) or strips their comments
  (`lines`), keeping tool names, argument names and types byte-identical; `stubOutputMap()`
  collapses the near-identical `ToolOutputMap` result typings into one index signature.
- Config keys `sdkSlimInclude`, `sdkSlimStyle`, `sdkSlimDocCap`, `sdkSlimMinEntries`,
  `sdkSlimRecord`, `sdkOutputMap`, `sdkSlimMarker`, `sdkSlimHeal` (all documented in
  README; every one defaults to shrinking nothing, so an existing mount is unaffected).
- Self-heal for slimmed declarations: an argument-shaped rejection — including the plain
  error objects MCP servers return, which never carry `ToolArgsError` — is answered with
  the live registry schema, or with the stored original declaration when the registry is
  out of reach. Runtime failures (a server that is simply down) are left untouched.
- A fixed 457-character note appended once under a slimmed section, saying what the
  compact table stopped spelling out (the MCP result envelope, the disclosure path).
- `test/sdk-slim.test.mjs`: 13 pure tests (idempotence, structural contract, gating,
  include/exclude, stub independence, note placement).
- `tools/measure.mjs`: dependency-free session-log measurer — decodes the zstd session
  logs, reports the served `tools:sdk` size and which shrink fingerprints are present,
  and A/Bs two assemblies that declared the same tool inventory.

### Fixed

- The plugin did not declare `inject: ['systemPrompt', 'tools']`. Reading an uninjected
  service off `ctx` throws in cordis rather than returning `undefined`, so the registry
  lookup inside the self-heal path died as an swallowed error and slimmed tools were
  never rescued. The lookup now runs entirely inside a `try`.
- Test harness resolution: `DSH_ROOT`, then a local/hoisted `node_modules` install, then
  the npm global root — instead of one hardcoded absolute path.

### Docs

- README rewritten around the measured variants A–J (whole-prompt −41.8% at the
  recommended `sdkSlimDocCap: 90`, −62.2% at `0`), including why 90 characters of
  description are worth keeping: 241 of 349 MCP tools render their arguments as
  `unknown` because MCP servers emit `"type": ["string", "number"]` unions, which the
  SDK type renderer answers with `unknown`.

## [0.1.0] - 2026-10-22

### Added

- Assembly-time wire shrink of oversized tool schemas (`include`, `exclude`, `minChars`,
  `descriptionCap`, `nestedDescriptionCap`): prose annotations capped or dropped, every
  structural JSON Schema keyword copied byte-for-byte, `run_code` never touched.
- `instructionsCap` for `### MCP server: …` instruction sections.
- `sdkDescriptionCap` / `sdkTagCap` / `sdkBlockMinChars`: JSDoc prose shrink for the PTC
  `tools:sdk` section, opt-in, with the structural invariant (strip the comments and you
  get the input back) enforced by a test.
- Self-heal through `tools/post-execute`: a `ToolArgsError` comes back with the original
  violations plus the full real parameter schema attached.
- Profile-bundle deployment shape (`dsh.bundle.patch` + a bundle entry) so the row is a
  Loader entry and therefore visible to the plugins page and its enable/disable toggle;
  localized `meta.title` / `meta.description` and `icon.svg`.
- 23 tests against a real cordis universe on the production topology (tools registered
  in the preset's own layer, ancestor mount, self-heal from a nested agent, byte-stability
  across assemblies).
