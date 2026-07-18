# veb 0.5.1 — web server & templates, deep detail

Companion to `v-fullstack-dev` SKILL.md. All patterns verified on V 0.5.1.

## Route attribute syntax (VERIFIED)
The parser reads attrs left-to-right, splitting `@[...]` on `;`/space. Working:
- Path-only GET: `@['/path']` (method inferred GET).
- Method-only (path from fn name): `[post]` → route `/fn_name`.
- **POST-with-path (the form that works): `@['/path'; post]` and `@['/path'; get]` —
  path FIRST, then `;` + space, then method.**
- **INVALID (panic `unexpected extra attributes`):** `@[post: '/path']`,
  `@[post; '/path']`, `@[get: '/']`. The combined MUST be exactly `@['/path'; post]`.

Path params: `@['/country/:iso3']` → handler arg `iso3 string` CAN compile, but
see the codegen quirk below — prefer `?id=` query params in this build.

## Template variable scope (CRITICAL)
`$veb.html()` inherits the HANDLER'S LOCAL SCOPE. `@foo` resolves against locals
declared in the handler, NOT `App`/`Context` struct fields. Declaring page data on
struct fields → `undefined ident: foo`. `before_request` sets `Context` fields
(e.g. `ctx.lang`); the handler copies them into locals (`lang := ctx.lang`) for
`@lang` to work.

## `$veb.html()` path resolution
Relative to COMPILE-TIME cwd. With explicit path it first looks next to the .v
file, then falls back to searching from the `v.mod` root. Build
`v -o bin cmd/serve/main.v` from the project root with
`return $veb.html('internal/server/templates/index.html')`. (`v build` rejected — use
`v -o <out> <file>`.)

## `ctx.json()` payload
- Anonymous struct literal `{ error: 'x' }` fails (`undefined ident: error`). Use
  `mut m := map[string]string{}; m['message'] = '...'; return ctx.json(m)`, or a
  named struct.
- `ctx.redirect(url, veb.RedirectParams{})` works.

## Static files
- `mut sh := veb.StaticHandler{}; sh.handle_static(path, true) or {}` does NOTHING —
  veb finds the `StaticHandler` only by reflecting on the `App` struct's embedded
  fields. So `App` MUST embed `veb.StaticHandler` and you call
  `app.handle_static(path, root)` on the `app` value:
```v
struct App { veb.StaticHandler; mut: repo repository.Repository }
fn main() {
    mut app := &App{ ... }
    app.handle_static('./internal/server/static', true) or {}
    veb.run_at[App, Context](mut app, port: 8080, family: .ip) or { panic(err) }
}
```
- `root=true` mounts at `/` preserving subdirs (`static/css/x.css` → `/css/x.css`).
  `root=false` mounts under `/<dir>`.
- **CRITICAL: `handle_static` PANICS on any file with an unknown extension** (`.bak`,
  `.tmp`). A stray `app.js.bak` in the static dir silently drops every file scanned
  AFTER it. Keep the static dir free of non-standard extensions.

## veb.tr / i18n
- `veb.tr(lang, key)` where `lang` is `string`. Startup walks `translations/*.tr`
  from cwd (`os.walk_ext('translations', '.tr')`). `.tr` format: each entry
  `key\nvalue`, entries separated by `-----`. Templates use `%key`. Missing key →
  `NO TRANSLATION FOR KEY`.
- **`veb.tr` returns the value WITH a trailing newline** — trim it:
  `m[k] = veb.tr(lang, k).trim('\\n')`.
- **CRITICAL `.tr` format pitfall:** veb's `parse_tr_text` splits on `-----\n`,
  then takes the first `\n` in each section as the key/value boundary. If multiple
  key-value pairs land in the SAME section (missing `-----` separator), ALL
  subsequent keys become part of the preceding value — the handler sees empty
  strings for those keys. **Every key-value pair MUST be in its own section:**
  ```
  key1
  value1
  -----
  key2
  value2
  -----
  ```
  Adding a key without its `-----` prefix silently merges it into the previous
  value. Validate: split on `-----\n`, assert each section has exactly one `\n`
  separating a non-empty key from a non-empty value.

## run_at[A, X] generics
- `X` MUST embed `veb.Context` as a field literally named `Context` (veb codegens
  `X{ Context: ctx }`). Declare:
```v
pub struct WebCtx { veb.Context }
pub fn (mut app WebApp) handler(mut ctx WebCtx) veb.Result { ... }
```
- The handler's 2nd param is `mut ctx WebCtx` (the embedding type), NOT
  `veb.Context` directly.

## Path-param routes hit a codegen quirk
- `@['/sessions/:id']` with `(mut ctx WebCtx, id string)` compiled but dispatch
  errored (`cannot use agent.WebCtx as &veb.Context`). Fix: drop `:id`; use query
  params — `@['/sessions']` + `id := ctx.query['id'] or { return ctx.text('missing id') }`.
  `ctx.query['id']` is reliable; path params are not in this veb.
- `ctx.get_cookie(key) ?string` (NOT `ctx.cookie()`). `set_cookie` takes named args:
  `ctx.set_cookie(name: 'x', value: 'y', path: '/', max_age: 31536000)`.

## SSE streaming (veb.sse)
```v
@['/api/stream'; post]
pub fn (mut app WebApp) stream(mut ctx WebCtx) veb.Result {
    raw := ctx.req.data
    ctx.takeover_conn()
    mut sse_conn := sse.start_connection(mut ctx)
    sse_conn.send_message(data: '{"role":"assistant"}') or {}
    sse_conn.send_message(event: 'done', data: 'END') or {}
    sse_conn.close()
    return veb.no_result()
}
```
- `veb.no_result()` means "I sent the response myself over the taken-over conn".
- Client reads `data:` lines; close with `event: done` then `data: END`.

## Template `@(fn())` is BROKEN in this build
- `@(RawHtml(veb.tr(...)))` errors. Fix: compute i18n/derived values as handler
  LOCAL vars, reference with `@var`.
- `@css '/x.css'` / `@js '/x.js'` work, BUT `@css '/x.css?v=1'` breaks the parser —
  use plain `<link href='/style.css'>` / `<script src='/app.js'>` tags.
- `map[key].method()` mis-parses — assign the value to a local first: `v := m['k']; v.trim('\n')`.

## `sync.Mutex` for an in-memory store
- `sync.new_mutex()` returns `&Mutex`; lock/unlock explicitly (no `defer`):
```v
mut mu := sync.new_mutex()
mu.lock(); /* ... */; mu.unlock()
```
- `get(id)` must return a real `?T`: check `if id !in m { mu.unlock(); return none }`
  BEFORE reading — `m[id]` on a missing key returns the zero value, not `none`.

## HTTP-level integration tests (veb test pattern)
- Boot the real app in a goroutine and hit it with `net.http`.
- `spawn` CANNOT take mutable non-reference args → make the app a reference:
```v
mut app := &WebApp{ store: new_test_store(), config: Config{} }
spawn fn [mut app] () {
    veb.run_at[WebApp, WebCtx](mut app, port: test_port) or { panic(err) }
}()
// then: http.fetch(http.FetchConfig{ url: 'http://localhost:${test_port}/' })
```
- `Config` with default bools (e.g. `allow_write: false`) keeps tests offline-safe.
