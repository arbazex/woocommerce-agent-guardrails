# WooCommerce Agent Guardrails

Safety layer for AI agents that write to a live WooCommerce store (via MCP or the REST API). Stops an agent from silently doing something expensive, public, or irreversible — bad bulk price update, mass delete, storewide discount typo, poisoned supplier CSV.

## What it does

- Classifies every WooCommerce action into 4 risk tiers (read-only → low-risk → needs approval → hard stop)
- Enforces hard caps: 25 products per bulk batch, 30% price-change threshold, 10-item delete confirmation
- Forces a dry-run preview (before/after table) before any Tier 2+ action executes
- Circuit breaker: halts after 3 consecutive failures instead of retrying blind
- Kill switch: "stop"/"abort" halts mid-batch and reports exact state
- Blocks prompt injection hidden in supplier CSVs, scraped pages, or reviews

## Install

Drop the `.skill` file into Claude (claude.ai → Settings → Skills → Upload, or Claude Code's skills folder). It auto-loads whenever a task touches WooCommerce products, prices, inventory, orders, coupons, or customer data — no need to invoke it by name.

## Customize

The caps (25 products/batch, 30% price threshold, 10-item delete limit) are defaults for a small-to-mid store. If your store runs at a different scale, tell Claude the numbers you want and it'll use those for the session — no file editing needed. For a permanent change, edit the "Hard caps" section in `SKILL.md`.

## Pairs with

Any WooCommerce MCP server or REST API integration that exposes write tools (create/update/delete products, orders, coupons). This skill doesn't replace your MCP server — it sits on top of it and governs _how_ Claude uses it.

## Not covered

Payment gateway config, tax/shipping settings changes, and plugin installs are treated as Tier 3 (hard stop) but this skill assumes you already trust the underlying MCP server's auth/permissions — it's a behavior layer, not an access-control layer.
