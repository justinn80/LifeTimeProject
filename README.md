# PACE: Predictive Allocation for Club Excellence

**Multi-objective staffing optimization for Life Time (NYSE: LTH)**
*Justin Null | Final Project*

![Agent decision process](images/agent_decision_process.png)

## Overview
PACE is a decision-support tool for staffing a Life Time athletic country club. It answers one question: **how should a center split its weekly flexible labor (floor staff, trainers on shift, group fitness instructors, childcare) between peak and off-peak hours?** It maps every efficient tradeoff between **labor cost per member visit** and a **Member Experience Score** (Phase 1). Then a decision agent filters those plans by real business limits and recommends one, with a plain-language explanation (Phase 2). It is built for center general managers and regional operations leaders.

## Business Context
Life Time sells an experience, not a gym pass. Center operations, its largest cost line, ran **51.6% of revenue in Q1 2026 and 53.1% in Q3 2026**, and management tied part of the increase to higher utilization in mature clubs. Membership grew only 1.4% while average revenue per center membership rose 10.2% to **$930**, so growth now depends on spend per member, and members who pay more expect more service.

That creates the tradeoff. Staffing every hour for the 6 AM and 5 PM rushes protects the experience but leaves people idle at midday. Staffing to the "average" hour saves money but produces sold-out classes, unattended floors and childcare waitlists at exactly the moments members care about. Each 1% of Q1's $406.7M center-operations expense is about $4M per quarter, so even modest efficiency that preserves the experience is material.

## Part 1: Optimization Engine (Complete ✓)

![Pareto frontier analysis](images/pareto_frontier_analysis.png)

### What It Does
This optimization engine analyzes **100 combinations of peak and off-peak staffing coverage** to identify the Pareto frontier of efficient plans that balance **labor cost per visit (minimize)** against the **Member Experience Score (maximize)**.

| | Name | Range / definition |
|---|---|---|
| Decision variable 1 | `peak_coverage_pct` | 60–150% of the demand-based staffing target in peak windows (weekday 5–9 AM and 4–8 PM, weekend 8 AM–12 PM) |
| Decision variable 2 | `offpeak_coverage_pct` | 40–130% of target in all other open hours |
| Objective 1 (min) | `labor_cost_per_visit` | Floor + instructor + childcare labor (with 1.25× burden and 1.5× overtime) ÷ completed visits |
| Objective 2 (max) | `member_experience_score` | 0–100: 40% floor time-to-assistance (Erlang C queue), 35% class fill-fit ("full but not overbooked"), 25% childcare availability |

### Key Findings
- **36% of plans (36 of 100) are Pareto optimal.** The other 64 dominated plans should be avoided. A dominated plan can typically be replaced by one with equal-or-better experience for a median **$1,198 less per center-week (about $62k per year)**, and up to $4,808 per week.
- **Every plan above 120% peak coverage is dominated.** Over-staffing the rush leaves classes half empty, so experience falls while cost rises.
- **Key strategic points on the frontier:**

| Strategy | Peak / off-peak coverage | Cost per visit | Experience | Weekly labor |
|---|---|---|---|---|
| Cost Priority | 60% / 40% | $0.862 | 45.8 | $11,379 |
| Weighted (60% cost / 40% experience) | 100% / 50% | $1.114 | 75.6 | $14,757 |
| Balanced (max combined index) | 100% / 60% | $1.129 | 76.7 | $14,954 |
| Equity (smallest gap between indices) | 100% / 40% | $1.108 | 75.1 | $14,670 |
| Experience Priority | 120% / 130% | $1.415 | 87.2 | $18,742 |

- **"Staff the rush, trim the lull."** Three different philosophies (Weighted, Balanced, Equity) all choose **100% peak coverage** and differ only on off-peak hours. Peak staffing is the high-leverage decision, and off-peak staffing is a budget dial.

### Technical Approach
**Data (synthetic, LLM + Python).** Clubs don't publish hourly traffic or shift data, so I prompted an LLM (Claude) to write a **seeded simulator** to an explicit spec rather than paste numbers by hand. The exact prompt is in [`data/data_generation_prompt.txt`](data/data_generation_prompt.txt).
- Demand is calibrated to Life Time's Q1 2026 results (837,903 memberships ÷ 190 centers ≈ 4,410 per center, × 3.0 visits per week). It includes weekday double rushes, a weekend late-morning peak, and week-, day- and hour-level noise.
- Every plan is evaluated on the **same 8 simulated weeks** (common random numbers), so the comparison between plans is fair.
- Hard rules are enforced in the physics: a 1:6 childcare ratio with a two-adult minimum, at least 2 floor staff always on duty, 3 studios × 35 spots, and overtime past roster hours.
- Validation notes are in [`data/DATA_SOURCE.md`](data/DATA_SOURCE.md).

**Pareto frontier.** A plan is dominated if another plan is at least as good on both objectives and strictly better on one. The dominance test takes each objective's direction (`min` / `max`) explicitly. It is implemented twice, as a readable pairwise loop and as a vectorized NumPy check, and the notebook asserts that the two agree and that no frontier plan dominates another.

**Strategic analysis.** Because the objectives have different units ($ vs. points), the combined strategies (Balanced, Equity, Weighted) use 0–100 min-max indices.

## Part 2: Constraint-Aware Decision Agent (Complete ✓)

![Final recommendation](images/final_recommendation_summary.png)

### What It Does
The decision agent takes the 36-plan Pareto frontier from Phase 1 and applies:
1. **Business constraints** to keep only plans Life Time could actually run
2. **Heuristic decision logic** based on the current business situation
3. **Plain-language explanations** of what it chose and why

### Business Constraints
| # | Constraint | Type | Rule | Can the agent loosen it? |
|---|---|---|---|---|
| 1 | Weekly labor-hours budget | Budget | ≤ 620 hours/week (591-hour target schedule + 5%) | Yes (policy) |
| 2 | No planned overtime | Regulatory (FLSA labor rules) | 0 overtime hours | **No** |
| 3 | Childcare availability | Regulatory (1:6 ratio capacity) | ≤ 10 children turned away/week | **No** |
| 4 | Floor service standard | Strategic (premium brand) | Peak wait for help ≤ 4 min | Yes (policy) |
| 5 | Class access | Capacity (studio rooms) | ≥ 75% of class requests get a spot | Yes (policy) |

The simulator also enforces the 1:6 childcare ratio, a two-adult kids-area minimum, at least 2 floor staff on duty, 3 studios × 35 spots, and skill matching by role.

### Agent Logic
1. **Feasibility first.** Keep plans that pass every limit. If none do, loosen the softest *policy* limit by the smallest amount that works. Legal limits are never loosened.
2. **Weights from the situation.** Priority sets the cost/experience weights (cost 75/25, experience 25/75, balanced 50/50, or equity = most even scores). Cost pressure shifts weight toward cost, and competitive pressure shifts it toward experience.
3. **Risk penalties.** Plans that pass a limit by less than weekly noise lose points (fragile), and under high urgency, big changes from today's schedule lose points.
4. **Near-tie rule.** If plans score within 1 point, choose the cheapest.

### Key Findings
- Applied **5 business constraints**: **9 of 36** Pareto optimal plans are feasible in a normal week. All of them staff peaks at 100–110%.
- The agent gave **different, sensible answers in 4 scenarios**:

| Scenario | Recommendation | Weekly labor | Experience | Note |
|---|---|---|---|---|
| Normal operations | 100% peak / 80% off-peak | $15,504 | 78.6 | 7 plans near-tied; cheapest chosen |
| Margin squeeze (hours cap 561) | 100% / 40% | $14,670 | 75.1 | Loosened class access to 65%; peaks and childcare protected |
| New competitor (3-min wait rule) | 110% / 90% | $16,591 | 82.7 | +$1,087/week for +4.1 points |
| January rush (+15% demand, engine rerun) | 110% / 60% | $17,406 | 80.6 | Needed budget raised to 650 hrs; overtime plans blocked |

- **Final recommendation (current Life Time situation, Q3 2026):** staff **peaks at 100%** and **off-peak hours at 80%** of target (plan P045). That is $15,504/week, $1.171 per visit, experience 78.6, with every limit met. Compared with staffing 100% all day, it saves about **$700/week (~$36,500 per center per year)** for 2.7 experience points. See [`FINAL_RECOMMENDATION.txt`](FINAL_RECOMMENDATION.txt).

### Agent Features
- **Input:** business scenario (priority, urgency, cost pressure, competitive pressure, demand level, constraint changes)
- **Output:** one staffing plan with reasons, alternatives, tradeoffs, risks and next steps
- **Explainability:** an executive brief and a what-if table (priorities and budget caps)
- **Testability:** scenarios are plain Python dictionaries, and new demand levels rerun the whole engine

### Running the Agent
1. Run all cells in `optimization_engine.ipynb` (Phase 1 runs first and builds the frontier).
2. Change thresholds in **Part 2.1** or scenarios in **Part 2.4** to test other conditions.
3. Read the final recommendation in **Part 2.6** and in `FINAL_RECOMMENDATION.txt`.

## Repository Structure
```
LifeTimeProject/
├── optimization_engine.ipynb      # Phase 1 (Sections 1-6) + Phase 2 (Parts 2.1-2.6)
├── FINAL_RECOMMENDATION.txt       # Executive brief from the agent
├── src/
│   └── generate_data.py           # Seeded simulator that produces the dataset
├── data/
│   ├── staffing_scenarios.csv     # 100 staffing plans (analysis dataset)
│   ├── hourly_demand.csv          # 952 simulated center-hours behind it
│   ├── pareto_frontier.csv        # 36 efficient plans (input to the agent)
│   ├── data_generation_prompt.txt # Exact LLM prompt
│   └── DATA_SOURCE.md             # Calibration sources + validation notes
├── images/
│   ├── data_exploration.png
│   ├── pareto_frontier_analysis.png
│   ├── feasible_region.png
│   ├── scenario_recommendations.png
│   ├── agent_decision_process.png
│   └── final_recommendation_summary.png
├── requirements.txt
└── README.md
```

## Technologies
- **Python 3.10+**, **pandas**, **NumPy**, **Matplotlib**, **Jupyter Notebook**
- **Claude (Anthropic)**: LLM used to write the synthetic data generator from my specification
- Queueing theory (Erlang C / M/M/c) for floor time-to-assistance
- Rule-based (heuristic) decision agent and multi-objective optimization

## Setup and Installation
```bash
git clone https://github.com/justinn80/LifeTimeProject.git
cd LifeTimeProject
python -m venv .venv && source .venv/bin/activate   # optional
pip install -r requirements.txt
```

## Running the Analysis
1. Open the notebook: `jupyter notebook optimization_engine.ipynb`
2. Run all cells in order (Kernel → Restart & Run All).
3. Outputs are saved to `images/`, `data/pareto_frontier.csv`, and `FINAL_RECOMMENDATION.txt`.

To regenerate or verify the dataset:
```bash
python src/generate_data.py           # rewrite data/staffing_scenarios.csv and data/hourly_demand.csv
python src/generate_data.py --check   # confirm the committed CSV is reproducible from the seed
```

## Limitations and Future Improvements
- **Synthetic, single representative center.** Wages, ratios, help-request rates and experience weights are documented assumptions, not Life Time's internal data.
- **One coverage knob per time window**, shared by all roles, with no shift-length or break rules yet. Future work: role-specific decision variables and a shift-level scheduler.
- **Agent rules are hand-set.** Constraint limits and weights are researched assumptions, not Life Time's internal policies or learned from data. A person should review recommendations before use.
- **Static member behavior.** No demand shifting, and no link from experience to retention or revenue yet. Future work: a revenue-at-risk objective, multiple center archetypes, and a robust frontier that accounts for week-to-week noise.

## Next Steps
- Record the executive presentation video (Unit 14)
- Future work: role-specific decision variables, weights learned from retention data, and uncertainty ranges on every recommendation

## Sources
1. Life Time Group Holdings, Inc. (2026, May 5). *Life Time Reports First Quarter 2026 Financial Results.* https://ir.lifetime.life/news-events/press-releases/detail/1205
2. Life Time Group Holdings, Inc. (2026). *Form 10-Q, quarter ended March 31, 2026.* https://www.sec.gov/Archives/edgar/data/0001869198/000186919826000030/lth-20260331.htm
3. Life Time Group Holdings, Inc. (2026). *Form 10-Q, quarter ended September 30, 2026.* https://www.sec.gov/Archives/edgar/data/0001869198/000186919826000055/lth-20260930.htm
4. Life Time Group Holdings, Inc. (2026, October 29). *Life Time Reports Third Quarter 2026 Financial Results* (Form 8-K, Exhibit 99.1). https://www.sec.gov/Archives/edgar/data/0001869198/000186919826000053/lth-20260930xex991.htm
5. Six Flags / Carowinds. (2026, May). *Workforce Analyst* [Job posting]. https://careers-sixflags.icims.com/jobs/33224/workforce-analyst/job
