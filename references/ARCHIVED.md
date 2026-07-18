---
name: v-fullstack-dev-archived-index
description: Index of the OLD V-dev skills that were consolidated into v-fullstack-dev on 2026-07-18. Load only if you need the full verbose treatment not captured in the references. These originals are preserved (not deleted) under .bak/2026-07-18-consolidation/.
version: 2.0.0
---

# ARCHIVED — superseded V-dev skills (2026-07-18 consolidation)

All of these were merged into `v-fullstack-dev` (this skill's parent dir). They are
kept for reference only — do NOT load alongside `v-fullstack-dev` for the same task
unless you need the extra verbose detail. Originals preserved at
`~/.hermes/skills/.bak/2026-07-18-consolidation/`.

| Old skill | Why superseded | Where its content now lives |
|-----------|----------------|------------------------------|
| `v-lang-05x-patterns` | largest, scattered pitfalls | `references/syntax.md`, `references/web_veb.md`, `references/db_orm.md`, plus `references/xp_*.md` (verified project recipes) |
| `vlang-fullstack-project` | generic V project guide | `references/build_test_vet.md` |
| `vlang-medium-project` (profile copy) | dup of above | `references/build_test_vet.md` |
| `v-sqlite-orm-pitfalls` | verbose ORM deep-dive | `references/db_orm.md` (summary) + `references/db_orm_deep.md` (verbatim) |
| `v-openai-compatible-llm-wirefmt` | verbose LLM deep-dive | `references/openai_llm.md` (summary) + `references/openai_llm_deep.md` / `openai_sse_streaming.md` / `openai_shangtang_verify.md` |
| `v-go2v-port` | Go→V porting | `references/go2v.md` + `go2v_workflow.md` / `go2v_pitfalls.md` / `classify_modules.sh` |
| `go-to-v-porting` | dup of go2v-port (smaller) | `references/go2v.md` + `xp_go2v_pitfalls_b.md` / `known_good_patterns.v` |
| `v-gui` | GUI frameworks | `references/gui.md` + `gui_frameworks.md`(+`_pt2`) |
| `vlang-web-dev` (devops/) | web-dev quick ref | folded into master + `web_veb.md` / `json_http.md` / `db_orm.md` |
| `v-fullstack-dev` (old, top-level) | previous consolidation attempt, mis-leveled | THIS skill (moved to `software-development/v-fullstack-dev/`) |

## Notes
- The previous `v-fullstack-dev` lived at `skills/v-fullstack-dev/` (wrong level) and
  its references lived only in `skills/.archive/v-fullstack-dev/references/` — the
  wiring was broken. This consolidation reunites master + references in one dir at the
  correct level (`skills/software-development/v-fullstack-dev/`).
- `vlang-coder` profile symlinks now point here (see `profiles/vlang-coder/skills/
  software-development/v-fullstack-dev` → `skills/software-development/v-fullstack-dev`).
