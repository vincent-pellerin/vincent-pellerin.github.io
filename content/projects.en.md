+++
title = "Projects"
slug = "projects"
description = "Data work in production, AI prototypes and experimental projects - Vincent Pellerin, AI Data Engineer"
date = "2026-10-12"
lastmod = "2026-10-12"
+++

## What I built

Each project is described with its technical decisions and its scope: what the
system covers, and where it stops. Secondary projects are listed at the end.

### Client mission - Les Bredelers (2025)

**Context and constraint.** A professional music group tracked its online presence in hand-maintained spreadsheets, with data split between YouTube and Meta. The need was not another dashboard: it was a single, reloadable source whose figures hold from one month to the next.

**What was built.** Ingestion of the YouTube Analytics and Meta Graph APIs with dlt, loading into BigQuery, transformation into 313 dbt models organised in layers, four CI workflows, five pipeline versions delivered as requests came.

**Two decisions.** Checks run before the write, not after: a load that fails its tests does not replace the previous partition. And the model stays readable by the client: an intermediate layer named in business language rather than warehouse language.

**What it produced.** The client decides its programming and content from a single source, without rebuilding its figures by hand.

**Scope.** The system covers the group's marketing chain, from API collection to reporting. It stops at the door of business systems: no ERP, no CRM, no data under regulatory constraint.

### Job market platform - jobs.vpdata.fr

**Context and constraint.** Tracking the data and AI job market means aggregating platforms that share neither formats, nor deduplication rules, nor conventions.

**What was built.** Daily collection across 14 platforms, dlt ingestion, 225 dbt models in a medallion architecture, BigQuery and DuckDB storage, a public dashboard, and an MCP server that exposes the data to agents.

**Two decisions.** Deduplication is treated as a quality problem, not a volume one: an offer counts once, even when published on several platforms. And the system is exposed to agents rather than imposing a proprietary schema on them: the same data, with an explicit access contract.

**What it produced.** A publicly accessible platform, also used as the internal analysis base.

**Scope.** The chain relies on GCP and external scoring APIs. End-to-end sovereignty is not there, and it says so here.

## Other work

- **Immo Strasbourg**: real estate listing collection, fuzzy deduplication, dashboard and daily alert, containerised deployment. Restricted access, not a public demo.
- **Web data collection - OTM Festival (2025)**: a measurement system built to answer three client questions: who are our visitors, where do they come from, and does traffic grow with campaigns. Self-hosted Matomo, GDPR consent, sales analysis.
- **Agentic framework**: two-system architecture with meta-supervision, episodic memory, MCP server, 1,253 tests, one-command distribution.
- **Document orchestration**: 43,000 files indexed and 37,000 cards, multiple providers, lexical and vector search, batch processing.
- **End-to-end AI workflow**: collection, model summaries, human validation, notifications, server deployment.
- **Car market collection**: acquisition and transformation, 237 tests, CLI, continuous integration.
- **Local RAG**: local document chain with anti-hallucination guardrails.
