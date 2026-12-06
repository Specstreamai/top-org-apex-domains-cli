# Top .org Apex Domains by PageRank 2026

Structured zero PII sample of top .org apex domains ranked by Common Crawl PageRank and harmonic centrality, including host names, TLD tags, PageRank ranks, scores, and direct Common Crawl source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **143,673 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (143,673 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/top-domain-pagerank-lists/top-org-apex-domains
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/top-domain-pagerank-lists/top-org-apex-domains.md
* **Browse all slices in this family:** https://specstream.ai/data/top-domain-pagerank-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `host` | Verified field from SpecStream |
| `apex` | Verified field from SpecStream |
| `tld` | Verified field from SpecStream |
| `pr_rank` | Verified field from SpecStream |
| `pr_score` | Verified field from SpecStream |
| `hr_rank` | Verified field from SpecStream |
| `host_type` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
