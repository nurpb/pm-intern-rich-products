---
trigger: always_on
description: Core token and quota optimization rules for pm-intern-rich-products.
---

# Token & Usage Optimization Rules

Follow these efficiency guardrails on every task without sacrificing accuracy, Rich's brand compliance, or confidentiality (`*.local.md`).

## 1. File & Context Budget
- **Index-first:** Check `README.md` or use PowerShell `Select-String` before reading files `> 10 KB`.
- **Slice large docs:** Use `StartLine`/`EndLine` on large files (`product-portfolio-rich-indonesia.md`, `visual-identity-guidelines-2024.md`, food-science docs, `03-market-intelligence/` reports).
- **No redundant reads:** Skip `raw/` folders unless auditing raw sources; never read both `.md` and `.csv` of the same dataset (query `.csv` via `Import-Csv`); extract text/media from large `.pdf`/`.pptx` via script before reading excerpts.

## 2. Script-First Ops & Quiet Shell
- Use PowerShell/Python for filtering, counting, deduplicating, SKU validation, and transforming tables (`> 20` rows) instead of loading full datasets into LLM context or rewriting big tables token-by-token.
- Keep shell stdout compact: exclude `.git` on recursive scans and bound results (`Select-Object`, `-First N`).
- Parallelize independent read-only tool calls in one turn.

## 3. Subagents & Tool Routing
- **Subagent models:** Pass `Model: "flash"` (or `"flash_lite"` for simple extraction/formatting) on `invoke_subagent` for web scouting, chunk summarization, and batch work; reserve `"inherit"` / `"pro"` for complex strategy or final QA unless the user requests another model.
- **Short handoffs:** Require subagents to write bulky data to disk and reply with a `<= 10`-line summary + file path.
- **Lookup tool choice:** Use `search_web` over `browser` for static lookups, brand/menu checks, and login-walled social platforms (TikTok, IG, X).

## 4. Memory, Output & Sessions
- **Lean `MEMORY.md` (`<= 2 KB`):** `AGENTS.md` injects `MEMORY.md` on every turn; keep only sync metadata, active status, and doc pointers there. Put detailed specs in `.agents/skills/` or `trigger: model_decision` rules.
- **Right-sized output:** Reply immediately with minimal tool calls on quick syncs (`"mengetik kata"`, `git push`, Drive sync). For `daily-reports/`, read only `templates/daily-report-template.md` + relevant notes (`>= 100` chars/section).
- **Large deck ingestion:** Extract `.pdf`/`.pptx` text/images via script first; for `> 20`-page decks, summarize sections with `flash` subagents before consolidating.
- **Reset stale context:** Recommend `/compact` or a fresh chat when switching major phases or after multi-image Canva loops.
