---
trigger: model_decision
description: >-
  Token and quota optimization playbook for market intelligence, social listening
  (TikTok/IG/X), HoReCa watchlists, competitor benchmarks, and compiling large
  CSV/MD/PPTX/PDF reports in 03-market-intelligence/.
---

# Market Intelligence & Research Token Optimization

Apply these rules when researching Indonesian F&B / Food Service / HoReCa trends, building brand watchlists, or compiling multi-format intelligence deliverables.

## 1. Reuse Existing Knowledge Before Searching
- Query existing workspace datasets first with PowerShell (`Import-Csv` / `Select-String`) before calling `search_web`:
  - Verified HoReCa handles & tiers: `03-market-intelligence/horeca-watchlist/2026-12-16-indonesia-horeca-100-watchlist.csv`
  - Canonical Rich's SKUs (Food Service vs Bakery): `02-product-business/product-portfolio-rich-indonesia.md` (targeted line slice)
  - Competitor benchmarks: `03-market-intelligence/competitor-landscape.md`
- Do not re-verify already-confirmed brand handles or SKU names unless the user explicitly asks for a refresh.

## 2. Lean Multi-Agent Scouting (`raw/` Files)
- **Compact schema only:** When fanning out scouts across platforms (TikTok/IG/X) or HoReCa segments, instruct each worker to write **strict tabular rows (CSV or compact Markdown table, fixed schema)** directly to `raw/` — no repeated methodology essays, no narrative filler, and no duplicate boilerplate across sibling files.
- **Model & handoff discipline:** Run scouting subagents on `Model: "flash"` (unless the user specifies another model) and require each worker to return only a `<= 8`-line status summary (row count, coverage gaps, file path).
- **Search query efficiency:** Combine bilingual Indonesian + English keywords per `search_web` call. Stop once a brand handle or launch date is triangulated by 2 authoritative sources. Never invoke `browser` for login-walled social platforms (TikTok, Instagram, X).

## 3. Single-Source-of-Truth Merge & Multi-Format Export
- Maintain one structured `.csv` (or JSON in `scratch/`) as the master dataset.
- Run a deterministic PowerShell or Python script to:
  1. Merge `raw/` scout files and verify exact target row counts (e.g., 100 unique brands).
  2. Detect duplicate brands/handles, enforce scope exclusions (e.g., zero standalone bakeries for Food Service reports), and validate canonical Rich's SKU names.
  3. Generate companion `.md` tables, `.csv`, `.pptx`, and `.pdf` programmatically from the master dataset — never spend LLM output tokens manually rewriting 50–100+ rows across multiple formats.
- Reserve LLM writing tokens strictly for Executive Summaries, cross-platform synthesis, and Rich's commercial pitch angles.

## 4. Reading Completed Reports
- When referencing large reports (`> 30 KB`), read only the Executive Summary (`StartLine: 1, EndLine: 60`) or filter specific rows from the companion `.csv` via PowerShell. Never load both the full `.md` and `.csv` into context.
