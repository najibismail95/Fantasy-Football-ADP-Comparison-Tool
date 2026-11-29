# Fantasy ADP report — 2026-11-29

_Snapshot 2026-11-29 · 125 days of history collected. Generated automatically by the daily ingest workflow._

_ESPN ADP is censored above pick 165 — those values mean "very late", not a real average, so they are excluded from arbitrage._


_SLEEPER ADP is censored above pick 691 — those values mean "very late", not a real average, so they are excluded from arbitrage._


## Integrity: ADP must be decimal, not rank (PLAN.md §0.3)

| source | players | earliest_pick | deepest_pick | pct_decimal_top300 |
| --- | --- | --- | --- | --- |
| ESPN | 349 | 1.48 | 170 | 98.7 |
| SLEEPER | 2498 | 1.4 | 700.9 | 86.3 |
| YAHOO | 227 | 1.2 | 143.9 | 89.9 |


## Resolution tier distribution (fuzzy should stay ~0)

| source | resolve_tier | n |
| --- | --- | --- |
| ESPN | exact | 1175 |
| ESPN | id | 460 |
| ESPN | team | 110 |
| SLEEPER | id | 2498 |
| YAHOO | exact | 205 |
| YAHOO | team | 22 |


## Cross-platform arbitrage: leave-one-out median (PPR/1QB)

| player | pos | espn_adp | sleeper_adp | yahoo_adp | outlier_source | rounds | verdict | proj_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Brian Thomas Jr. | WR | 143 | 74.7 | 84.9 | ESPN | 5.3 | CHEAPER on ESPN | 120 |
| C.J. Stroud | QB | 115.6 | 199.6 | 121.5 | SLEEPER | 6.8 | CHEAPER on SLEEPER | 194 |
| Chris Godwin Jr. | WR | 147.6 | 92.7 | 94.1 | ESPN | 4.5 | CHEAPER on ESPN | 108 |
| David Montgomery | RB | 109 | 46.8 | 53.8 | ESPN | 4.9 | CHEAPER on ESPN | 141 |
| Drake Maye | QB | 99.4 | 47.1 | 49.6 | ESPN | 4.3 | CHEAPER on ESPN | 321 |
| Emmett Johnson | RB | 112.4 | 202.3 | 116.7 | SLEEPER | 7.3 | CHEAPER on SLEEPER | 66 |
| J.K. Dobbins | RB | 145.6 | 90.1 | 94.9 | ESPN | 4.4 | CHEAPER on ESPN | 88 |
| Jadarian Price | RB | 120 | 61.6 | 63.3 | ESPN | 4.8 | CHEAPER on ESPN | 115 |
| Jalen Hurts | QB | 113.8 | 58.9 | 54.5 | ESPN | 4.8 | CHEAPER on ESPN | 311 |
| Jaylen Waddle | WR | 104 | 44.6 | 39.7 | ESPN | 5.2 | CHEAPER on ESPN | 148 |
| Jordan Mason | RB | 162.5 | 109.4 | 110.5 | ESPN | 4.4 | CHEAPER on ESPN | 113 |
| Josh Jacobs | RB | 115.7 | 51.4 | 71.1 | ESPN | 4.5 | CHEAPER on ESPN | 119 |
| Justin Herbert | QB | 133.8 | 83.2 | 71.1 | ESPN | 4.7 | CHEAPER on ESPN | 184 |
| Ladd McConkey | WR | 96.2 | 34.8 | 46.8 | ESPN | 4.6 | CHEAPER on ESPN | 152 |
| MarShawn Lloyd | RB | 139.2 | 137 | 85.6 | YAHOO | 4.4 | pricier on YAHOO | 77 |
| Matthew Golden | WR | 59.9 | 125 | 119.1 | ESPN | 5.2 | pricier on ESPN | 146 |
| Rico Dowdle | RB | 139.1 | 86 | 88.9 | ESPN | 4.3 | CHEAPER on ESPN | 111 |
| Terry McLaurin | WR | 112.2 | 55.2 | 56.9 | ESPN | 4.7 | CHEAPER on ESPN | 214 |
| TreVeyon Henderson | RB | 124.3 | 60.6 | 71.1 | ESPN | 4.9 | CHEAPER on ESPN | 171 |
| Tucker Kraft | TE | 113.2 | 64.6 | 59.7 | ESPN | 4.3 | CHEAPER on ESPN | 121 |


## Who’s rising


_Last 7 days, as of 2026-11-29. `*_then`/`*_now` are that source's OWN ADP 7 days ago and today — a lower number now than then means rising, higher means falling. '—' means that source has no data for him this window (often Yahoo, whose history is still short — shorter windows fill it in). A player needs ESPN plus at least one other source to appear at all — one source moving alone, with nobody else to check it against, isn't shown no matter how big that move looks, and ESPN specifically has to be one of the sources backing it (see the code comment for why). Rows are sorted so players whose sources actually agree on direction surface above ones where only a single source backs the move — a real disagreement between tracked sources is still shown, not hidden, just ranked lower._


### Rising

| player | pos | espn_then | espn_now | sleeper_then | sleeper_now | yahoo_then | yahoo_now |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Emmett Johnson | RB | 132.2 | 111.5 | — | — | 121.2 | 117.1 |
| Dak Prescott | QB | 83.1 | 63.7 | 77.3 | 77.3 | 72.3 | 72.3 |
| Jonah Coleman | RB | 101.5 | 82.9 | 164 | 164.9 | 120.2 | 117.2 |
| Mike Evans | WR | 102.1 | 85 | 63.1 | 62.9 | 70.3 | 70.3 |
| Travis Kelce | TE | 91.7 | 78.3 | 89.1 | 89.1 | 93.9 | 93.9 |
| DeVonta Smith | WR | 67.6 | 56.9 | 33.2 | 33.2 | 30.1 | 30.3 |
| T.J. Hockenson | TE | 141.2 | 131.2 | 163.5 | 163.5 | 125.6 | 125.1 |
| Blake Corum | RB | 114 | 104.9 | 100.3 | 100.3 | 99.9 | 99.8 |
| Jacory Croskey-Merritt | RB | 157.8 | 149.6 | 115.4 | 115.4 | 104.5 | 104.5 |
| Patrick Mahomes | QB | 78 | 71.5 | 110.2 | 110.2 | 102.7 | 102.6 |
| C.J. Stroud | QB | 122.2 | 116 | 199.8 | 199.6 | 122.5 | 121.6 |


### Falling

| player | pos | espn_then | espn_now | sleeper_then | sleeper_now | yahoo_then | yahoo_now |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ollie Gordon II | RB | 125.6 | 141.8 | — | — | 88.6 | 87 |
| Jaylen Warren | RB | 73 | 86.1 | 70.3 | 70 | 73.9 | 73.8 |
| Jordan Love | QB | 107 | 120.1 | 158.5 | 158.5 | 118.5 | 118.3 |
| Bhayshul Tuten | RB | 52.1 | 64.6 | 62.3 | 62.3 | 60.7 | 60.6 |
| Jalen Coker | WR | 140.2 | 152.4 | 146.3 | 146.3 | 121.3 | 121 |
| Jordyn Tyson | WR | 144.3 | 155.8 | 117.9 | 117 | 108.3 | 108.3 |
| Drake Maye | QB | 87.9 | 99 | 47.1 | 47.1 | 49.5 | 49.6 |
| Luther Burden III | WR | 70 | 80 | 55.8 | 56.2 | 57.1 | 57 |
| Kirk Cousins | QB | 146.5 | 156.4 | — | — | 108.4 | 106.3 |
| Josh Downs | WR | 123.3 | 133.1 | 113.4 | 113.5 | 102.3 | 102.2 |
| Puka Nacua | WR | 33.3 | 42.1 | 4 | 4.1 | 5.4 | 5.6 |
| DK Metcalf | WR | 112.9 | 121.6 | 75 | 75.1 | 84.9 | 84.9 |
| Isaiah Likely | TE | 59.9 | 68.2 | 105.1 | 105.1 | 106.4 | 106.2 |
| Zach Charbonnet | RB | 136.4 | 144.4 | 149.4 | 149.4 | 129.8 | 129.4 |
| Trevor Lawrence | QB | 73.5 | 81 | 102.2 | 102.2 | 78.9 | 78.8 |
| Stefon Diggs | WR | 101.2 | 108.1 | 104.2 | 104.5 | 106.2 | 106.1 |
| Dalton Kincaid | TE | 134.5 | 141.4 | 88.2 | 88.7 | 93.3 | 93.2 |
| Travis Etienne Jr. | RB | 78.8 | 85.7 | 41.9 | 41.9 | 43.8 | 43.9 |
| A.J. Brown | WR | 60.1 | 66.9 | 17.4 | 17.4 | 27.5 | 27.8 |
| Bryce Young | QB | 154.3 | 161 | — | — | 104.8 | 104.6 |


## Value board


_12-team PPR, 1QB/2RB/2WR/1TE/1FLEX. Replacement level: QB13 209pts, RB26 135pts, WR36 136pts, TE13 112pts, K13 91pts, DEF13 69pts._


_`espn_pts`/`sleeper_pts`: each source's own PPR projection, compare them yourself. `drafted_as`/`produces_like` are his rank by ADP vs. by production, per position — the gap between them is the story. `grade` curves the underlying point edge within his own position (A/B = top ~30%). A player must also project ABOVE replacement level to appear — outproducing the typical pick at your draft slot doesn't help if the whole neighborhood is worse than a waiver-wire add. Only A/B players make this board, listed alphabetically — an empty or short section means there's no real value in that range, not a bug._


_2333 players excluded league-wide: fewer than 2 real ADP sources after removing values censored at a source's ceiling._


_30 more excluded league-wide: fewer than 2 projection sources, so "produces_like" would really just be one source's unchecked number — often because a player was dropped from one source's pool (e.g. a season-ending injury) while the other hasn't caught up yet._


_34 more excluded league-wide: ADP beyond 156 picks (12-team, 13 rounds) — most real drafters spend their last few rounds on K/DEF, not another skill player, so an ADP average past this depth isn't a real signal that someone is actually being drafted there._


### QB

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Brock Purdy | QB | 93.4 | 8.7 | QB8 | QB5 | B | 124 | 303 |
| Patrick Mahomes | QB | 102.5 | 9.5 | QB10 | QB6 | B | 137 | 287 |
| Trevor Lawrence | QB | 81 | 7.7 | QB6 | QB4 | B | 138 | 303 |


### RB

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bucky Irving | RB | 43.9 | 4.6 | RB18 | RB9 | A | 142 | 197 |
| Chuba Hubbard | RB | 80.8 | 7.6 | RB27 | RB21 | A | 132 | 148 |
| D'Andre Swift | RB | 48.8 | 5 | RB19 | RB15 | B | 99 | 208 |
| Jaylen Warren | RB | 73.7 | 7.1 | RB25 | RB23 | B | 103 | 171 |
| Tony Pollard | RB | 83.7 | 7.9 | RB28 | RB22 | A | 119 | 160 |


### WR

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Christian Watson | WR | 65 | 6.3 | WR24 | WR16 | B | 104 | 208 |
| Matthew Golden | WR | 119.1 | 10.8 | WR39 | WR25 | A | 123 | 170 |
| Mike Evans | WR | 70.3 | 6.8 | WR26 | WR11 | A | 106 | 222 |
| Parker Washington | WR | 71.7 | 6.9 | WR27 | WR19 | A | 96 | 212 |


### TE

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| George Kittle | TE | 77.7 | 7.4 | TE9 | TE4 | B | 93 | 169 |
| Isaiah Likely | TE | 104.7 | 9.6 | TE12 | TE9 | B | 85 | 157 |
| Sam LaPorta | TE | 62.6 | 6.1 | TE5 | TE3 | B | 77 | 197 |
| Travis Kelce | TE | 89.1 | 8.3 | TE10 | TE5 | B | 87 | 171 |


## Strength of schedule


_2026 season, PPR scoring. Built from 2025 defensive results — last year's defenses pricing this year's schedule. Personnel turns over, so treat this as a tiebreaker between similar players, not a reason to move anyone across tiers._


_`weeks 1-14` is the fantasy regular season and `weeks 15-17` the playoffs. Each shows a grade curved against all 32 teams (A = easiest ~10%, F = hardest ~10%) followed by that team's exact placing, counted from whichever end is closer — so 4th easiest and 2nd hardest both mean what they say. `playoff shift` says whether it gets easier or harder when it counts. Each position below is split into its 5 easiest and 5 hardest playoff schedules among the most-drafted (one row per team) — two separate tables, not one combined list, so which end you're looking at is never something you have to notice from a rank jumping mid-table._


_Both are placings, not magnitudes: three playoff games swing much wider than fourteen regular-season ones, so 4th easiest over weeks 15-17 is a bigger real edge than 4th easiest over weeks 1-14, where the whole league sits within a few points of average._


### QB


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Kirk Cousins | MIN | 6 | 131.7 | C · 16th hardest | A · 1st easiest | much easier |
| Matthew Stafford | LAR | 11 | 98.6 | D · 10th hardest | A · 2nd easiest | much easier |
| Trevor Lawrence | JAX | 7 | 81 | C · 11th easiest | A · 3rd easiest | much easier |
| Jaxson Dart | NYG | 8 | 97.4 | B · 8th easiest | A · 4th easiest | much easier |
| Tyler Shough | NO | 8 | 156.9 | C · 14th hardest | B · 7th easiest | much easier |


#### Hardest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Jalen Hurts | PHI | 10 | 58.9 | A · 1st easiest | D · 7th hardest | much harder |
| Bo Nix | DEN | 10 | 116.8 | C · 12th hardest | D · 6th hardest | much harder |
| Sam Darnold | SEA | 11 | 141.8 | B · 5th easiest | D · 5th hardest | much harder |
| Jayden Daniels | WAS | 7 | 59.2 | B · 6th easiest | F · 4th hardest | much harder |
| Brock Purdy | SF | 8 | 93.4 | C · 13th easiest | F · 2nd hardest | much harder |


### RB


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Jeremiyah Love | ARI | 14 | 31.2 | F · 3rd hardest | A · 2nd easiest | much easier |
| Jonathan Taylor | IND | 13 | 6.8 | C · 16th hardest | A · 3rd easiest | much easier |
| Bhayshul Tuten | JAX | 7 | 62.3 | D · 9th hardest | A · 4th easiest | much easier |
| Travis Etienne Jr. | NO | 8 | 43.9 | B · 8th easiest | B · 5th easiest | easier |
| Derrick Henry | BAL | 13 | 18.5 | C · 15th easiest | B · 6th easiest | easier |


#### Hardest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| David Montgomery | HOU | 8 | 53.8 | B · 9th easiest | D · 7th hardest | harder |
| Bucky Irving | TB | 10 | 43.9 | C · 12th easiest | D · 6th hardest | harder |
| Saquon Barkley | PHI | 10 | 12 | A · 2nd easiest | D · 4th hardest | much harder |
| Kenneth Walker III | KC | 5 | 18.8 | C · 14th easiest | F · 3rd hardest | much harder |
| Christian McCaffrey | SF | 8 | 6.4 | C · 16th easiest | F · 2nd hardest | much harder |


### WR


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Malik Nabers | NYG | 8 | 30 | B · 5th easiest | A · 3rd easiest | easier |
| Justin Jefferson | MIN | 6 | 13.3 | B · 9th easiest | A · 4th easiest | easier |
| Ja'Marr Chase | CIN | 6 | 3.9 | B · 6th easiest | B · 6th easiest | easier |
| Puka Nacua | LAR | 11 | 5.6 | C · 9th hardest | B · 8th easiest | easier |
| CeeDee Lamb | DAL | 14 | 10 | C · 10th easiest | B · 9th easiest | easier |


#### Hardest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Tetairoa McMillan | CAR | 5 | 42.1 | C · 14th hardest | D · 7th hardest | harder |
| Jaxon Smith-Njigba | SEA | 11 | 6.7 | B · 4th easiest | D · 5th hardest | much harder |
| A.J. Brown | NE | 11 | 27.8 | C · 11th hardest | D · 4th hardest | harder |
| DeVonta Smith | PHI | 10 | 33.3 | A · 1st easiest | D · 3rd hardest | much harder |
| Garrett Wilson | NYJ | 13 | 45.6 | C · 16th hardest | F · 2nd hardest | much harder |


### TE


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Mark Andrews | BAL | 13 | 125.8 | C · 15th hardest | A · 2nd easiest | much easier |
| Tyler Warren | IND | 13 | 48.5 | D · 8th hardest | A · 3rd easiest | much easier |
| T.J. Hockenson | MIN | 6 | 131.6 | C · 14th hardest | B · 4th easiest | much easier |
| Brock Bowers | LV | 13 | 23.3 | D · 9th hardest | B · 5th easiest | much easier |
| Kyle Pitts Sr. | ATL | 11 | 74.4 | B · 9th easiest | B · 6th easiest | easier |


#### Hardest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Dalton Schultz | HOU | 8 | 151.4 | B · 8th easiest | D · 7th hardest | much harder |
| AJ Barner | SEA | 11 | 155.8 | C · 13th easiest | D · 6th hardest | much harder |
| Sam LaPorta | DET | 6 | 62.6 | C · 15th easiest | D · 5th hardest | much harder |
| Colston Loveland | CHI | 10 | 41.6 | C · 16th hardest | D · 4th hardest | much harder |
| George Kittle | SF | 8 | 77.7 | C · 16th easiest | F · 1st hardest | much harder |

