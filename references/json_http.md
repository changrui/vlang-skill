# V 0.5.1 JSON & HTTP — deep detail

Companion to `v-fullstack-dev` SKILL.md.

## x.json2 (typed JSON)
- Decode: `x.json2.decode[T](body) !T` — generic bracket form (NOT old
  `json.decode(&var, s)`). 2-arg `decode(body, DecoderOptions{})` also exists;
  1-arg generic is fine.
- Encode REQUIRES 2 args: `x.json2.encode[T](val, json2.EncoderOptions{}) string` —
  NO 1-arg `encode`. Use `json2.EncoderOptions{}` for the 2nd.
- stdlib `json.decode` is 2-arg `json.decode(Typ, s) !voidptr` (no generic) — prefer
  `x.json2` for typed decoding.
- World Bank-style `[meta, data]` envelope: decode as `[]json2.Any`, then
  `arr[0].as_map()` (pager) and `arr[1].as_array()` (rows).
- Extract scalars: `.str()`, `.f64()`, `.int()`, `.as_map()`, `.as_array()`,
  `.json_str()` (compare `== 'null'` to detect nulls).
- Map index returns an Option: `m['key'] or { json2.Any{} }`.
- **Indexing `map[string]json2.Any` REQUIRES `or {}` even when sure the key exists**
  (`o['provider'].str()` without `or {}` → warning "or {} block required ...", error
  under `-strict`). Safe pattern: build a string via `o['provider'].json_str()` and
  `assert encoded.contains('"provider":"mock"')`; or `p := o['provider'] or { json2.Any{} }; assert p.str() == 'mock'`.

## net.http
- `http.get(url)` returns `!Response`; body via `.body` (string):
  `resp := http.get(url) or { return err }; body := resp.body`. `resp.status_code`
  available.
- `http.Request` is MINIMAL in 0.5.1: only `filename`, `content_type`, `data` fields.
  NO `user_agent`, `timeout`, `url`, `method`. Don't build a Request struct for GET.
- **`net.http` full-module `Request` builder quirk (0.5.1):** building
  `net.http.Request{ method: .get, url: ..., read_timeout: ... }` then `req.do() !Response`
  and reading the body via `resp.body` (field) OR `resp.text()` (method) can fail with
  `assignment mismatch: 0 values` — the compiler mis-treats `resp.body` as a void
  method. Reliable fallback (also reuses "prefer system tools" + "exec gate" rules):
  `res := os.execute('curl -s --max-time 10 -A "ua" "${url}"')`; on `res.exit_code == 0`
  parse `res.output`. (vaiv's `web_search` hit this exact error and switched to curl.)
  The top-level `import http` + `http.get(url)` form is still fine for simple GETs —
  the quirk is specific to the `net.http.Request` builder path.

## HTML escaping before injection
- Any LLM/user-generated text rendered into a template or SSE HTML MUST be escaped
  (`&`→`&amp;`, `<`→`&lt;`, `>`→`&gt;`) to prevent injection. A self-rolled
  highlighter must escape both token text and gaps.

## SSE streaming (real-time token flow) — V 0.5.1 traps
- Use `http.Request` with `on_progress_body` callback, set `read_timeout`, then
  `req.do()`.
- **Closure capture is COPY semantics (the #1 killer):** `fn [mut x] (...)` closure
  mutations do NOT reflect to the caller (`buf`/`full`/`n` stay empty). `*ptr +=`
  needs `unsafe` (forbidden). → Do NOT accumulate state inside `on_progress_body`.
  The closure should only do a real-time SIDE EFFECT (call `on_token(kind, delta)` to
  push). Re-assemble the full message from `req.do()`'s returned `resp.body` (the
  complete response) AFTER the call returns.
- `[heap]` struct does NOT fix the copy either — use `resp.body` re-parse.
- Shangtang emits `reasoning` BEFORE `content`: `delta.reasoning` is the thinking
  chain, `delta.content` is the final answer. Capture BOTH (frontend shows reasoning
  in grey italic) — otherwise you see empty content or only the thinking.
- `buf.index('\n')` returns `?int` → `nl := buf.index('\n') or { -1 }; if nl < 0 { break }`
  (not `if nl := ...; nl >= 0` — V doesn't support short-decl+condition combo).
- Array element fields can't be mutated in place (`tcs[i].id = x` → immutable) →
  replace the whole element or take out/modify/put back.
- `ChatRequest` needs `stream bool @[json: 'stream']` for the correct wire field name.

See `references/openai_llm.md` for the full chat/completions wire format, and
`references/streaming_sse_v051.md`-style recipes in the old `v-openai-compatible-llm-wirefmt`
skill if you need the exact probe code.
