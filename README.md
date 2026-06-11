# The Proof Index

Open dataset from **Magnetite (magnetite.ai), the Proof Engine**: how much genuine, unused third-party praise B2B products have, what it costs to discover, and how it grades.

Every number is a logged event from the engine's live metering (discovery runs, grading verdicts, spend ledger). Aggregates only: no client names, no author data. Monthly snapshots are committed to `snapshots/` as versioned JSON; the canonical, always-current copy lives at [magnetite.ai/proof-index](https://magnetite.ai/proof-index) ([JSON](https://magnetite.ai/proof-index.json)).

## License

CC BY 4.0. Cite as: Magnetite (magnetite.ai), The Proof Index, 2026.

## Methodology, in one paragraph

The Magnetite discovery engine sweeps public sources for mentions of each product, dedupes by URL and author, passes every candidate through an entity gate (is this actually about the product, not a same-named company), and grades survivors for authenticity, specificity, author credibility and persona fit into tiers: gold, expert, mention, review. Exclusions (wrong entity, employees and partners, no proof content) are counted, not hidden. Discovery currently runs deepest on LinkedIn; other sources under-count and the index widens as connectors come online. Full grading taxonomy: [the proof grading system](https://magnetite.ai/blog/proof-grading-system).

## Related

- [Thought Leader Ads benchmarks](https://magnetite.ai/thought-leader-ads-benchmarks) (the companion dataset)
- [magnetite-benchmarks-mcp](https://github.com/MagnetiteAI/magnetite-benchmarks-mcp) (both datasets inside any MCP client)

Questions, corrections, or your product in the next edition: founders@magnetite.ai
