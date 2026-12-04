# Care-Queue Prioritisation Tools

Fourteen tools that turn a waiting list into an auditable, optimised schedule: validate the data, measure the harm of waiting, build a multi-criteria priority index, allocate slots under equity constraints, schedule multi-step pathways, simulate and compare queue disciplines, backtest against history, search the policy trade-offs and brief the secretariat.

**Plan:** Pro and above (feature `advanced_analysis`, category `queue_policy`). Every tool takes parquet paths plus a `policy_json` configuration and returns a JSON result with status, KPIs, a reproducibility manifest and downloadable artefacts.

**Privacy by design (LGPD):** the tools refuse direct identifiers — names, dates of birth, addresses, CPF/CNS are rejected by column name *or* by value. Only pseudonymous referral ids are accepted.

**Refusal path:** an allocation that breaches the equity tolerance *and* worsens a protected group relative to first-come-first-served is returned `refused` with the audit attached — it must not be deployed. The answer is a budget or policy review, never a relaxed tolerance.

## Typical workflow

```mermaid
flowchart LR
    A[validate_queue_data] --> B[estimate_waiting_hazard]
    B --> C[build_priority_index]
    C --> D[optimize_slot_allocation]
    D --> E[fairness_audit]
    E --> F[simulate_queue_policy / compare_policies]
    F --> G[backtest_policy]
    G --> H[build_policy_report]
    D -. weights contested .-> P[pareto_front]
```

1. `validate_queue_data` — the mandatory first step; nothing runs on invalid data
2. `estimate_waiting_hazard` — the harm of waiting, per referral
3. `build_priority_index` — the MCDA score, with weight-sensitivity analysis
4. `optimize_slot_allocation` — the optimised schedule (with `fairness_audit` attached)
5. `simulate_queue_policy` / `compare_policies` — what happens under each discipline
6. `backtest_policy` — offline evaluation against the historical log before deployment
7. `build_policy_report` — the reproducible brief for the secretariat

When stakeholders disagree about the weights, `pareto_front` shows the trade-off surface instead of hiding a choice.

## Input data

Two inputs, both parquet:

- **Referral line-list** — one row per pending referral: pseudonymous `referral_id`, `requested_procedure_code`, `municipality_code`, `clinician_priority_class` (1–5), `max_clinically_safe_wait_days`, cohort attributes (`age_band`, `sex`, `race_colour`, …), optional `wait_so_far`, `severity_score`, `comorbidity_count`, `expected_health_gain`, `depends_on_referral_id` (pathway precedence) and `harm_per_period` (projected hazard from `estimate_waiting_hazard`).
- **Service network directory** — `facilities.parquet`, `eligibility.parquet`, `capacity.parquet` (slots per facility/procedure/period), optional `costs.parquet` (SIGTAP unit costs) and `travel.parquet` (municipality→facility travel times).

Seeded synthetic SUS-like data for the three service lines (consultations, diagnostics, complex treatments) ships with the toolkit, together with runnable notebooks (`docs/examples/queue_policy/` in the EpiDBot repository).

---

## validate_queue_data

Validate a referral line-list and service network before any prioritisation: data contract (column names/types), **privacy screening**, quality (duplicates, impossible dates, missing cohort attributes), capacity coverage and priority-class drift against a reference period.

- Mandatory first step — every other tool refuses invalid data.
- Reports errors (blocking), warnings (informational) and what it imputed; the class-distribution drift block is the guard against **priority inflation** once the class starts driving access.

```
Validate /data/public/queue/referrals.parquet against the network in /data/public/queue/network
```

## estimate_waiting_hazard

Estimate the harm of waiting longer with a cause-specific **competing-risks** survival model (Cox per event, Aalen–Johansen cumulative incidence): for every pending referral, the expected health harm of one more waiting period and of crossing its maximum safe wait.

- Trained on a historical wait-list log (`waitlist.parquet`); reports concordance per cause.
- `harm` feeds the priority index and the allocation objective.

## build_priority_index

Build the multi-criteria priority score (MCDA): criteria, weights (equal, ROC, swing, AHP with consistency ratio, Dirichlet sampling) and a method (weighted sum, MAUT, TOPSIS, VIKOR, PROMETHEE).

- Every score comes with **rank-reversal sensitivity analysis** (how stable the top-100 is under plausible weight changes) and exact **Shapley contributions** per criterion via `explain_priority_decision`.
- Weight sets are recorded with provenance (author, method, parameters) — every optimisation run references its weight-set id.

## explain_priority_decision

Explain one referral's priority decision: exact Shapley criterion contributions, the capacity counterfactual ("when would this referral be seen with N extra slots?"), and the policy/weight-set versions behind the decision. Built for the point of care and for appeals.

## optimize_slot_allocation

Optimise the allocation of referrals to (facility, period) slots — a time-indexed MILP on HiGHS (exact per-referral model, grouped/aggregated model for large queues, heuristic fallback) minimising a weighted objective: waiting time, urgency-weighted wait, harm of waiting, travel, cost, throughput.

- Equity constraints (max/min wait ratio across protected groups) are enforced **in the model** with lazy constraints and a capacity-neutral swap repair; the result carries an automatic `fairness_audit` and the **refusal path**.
- A budget cap (SIGTAP costs) and dependency chains (precedence with lead times) are supported.
- Reports KPIs by priority class (mean/p90 wait, target attainment), optimality gap and a reproducibility manifest.

## fairness_audit

Audit any allocation for equity across protected groups: max–min wait ratio, Gini, target-attainment (disparate impact) ratio, per-group and cross-classified tables, with the configured tolerances. Runs automatically inside `optimize_slot_allocation`; also usable standalone on any assignment.

## robust_allocation

Robust/stochastic allocation under demand and no-show uncertainty: two-stage stochastic programming and a min–max robust variant, reporting the **price of robustness** — how much expected waiting the hedge costs.

## capacity_requirement

The inverse problem: the minimal slots per facility/procedure/period that meet the class wait-time targets at a service level (steady-state queueing estimate + backlog-clearance confirmation). Use it to turn "we need to see patients faster" into a number of slots per week.

## optimize_pathway

Schedule multi-step pathways (imaging → result turnaround → consult → procedure) with precedence and lead times: exact MILP, rolling horizon, or the multi-stage priority heuristic. **Zero precedence violations by construction** — a diagnostic result is always available before the dependent consult — verified across 10 000 randomised instances. Optional steps are skipped for good; a step with substitutes is a choice, never a skip.

## simulate_queue_policy

Simulate the queue under a named discipline (`fcfs`, `static_class`, `accumulating`, `mcda`, `optimised`, `hybrid`) with stochastic arrivals (estimated from the snapshot, with a demand-shock multiplier), no-shows, cancellations, emergency displacement and capacity outages.

- Reports **policy-controllable waits** by class, target attainment, utilisation, overtime, backlog trajectory and starvation — and reads the load regime (ρ including backlog) before recommending a discipline.
- Under sustained overload, strongly accumulating priorities inflate *every* class's wait; static/hybrid protect the top class.

## compare_policies

Compare the six disciplines head-to-head on identical seeded demand (replicates): one table of mean/median/p90 waits and attainment by class, utilisation, cross-class gap, starving-month share and backlog — plus **acceptance checks**: optimised beats FCFS for the two highest classes, and the dynamic policy is non-starving in ≥ 95 % of months.

## backtest_policy

Offline evaluation against the historical waitlist log **before** deployment: replay of the logged policy, doubly-robust / IPW estimates with bootstrap confidence intervals when the log carries assignment propensities, otherwise a documented simulation-based counterfactual. Never a point estimate without an interval.

## pareto_front

Search the policy's objective weights with NSGA-II and return the non-dominated set over four objectives (mean wait, total cost, equity gap, expected harm), the hypervolume and the knee candidates — knee objectives confirmed with the exact solver on the full queue. Pick a point by **explicit preference** (`preference_json` filters and ordering); the chosen weights feed back into `optimize_slot_allocation`.

## build_policy_report

The reproducible brief for a health secretariat, in one run: current state and regime, the six-discipline comparison, a data-driven recommended discipline, expected gains of the optimised allocation vs FCFS, the equity audit, the sensitivity envelope and implementation risks — as markdown with figures.

## Governance prerequisites

The [implementation-readiness checklist](https://github.com/Deeplearn-PeD/EpiDBot/blob/main/docs/queue-policy-readiness-checklist.md) in the EpiDBot repository lists the organisational prerequisites (committee-approved weights with provenance, priority-inflation monitoring, appeal route, shadow-mode pilot, monthly fairness review) that software cannot check. Every run records input fingerprints, policy version, weight-set id, seed and solver status, so every decision is reproducible from (inputs, config, seed).
