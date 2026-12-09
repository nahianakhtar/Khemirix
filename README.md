# Khemirix: Sparse Top 2 Mixture of Experts Routing and Guardrail Gateway

Author: **NAHIAN AKHTAR** · Systems Design, Protocol, ML and Applied AI Engineer (New York, USA) · [subvenyx.com](https://subvenyx.com/)

Zero dependency Python 3.12 SDK and Streamable HTTP server uniting a Model Context Protocol (`MCP 2025-11-25`) JSON RPC 2.0 dispatcher, a hardware and latency SLA aware Sparse Top 2 Mixture of Experts (`MoE`) router, and an embedded SQLite WAL (`FTS5` BM25 plus dense cosine Reciprocal Rank Fusion) hybrid retrieval vault.

## Architectural Guarantees

* **Zero External Runtime Dependencies**: Executes strictly on the Python 3.12 standard library and embedded SQLite WAL and FTS5 without external vector servers or hosted API keys.
* **Deterministic Memory and Latency SLA Routing**: Routes incoming requests across four specialized expert tiers under explicit memory capacity and millisecond SLA budgets.
* **Protocol Governance and Cryptographic Attestation**: Enforces PII and secret redaction (`RedactionGuard`), sliding window token rate limiting (`X-RateLimit-Remaining`, HTTP 429 `Retry-After`), OAuth 2.1 PKCE `S256` resource protection, RFC 9449 DPoP proof replay defense, binary SHA 256 transcript Merkle trees, and W3C `traceparent` OpenTelemetry export.
* **Offline Reproducibility**: Every protocol unit test, routing edge case test, and golden evaluation benchmark runs deterministically offline.

## Quickstart

```bash
ruff check .
PYTHONPATH=src pytest -q
PYTHONPATH=src python3 benchmarks/run_golden_eval.py
PYTHONPATH=src python3 -m mcp_moe_sdk.server
```

## Python SDK Example

```python
from mcp_moe_sdk import HybridKnowledgeVault, McpJsonRpcDispatcher, SparseTop2MoeRouter

vault = HybridKnowledgeVault(":memory:")
vault.upsert(
    doc_id="doc01",
    title="SQLite WAL FTS5 and Cosine RRF",
    body="Combines exact BM25 lexical matching with dense vector similarity.",
    tags=["rag", "sqlite", "fts5"],
)

router = SparseTop2MoeRouter()
decision = router.route("Verify hybrid retrieval invariants", max_vram_gib=6.0, latency_sla_ms=1200.0)
mcp = McpJsonRpcDispatcher(vault=vault, router=router)
```

## License

Apache License, Version 2.0. Copyright (c) 2026 Nahian Akhtar, Subvenyx Systems International.
