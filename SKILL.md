---
name: v-fullstack-dev
description: Consolidated V 0.5.2 fullstack dev (vlang.io, compiler at ~/v). Covers syntax pitfalls, veb web server + templates, db.sqlite ORM, json2 + i18n + net.http, concurrency, C FFI (mmap/SIMD), terminal (term/term.ui), GUI (ui/gui), OpenAI-compatible LLM wiring, Go→V porting. Load on any V task or when a project root has v.mod. Deep detail per topic in references/*.md.
version: 2.0.0
author: OWL Agent
license: MIT
---

# V 0.5.2 Fullstack Dev (v-fullstack-dev) — CONSOLIDATED

Single authoritative entry point for ALL V dev skills (supersedes v-lang-05x-patterns,
vlang-fullstack/medium-project, v-sqlite-orm-pitfalls, v-openai-compatible-llm-wirefmt,
v-go2v-port, go-to-v-porting, v-gui, vlang-web-dev). Deep recipes live in `references/*.md`.

Authoritative env: V compiler at `~/v` (NOT `/mnt/g/v`); version 0.5.2 (b07c40e).
Bundled sqlite means `import db.sqlite` needs NO system libsqlite3.

## When to load
Task touches V / veb / vweb / V CLI / V database / V module / V testing / V build /
V terminal / V GUI, or project root has `v.mod`; OR a compile error / HTTP-400-from-LLM /
Go→V port / GUI / terminal task.

## Topic index (read the reference on demand)
- `references/syntax.md` — syntax/runtime pitfalls (mutability, `!`/`?`, slices, pcre, vet).
- `references/web_veb.md` — veb routes, Context, `$veb.html()`, static, SSE, i18n, HTTP tests.
- `references/db_orm.md` — sqlite ORM PK/`insert`/`delete`/`select` traps, test isolation.
- `references/json_http.md` — `json2` decode/encode, `net.http` quirk, SSE streaming.
- `references/i18n_json2.md` — NEW 0.5.2: `json2` (vlib) vs `x/json2` (alias), `vlib/i18n` API.
- `references/concurrency.md` — `go`/`chan`/`select`, closure-copy, `sync.Mutex`, `?fn`.
- `references/openai_llm.md` — three wire-format 400 bugs, SSE streaming, curl bisection.
- `references/c_ffi.md` (+`_pt2.md`) — `#include`/`fn C.xxx()`, mmap, SIMD, `#[c_extern]` linking.
- `references/tui.md` (+`_pt2.md`) — `term` + `term.ui` API, raw mode, progress bar.
- `references/gui.md` — `vlib/ui` vs `gui` decision + pitfalls; full API in `gui_frameworks.md`(+`_pt2`).
- `references/go2v.md` — Go→V porting with go2v: install, A/B/C classification, pitfall table.
- `references/build_test_vet.md` — v.mod, layout, module system, build/run/test/vet, vfmt, Makefile, env vars.
- `references/ARCHIVED.md` — index of OLD verbose skills retired to `.bak/2026-07-18-consolidation/`.
- `templates/1brc_*.v`, `scripts/validate_tr.py`, `references/1brc_benchmarks.md` — 1BRC C-FFI ref.

================================================================================
## SYNTAX — top pitfalls (detail: references/syntax.md)
================================================================================
- **`!T` (Result) vs `?T` (Option) are SPLIT.** `foo()?` only legal when caller
  returns `?T`; fn returning `!T` must use `or { return err }`.
- **Struct mutability:** `mut` fields go in a `mut:` section. A `pub:` field is
  IMMUTABLE — mutable state needs `mut:` + a `pub fn` getter returning a copy.
  Only ONE `pub:` and ONE `mut:` section per struct.
- **`mut` args only for arrays/maps/structs/pointers — NOT scalars.**
- **slice assignment needs `.clone()`:** `a = b[..].clone()`.
- **strings single-quoted.** `s == ''` not `s.len == 0`. `s[0..n]` is STRICT substr
  — guard `if s.len > n` first.
- **`defer` DOES exist in 0.5.2** — `defer { cleanup() }` valid.
- **closure capture is COPY:** `fn [mut x](..){ x<<.. }` does NOT mutate caller's `x`.
- **pcre:** `import regex.pcre`; `m.get(i) ?string` (NOT `m[i]`). Look-ahead `(?=…)`
  BROKEN — avoid.
- **`v vet` requires every `pub fn` to have a `//` doc comment.**

================================================================================
## VEB / TEMPLATES (detail: references/web_veb.md)
================================================================================
- **Route attr:** `@['/path']` (GET) or `@['/path'; post]`. `@[post: '/path']`
  PANICS (`unexpected extra attributes`). Path params `/x/:id` hit a codegen quirk
  — prefer `?id=` query params (`ctx.query['id']`).
- **Context struct:** `run_at[A, X]` needs `X` embedding `veb.Context` as a field
  literally named `Context`. Handler 2nd param is `mut ctx WebCtx`.
- **Template vars come from the HANDLER'S LOCAL SCOPE**, not App/Context fields.
- **`$veb.html()` resolves relative to COMPILE-TIME cwd** — pass explicit path,
  build from project root.
- **`@(fn())` is BROKEN** — compute as locals, use `@var`. `@css '/x.css?v=1'`
  breaks the parser — use plain `<link>`.
- **Static:** `App` must EMBED `veb.StaticHandler`; `handle_static` PANICS on
  unknown extensions (`.bak`, `.tmp`).
- **i18n:** prefer new `vlib/i18n` (`load_tr_map`, `tr`) over veb's `.tr` — see
  `references/i18n_json2.md`.

================================================================================
## DB / ORM (detail: references/db_orm.md)
================================================================================
- **String PK:** `id string @[primary]` (ORM infers TEXT). NEVER
  `string @[primary; sql: text]` — swallows `create table` error → later
  `no such table`.
- **`int` PK is a TRAP:** ORM writes `id=0` every insert → 2nd row UNIQUE conflict.
  Use `string @[primary]` + generate id yourself.
- **`insert ... into T` or-block NON-EMPTY, returns `int`:** `or { 0 }`.
  `update`/`delete`/`select` accept bare `or {}`.
- **`delete` requires `where`** — truncate via raw `s.db.exec('DELETE FROM T') or {}`.
- **`select` has NO `order by`** — sort in V.
- **`where` bare id resolves RECEIVER name BEFORE column** — rename receiver (`ts`→`st`).
- **Test isolation:** unique temp DB per call. **Stale binary trap:** rebuild after edits.

================================================================================
## JSON / HTTP / i18n (detail: json_http.md + i18n_json2.md)
================================================================================
- **Use `vlib/json2`** (NOT `x.json2`): `json2.decode[T](body, json2.DecoderOptions{}) !T`;
  `json2.encode[T](val, json2.EncoderOptions{})` (2-arg). `x.json2` is now just an
  alias — `json2` is canonical.
- **Map index needs `or {}`:** `m['k'] or { json2.Any{} }` then `.str()/.f64()/.int()/
  .as_map()/.as_array()`.
- **`net.http` `Request` builder quirk:** `req.do()` + `.body` can fail
  (`assignment mismatch`). Fallback: `os.execute('curl -s ...')`; top-level
  `http.get(url)` is fine for simple GETs.
- **NEW `vlib/i18n`:** `i18n.load_tr_map()` / `i18n.tr('en','key')` / `i18n.tr_plural(...)`.
- **HTML-escape any LLM/user text before injecting into template or SSE HTML.**

================================================================================
## CONCURRENCY (detail: references/concurrency.md)
================================================================================
- **`go` + `chan` + `select`** exist; `spawn` cannot take mutable non-reference args
  — pass `&T` or a holder struct.
- **Closure capture is COPY** — share via `chan` or `sync.Mutex`-guarded struct.
- **`sync.Mutex`:** `mu.lock()`/`mu.unlock()` — go2v's `lock_()`/`unlock_()` WRONG.
- **`?fn` optional fn-pointer field** called with `?`: `t.run?(args)` returns bare `Ret`.

================================================================================
## GUI — quick decision (detail: references/gui.md)
- **`vlib/ui`** — Sokol, declarative widget tree, 20+ widgets, webview, native on
  Win/macOS. Mature. **`gui`** — Clay, reactive `view=fn(state)`, flexbox, 6 widgets,
  NOT in `vlib/` (vendor `src/examples/gui/`).
- **Both use sokol — cannot coexist in one binary.** `vlib/ui` state heap (`&App{}`);
  `gui` struct MUST be `@[heap]`.

================================================================================
## OPENAI-COMPATIBLE LLM (detail: references/openai_llm.md)
================================================================================
Three wire-format bugs → HTTP 400 even when `v vet` clean:
1. **`type` serializes as `ty`** → `ty string @[json: 'type']`.
2. **`parameters` must be JSON OBJECT** → type `json2.Any`, build via
   `json2.decode[json2.Any]('{...}') or { json2.Any{} }`. Cover EVERY tool def
   (incl. `patch.v`). `grep -rn '"parameters":"' agent/` → ZERO matches.
3. **Tool-result needs `tool_call_id`** matching `tool_calls[].id`. `messages` must
   be `[]json2.Any`; first message `role: system`.
- **Streaming (SSE):** `http.Request` + `on_progress_body`; callback COPY-semantics
  (re-parse `resp.body`). 401=key, 400=wire-format.

================================================================================
## PORTING Go → V (detail: references/go2v.md)
================================================================================
- go2v = DRAFT GENERATOR, not translator. Classify: A (pure logic→go2v), B
  (context/sync/os/path/regex/bufio→native rewrite), C (unported deps→block).
- Install: `git clone https://github.com/vlang/go2v`; first run needs
  `GOPROXY=direct go install github.com/asty-org/asty@latest`. Translate a SINGLE
  `.go` file (dir mode needs `.vv` fixtures). Systematic failures: `strings.Builder
  .grow`→`strings.new_builder(n)`; `path/filepath`→`os.*`; `err.error_()`→`err.str()`;
  `any`→`json2.Any`; no `bufio`/`context` (see reference table).
- **Do NOT 1:1 port a large Go framework — prefer V-native reimplementation.**

================================================================================
## Workflow (build / test / vet)
================================================================================
- Prefer stdlib (`~/v/vlib/`: yaml, json2, regex.pcre, db.sqlite, i18n) over
  hand-rolling. Use `import yaml`, not a hand-rolled parser.
- Anchor runtime paths to `os.executable()` + `v.mod` sentinel, not `os.getwd()`.
- Check module: `v -check .` (NOT `v -c`/`v check`). Build: `v build-module <mod>`.
  End-to-end: `main.v` importing the module + asserts, then `v run .`.
- Gate: `v fmt -w . && v vet . && v -silent test .`
- Standing user convention: record each V 0.5.x pitfall into BOTH (1) `~/.vaiv/conventions.md`
  and (2) this skill's references.
