# Hi, I'm Michael Xie

Computer Science co-op student at the University of Waterloo (expected Apr 2031). I build and run data-heavy backend systems on my own, from ingestion and transactions to deployment and security.

Looking for a **Summer 2027 (May–August) co-op**. [LinkedIn](https://www.linkedin.com/in/michael-xie-565942434)

## What I'm building

**Market-data platform** for an online game's economy (Node.js, Python, MySQL, Azure)
- Covers 1.46M trades by 6,000 active traders in Jul–Nov 2026, with order-book depth for 340 items collected daily
- Publishes a chain-linked price index, an OHLC dashboard with a self-written canvas chart, and daily trader rankings with FIFO profit
- Rebuilds complete trade history from a feed with no trade IDs; found that 49% of one market's stored rows were repeated page reads and corrected the daily candles

**Live auction exchange** for in-game equipment (Python, PHP, MySQL, Linux)
- 2,300+ lots sold to 277 bidders in 5 months, with listing, bidding, payment collection and delivery on one transactional ledger
- Weighted least-squares valuation API (3,500+ queries a month), budget-capped buying agents, and an exact branch-and-bound upgrade planner
- Hardened production after a PHP RCE advisory: Cloudflare-only ingress, key-only SSH, least-privilege database accounts

**AI assistants on MCP**: typed, read-only Model Context Protocol tools that let AI clients plan upgrades and read operations data, while pricing and optimization stay in deterministic code.
→ Public demo with synthetic data: **[mcp-demo](https://github.com/Rineon/mcp-demo)**

The production code and sites for these projects are private. I'm happy to walk through them in an interview.

## Tools

Python · JavaScript (Node.js) · PHP · SQL · Bash · Racket · MySQL/MariaDB · SQLite · Linux · nginx · Cloudflare · Azure · systemd · Git · MCP · OpenAI API · Claude Code · Codex
