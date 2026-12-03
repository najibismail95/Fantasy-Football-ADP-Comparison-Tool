# Fantasy ADP report — 2026-12-03

_Snapshot 2026-12-03 · 128 days of history collected. Generated automatically by the daily ingest workflow._

_ESPN ADP is censored above pick 165 — those values mean "very late", not a real average, so they are excluded from arbitrage._


_SLEEPER ADP is censored above pick 691 — those values mean "very late", not a real average, so they are excluded from arbitrage._


## Integrity: ADP must be decimal, not rank (PLAN.md §0.3)

| source | players | earliest_pick | deepest_pick | pct_decimal_top300 |
| --- | --- | --- | --- | --- |
| ESPN | 349 | 1.54 | 170 | 98.7 |
| SLEEPER | 2498 | 1.4 | 700.9 | 86 |
| YAHOO | 227 | 1.2 | 143.9 | 90.7 |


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
| Brian Thomas Jr. | WR | 143.7 | 74.7 | 84.9 | ESPN | 5.3 | CHEAPER on ESPN | 113 |
| C.J. Stroud | QB | 112.8 | 199.6 | 121.2 | SLEEPER | 6.9 | CHEAPER on SLEEPER | 182 |
| Chris Godwin Jr. | WR | 148.1 | 92.7 | 94.1 | ESPN | 4.6 | CHEAPER on ESPN | 108 |
| David Montgomery | RB | 113.5 | 46.9 | 53.8 | ESPN | 5.3 | CHEAPER on ESPN | 135 |
| Drake Maye | QB | 101.2 | 47.1 | 49.6 | ESPN | 4.4 | CHEAPER on ESPN | 321 |
| Emmett Johnson | RB | 123.1 | 202.4 | 115.9 | SLEEPER | 6.9 | CHEAPER on SLEEPER | 56 |
| J.K. Dobbins | RB | 146.2 | 90.1 | 94.9 | ESPN | 4.5 | CHEAPER on ESPN | 160 |
| Jadarian Price | RB | 121.5 | 61.6 | 63.3 | ESPN | 4.9 | CHEAPER on ESPN | 110 |
| Jalen Hurts | QB | 114.5 | 58.9 | 54.5 | ESPN | 4.8 | CHEAPER on ESPN | 311 |
| Jaylen Waddle | WR | 106.8 | 44.6 | 39.8 | ESPN | 5.4 | CHEAPER on ESPN | 139 |
| Jordan Mason | RB | 162.3 | 109.4 | 110.5 | ESPN | 4.4 | CHEAPER on ESPN | 108 |
| Josh Jacobs | RB | 115.3 | 51.4 | 71.1 | ESPN | 4.5 | CHEAPER on ESPN | 115 |
| Justin Herbert | QB | 134.4 | 83.2 | 71.1 | ESPN | 4.8 | CHEAPER on ESPN | 186 |
| Ladd McConkey | WR | 98.7 | 34.8 | 46.8 | ESPN | 4.8 | CHEAPER on ESPN | 147 |
| MarShawn Lloyd | RB | 139.8 | 137 | 85.6 | YAHOO | 4.4 | pricier on YAHOO | 149 |
| Matthew Golden | WR | 61 | 125 | 119.1 | ESPN | 5.1 | pricier on ESPN | 135 |
| Rico Dowdle | RB | 139.7 | 86 | 88.9 | ESPN | 4.4 | CHEAPER on ESPN | 105 |
| Terry McLaurin | WR | 113.9 | 55.2 | 56.9 | ESPN | 4.8 | CHEAPER on ESPN | 214 |
| TreVeyon Henderson | RB | 125.7 | 60.6 | 71.1 | ESPN | 5 | CHEAPER on ESPN | 171 |
| Tucker Kraft | TE | 116.2 | 64.6 | 59.7 | ESPN | 4.5 | CHEAPER on ESPN | 115 |


## Who’s rising


_Last 7 days, as of 2026-12-03. `*_then`/`*_now` are that source's OWN ADP 7 days ago and today — a lower number now than then means rising, higher means falling. '—' means that source has no data for him this window (often Yahoo, whose history is still short — shorter windows fill it in). A player needs ESPN plus at least one other source to appear at all — one source moving alone, with nobody else to check it against, isn't shown no matter how big that move looks, and ESPN specifically has to be one of the sources backing it (see the code comment for why). Rows are sorted so players whose sources actually agree on direction surface above ones where only a single source backs the move — a real disagreement between tracked sources is still shown, not hidden, just ranked lower._


### Rising

| player | pos | espn_then | espn_now | sleeper_then | sleeper_now | yahoo_then | yahoo_now |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Blake Corum | RB | 111.6 | 95.4 | 100.3 | 100.3 | 99.8 | 99.7 |
| DeVonta Smith | WR | 63.8 | 51.5 | 33.2 | 33.3 | 30.2 | 30.3 |
| Dak Prescott | QB | 70.7 | 59 | 77.3 | 76.7 | 72.3 | 72.3 |
| Rome Odunze | WR | 107.8 | 100.2 | 65.4 | 65.4 | 68.6 | 68.6 |
| Sam LaPorta | TE | 90.3 | 83 | 57.9 | 57.9 | 62.6 | 62.6 |
| Jacory Croskey-Merritt | RB | 154.1 | 147 | 115.4 | 115.4 | 104.5 | 104.5 |
| Mike Evans | WR | 90.7 | 83.8 | 63.1 | 62.9 | 70.3 | 70.3 |
| Travis Kelce | TE | 83.9 | 77.4 | 89.1 | 89.1 | 93.9 | 93.8 |


### Falling

| player | pos | espn_then | espn_now | sleeper_then | sleeper_now | yahoo_then | yahoo_now |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Jordyn Tyson | WR | 146.3 | 160.7 | 117 | 117 | 108.3 | 108.3 |
| Luther Burden III | WR | 70.8 | 84.4 | 55.8 | 55.3 | 57.1 | 57 |
| Ollie Gordon II | RB | 131.8 | 144.9 | — | — | 87.7 | 86.6 |
| Bhayshul Tuten | RB | 56.6 | 69.6 | 62.3 | 62.3 | 60.7 | 60.6 |
| Colston Loveland | TE | 50.8 | 63.4 | 39.3 | 39.4 | 41.5 | 41.6 |
| Parker Washington | WR | 58.7 | 70.9 | 71.8 | 72.2 | 71.8 | 71.7 |
| Brock Purdy | QB | 51.9 | 64.1 | 122.4 | 122.3 | 93.5 | 93.4 |
| Josh Downs | WR | 127.8 | 138.3 | 113.5 | 113.5 | 102.3 | 102.2 |
| Jordan Love | QB | 113.2 | 123.6 | 158.5 | 158.5 | 118.4 | 118.2 |
| Jaylen Warren | RB | 79 | 89.3 | 70 | 70 | 73.8 | 73.7 |
| Tee Higgins | WR | 30.9 | 39.4 | 36 | 36 | 34.4 | 34.4 |
| Isaiah Likely | TE | 61.7 | 70.1 | 105.1 | 104.9 | 106.3 | 106.1 |
| Stefon Diggs | WR | 104.1 | 111.7 | 104.2 | 104.2 | 106.1 | 106 |
| Deebo Samuel Sr. | WR | 130.1 | 137.4 | 130.2 | 130.2 | 119.8 | 119.8 |
| Bo Nix | QB | 124.3 | 131.2 | 116.8 | 116.9 | 98.8 | 98.8 |
| Kirk Cousins | QB | 151.7 | 158.6 | — | — | 107.3 | 105.7 |
| Cam Skattebo | RB | 59.2 | 65.8 | 40 | 40 | 43 | 43 |
| Zach Charbonnet | RB | 140.3 | 146.3 | 149.4 | 149.4 | 129.6 | 129.2 |


## Value board


_12-team PPR, 1QB/2RB/2WR/1TE/1FLEX. Replacement level: QB13 199pts, RB27 132pts, WR35 133pts, TE13 105pts, K13 90pts, DEF13 65pts._


_`espn_pts`/`sleeper_pts`: each source's own PPR projection, compare them yourself. `drafted_as`/`produces_like` are his rank by ADP vs. by production, per position — the gap between them is the story. `grade` curves the underlying point edge within his own position (A/B = top ~30%). A player must also project ABOVE replacement level to appear — outproducing the typical pick at your draft slot doesn't help if the whole neighborhood is worse than a waiver-wire add. Only A/B players make this board, listed alphabetically — an empty or short section means there's no real value in that range, not a bug._


_2332 players excluded league-wide: fewer than 2 real ADP sources after removing values censored at a source's ceiling._


_35 more excluded league-wide: fewer than 2 projection sources, so "produces_like" would really just be one source's unchecked number — often because a player was dropped from one source's pool (e.g. a season-ending injury) while the other hasn't caught up yet._


_33 more excluded league-wide: ADP beyond 156 picks (12-team, 13 rounds) — most real drafters spend their last few rounds on K/DEF, not another skill player, so an ADP average past this depth isn't a real signal that someone is actually being drafted there._


### QB

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Brock Purdy | QB | 93.4 | 8.7 | QB8 | QB3 | B | 125 | 303 |
| Trevor Lawrence | QB | 79 | 7.5 | QB6 | QB5 | B | 114 | 303 |


### RB

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bucky Irving | RB | 43.8 | 4.6 | RB17 | RB11 | A | 118 | 197 |
| Chuba Hubbard | RB | 80.8 | 7.6 | RB27 | RB20 | A | 121 | 148 |
| D'Andre Swift | RB | 46.4 | 4.8 | RB19 | RB14 | B | 92 | 208 |
| Travis Etienne Jr. | RB | 43.9 | 4.6 | RB18 | RB16 | B | 81 | 208 |


### WR

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Christian Watson | WR | 65 | 6.3 | WR24 | WR19 | B | 84 | 208 |
| Matthew Golden | WR | 119.1 | 10.8 | WR40 | WR26 | A | 100 | 170 |
| Mike Evans | WR | 70.3 | 6.8 | WR26 | WR12 | A | 88 | 222 |
| Parker Washington | WR | 72.5 | 7 | WR27 | WR18 | B | 79 | 212 |


### TE

| player | pos | adp | round | drafted_as | produces_like | grade | espn_pts | sleeper_pts |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| George Kittle | TE | 77.7 | 7.4 | TE9 | TE5 | B | 83 | 169 |
| Travis Kelce | TE | 89.1 | 8.3 | TE10 | TE8 | B | 71 | 171 |


## Strength of schedule


_2026 season, PPR scoring. Built from 2025 defensive results — last year's defenses pricing this year's schedule. Personnel turns over, so treat this as a tiebreaker between similar players, not a reason to move anyone across tiers._


_`weeks 1-14` is the fantasy regular season and `weeks 15-17` the playoffs. Each shows a grade curved against all 32 teams (A = easiest ~10%, F = hardest ~10%) followed by that team's exact placing, counted from whichever end is closer — so 4th easiest and 2nd hardest both mean what they say. `playoff shift` says whether it gets easier or harder when it counts. Each position below is split into its 5 easiest and 5 hardest playoff schedules among the most-drafted (one row per team) — two separate tables, not one combined list, so which end you're looking at is never something you have to notice from a rank jumping mid-table._


_Both are placings, not magnitudes: three playoff games swing much wider than fourteen regular-season ones, so 4th easiest over weeks 15-17 is a bigger real edge than 4th easiest over weeks 1-14, where the whole league sits within a few points of average._


### QB


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Kirk Cousins | MIN | 6 | 132.5 | C · 16th hardest | A · 1st easiest | much easier |
| Matthew Stafford | LAR | 11 | 98.6 | D · 10th hardest | A · 2nd easiest | much easier |
| Trevor Lawrence | JAX | 7 | 79 | C · 11th easiest | A · 3rd easiest | much easier |
| Jaxson Dart | NYG | 8 | 97.4 | B · 8th easiest | A · 4th easiest | much easier |
| Tyler Shough | NO | 8 | 159.7 | C · 14th hardest | B · 7th easiest | much easier |


#### Hardest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Jalen Hurts | PHI | 10 | 58.9 | A · 1st easiest | D · 7th hardest | much harder |
| Bo Nix | DEN | 10 | 116.9 | C · 12th hardest | D · 6th hardest | much harder |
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
| Bucky Irving | TB | 10 | 43.8 | C · 12th easiest | D · 6th hardest | harder |
| Saquon Barkley | PHI | 10 | 12.1 | A · 2nd easiest | D · 4th hardest | much harder |
| Kenneth Walker III | KC | 5 | 18.3 | C · 14th easiest | F · 3rd hardest | much harder |
| Christian McCaffrey | SF | 8 | 6.4 | C · 16th easiest | F · 2nd hardest | much harder |


### WR


#### Easiest

| player | team | bye | adp | weeks 1-14 | weeks 15-17 | playoff shift |
| --- | --- | --- | --- | --- | --- | --- |
| Malik Nabers | NYG | 8 | 30 | B · 5th easiest | A · 3rd easiest | easier |
| Justin Jefferson | MIN | 6 | 13.5 | B · 9th easiest | A · 4th easiest | easier |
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
| T.J. Hockenson | MIN | 6 | 124.9 | C · 14th hardest | B · 4th easiest | much easier |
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

