# Voxell, Inc.

[![Voxell AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/)
[![vciy Docs Truth](https://api.voxell.ai/badge/vciy.com.svg)](https://voxell.ai/audit/)
[![OpenVEX Verified](https://app.vciy.com/badge/openvex.svg)](https://vciy.com/verify)
[![Live CISA KEV](https://app.vciy.com/badge/kev.svg)](https://vciy.com/kev)

GPU-native AI retrieval, verified document answers, sovereign VPC infrastructure, and multi-authority vulnerability intelligence. NVIDIA Inception member, based in California.

- **Open Engineering, Benchmarks & MCP Hub (`github.io`):** [https://voxellinc.github.io](https://voxellinc.github.io) | [Security & OpenVEX Proof](https://voxellinc.github.io/security/) | [CC-BY-4.0 Benchmarks](https://voxellinc.github.io/benchmarks/) | [MCP & CI Guide](https://voxellinc.github.io/mcp/) | [Founder Profile](https://jcorners68.github.io/)
- **Voxell Forge & Platform:** [https://voxell.ai](https://voxell.ai) | [Live MCP Inspector & Hub](https://voxell.ai/mcp/#mcp-live-demo) | [Certified Retrieval Receipts](https://voxell.ai/retrieval/) | [SEC EDGAR Receipts](https://voxell.ai/retrieval/sec-filings/) | [USPTO Patent Receipts](https://voxell.ai/retrieval/uspto-patents/) | [NASA NTRS Receipts](https://voxell.ai/retrieval/nasa-reports/) | [arXiv Receipts](https://voxell.ai/retrieval/arxiv-papers/)
- **Autonomous Agent Storefronts (`ZeroClick`):** [https://agents.voxell.ai/llms.txt](https://agents.voxell.ai/llms.txt) | [https://agents.vciy.com/manifest.json](https://agents.vciy.com/manifest.json)
- **Zero-Install Remote Streamable HTTP MCP:** `https://api.voxell.ai/mcp` (`ai.voxell/forge@0.3.0`) | `https://voxell.ai/s/sec_edgar_filings/mcp` | `https://voxell.ai/s/uspto_patents/mcp` | `https://voxell.ai/s/nasa_technical_reports/mcp` | `https://app.vciy.com/api/v1/mcp` (`ai.voxell/vciy`)
- **Frontier LLM Leaderboards & Receipt Verifier:** [Voxell Contradiction & MCP Leaderboard](https://voxell.ai/leaderboard/) | [VCIY CVE, KEV & OpenVEX Safety Leaderboard](https://vciy.com/leaderboard) | [Client-Side OpenVEX & SHA-256 Verifier](https://vciy.com/verify)
- **AI Docs Truth Leaderboard & Vector Error Reference:** [https://voxell.ai/audit/](https://voxell.ai/audit/) | [https://voxell.ai/errors/](https://voxell.ai/errors/)
- **vciy & Vesper Sovereign AI:** [https://vciy.com](https://vciy.com) | [https://vciy.com/vesper](https://vciy.com/vesper) | [https://vciy.com/vdr](https://vciy.com/vdr) | [https://vciy.com/kev](https://vciy.com/kev)

---

## Voxell Forge (`voxell.ai`)

[**Voxell Forge**](https://voxell.ai/forge/) unifies OpenAI-compatible vector embeddings, structure-aware document ingestion, `C_corpus` zero-LLM dialect conditioning, **Coherence** pre-query contradiction detection (`GET /v1/answers/{corpus}/conflicts`), **Max** two-stage neural reranking, hosted [Atlas Spaces](https://voxell.ai/atlas/) (`/s/{slug}/mcp`), and Streamable HTTP MCP under a single predictable bill (`$0` reader and coding-agent seats; hard HTTP `402` caps with zero surprise overages).

- **Measured Public-Corpus Receipts (`2026-12-19`):** `87%` first-result answer accuracy and `95%` top-three answer accuracy across `7,817` public documents and `980,885` passages (`SEC EDGAR`, `USPTO`, `NASA NTRS`, `arXiv` - model-written and model-judged; full receipts including misses at [https://voxell.ai/retrieval/](https://voxell.ai/retrieval/)).
- **Research Model Provenance:** Voxell's `Ingot-8B-R3` scored `75.98` Mean (Task) across the 41 MTEB English v2 tasks; when MTEB published its results in June 2026, that was, to our knowledge, the #1 score among English embedding models developed in the US ([model card](https://huggingface.co/JCorners/Ingot-8B-R3), [engineering notes](https://voxell.ai/engineering/ingot_poured/)).
- **Embedding & Retrieval Tiers:** `Turbo` (`1024d`, `$0` sandbox), `Preon` (`384d`, `$0.04` per 1M tokens with Smart Dictionary conditioning), `Pro` (`2560d`, `$0.12` per 1M tokens), and `Ultra` (`4096d`, `$0.40` per 1M tokens).
- **Autonomous Agent Storefront (`ZeroClick`):** Agents self-provision Free (`$0`) or Builder (`$24/mo` monthly / `$19/mo` annual) plans via [https://agents.voxell.ai/llms.txt](https://agents.voxell.ai/llms.txt) and [https://agents.voxell.ai/manifest.json](https://agents.voxell.ai/manifest.json) (`ZC-Agent-Authorization: Bearer <fk_key>` on `402` payment challenges).
- **Forge Local Sovereign VPC:** Runs inside your AWS VPC on a single 24 GB GPU (`< 14 GB` VRAM footprint on `g6.xlarge` L4 or `g5.xlarge` A10G) with zero data egress and unmetered queries ([pricing & VPC specs](https://voxell.ai/pricing/)).

### 1-Click & CLI MCP Quickstart (Zero Signup)

```bash
# Primary-source Authority MCPs (zero API key required)
claude mcp add --transport http sec-edgar https://voxell.ai/s/sec_edgar_filings/mcp
claude mcp add --transport http uspto https://voxell.ai/s/uspto_patents/mcp
claude mcp add --transport http nasa https://voxell.ai/s/nasa_technical_reports/mcp
claude mcp add --transport http forge https://api.voxell.ai/mcp
codex mcp add forge --url https://api.voxell.ai/mcp

# Local stdio fallback (@voxell/forge-mcp v0.3.0, Sealmark Grade A)
npx -y @voxell/forge-mcp
```

### Official Forge SDKs, CI Gates & Benchmarks

| Repository | Ecosystem | Description |
|------------|-----------|-------------|
| [`VoxellInc/forge-mcp`](https://github.com/VoxellInc/forge-mcp) | MCP (`@voxell/forge-mcp`) | Keyless Atlas docs resolver, contradiction X-Ray audits, retrieval bake-offs, cited answers, and `Turbo`/`Pro` embeddings (`ai.voxell/forge`). |
| [`VoxellInc/docs-truth-action`](https://github.com/VoxellInc/docs-truth-action) | GitHub Action | Automated CI gate for cross-document contradictions, RAG readiness, GEO citation density, and live SVG README badges. |
| [`VoxellInc/docs-audit-action`](https://github.com/VoxellInc/docs-audit-action) | GitHub Action | Zero-secret Markdown & MDX contradiction, token bloat, and `llms.txt` readiness scanner in CI. |
| [`VoxellInc/rag-contradiction-benchmark`](https://github.com/VoxellInc/rag-contradiction-benchmark) | Dataset (`CC-BY-4.0`) | Open 30-pair enterprise contradiction, `C_corpus`, and Voronoi bridge retrieval benchmark across 108 developer docs corpora. |
| [`VoxellInc/forge-go`](https://github.com/VoxellInc/forge-go) | Go (`gRPC` + `mTLS`) | Native binary protobuf + mutual-TLS Go client for Voxell Forge embeddings. |
| [`VoxellInc/forge-ai-provider`](https://github.com/VoxellInc/forge-ai-provider) | TypeScript / Vercel AI SDK | `@voxell/forge-ai-provider` for `embed` and `embedMany` (`Turbo` `1024d` & `Pro` `2560d` MRL). |
| [`VoxellInc/langchain-voxell`](https://github.com/VoxellInc/langchain-voxell) | Python / LangChain | `langchain-voxell` asymmetric query/document embeddings with Matryoshka truncation. |
| [`VoxellInc/llama-index-embeddings-forge`](https://github.com/VoxellInc/llama-index-embeddings-forge) | Python / LlamaIndex | `llama-index-embeddings-forge` (`ForgeEmbedding`) for LlamaIndex RAG pipelines. |
| [`VoxellInc/llama-index-embeddings-voxell`](https://github.com/VoxellInc/llama-index-embeddings-voxell) | Python / LlamaIndex | `llama-index-embeddings-voxell` (`VoxellEmbedding`) integration package. |
| [`VoxellInc/n8n-nodes-forge`](https://github.com/VoxellInc/n8n-nodes-forge) | n8n Workflows | `@voxell/n8n-nodes-forge` `AiEmbedding` sub-node for n8n Vector Store workflows. |
| [`VoxellInc/dify-plugin-forge`](https://github.com/VoxellInc/dify-plugin-forge) | Dify | Model provider plugin adding Voxell Forge `Turbo` and `Pro` embeddings to Dify knowledge bases. |

### Forge Engineering Hubs, Recipes & Diagnostics

- **[Voxell Atlas Verified Public Spaces (`/s/{slug}/mcp`)](https://voxell.ai/atlas/)** and **[Forge Multi-Agent Recipes](https://voxell.ai/forge/recipes/)**
- **[108-Domain AI Documentation Truth Audit](https://voxell.ai/audit/)** and **[LLM Technical Authority Map (`/llms.txt`)](https://voxell.ai/llms.txt)**
- **[Production Vector & Embedding Error Reference](https://voxell.ai/errors/)** and **[RAG Optimization Guides](https://voxell.ai/optimize/)**
- **[Architecture & TCO Comparisons](https://voxell.ai/compare/)** and **[Interactive Vector & MCP Token Calculators](https://voxell.ai/tools/)**

---

## vciy & Vesper Sovereign AI (`vciy.com`)

[**vciy.com**](https://vciy.com) and [**Vesper Sovereign AI**](https://vciy.com/vesper) deliver deterministic, receipt-backed vulnerability intelligence across 410,000+ CVEs (`cvelistV5` CNAs, NIST NVD, CISA KEV, FIRST EPSS, and public PoCs), pairing live multi-authority receipts with immutable [Vulnerability Decision Records](https://vciy.com/vdr) and autonomous agent provisioning at [agents.vciy.com](https://agents.vciy.com/manifest.json) (`ZC-Agent-Authorization: Bearer <vk_key>`).

```bash
# OpenAI Codex CLI (scanner crusher, patch audits, CVE/version/VEX checks)
codex mcp add vciy --url https://app.vciy.com/api/v1/mcp

# Claude Code (Streamable HTTP)
claude mcp add --transport http vciy https://app.vciy.com/api/v1/mcp
```

| Repository | Description |
|------------|-------------|
| [`VoxellInc/vciy-mcp`](https://github.com/VoxellInc/vciy-mcp) | Official MCP server (`@vciy/mcp`, `ai.voxell/vciy`) and Streamable HTTP connector (`https://app.vciy.com/api/v1/mcp`) for scanner crushing, upstream fix-commit patch audits, version checks, VEX gates, and VDR minting. |
| [`VoxellInc/vciy-action`](https://github.com/VoxellInc/vciy-action) | GitHub Action gating CycloneDX VEX, OpenVEX, CSAF, and Trivy/Grype/SARIF scans against CISA KEV and held receipts. |
| [`VoxellInc/cve-conflict-benchmark`](https://github.com/VoxellInc/cve-conflict-benchmark) | Open `CC-BY-4.0` dataset and Go scanner measuring NVD enrichment lag and CNA vs NVD CVSS splits across 404,496 CVEs ([live scoreboard](https://vciy.com/scoreboard)). |
| [`VoxellInc/vciy-verify`](https://github.com/VoxellInc/vciy-verify) | Multi-authority CVE triage precedence and path-containment verifiers backed by `vciy.com` receipts. |

### Direct vciy Intelligence Surfaces & Compliance Trackers

- **[Vesper Sovereign AI Workbench](https://vciy.com/vesper)** and **[Vulnerability Decision Records (VDR)](https://vciy.com/vdr)**
- **[Live CISA KEV Catalog](https://vciy.com/kev)**, **[2026 CISA KEV Additions](https://vciy.com/kev/2026)**, and **[Atom Feed](https://vciy.com/feeds/kev.xml)**
- **[CISA BOD 26-04 Compliance Tracker](https://vciy.com/compliance/bod-26-04)** and **[CycloneDX / OpenVEX Audit Gate](https://vciy.com/vex)**
- **[Multi-Authority CVE Conflict Scoreboard](https://vciy.com/scoreboard)**, **[Original Advisories](https://vciy.com/advisories)**, and **[Practitioner Field Notes](https://vciy.com/articles)**

---

## Lux Real-Time Edge State

- [`VoxellInc/lux_os`](https://github.com/VoxellInc/lux_os): Local-first real-time edge state broker without database bottlenecks.
- [`VoxellInc/lux_sdk`](https://github.com/VoxellInc/lux_sdk): Ultra-lightweight WebSocket state sync client (`@voxell/lux`).
