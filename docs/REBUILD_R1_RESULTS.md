# Rebuild R1/R2 results (docs/REBUILD_R1_PLAN.md)

R1 and R2 ran 2026-11-26 to 2026-11-30 in the training worktree, layout v4. The evaluation files are in
`docs/eval/` (`r1-*`, `r2-*`, `b3-v4-hard64*`, `league-r1.json`, `league-r2.json`); `*-report.json`
are `headless/src/behaviourReport.ts` outputs. No model has been shipped or deployed.

## Headline

| | b3 (surgered) | r1 cycle 2 | r2 cycle 2 | R2 gate |
|---|---|---|---|---|
| Pool (24 bots, 384 games) | — | 0.966 | **0.974** | ≥ 0.94 ✓ |
| backdoor (64 games) | 0.609 | 0.844 | **0.891** | ≥ 0.85 ✓ |
| flank (64 games) | 0.859 | 0.938 | **1.000** | ≥ 0.85 ✓ |
| swing / hidden / rush_post | 0.81 / 0.98 / 0.98 | 0.83 / 1.00 / 1.00 | 0.92 / 1.00 / 0.97 | — |
| Raid recall at 20 s (all hard games) | 0.00 (108 raids) | 1.00 (39) | 0.95 (21) | ≥ 0.6 ✓ |
| Backdoor defused before the first raid | 0.19 | 0.06 | 0.23 | > 0.5 ✗ |
| Head to head vs b3 (64 games) | — | 0.73 | 0.70 | ≥ 0.5 ✓ |
| Head to head r2 vs r1 (64 games) | — | — | 0.39 (25 W, 26 L, 13 D) | — |
| No-order share | 0.64 | 0.40 | 0.41 | (R1: 40–80%) |
| Switch rate | 0.24 | 0.47 | 0.47 | — |

R1 passed its go/no-go. R2 passes five of six gate items and fails the defusal item.

## What worked

- Raid recall (R1's critic, features, ROA and the defence teacher): b3 never pulled an away army back when a
  raid hit (0.00); r1 and r2 do almost every time. Raids reaching the base fell from 108 to 39 to 21 in 320
  hard games.
- Scenario starts (S10, R2): in training, the win rate from backdoor-loss positions rose 0.62 → 0.76, flank
  0.54 → 0.62, swing 0.38 → 0.42. In evaluation r2 is best or tied against every hard bot except rush_post (0.97 vs r1 1.00).

## What did not

- **Defusal.** r2 intercepts the enemy builder in 23% of backdoor games (r1 6%) and clears outposts in 0 of 36
  games where they stood. It wins by beating the raid, not by stopping the set-up.
- **Strategy-forced exploiters (S11).** All four (backdoor and flank, both cycles) lost every game to the main
  agent (0 of 32) and failed fidelity (backdoor 0.19, flank 0.00), so none joined the pool; R2 was in effect
  r1's league plus scenario starts. They learned the bot's economy (86–91% agreement) but not its army play
  (53% / 73%), and with KL 0 and a 1M-decision budget, starting from a main agent that already beats those
  bots 84–94%, they never found a winning version of the plan.
- **Exploiter response.** In r2 cycle 2 the main agent's training win rate against the cycle-1 exploiter fell
  0.20 → 0.08 (r1: 0.48 → 0.65), and PFSP gave that exploiter most of the games, so the printed training win
  dropped 0.86 → 0.71. The cycle-2 exploiter still beat the frozen r2 by 0.47 (r1's cycle 2: 0.22).
- **r2 vs r1.** Even on decisive games (25–26), behind on win rate (0.39) because of 13 draws; it loses most
  on shardfall (0.12), basalt-run, glimmerfen and twin-spires (0.25 each). It does not dominate r1.
- **Order churn.** Both r1 and r2 switch units' orders twice as often as b3; the Outrider reverses direction
  on about 0.73 of hops. Worth checking in the behaviour replays for the dithering seen in b2.

## Notes and quirks

- fidelity.ts checks backdoor and flank only (no separable hidden signal); flank is scored on 5 central-lane
  maps; PASS_RATE 0.6. The scripted backdoor bot places no outposts on saltmarsh and twin-spires.
- Bot-vs-bot evaluation games are mirrored: blue and red with the same seed play the same game.
- The printed train "win" includes scenario episodes, which start from lost positions.
- Known test failure: test_vec_env_v2 "truncated at the cap".

## Options

1. r2 or r1 as the 0.10.0 candidate: r2 is stronger against the scripted pool and hard bots, r1 at least as
   strong head to head. The user's call.
2. Defusal needs its own signal: a reward or teacher target for killing the enemy worker in the own half and
   for outposts near the own crystal, since outcome reward alone does not separate "defused" from "defended".
3. Forced exploiters, if kept: start them from a league exploiter instead of the main agent, give them a
   longer budget with the win reward weighted up, and keep a KL to the shadow bot instead of to nothing.
