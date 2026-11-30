# Rebuild plan R3: defusal (2026-11-30, for approval)

R2 passed five of six gate items and failed defusal (`docs/REBUILD_R1_RESULTS.md`). r2 ships as beta
Hard (0.9.17-ML). R3 trains from r2 to stop a backdoor before it starts: kill the enemy builder in
the own half, and destroy enemy buildings near the own crystal before the raid. Everything stays
learned. Scripted rules supply training labels and measurements only; nothing scripted runs at play time.

## 0. What the replays say (diagnosis, done)

`backdoor` games from the hard64 evaluations, replayed tick by tick. Seen means visible to the
policy seat. The builder is the first enemy worker in the own half after 50 s, as in
`behaviourReport.ts`.

| | r1 cycle 2 | r2 cycle 2 |
|---|---|---|
| Builder trips | 63 | 64 |
| Builder killed before 1000 px of the crystal | 4 | 15 |
| Builder seen in the own half | 61 / 63 | 62 / 64 |
| Median time seen before it got through | 18 s | 27 s |
| Median nearest own combat unit while seen | 356 px | 182 px |
| Games with outposts near the crystal | 52 | 36 |
| Outposts seen before the raid | 46 / 52 | 32 / 36 |
| Median warning: outposts first seen → raid | 13 s | 11 s |
| Outposts damaged at all | 48 / 52 | 31 / 36 |
| Outposts all destroyed before the raid | 0 | 0 |

**What this means.** Vision is not the problem. r2 sees the builder in almost every game, for about
half a minute, with a unit about 180 px away, and still lets it through three times in four. It
also sees the outposts and hits them in most games, but never finishes them before the raid.

The cause is the incentive:
- Under the `dmg` shaped term, killing a worker is worth about the same as a few hits on any unit.
- Outcome reward cannot tell a defused backdoor from a defended one, because r2 wins 89% of these
  games anyway.
- The defence teacher fires only on a crystal threat or an Outrider raid. It never fires on a
  builder or an outpost.
- The scenario starts came only from losses. r2 loses few backdoor games, so it had few chances
  to practise this.

## 1. Changes

### D1. Defusal reward: `shaped.defuse`, `--defuse-w` (runner.ts, train.py)

- **Event, per seat, per decision window:**
  - +1 for each enemy worker that dies in the own half (nearer the own crystal than the enemy's).
  - +1 for each enemy building destroyed within 1000 px of the own crystal. These match the
    behaviour report's definitions.
- **Zero-sum**, like every shaped term: my events minus the opponent's.
- **Weighting:** on the shaped head, weight `--defuse-w`, linearly annealed over `--defuse-anneal`
  of the budget.
  - Start at 0.05. That is about 5× a typical decision's shaped reward, and the event happens
    once or twice a game.
  - Anneal to 0 at 0.75 of the budget, so the final policy is judged on winning alone.
- **Farming risk is low.** The event needs the enemy to send a worker or build near our base.
  The training log will compare defuse events per game with win rate, as the scout reward did.

### D2. Defusal teacher (defence.ts, under the existing `--defence-teacher`)

- A third rule, after threat and raid. It fires when there is no crystal threat and either:
  - a visible enemy worker is in the own half and over 600 px from the enemy's safe nodes (not a
    contested-node gatherer); or
  - a visible enemy building is within 1000 px of the own crystal.
- **Label:** the nearest own fighting unit (not a medic or bulwark) attack-moves to the target's
  grid cell. This is the `unit` group, the same shape as `guardOrder`.
  - It uses existing heads and the existing `DefenceLabel` format, so no network or label-format
    change is needed.
- Same coefficient and schedule as now: 0.5 → 0.05.
- **Pure and tested:**
  - fixed observations give the expected label;
  - a contested gatherer gives no label;
  - only legal labels are returned.

### D3. Scenario starts from every backdoor and flank game, not only losses (scenarios.py)

- **New option `--events-all OPPS`.** For those opponents, add the `event` scenario from every game
  whose builder or outpost event exists, won or lost. Existing handover: 20–40 s before the event.
- **Source:** r2's hard64 replays.
  - About 64 backdoor games and the flank games with an event.
  - Plus the existing loss scenarios from r2 and r1.
- `--scenario-frac` stays 0.25.

### D4. No forced exploiters in R3

- R2's four forced exploiters never joined the pool, and cost about 8 M decisions.
- R3 keeps the regular league exploiters only. Then defusal is the only change being measured.
- Reworking forced exploiters is listed separately in §5.

### D5. Behaviour-report columns (behaviourReport.ts)

- Add builder seen time and nearest-unit distance (the diagnosis numbers above) as report columns.
- Each R3 report then shows whether a failure is vision or decision.
- The diagnostic script moves from the scratchpad into this file. No new file goes in `headless/src`.

## 2. Runs (`logs/r3_chain.sh`, layout v4, 0.9.18-ML)

- **Init:** r2-main cycle 2.
- **Settings:** r2's train args, plus:
  - `--defuse-w 0.05 --defuse-anneal 0.75`;
  - the defusal teacher (already under `--defence-teacher`);
  - D3's scenario index.
- **League:** 2 cycles, 4 M main decisions per cycle; regular exploiters 2 M.
- **Evaluations** as for r2:
  - pool (24 bots × 16);
  - hard64 with replays;
  - behaviour report.
- **Head to head:** vs b3, vs r1 and vs r2, 64 games each.

## 3. Gate

- Defused (builder killed or outposts cleared before the first raid) in over half of the `backdoor`
  games. The main target.
- No regression:
  - pool ≥ 0.96;
  - `backdoor` ≥ 0.85 and `flank` ≥ 0.85;
  - raid recall median at 20 s ≥ 0.6;
  - ≥ 0.5 vs r2 head to head.
- **Check on r1:** report the score vs r1 (r2 scored 0.39). Not a gate item.
- **Stop rule:** if cycle 1's evaluation shows defused below 0.35 or pool below 0.94, I stop and
  report before cycle 2.

## 4. Budget

| Stage | Wall time |
|---|---|
| D1–D5 code and tests | about half a day, before any long run |
| Scenario build from r2 replays | about 1 h |
| r3 league (2 cycles, no forced exploiters) | about 35 h |
| Evaluations, report, replays for you | about 4 h |

## 5. Not in R3 (options for later)

- **Forced exploiters, reworked:**
  - start them from a league exploiter rather than the main agent;
  - longer budget, with the win reward weighted up;
  - KL to the shadow bot.
- **Order churn.** The switch rate is 0.47 against b3's 0.24. A larger `--switch-w` would change
  something R3 is not measuring, so it waits. R3's report keeps the column.
- **r2 vs r1 (0.39).** If R3 does not lift the score vs r1, r1 joins the league as a fixed
  opponent in a later round.

## 6. Risks

- **Units chase workers across the map.** The reward and the teacher count only kills in the own
  half, and both anneal. The report's attack timing and pool score check this.
- **Over-defending.** The army stays home waiting for builders. The no-order share, attack timing
  and pool score are reported.
- **Contested gatherers counted as builders.** The teacher excludes workers near the enemy's safe
  nodes. The reward still counts them, which is fine: killing them is good play.

## 7. Not changing

- Engine, rules, golden hashes.
- Observation and action layout (v4 schema 8 / action space 10).
- Network, PPO, PFSP.
- The live service and the shipped models until you approve a ship.
