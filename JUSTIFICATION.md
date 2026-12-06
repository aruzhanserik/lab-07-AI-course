# JUSTIFICATION — which route, and why
All the numbers here are from my own notebook run, and they are also in `results.json`.The setting is: γ = 0.95, start stock 5, the endless-shop scoring rule (`score_policy`),
ten seeds (0–9), Q-learning with the default settings (α = 0.5 that gets smaller with half-life 50,
ε = 0.2), and the sweep with 30 episodes of 100 days for each of the 11 levels (33,000 days).

## 1. What was held identical

**What I wrote and what was given.** I wrote three functions: `bellman_backup` (the one-step look ahead
for value iteration), `epsilon_greedy` (how Q-learning chooses an order) and `q_update` (how Q-learning
learns from one day). Everything else was given in the notebook: the shop, the drivers that call my
functions, the order-up-to sweep, the scoring rule and the comparison tables.

**My checks passed.** The notebook printed `check_bellman_backup: all three tests passed` and
`check_q_learning: all tests passed`.
- `check_bellman_backup` tries my backup with V = 0, with V = 1000 everywhere, and with an uneven V
  that it compares with a calculation from the shop's own day rules. So it checks that I sum over
  tomorrow's stock and that I use γ in the right place.
- `check_q_learning` checks that with ε = 0 my choice takes the best legal order, that with ε = 1 it
  only takes legal orders and not always the same one, that with ε = 0.2 the best order comes about
  80–90 % of the time, and that my update moves only one cell, to the right value (18.7).
- What the checks don't show: whether Q-learning really learns a good policy in the shop, and how many
  days it needs. Only the comparison tables show that.

I also did a small check myself. On the lecture shop, my value iteration stopped after **386 sweeps**
with the score **8,460.2** and the policy "order up to 4 when stock <= 3". In Part 1 the best
order-up-to level (level 4) also scored **8,460.2**, so they agree. One Q-learning run (seed 0, 100,000
days) also got **8,460.2**, regret **0.0**.

**What was the same for all three routes:** the shop (one table for each fee), γ = 0.95, the scoring
rule (exact expected discounted profit from stock 5 in an endless shop) and the same ten seeds for the
two routes that use randomness. You can see this in Part 3 and Part 4b, where both cells call
`compare_strategies` with `GAMMA` and `SEEDS`.

**What was not the same:** the number of days. Value iteration used **0** days because it reads the
table. The sweep used **33,000** and Q-learning **100,000** in Parts 3 and 4b. In Part 4c both get the
same budget, but at 1,000 and 3,000 days the sweep needs at least 2 episodes, so it used **2,200** days.
This means at 1,000 days the sweep actually had *more* days than Q-learning. Also, value iteration ran
only once, because it has nothing random in it.

## 2. Why each route behaves as it does

**Order-up-to sweep: it only searches one family of rules.** It tries the 11 rules "fill the shelf up
to S" and keeps the best simulated one, so it can never beat the best rule in this family. Without a
fee, the best policy is in the family (value iteration also says "order up to 4"), so I expected regret
0 and got **0.0**. With fee 200, the best policy becomes "order up to 6 when stock <= 2" (wait, then
order a lot, so the fee is paid less often). That is not an order-up-to rule, so I expected a loss that
more days can't fix. I got regret **983.3** (sd **0.0**), and in Part 4c it stays around **983–1,004** for
every budget.
*Where it stops working:* when the best policy has another shape. Part 4a shows the loss grows with the
fee: **54.3** at K = 50, **983.3** at 200, **2,864.5** at 400.

**Value iteration: the Bellman optimality equation used as an update** (Lecture 12, slide 10). Each
sweep sets V(s) to the best "profit today + γ × average value of tomorrow". Because γ < 1, every sweep
gets closer to the true values, so it must settle, and the greedy policy is then optimal. In my run it
stopped after **386 sweeps**, in about **0.01 s**, with **0 days**, and scored the optimum (**8,460.2**
without a fee, **6,065.5** with fee 200). It also found the "wait, then order a lot" rule by itself.
*Where it stops working:* it needs the full table `P`, `R`. If the table is unknown or wrong, it solves
the wrong shop, and with many products the table gets too big (Lecture 12, Act IV).

**Q-learning: the same Bellman idea, learned from single days** (Lecture 12, slide 18). It updates one
Q(s, a) per day from the real profit and the best Q of tomorrow, so it needs no table. But it only finds
the best Q if every pair is tried many times with a shrinking step size, so it needs exploring
(ε = 0.2) and a lot of days. I expected it to beat the sweep with a fee (it can learn any policy) but
to vary between seeds. Both were true: at fee 200 mean regret **86.2**, sd **108.2**, worst seed
**5,691.6**. With fewer days it was worse: **641.8** at 1,000 days, **204.6** at 10,000.
*Where it stops working:* when real days are expensive, when some pairs are rarely visited, or when
the table is too big and needs a neural network, where the "deadly triad" can make it unstable
(Lecture 12, slide 22).

## 3. What was measured

**Settings:** scoring rule `score_policy` (exact, no simulation noise), γ = 0.95, start stock 5, seeds
0–9, Q-learning α = 0.5 with half-life 50 and ε = 0.2 (I didn't change the defaults), sweep 30 episodes
per level. If you run my notebook from top to bottom you get the same numbers.

**Lecture shop (no fee), Part 3:**

| route | regret mean | sd of score | worst score | days used |
|---|---|---|---|---|
| order-up-to sweep | 0.0 | 0.0 | 8,460.2 | 33,000 |
| value iteration | 0.0 | 0.0 | 8,460.2 | 0 |
| Q-learning | 39.2 | 41.5 | 8,341.5 | 100,000 |

**Shop with fee K = 200, Part 4b** (optimum **6,065.5**):

| route | regret mean | sd of score | worst score | days used |
|---|---|---|---|---|
| order-up-to sweep | 983.3 | 0.0 | 5,082.2 | 33,000 |
| value iteration | 0.0 | 0.0 | 6,065.5 | 0 |
| Q-learning | 86.2 | 108.2 | 5,691.6 | 100,000 |

**Same number of days, fee 200, Part 4c** (regret, ten seeds):

| days | Q-learning mean | Q-learning sd | Q-learning max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

At every budget, Q-learning's mean regret was lower than the sweep's.

**Why I chose K = 200.** In Part 4a, at K = 50 the best order-up-to rule only loses **54.3**, and that's
too small to really see a difference. At K = 200 it loses **983.3**, which is about a sixth of the
optimum, and the best policy clearly changes its shape (to "order up to 6 when stock <= 2"). Also,
200 tenge is the margin of one unit (500 − 300), so it's a normal delivery fee, not a crazy one. At 300
and 400 the order-up-to rules almost stop making money (best score **3,393.2** and **1,704.2**), which I
thought was too extreme.

**Why I compare regret and not the score.** The score depends on the shop. With a fee, all scores go
down, and with a big fee they can even go negative, so a percentage wouldn't make sense. Regret
(optimum − score) always means the same thing: how many tenge the route loses compared with the best
possible policy. For the best policy it is 0.

**Why the same seeds.** With the same seeds, the routes see the same random demand. So if two routes
are different, it's because of the route and not because of luck. The spread across the ten seeds
(sd, min, max) shows how much I can trust one single run.

## 4. The choice, and what would reverse it

**I recommend value iteration**, for a shop manager who **knows the demand distribution** (for example
from old sales data) and knows the prices and costs, so the table `P`, `R` can be built. For this
manager value iteration is clearly the best:
- **Accuracy:** regret **0.0** in both shops. No policy can do better.
- **Cost:** **0 days** of experience and about **0.01 s**. The sweep needed 33,000 simulated days and
  Q-learning 100,000.
- **Compared with the sweep:** at fee 200 it is **983.3** tenge better (6,065.5 vs 5,082.2), because it
  can find the "wait, then order a lot" rule.
- **Compared with Q-learning:** at fee 200 it is **86.2** tenge better on average, and **373.9** better
  than the worst Q-learning seed. And it gives the same answer every time.

**For a manager who doesn't have the table** but has a simulator, Q-learning is better than the sweep
when there is a delivery fee. Its mean regret was lower at every budget, from **641.8 vs 1,004.2** at
1,000 days to **46.2 vs 983.3** at 30,000 days. But these are simulated days. If the manager only has
*real* days, both are very slow: after 1,000 days (almost 3 years) the mean regret was still **641.8**,
and 100,000 days is about 274 years.

**What would change my choice:**
- **No delivery fee:** then the sweep is just as good (regret **0.0**) and gives a simple rule ("order
  up to 4") that any manager understands. Then I would pick the sweep because it's simple, or value
  iteration, because both are exact here.
- **The table is unknown or wrong** (for example demand changes with the season): then value iteration
  solves the wrong shop, and I would need a route that learns from experience, best with a simulator.
- **A much bigger shop** (many products, too many states for a table): then value iteration and
  Q-learning with a table both stop working, and I would need something like DQN.
- **A small fee** (like K = 50, where the sweep only loses **54.3**): the simple order-up-to rule could be
  good enough, and being simple might be worth the small loss.

## 5. What this comparison cannot settle

- **Only one kind of shop and one γ.** I only changed the delivery fee, and I only looked closely at
  K = 200. I didn't try other demand distributions, other prices, delivery delays, or another γ.
- **Only ten seeds.** Some differences are smaller than the spread between seeds. For example,
  Q-learning had a *lower* mean regret at 30,000 days (**46.2**, sd **40.5**) than at 100,000 days (**86.2**,
  sd **108.2**). This difference is smaller than the spread, so I don't think it means "fewer days is
  better". With ten seeds it can just be luck. In the lecture shop, Q-learning's regret of **39.2** is
  also about one sd (**41.5**) away from zero.
- **I didn't tune Q-learning.** I used the defaults α = 0.5, half-life 50 and ε = 0.2. Other settings
  could make it better or worse, so my Q-learning numbers are only for these settings.
- **The sweep only had order-up-to rules.** A sweep over (s, S) rules could probably do much better with
  a fee. So my result shows the limit of this one family, not of every simple rule.
- **Everything is made up.** The scoring rule uses the same table as value iteration, so value
  iteration is optimal here by design. In a real shop the table would only be a guess.
- **Time (sec/run)** I measured only once in Colab, so it's just a rough idea.

**What I would run next:** more seeds (like 50) for Q-learning at 30,000 and 100,000 days, a few other ε
and α values, more fees, and a shop with a different demand. Because of these limits, I'm confident
about my choice in section 4 for *this* shop when the table is known (there value iteration is exact
by design). But I'm less sure about the ranking between Q-learning and other ways to find a policy
without a table.

## 6. AI-use declaration

I used Claude (Anthropic):

- to help me understand the main concepts, including value iteration vs. Q-learning, exploration, and the effect of the delivery fee.
- to explain what the functions (`bellman_backup`, `epsilon_greedy`, `q_update`) were supposed to do and what their purpose was. I implemented them based on my understanding of these explanations.
- for help with git. Once I saved the notebook from Colab to GitHub by mistake before DECOMPOSITION.md was pushed. With the AI's help I removed that early commit (with a force push), so that DECOMPOSITION.md is the first commit like the task asks. That early commit only had the unchanged template notebook.
- to proofread my sentences, improve the wording of my explanations. I wrote and edited the text and checked the justification against the numbers printed by my notebook.

All numbers in these files were printed by my own notebook and are available in `results.json`.