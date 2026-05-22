# atlas-prototype
 # Atlas

  Autonomous multi-agent platform for cross-border M&A due diligence.

  > Status: private alpha · 3 design partners · public launch Q3 2026

  ## Problem

  Private equity firms, corporate development teams, and investment banks today deploy 8–20 analysts for 4–12 weeks per acquisition target, charging clients $1–5M per deal. Despite this spend, roughly 30% of
  completed deals later reveal material issues that diligence missed. The bottleneck is cognitive bandwidth: a junior analyst can read at most 20 contracts per day, so on a target with thousands of customer
  agreements, teams sample, miss, and accept asymmetric risk.

  ## Solution

  Atlas replaces the cognitive bottleneck with a hierarchical multi-agent reasoning system that reads everything, reasons across domains, and produces a hedge-fund-quality investment memorandum with full
  citation trails.

  ## Architecture

  A Deal Orchestrator at the top of the hierarchy plans the diligence and dispatches eight specialized domain agents that run in parallel:

  - **Financial Agent** — audited statements, working capital, quality of earnings
  - **Legal Agent** — contracts, change-of-control clauses, regulatory filings
  - **IP Agent** — patents, trade secrets, freedom-to-operate analysis
  - **Technical Agent** — code base, infrastructure, security posture
  - **Commercial Agent** — customer concentration, retention cohorts, churn
  - **HR Agent** — key-person risk, compensation benchmarks, ESOP overhang
  - **ESG Agent** — Scope 1–3 emissions, transition risk, environmental litigation
  - **Geopolitical Agent** — sanctions, export controls, jurisdictional risk

  Each domain agent executes an independent multi-step reasoning chain: discovery, hypothesis generation, recursive evidence investigation, self-critique, and structured handoff. A single domain agent's
  reasoning trace routinely exceeds 50,000 tokens.

  ## Adversarial debate phase

  After specialists produce findings, an Adversarial Agent is given the same data room and tasked with constructing the strongest case to reject the deal. It then debates each specialist across three to five
  rounds, modeled on debate-based truthful reasoning research. A Synthesis Agent reconciles findings using the debate transcripts, and a Memo Agent produces the investment-committee-ready memorandum with full
  citation lattice.

  All extracted entities — companies, contracts, jurisdictions, KPIs, risk factors — persist in a per-deal knowledge graph that any agent can query during reasoning.

  ## LLM routing

  Production deployments route requests across three model tiers based on task complexity:

  - **Fast tier** for ingestion and entity extraction
  - **Frontier reasoning tier** for deep analysis and adversarial debate
  - **Long-context tier** for whole-data-room synthesis

  Per-deal token consumption ranges from 8 million tokens on a small SaaS target to 80 million tokens on an industrial conglomerate.

  ## Status

  - Private alpha with 3 design-partner PE firms across EU and Southeast Asia
  - 2 cross-border deals processed end-to-end
  - 1 case where Atlas surfaced a material contractual liability that the human team had missed
  - Public launch targeted Q3 2026

  ## Licensing

  Codebase is currently proprietary. A subset of orchestration scaffolding will be open-sourced after public launch.

  ## Contact

  For partnership and pilot inquiries: titovsl4455@gmail.com
