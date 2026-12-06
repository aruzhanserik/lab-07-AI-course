# DECOMPOSITION — the task in named parts, before any code

**The task:** for the shop of Lecture 11.1, find an ordering policy in three ways (order-up-to sweep,
value iteration, Q-learning), score all three with one rule, change one condition of the shop (a
delivery fee), and recommend one route in writing.

## 1. The subproblems

I split the task into 9 parts. S1 and S2 are the base that all routes use. S3, S4 and S5 are the three
routes. S6 and S7 are the experiments. S8 and S9 are the output.

| # | Name | What it does |
|---|---|---|
| S1 | **Shop model** | Describes the shop: stock 0..10, which orders are allowed, prices and costs, random demand, and the profit of one day. It gives the shop in two forms: a simulator (one day at a time) and the full table `P`, `R`. This part is supplied. |
| S2 | **Scoring rule** | Takes any policy and gives one number: the exact expected discounted profit from stock 5, in an endless shop, with γ = 0.95. It also gives **regret** = optimum − score. Supplied. |
| S3 | **Route A: order-up-to sweep** | Tries every rule "fill the shelf up to S" (S = 0..10) in the simulator and keeps the S with the best average. It only uses simulation. Supplied. |
| S4 | **Route B: value iteration** | Uses the table `P`, `R` to find the best value of every stock level and the best order. I write the **backup** (one-step look ahead). The driver repeats it until the values stop changing. |
| S5 | **Route C: Q-learning** | Learns a Q table only from days of experience, without the table. I write the **ε-greedy choice** and the **Q update**. The driver runs the days. |
| S6 | **Comparison runner** | Runs S3, S4 and S5 on one shop, with the same γ, the same scoring rule (S2) and the same ten seeds. Puts the regret, the spread between seeds and the cost (days, backups, seconds) in one table. |
| S7 | **Change one condition** | (a) For several delivery fees, shows how far the best order-up-to rule is from the optimum. (b) I choose one fee K > 0 and run S6 again with it. (c) Gives Q-learning and the sweep the same number of days (1,000 to 100,000) and compares them. |
| S8 | **Save the results** | Writes all numbers from S6 and S7 to `results.json` and shows if something is missing. |
| S9 | **Recommendation** | Uses only numbers from S8 and the ideas behind each route. Chooses one route for a certain type of shop manager, says what would change the choice and what the comparison cannot show (`JUSTIFICATION.md`). |

**Is the set complete? Is there overlap?** Every part of the task sentence goes to exactly one
subproblem: "three ways" → S3, S4, S5; "one rule" → S2; "compare" → S6; "change one condition" → S7;
"recommend in writing" → S9. All parts need S1, and S9 needs S8 so that the numbers can be checked.
To check this, a reader can go through the task sentence and find each phrase once in the table.
Only S2 computes a score. No route scores itself, so scoring is not done twice.

**Can the set be smaller?** I could put S6 and S7 together, because S7 mostly runs S6 again. I kept
them separate because S6 is a *tool* (run the three routes under fixed conditions), but S7 is a
*decision* (what to change and which fee to choose). The fee choice needs its own reason in the
write-up. I also kept S4 and S5 separate, even though both use a Bellman-type update. S4 needs the
table and S5 must never see it, and this difference is the main thing the lab compares.

## 2. Inputs, outputs and data flow

Size: 11 stock levels (states) and 11 order sizes (actions).

| # | Inputs | Outputs |
|---|---|---|
| S1 | `ShopParams` (capacity, prices, costs, demand probabilities, start stock 5, horizon 100, delivery fee) | simulator `InventoryEnv` (`reset`, `step(order)` → next stock, reward); `P` float array `(actions, states, states)` = `(11, 11, 11)`; `R` float array `(states, actions)` = `(11, 11)`; `mask` bool array `(11, 11)`, True where the order fits |
| S2 | shop, policy (table `(11, 11)`, every row sums to 1, nothing on orders that don't fit), γ | score: float (tenge); regret = optimum − score: float |
| S3 | shop, γ, number of episodes, seed | `StrategyResult`: chosen level S, its policy, its score, days used |
| S4 | `P`, `R`, `mask`, γ, current values `v` `(11,)` | my backup returns `q` `(11, 11)`; the driver returns `StrategyResult`: greedy policy, its score (= the optimum), number of sweeps, backups, days used = 0 |
| S5 | simulator, γ, number of days, seed, step size α, ε | my choice: one legal order (int); my update: changes one cell `q[s, a]` in place; the driver returns `StrategyResult`: greedy policy from `q`, its score, days used |
| S6 | shop, γ, ten seeds, number of Q-learning days, my three functions | one `StrategyResult` for S4, ten for S3, ten for S5; a table of regret (mean, sd, min, max) and cost |
| S7 | list of fees, my backup; my chosen fee K; list of day budgets | table fee → optimum, best order-up-to, regret; the S6 table at fee K; table budget → regret for Q-learning and for the sweep |
| S8 | outputs of S4, S6 and S7 | `results.json` (dict: γ, seeds, both shop tables, budget rows, step-size settings) |
| S9 | `results.json` and the notebook output | `JUSTIFICATION.md` (text) |

**Data flow, step by step:**

1. S1 builds the shop. The simulator goes to S3 and S5. The table `P`, `R` goes to S4 and S2.
2. S4 runs first and gives the **optimum**. S2 needs it to compute regret for every route.
3. S3 and S5 each give a policy. S2 turns each policy into a score and a regret.
4. S6 collects steps 2–3 for the lecture shop (fee 0).
5. S7 changes the shop in S1 (fee K) and runs steps 1–4 again. Then it runs S3 and S5 again with the
   same number of days for both.
6. S8 saves everything from steps 4 and 5.
7. S9 reads only S8 and the printed output.

```
S1 shop ──simulator──► S3 sweep ──policy──┐
   │                                      │
   ├────simulator────► S5 Q-learning ─policy─┼──► S2 score/regret ──► S6 compare ──► S8 results.json ──► S9 write-up
   │                                      │                          ▲
   └──table P, R─────► S4 value iteration ┘ (also gives the optimum)   │
                                                                     │
           S7: change the fee in S1, run again; same day budgets ────┘
```

**Can one part be built alone?** Yes. For example, S4's backup only needs the shapes above: with `P`,
`R`, `v` and γ, return `q[s, a] = R[s, a] + γ · Σ P[a, s, s'] · v[s']`. It does not need to know
anything about Q-learning or the sweep.

**What happens when an input is wrong or a result can't be used:**

- S4 does not converge → the driver stops with an error after the maximum number of sweeps. I don't
  use any value iteration number until this is fixed, because every regret depends on the optimum.
- My backup returns the wrong shape, or a value that is not finite on a legal order → the driver stops
  with an error.
- A route returns a policy that orders more than fits on the shelf → the policy table gives an error,
  so it can never be scored. That is why ε-greedy must only choose from the orders in `mask[s]`.
- Q-learning finishes but did not learn well (too few days) → this is not an error, it is a result.
  It shows as a high regret and a big spread between seeds, and I report it like that.
- The sweep picks the wrong level because of noise → also a result, shown as regret above zero.
- The checks for my functions fail → I don't go to S6 until they pass.


## 3. Constraints, assumptions and the reason for the split

**Constraints, and where they apply:**

- **Same for all routes (S3–S7):** the same shop, γ = 0.95, the same scoring rule S2, start stock 5,
  and the same ten seeds (0–9) for the routes that use randomness. Without this the comparison is not
  fair.
- **S4** can use `P` and `R`. It uses no days of experience.
- **S5** must *not* use `P` or `R`. It only sees (stock, order, profit, next stock) from the simulator.
  Its step size and ε stay at the default values (α = 0.5 with half-life 50, ε = 0.2), unless I say
  something different in the write-up.
- **S3** can only simulate, and only tries order-up-to rules.
- **S3 and S5** can only choose legal orders (not more than fits on the shelf).
- **S7:** the fee K must be above 0, and only this one condition changes.
- **S9:** every number must come from my own notebook output.

**Assumptions, and where they matter:**

- The stock on the shelf in the morning is enough to make the decision (Markov property). This matters
  most for S4 and S5, because both depend on it. It is true here because the order arrives at once,
  so no units are on the road. If delivery took two days, the state would also need the units on the
  road (Lecture 11.1).
- The day's profit (revenue − purchase − holding − shortage penalty, and now − delivery fee) is really
  what the manager wants. This matters for every route, because each route maximises exactly this
  number. Lecture 11.1 showed that a reward that is "almost right" (revenue only) gives a bad policy.
- Demand every day comes from the same fixed distribution and does not depend on earlier days. This
  matters for S1 and for the table in S4 being correct.
- If customers can't buy, the sale is lost. It is not saved for later (S1).
- The shop never ends, and future profit is discounted with γ = 0.95 (S2, S4, S5). When the calendar
  cuts a 100-day episode, this is truncation, not the end of the shop, so Q-learning still looks ahead
  on the last day.
- The shop is small (11 × 11), so a table is enough and no neural network is needed (S4, S5).
- All numbers are invented, so the results tell us about the *methods*, not about a real shop (S9).

**Why this split?** I split the task by **what each part needs to know** (the table, only a simulator,
or only experience), and I made **scoring one separate part**. This makes the comparison fair: every
route only gives back a policy, and one judge (S2) scores all of them the same way.

**Another split I thought about and rejected:** one block per route, where each route does everything
itself, also its own scoring. For example, the sweep reports its own simulated average, Q-learning
reports the number in its own Q table, and value iteration reports its V. I rejected this because the
three numbers would not mean the same thing. The sweep's average has simulation noise, the Q table can
be too optimistic because of the max in its target, and only value iteration's number is exact. Then I
would partly compare the scoring methods, not the routes. I also thought about splitting by notebook
part (Part 1 … Part 5). But that follows the order of the cells, not the structure of the problem, and
it would put value iteration and the optimum in the same part as the shop model.

**The assumption that would hurt most if it is wrong:** that the table `P`, `R` (used by value
iteration and by the scoring rule) is the true shop. The "optimum" and every regret are computed from
it. If the real demand was different from the table, value iteration would be optimal for the wrong
shop. A route that learns from real days (Q-learning) could then actually be better, and my regret
numbers would not show it.