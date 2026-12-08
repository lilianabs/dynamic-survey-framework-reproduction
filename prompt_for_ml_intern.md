Reproduce the architecture ablations (Table 8) of arXiv 2602.04071 "Agentic AI-Empowered Dynamic Survey Framework" at small scale. No official code exists; rebuild from the paper's App. B prompts, Algorithm 1 and App. G metric definitions. Compute budget: $12 total; use one HF Job with vLLM per backbone, timeouts on every job, and run a 3-paper smoke test before the full run and report its cost to me before continuing.

**Benchmark:** download the LaTeX source of arXiv 1809.02165, 1801.00553, 2505.23248 and 2004.05993. For each survey, freeze an outline of its sections and tables. Withhold late papers: a late paper is a `\cite` key that is the main subject of exactly one paragraph. Sample 9, 15, 20 and 16 respectively with seed 0. G is that paragraph, removed from the survey text. Fetch each late paper's arXiv full text (truncate to 12k tokens, falling back to the abstract). Push this as an HF dataset with the withholding rule in its README.

**Backbone:** Qwen/Qwen3-4B (thinking on for routing, off for synthesis), temperature 0. Run these arms on identical papers:

1. FULL = Analysis → Section Routing (top-3 + insertion sentence) → Table Routing → Synthesis (one paragraph, inserted only);
2. FULL+ORACLE-ROUTE (same but the gold section is given);
3. A+S merged (synthesis from raw paper text, no summary);
4. A+R merged (routing from raw paper text);
5. SR+TR merged (one call returns 3 sections + table decision);
6. B2 oracle single-step (full survey + paper + gold section → revised survey);
7. B1 single-step, only if budget remains.

Save every prompt to the repo.

**Metrics, shared code for all arms:**

- BERT similarity = cosine of mean-pooled bert-base-uncased embeddings between the inserted/changed text and G;
- ROUGE-L F;
- section Top-1/Top-3, table accuracy, and joint accuracy against the gold section/table;
- ΔTokens (tiktoken cl100k_base insertions + deletions);
- ΔOut against the gold section for all arms.

**Report:** a table with each arm's metrics and the paired-bootstrap 95% CI of its difference from FULL, next to the paper's Table 8 values (Update Quality 0.856 / A+S 0.810 / Oracle 0.842; Routing 0.90 / A+R 0.76 / SR+TR 0.78). Do not treat B2 as an architectural ablation; FULL+ORACLE-ROUTE is the routing control. Push code, outputs and the report to the Hub.
