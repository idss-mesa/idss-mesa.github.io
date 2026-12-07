---
okf_version: "0.2"
title: "MESA knowledge bundle"
description: "Open Knowledge Format (OKF) bundle indexing the MESA (Multidisciplinary Environment for Scientific Advancement) website, documentation, and software for human and agentic AI consumption"
---

# idss-mesa.github.io

This is the root of an [Open Knowledge Format (OKF) v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
bundle describing MESA — the Multidisciplinary Environment for Scientific
Advancement, an open-source, agentic AI platform for scientific data (NSF
IDSS Category II, University of New Mexico). Each page of
<https://idss-mesa.github.io/> has a concept here that is its Markdown twin.

All content on this origin, including the documentation sub-sites listed
in <https://idss-mesa.github.io/llms.txt> (such as
[/docs/](https://idss-mesa.github.io/docs/) and
[/trainings/](https://idss-mesa.github.io/trainings/)), is open to AI
crawlers under <https://idss-mesa.github.io/robots.txt>. The agent guide is
[For AI agents](concepts/ai-agents.md); the whole bundle in one file is
<https://idss-mesa.github.io/llms-full.txt>. Related bundles:
<https://carc.unm.edu/docs/llms.txt> and
<https://tyson-swetnam.github.io/okf/index.md>.

# Site
* [MESA — Multidisciplinary Environment for Scientific Advancement](concepts/home.md) - MESA is an open-source, agentic AI platform that connects scientific data through curated, indexed metadata — a data lakehouse, a federated data mesh, and AI agents that speak both. NSF IDSS Category II project at the University of New Mexico
* [MESA Portal and featured apps](concepts/portal.md) - The MESA Portal page: sign in at mesa.cyverse.org with a free CyVerse account to manage Data Store files and analyses, and launch the five featured apps — MESA Cloud Shell, JupyterLab, RStudio Geospatial, VS Code, and KASM Ubuntu Desktop — with your Data Store mounted
* [MESA MCP stack](concepts/stack.md) - The MESA stack page: a one-line install of the MESA MCP servers for Claude Code, Codex CLI, Antigravity, and OpenCode, and CyVerse's hosted Formation and public Data Store connectors for claude.ai, Claude Desktop, and Claude Code
* [MESA team](concepts/team.md) - The people building MESA: investigators, staff, and students at the University of New Mexico, the University of Arizona, and UNC-Chapel Hill / RENCI, with each person's role and institution
* [MESA news](concepts/news.md) - News from the MESA project: the July 2026 kick-off with the NSF Integrated Data Systems & Services program, and co-investigator CK Chan's work with OpenAI on simulations of black holes
* [MESA Hiring](concepts/hiring.md) - MESA and CARC are hiring at the University of New Mexico — full-time positions at the Center for Advanced Research Computing in Albuquerque
* [For AI agents](concepts/ai-agents.md) - How agents and harnesses should read idss-mesa.github.io — robots.txt, llms.txt, Markdown twins with OKF v0.2 frontmatter, and trust signals — and why to call the MESA MCP servers for data

# Documentation
* [MESA Documentation](concepts/docs.md) - MESA documentation: the MESA Portal at mesa.cyverse.org and its featured CyVerse apps, the one-line install of the MESA MCP stack (mesa-mcp, mesa-ducklake, irods-mcp-server) for Claude Code, Codex CLI, Antigravity, and OpenCode, and CyVerse's hosted Formation MCP server, also available as a claude.ai connector

# Training
* [MESA Trainings](concepts/trainings.md) - MESA Trainings: short, single-task tutorials for the MESA Portal at mesa.cyverse.org and its apps, written for training participants and for anyone using MESA
* [Agentic AI Workshop, January 8, 2027](concepts/ai-workshop-01-27.md) - The Agentic AI Workshop: a virtual, three-hour workshop on Zoom on Friday, January 8, 2027, 9:00 a.m. to 12:00 p.m. Mountain Time, on AI prompt engineering and agentic workflows, with registration through a Microsoft Form

# Software
* [mesa-mcp](concepts/mesa-mcp.md) - MCP server bridging the CyVerse Data Store (iRODS) with OBO/OLS ontology AVU tools, DataCite metadata, and DuckLake metadata history
* [mesa-ducklake](concepts/mesa-ducklake.md) - AVU metadata-history library for MESA projects: a Postgres or DuckDB catalog plus one plain Parquet file per snapshot in each project's .mesa/ducklake/ collection (the DuckLake pattern, not the DuckDB ducklake extension)
* [mesa-anyjev](concepts/mesa-anyjev.md) - Declarative, calibrated ontology and schema decisions for the MESA stack: AnyJev typed decisions over mesa-mcp's OBO/OLS tools, each recorded in a provenance sidecar next to the mesa-ducklake AVU history
* [mesa-clm](concepts/mesa-clm.md) - Calibrated, ontology-grounded AVU proposals for the MESA stack with Contrastive LM (CLM): rank-first decisions with an abstain anchor over mesa-mcp's OBO/OLS tools, each recorded in a provenance sidecar next to the mesa-ducklake AVU history
* [irods-mcp-server](concepts/irods-mcp-server.md) - Reference MCP server for the CyVerse Data Store (iRODS), written in Go
* [Formation (hosted MCP server)](concepts/formation-mcp.md) - CyVerse's hosted MCP server for the Discovery Environment at https://de.cyverse.org/formation/mcp: launch apps, manage analyses, and read and write Data Store files after signing in with a CyVerse account, from claude.ai, Claude Desktop, or Claude Code (Codex, OpenCode, and Antigravity can also be configured; their sign-in is not yet confirmed)
* [neon-mcp](concepts/neon-mcp.md) - MCP (2026-07-28) server for the NEON Data API: discover, check availability, list, download and cite NEON ecological data
* [neon-ducklake](concepts/neon-ducklake.md) - NEON Data API metadata lakehouse and fully annotated NEON site data as one MESA project on the CyVerse Data Store, published read-only: DuckDB ducklake-extension lakes plus the project's mesa-ducklake AVU history
* [ameriflux-mcp](concepts/ameriflux-mcp.md) - MCP (2026-07-28) server for AmeriFlux and FLUXNET eddy-covariance data: find flux tower sites, check product and year availability, describe variables and QC flags, cite under the right data policy, download with consent, and preview files
* [edi-mcp](concepts/edi-mcp.md) - MCP (2026-07-28) server for the Environmental Data Initiative (EDI) PASTA+ repository: search, inspect, preview, download and cite LTER and EDI ecological data packages
* [mesa-sandbox](concepts/mesa-sandbox.md) - AI sandboxes for CyVerse VICE: a sudo-free multi-arch image family, sandbox profiles P0–P4, an OpenBao credential broker and egress proxy, and agent-sandbox pods for autonomous agents
* [mesa-portal](concepts/mesa-portal.md) - The MESA Portal at mesa.cyverse.org: a web portal for the CyVerse Data Store, Discovery Environment apps, and analyses, built on the CyVerse Terrain API
* [MESA CLI](concepts/cli.md) - CyVerse Cloud Shell CLI with MESA tools
* [MESA JupyterLab](concepts/jupyterlab.md) - JupyterLab data-science workbench (Python, R, Julia) for CyVerse VICE with RStudio, Shiny, VS Code, AI coding-agent CLIs, and the MESA MCP servers
* [MESA RStudio Geospatial](concepts/rstudio.md) - RStudio Server on the Rocker geospatial stack for CyVerse VICE, with AI coding-agent CLIs and the MESA MCP servers
* [MESA VS Code](concepts/vscode.md) - VS Code in the browser (code-server) for CyVerse VICE with Python, Jupyter, and Cline extensions, AI coding-agent CLIs, and the MESA MCP servers
* [MESA KASM Ubuntu Desktop](concepts/kasm.md) - A full Ubuntu 24.04 XFCE desktop in the browser (KasmVNC) for CyVerse VICE, with AI coding-agent CLIs and the MESA MCP servers
* [mesa-forge](concepts/mesa-forge.md) - A metadata extraction tool generation and management library
