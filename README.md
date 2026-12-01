# Cracked-Fare Potential Ledger with Refuge Cohorts for Driver-Owned Ride-Hail Dispatch

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Computational Game Theory](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=computational-game-theory)

---

### Why We Invented This Technology
Ride-hail and delivery drivers (Uber alone reports roughly 8-9 million worldwide; the wider gig workforce runs to tens of millions) work under dispatch and surge-pricing mechanisms they cannot inspect, with platforms keeping an estimated 20-40% of each fare where driver co-ops charge about 15% (figures from memory, not checked in this run). The suspected enclosure is the incumbents' patent portfolios on dynamic pricing, batched matching and driver incentives, which add freedom-to-operate risk and legal cost for co-ops and municipal platforms. Honest sizing: my one search found no evidence that patents are the binding barrier. It pointed to trade secrecy and information asymmetry, the core techniques are openly published, and network effects probably matter more, so this is a real but secondary barrier. If nothing changes, drivers plausibly keep losing a few thousand dollars a year each to a take-rate gap that an open, auditable alternative could narrow.

### The Innovation
## Abstract
A dispatch-and-pay mechanism for cooperative ride-hail in which each rider fare is "cracked" into three cuts: a vehicle-cost cut, a pooled time-wage cut, and a position cut equal to the difference of two public space-time potentials. A driver's pay for a leg therefore contains no term from that leg's fare. Session earnings telescope to entry and exit states, so accepting dispatched trips is weakly dominant for non-final legs without hiding destinations or policing acceptance rates. Potentials are regenerated from the ledger's own per-node residue, and a pooled wage clears the budget exactly each week. Pest-management controls (action thresholds, refuge cohorts, degree-day accumulation) contain strategic adaptation.

## Background & Prior Work
Ma, Fang and Parkes' Spatio-Temporal Pricing (STP) already publishes the key economic idea: a trip price equal to trip cost plus the origin-minus-destination difference of marginal driver values, which makes drivers destination-indifferent. STP derives those values from the dual of a complete-information min-cost-flow plan, charges riders the same price it pays drivers, and replans after deviations. Garg and Nazerzadeh show multiplicative surge invites cherry-picking and propose additive surge. A Lyft-authored escrow paper applies related upfront bonuses. Didi-style systems (Xu et al.; "Value Function is All You Need") learn temporal-difference value functions but use them only to score matches, not to pay drivers.

This concept differs in four ways. Potentials come from an auditable accounting residue, not a demand-model LP. Pay is fare-blind. A pooled wage closes the budget ex post. Settlement tables exclude each cohort's own data.

## Competitive Landscape & Strategic Edge
Uber, Lyft, Didi and inDrive run proprietary pricing and matching stacks. Co-ops such as The Drivers Cooperative (New York) and Eva (Montreal) operate without a published dispatch-and-pay rule of comparable incentive quality. Incumbents fight driver gaming with "pesticide": hidden destinations, acceptance-rate thresholds, deactivation. That selects for ever-better evasion tooling. Academic mechanisms assume demand models and solver infrastructure a co-op lacks. The blind spot is that obedience incentives need only a conservative (path-independent) pay field, not an accurate one. Accuracy affects efficiency and budget shares, and can be learned slowly from a ledger. A co-op can therefore run this on PostgreSQL with thin data, and members can audit every potential update.

## Core Concept
**Lattice and cracking rule.** Space is tiled with H3 resolution-7 cells and time with 30-minute epoch-of-week bins (336 per week). A state is s = (cell, epoch). A leg starts at an anchor (log-on or previous drop-off) and ends at the next drop-off state s1. For a leg with rider fare F and co-op retention r (e.g. 15%), net fare N = (1−r)F. The driver is paid

P = H + ρ·τ + (a − h_k(s1)).

- H = c_d·d̂ is the haul cut: routed pickup-plus-trip distance times a published per-km vehicle cost.
- τ is actual wait since the anchor plus routed pickup-and-trip time (estimates, not actuals, so slow driving earns nothing).
- ρ is the co-op-wide wage in $/hour.
- a is the anchor value: the potential locked when the driver was last debited, or h_k at log-on.
- h_k is the potential table for the driver's cohort k.

N never appears in P. Trip length, destination and surge are all insured by the pool.

**Telescoping and obedience.** Because each drop-off debit becomes the next anchor credit, session pay sums to ΣH + ρ·Στ + a_entry − h_k(last drop-off). It is independent of which trips were dispatched in between. Four rules complete the incentive design:

- **Leg cracking on decline.** A declined or ignored offer forfeits wait accrued since the anchor and resets a ← min(a, h_k(current state)). Declining can only lose money; three safety declines per week are exempt (policy parameter).
- **Session stitching.** A log-off and re-log-on within 45 minutes is treated as a decline.
- **Final-leg flag.** A driver ending a shift flags it, and the dispatcher then offers only trips with P ≥ H + 0.5ρτ. This handles the end-of-shift case where equity at a high-potential drop-off would be forfeited.
- **Directed repositioning.** The dispatcher issues these as legs with N = 0 under the same formula, when h(b, t_arrival) − h(current) exceeds c_d·d̂ + ρ·t̂.

Per-leg advances are floored at H, with shortfalls carried within the week.

**Residue ledger, regeneration, heat balance.** Each leg posts residue δ = N − P to its anchor node. This is the fluid-catalytic-cracking loop: "coke" accumulates at active sites, is burned off in a regenerator, and the heat released drives the reactor.

- Regeneration (weekly): h(s) ← h(s) + α·mean(δ at s), with α = 0.2, then recentring so the leg-weighted mean of h is zero. The fixed point is E[δ | s] = 0, the semi-Markov average-reward (differential) Bellman equation. Expected pay for legs anchored at a node then equals the expected net fare those legs bring in.
- Heat balance: ρ_week = [ΣN − ΣH − Σ(a − h(s1))] / Στ, so total pay equals total net fares exactly. Advances use ρ̂ = 0.9 × the trailing four-week ρ, with a weekly true-up. A 2% reserve (estimate) covers pathological weeks.

**Dispatch and rider price.** Every 5–10 s a linear assignment (Hungarian/LAPJV) maximises Σ[N_j − c_d·d̂_ij − ρ·t̂_ij + h(s1_j)] − η·(rider wait). Drivers are pay-indifferent, so the dispatcher optimises the system objective freely. Rider multipliers use degree-day accumulation, as in pest phenology models: G ← max(0, γG + u − b), where u is requests older than 90 s minus idle drivers within a 5-minute ETA. The multiplier is 1 + 0.1·⌊G/G₀⌋, capped at 1.8, with γ giving a 10-minute half-life. Brief supply blips do not accumulate, and since P ignores N, manufacturing surge pays colluders nothing directly.

**Integrated-pest-management layer.** Strategic adaptation is treated as pest pressure: remove its selective advantage, scout, and intervene only above an economic threshold.

- **Action threshold.** Each node runs a two-sided CUSUM on δ with slack 0.5σ_s. Out-of-cycle regeneration (α = 0.5) fires only when cumulative mis-payment exceeds max($50, 4σ_s). The $50 is the co-op's "economic injury level"; calendar updates stay slow and stable.
- **Refuge cohorts.** Drivers are secretly assigned to K = 4 random cohorts, redrawn every four weeks. Table h_k is regenerated only from legs driven by other cohorts, with residues recomputed against h_k. No driver or same-cohort clique can steer the potentials that settle its own pay. This matters most at thin nodes dominated by a few members.
- **Cracking severity.** A node is cracked into its seven resolution-8 children only with at least 200 legs in eight weeks and child mean residues that differ (one-way ANOVA, p < 0.01). Children are shrunk toward the parent with weight m/(m+50) and recombined below 50 legs. Over-cracking produces noise potentials, the analogue of over-cracked gas.
- **Scouting.** Per-driver entry/exit rents a_entry − h(exit) are published as a distribution. Outliers go to member review, never automatic deactivation.

**Optional embodiment (higher risk).** Blend h with marginal-value potentials from a weekly hindsight min-cost-flow dual, to sharpen entry incentives. LP duals are degenerate and volatile in thin markets, so the blend weight should start at or below 0.2 and be validated in simulation.

## Physics & Logical Feasibility
The mechanism is bookkeeping plus linear assignment. Conservation is exact: every net-fare dollar is routed to H, ρτ or potential differences, and ρ closes the identity. Regeneration is standard stochastic-approximation policy evaluation.

The decline rule is consistent with the fixed point. For a stationary idle driver, h rises no faster than ρ per unit time because revenue rates are non-negative, so resetting an anchor cannot beat keeping accrued wait pay. The min() clamp enforces this under estimation noise.

The claims do not contradict STP's result that no dominant-strategy mechanism achieves its competitive-equilibrium properties. This design gives up equilibrium optimality: potentials are average values, not marginal ones, and positioning is delegated to the dispatcher.

Prerequisites are GPS integrity, standardised vehicle costs and enough volume per node. Illustrative estimate: with 10,000 legs per week and a per-leg residue standard deviation of $10, pool noise is about $1,000 (10·√10,000), which ρ absorbs.

## Implementation Readiness & Key Constraints
Estimated budget is under $50,000:

1. **Months 1–2 (about $25k):** reference implementation on H3, OSRM, PostgreSQL/PostGIS and an open LAP solver; four tables of roughly 100,000 nodes each for a 300-cell city.
2. **Months 2–3 (about $10k):** replay simulation on public NYC TLC and Chicago TNP trip records with scripted strategic agents (cherry-pickers, surge manufacturers, log-off flickerers).
3. **Months 4–6 (about $10k):** shadow-mode pilot with a partner co-op, computing cracked pay alongside existing pay.
4. **About $5k:** documentation and an independent audit of the ledger identities.

Constraints are cold-start potentials (initialise h = 0 so pay reduces to cost plus hourly wage), driver comprehension of position cuts, wage-and-hour compliance for the floor, and routing-estimate quality.

## Utility & Purpose
Co-ops and municipal platforms need matching quality without surveillance-style discipline. This mechanism removes the monetary motive for destination- and length-based cherry-picking and for surge manufacturing. It pays waiting time that ends in service and insures drivers against trip-level luck. Every parameter and update is a public ledger entry members can verify. Beneficiaries are driver-owners (predictable hourly income), riders (fewer cancellations, capped multipliers) and cities procuring open dispatch. On the problem-statement estimates, incumbents take 20–40% against roughly 15% at co-ops. Closing the dispatch-quality gap removes one technical reason trips stay on high-take platforms.

## Potential Applications & Impact
Immediate uses are co-op ride-hail, municipal microtransit and paratransit dispatch, non-emergency medical transport, and courier or delivery co-ops. The same leg/anchor structure fits any platform where a worker's next opportunity depends on where the last job ended, including home-care routing and field service.

For research, the ledger makes a reinforcement-learning value function an auditable financial object, which enables public datasets of potentials and residues. For regulation, cracked pay maps onto utilisation-based minimum-pay standards, since ρ is an explicit hourly rate. Longer term, a published and timestamped specification acts as defensive prior art, lowering the patent-uncertainty cost that each new co-op currently bears alone. Refuge-cohort settlement may generalise to other learned-price markets where participants generate the training data that sets their own pay.

## Market/Adoption Feasibility (If Applicable)
Marginal compute cost is negligible; a single small server suffices for a mid-size city. Adoption barriers are organisational. Members must vote to pool fare risk and accept position cuts that can lower pay on trips into high-potential areas. Shadow-mode statements showing weekly totals under both rules are the main adoption tool. Open-source geospatial and routing stacks, existing white-label co-op apps and weekly payout rails are sufficient enablers. Scalability is linear in legs. Very thin markets (under roughly 1,000 legs per week, estimate) should run coarse resolution-6 nodes and K = 2 cohorts.

## Risk & Counterarguments
- **Efficiency.** Average-value potentials reproduce free-entry over-supply at attractive times; marginal-value efficiency is not claimed.
- **Positioning.** Delegating it to the dispatcher forgoes drivers' local knowledge.
- **Residual declines.** Obedience is dominant only in monetary terms under standardised costs. Idiosyncratic aversions, final-leg effects and GPS spoofing remain.
- **Perception.** Pooling may be seen as subsidising less productive hours, although h(entry) − h(exit) offsets this.
- **Estimation lag.** Stale potentials can be exploited until an action threshold fires.
- **Legal.** Minimum-pay rules, transparency statutes and worker-classification law vary by jurisdiction. Publication creates prior art but is not a freedom-to-operate opinion.

## Open Questions & Future Research Directions
- Convergence rates of regeneration when drivers adapt entry behaviour to published potentials.
- Welfare loss of average versus marginal potentials on real demand.
- Optimal cohort count K against data dilution.
- Whether hindsight-dual blending can be stabilised by regularisation.
- Formal coalition-proofness bounds under secret cohort assignment.
- Final-leg and home-destination handling that preserves telescoping.
- Rider-side strategy under degree-day multipliers.
- Multi-apping drivers whose outside options vary by state.
- Extension to pooled rides and scheduled trips.
- Behavioural field evidence on how drivers understand position cuts and paid waiting.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is STP ([arXiv:1801.04015](https://arxiv.org/pdf/1801.04015)), which already discloses potential-difference-plus-cost trip pricing and destination indifference. That element is not claimed as new. What is new relative to STP, [Driver Surge Pricing](https://arxiv.org/pdf/1905.07544), the [Lyft escrow mechanism](https://arxiv.org/pdf/2104.14740) and [value-function dispatch](https://arxiv.org/pdf/2105.08791) is the combination of:

1. fare-blind leg settlement whose potentials are regenerated from the settlement ledger's own node residue;
2. an ex-post pooled wage that closes the budget exactly;
3. anchor-reset "leg cracking" on decline;
4. leave-cohort-out refuge tables;
5. economic-threshold-triggered regeneration and residue-tested node cracking.

The three searches found no publication or patent combining these, which is not proof of absence.

## References & Prior Art Checks
- Ma, Fang, Parkes, "Spatio-Temporal Pricing for Ridesharing Platforms": [arxiv.org/pdf/1801.04015](https://arxiv.org/pdf/1801.04015)
- Garg, Nazerzadeh, "Driver Surge Pricing": [arxiv.org/pdf/1905.07544](https://arxiv.org/pdf/1905.07544)
- "Driver Positioning and Incentive Budgeting with an Escrow Mechanism": [arxiv.org/pdf/2104.14740](https://arxiv.org/pdf/2104.14740)
- "Value Function is All You Need": [arxiv.org/pdf/2105.08791](https://arxiv.org/pdf/2105.08791)
- Bimpikis, Candogan, Saban, "Spatial Pricing in Ride-Sharing Networks": [stanford.edu/~kostasb/papers/ride_sharing.pdf](https://stanford.edu/~kostasb/papers/ride_sharing.pdf)
- Rheingans-Yoo et al., "Ridesharing with Driver Location Preferences": [arxiv.org/pdf/1905.13191](https://arxiv.org/pdf/1905.13191)
- US20210247195A1: [patents.google.com/patent/US20210247195A1/en](https://patents.google.com/patent/US20210247195A1/en)
- From recall: Xu et al., KDD 2018 (order dispatch, learning and planning); Sutton & Barto, *Reinforcement Learning* (average-reward TD); Stern et al., 1959 (economic injury level); Page, 1954 (CUSUM).

**Prior art searched:**
1. Query: `Ma Fang Parkes "Spatio-Temporal Pricing for Ridesharing Platforms" driver incentive compatible dual prices origin destination`. Used: arXiv 1801.04015; arXiv 1905.07544.
2. Query: `ride-hailing driver pay "value function" difference origin destination continuation value compensation eliminates cherry-picking destination-invariant earnings temporal difference`. Used: arXiv 2104.14740; arXiv 2105.08791.
3. Query: `patent ride-sharing driver compensation decoupled from rider fare adjusted by expected future earnings at drop-off location relative to pickup location`. Used: US20210247195A1; Bimpikis et al.; arXiv 1905.13191.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/cracked-fare-potential-ledger-with-refuge-cohorts-for-driver-owned-ride-hail-dispatch)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-cracked-fare-potential-ledger-with-refuge-cohorts-for-driver-owned-ride-hail-dispatch)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-cracked-fare-potential-ledger-with-refuge-cohorts-for-driver-owned-ride-hail-dispatch)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Cracked-Fare-Potential-Ledger-with-Refuge-Cohorts-for-Driver-Owned-Ride-Hail-Dispatch.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Cracked-Fare-Potential-Ledger-with-Refuge-Cohorts-for-Driver-Owned-Rid.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Cracked-Fare-Potential-Ledger-with-Refuge-Cohorts-for-Driver-Owned-R.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/CyU4sAWkbl0KicWqyh4aBYrsKAdljNeA54PlPezPa_4)
- [View Implementation Guide on Arweave](https://arweave.net/WcrMiL8uhyFxXEZ_x71b3dl716lqWOA6WNrfa71Mwpg)

**Suggested Citation:**
> Unpatentable.org (2026). *Cracked-Fare Potential Ledger with Refuge Cohorts for Driver-Owned Ride-Hail Dispatch.* Defensive Publication Series.
> https://unpatentable.org/innovation/cracked-fare-potential-ledger-with-refuge-cohorts-for-driver-owned-ride-hail-dispatch

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Computational Game Theory",
  "published": "2026-12-01",
  "arweave_main_tx": "CyU4sAWkbl0KicWqyh4aBYrsKAdljNeA54PlPezPa_4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "WcrMiL8uhyFxXEZ_x71b3dl716lqWOA6WNrfa71Mwpg",
  "value_unlocked": "$50B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
