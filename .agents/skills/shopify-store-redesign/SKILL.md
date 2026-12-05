---
name: shopify-store-redesign
description: >-
  End-to-end workflow for redesigning pages and sections of The Bookmark & Co
  Shopify Dawn 16.2.0 storefront using Impeccable, reference mockups, brand tokens,
  local theme dev verification, Finish Review, live Shopify push, and GitHub backup.
  Use whenever redesigning, auditing, or building any page or section in this store.
---

# The Bookmark & Co — Store Redesign Process

Use this repeatable 5-phase runbook for every page or section redesign (Product Page, About, Contact, Cart, Header/Footer, or Landing sections) so the architecture, brand system, verification gates, and deployment flow never need to be reinvented.

Read [brand-and-architecture.md](./references/brand-and-architecture.md) for the exact store IDs, brand palette, typography, and file map.

## Phase 1: Context, Truth & Surface Brief

1. **Load Impeccable context** (run outside sandbox):
   ```powershell
   .\.gemini\skills\impeccable\scripts\impeccable.cmd context --target <target-template-or-section>
   ```
2. **Read the pinned system & floor**:
   - Read `DESIGN.md` and `PRODUCT.md` for brand truth and tokens.
   - Read `.gemini/skills/impeccable/reference/craft-floor.md` immediately before any UI edit.
3. **Inspect live store data & references**:
   - Check the target template/sections locally (`templates/*.json`, `sections/*.liquid`, `snippets/*.liquid`).
   - Query live `/products.json` or `/collections.json` on `https://g3nt8n-u8.myshopify.com` if real product/collection handles or image aspect ratios are needed.
   - Open the reference image(s) (`refrence/` or user-uploaded mockups).
4. **Record the surface brief**:
   - Write the Direction Contract (`THESIS`, `OWN-WORLD`, `STORY`, `FIRST VIEWPORT`, `FORM` with `seed: none (pinned)` when pinned to a reference, and `FINISH`) via:
     ```powershell
     .\.gemini\skills\impeccable\scripts\impeccable.cmd surface-brief write <target> <brief-file> [related-targets...]
     ```

## Phase 2: Online Store 2.0 Implementation

1. **Theme Editor & Dawn Conventions (`AGENTS.md`)**:
   - Preserve existing section setting IDs and merchant configuration.
   - Keep schema `name` and preset `name` **25 characters or fewer** (Shopify rejects longer names).
   - Keep `assets/` flat (no subdirectories — Shopify CLI ignores nested folders in `assets/`).
   - Scope page-specific CSS cleanly in `assets/tbc-editorial.css` using `main[data-template="<template-name>"]` and shared `--tbc-*` tokens.
   - Reuse snippets (`snippets/editorial-card-media.liquid`, `snippets/tbc-fonts.liquid`) instead of duplicating Liquid.
2. **Images & Assets**:
   - Set `loading="eager"` and `decoding="sync"` on above-the-fold and key showcase images so renders never paint blank frames.
   - Handle missing Shopify Admin images gracefully (e.g., `card_collection.featured_image | default: card_collection.products.first.featured_image`).
   - Use `object-fit: contain` inside uniform `1:1` frames when product photos mix landscape (`3:2`), square (`1:1`), and portrait (`3:4`) ratios.
   - For any new raster saved to `assets/`, embed provenance with `impeccable.cmd embed-prompt` and verify with `--scan assets`.

## Phase 3: Local Preview & Visual Verification

1. **Start Shopify theme dev** (outside sandbox, daemon):
   ```powershell
   shopify theme dev --store g3nt8n-u8.myshopify.com --port 9293 --no-color
   ```
2. **Capture desktop (`1440x900`) & mobile (`390x844`)** (outside sandbox):
   ```powershell
   .\.gemini\skills\impeccable\scripts\impeccable.cmd first-viewport http://127.0.0.1:9293/<route> --thesis "<selector>" --action "<selector>" --capture .impeccable/review/<page>
   .\.gemini\skills\impeccable\scripts\impeccable.cmd shot http://127.0.0.1:9293/<route> --viewport 1440x900,390x844 --full --out .impeccable/review/<page>/full
   ```
3. **Run the mechanical detector**:
   ```powershell
   .\.gemini\skills\impeccable\scripts\impeccable.cmd detect --json <changed-files...>
   ```
4. **Inspect every captured PNG** with `read_file` to verify layout, contrast, image loading, and mobile responsiveness before review.

## Phase 4: Fresh Finish Review & Documentation

1. **Spawn a fresh `research` subagent** (never inheriting the build thread) with `.gemini/skills/impeccable/reference/degraded/finish-reviewer.md`, `craft-floor.md`, the surface brief, `DESIGN.md`, `PRODUCT.md`, screenshots, and changed files.
2. If `disposition: fix`, apply all `material_fixes` in one batch, recapture the same screenshot paths, and run a **Verdict Pass** with the same reviewer until `disposition: ship`.
3. Update `DESIGN.md` and `.impeccable/design.json` with any new component tokens or rules.

## Phase 5: Live Store Push & GitHub Backup

1. **Push to the live Shopify theme** (`#167562903792`, outside sandbox):
   ```powershell
   shopify theme push --live --allow-live --store g3nt8n-u8.myshopify.com --ignore "impeccable-main/*" "New Products/*" "refrence/*" ".impeccable/*" ".gemini/*" "PRODUCT.md" "DESIGN.md" --no-color
   ```
2. **Commit & push backup to GitHub** (`https://github.com/Adhireyapranav05/demo.git`, `main` branch):
   ```powershell
   git add -A; git commit -m "<type>: <concise summary>"; git push origin main
   ```
   Verify `git status` is clean so any future issue can be reverted via `git revert` / `git checkout`.
