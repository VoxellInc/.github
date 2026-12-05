# Voxell, Inc.

GPU-native AI retrieval, verified document answers, sovereign VPC infrastructure, and multi-authority vulnerability intelligence. NVIDIA Inception member, based in California.

- **Voxell Platform & Forge:** [https://voxell.ai](https://voxell.ai) | [https://voxell.ai/forge/](https://voxell.ai/forge/)
- **Interactive Demos & Benchmarks:** [https://voxell.ai/demos/](https://voxell.ai/demos/) | [https://voxell.ai/retrieval/](https://voxell.ai/retrieval/)
- **LLM Technical Authority Map:** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)
- **Zero-Install Remote HTTP MCP:** `https://api.voxell.ai/mcp/try`
- **VCIY Vulnerability Intelligence & Vesper:** [https://vciy.com](https://vciy.com)

---

## Voxell Forge

[**Voxell Forge**](https://voxell.ai/forge/) unifies OpenAI-compatible vector embeddings, structure-aware document ingestion, `C_corpus` zero-LLM dialect conditioning, **Coherence** pre-query contradiction detection (`GET /v1/answers/{corpus}/conflicts`), **Max** two-stage neural reranking, hosted Spaces portals, and Streamable HTTP MCP under a single predictable bill (`$0` reader and coding-agent seats; hard HTTP `402` caps with zero surprise overages).

- **Measured Retrieval Precision:** `0.8849 nDCG@10` and `75.93% Strict@1` with `Max` neural reranking; `99.04% Recall@20` on `Pro` (`2560d`) with `C_corpus` conditioning.
- **Public MTEB Provenance:** `Ingot-8B-R3` ranks #1 for English on the public MTEB English v2 leaderboard (`75.98` mean score across 41 tasks; [model card](https://huggingface.co/JCorners/Ingot-8B-R3)).
- **Embedding Tiers:** `Turbo` (`1024d`, `$0` free forever, rate-limited, never metered) and `Pro` (`2560d` Matryoshka `256..2560`, `$0.25` per 1M tokens).
- **Forge Local Sovereign VPC:** Runs inside your AWS VPC on a single 24 GB GPU (`< 14 GB` VRAM footprint on `g6.xlarge` L4 or `g5.xlarge` A10G) with zero data egress and unmetered queries ([pricing & VPC specs](https://voxell.ai/pricing/)).

### Try Voxell Forge with Zero Signup

Connect any Streamable HTTP MCP client directly to the keyless evaluation endpoint:

```bash
claude mcp add --transport http forge-try https://api.voxell.ai/mcp/try
```

Or run the zero-dependency stdio MCP server (`@voxell/forge-mcp` v0.2.0) with no API key required:

```bash
npx -y @voxell/forge-mcp
```

### Official Forge SDKs, Integrations & Benchmarks

| Repository | Ecosystem | Description |
|------------|-----------|-------------|
| [`VoxellInc/forge-mcp`](https://github.com/VoxellInc/forge-mcp) | MCP (`@voxell/forge-mcp`) | Keyless contradiction X-Ray audits, retrieval bake-offs, public Spaces, cited answers, and `Turbo`/`Pro` embeddings (`ai.voxell/forge`). |
| [`VoxellInc/rag-contradiction-benchmark`](https://github.com/VoxellInc/rag-contradiction-benchmark) | Dataset (`CC-BY-4.0`) | Open 30-pair enterprise contradiction & temporal policy drift benchmark with zero-auth evaluation script. |
| [`VoxellInc/forge-go`](https://github.com/VoxellInc/forge-go) | Go (`gRPC` + `mTLS`) | Native binary protobuf + mutual-TLS Go client for Voxell Forge embeddings. |
| [`VoxellInc/forge-ai-provider`](https://github.com/VoxellInc/forge-ai-provider) | TypeScript / Vercel AI SDK | `@voxell/forge-ai-provider` for `embed` and `embedMany` (`Turbo` `1024d` & `Pro` `2560d` MRL). |
| [`VoxellInc/langchain-voxell`](https://github.com/VoxellInc/langchain-voxell) | Python / LangChain | `langchain-voxell` asymmetric query/document embeddings with Matryoshka truncation. |
| [`VoxellInc/llama-index-embeddings-forge`](https://github.com/VoxellInc/llama-index-embeddings-forge) | Python / LlamaIndex | `llama-index-embeddings-forge` (`ForgeEmbedding`) for LlamaIndex RAG pipelines. |
| [`VoxellInc/llama-index-embeddings-voxell`](https://github.com/VoxellInc/llama-index-embeddings-voxell) | Python / LlamaIndex | `llama-index-embeddings-voxell` (`VoxellEmbedding`) integration package. |
| [`VoxellInc/n8n-nodes-forge`](https://github.com/VoxellInc/n8n-nodes-forge) | n8n Workflows | `@voxell/n8n-nodes-forge` `AiEmbedding` sub-node for n8n Vector Store workflows. |
| [`VoxellInc/dify-plugin-forge`](https://github.com/VoxellInc/dify-plugin-forge) | Dify | Model provider plugin adding Voxell Forge `Turbo` and `Pro` embeddings to Dify knowledge bases. |

### Architecture & Migration Guides

- [MCP Server for Private Engineering Docs](https://voxell.ai/compare/mcp-server-for-private-engineering-docs/)
- [RAG Contradiction Detection Benchmark](https://voxell.ai/compare/rag-contradiction-detection-benchmark/)
- [Migrate from OpenAI `text-embedding-3-large`](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/)
- [Vertex AI Search vs Forge Sovereign VPC](https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/)

---

## VCIY & Vesper Sovereign AI

[**vciy.com**](https://vciy.com) delivers deterministic, receipt-backed vulnerability intelligence across 410,000+ CVEs (`cvelistV5` CNAs, NIST NVD, CISA KEV, FIRST EPSS, and public PoCs), pairing live multi-authority receipts with immutable Vulnerability Decision Records.

| Repository | Description |
|------------|-------------|
| [`VoxellInc/vciy-mcp`](https://github.com/VoxellInc/vciy-mcp) | Official MCP server (`@vciy/mcp`, `ai.voxell/vciy`) and Streamable HTTP connector (`https://app.vciy.com/api/v1/mcp`) for scanner crushing, patch audits, and VEX checks. |
| [`VoxellInc/vciy-action`](https://github.com/VoxellInc/vciy-action) | GitHub Action gating CycloneDX VEX, OpenVEX, CSAF, and Trivy/Grype/SARIF scans against CISA KEV and held receipts. |
| [`VoxellInc/cve-conflict-benchmark`](https://github.com/VoxellInc/cve-conflict-benchmark) | Open `CC-BY-4.0` dataset and Go scanner measuring NVD enrichment lag and CNA vs NVD CVSS splits across 404,496 CVEs ([live scoreboard](https://vciy.com/scoreboard)). |
| [`VoxellInc/vciy-verify`](https://github.com/VoxellInc/vciy-verify) | Multi-authority CVE triage precedence and path-containment verifiers backed by `vciy.com` receipts. |

---

## Lux Real-Time Edge State

- [`VoxellInc/lux_os`](https://github.com/VoxellInc/lux_os): Local-first real-time edge state broker without database bottlenecks.
- [`VoxellInc/lux_sdk`](https://github.com/VoxellInc/lux_sdk): Ultra-lightweight WebSocket state sync client (`@voxell/lux`).

### Direct VCIY Intelligence Surfaces & Compliance Trackers

- **[Live CISA KEV Catalog & Due Dates](https://vciy.com/kev)** ([Atom feed](https://vciy.com/feeds/kev.xml))
- **[CISA BOD 26-04 Compliance & Remediation Tracker](https://vciy.com/compliance/bod-26-04)**
- **[Vulnerability Decision Records (VDR)](https://vciy.com/vdr)** and **[CycloneDX / OpenVEX Audit Gate](https://vciy.com/vex)**
- **[Original Security Advisories](https://vciy.com/advisories)** ([Atom feed](https://vciy.com/feeds/advisories.xml)) and **[Multi-Authority Field Notes](https://vciy.com/articles)**
