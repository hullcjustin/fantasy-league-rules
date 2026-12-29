---
template: home.html
title: Home
hero_kicker: Welcome to the official rulebook
hero_title: Contenders & Pretenders
# Past winners and losers (managers' first names), shown in the banner.
# "year" is optional. First names only: the site is public.
honors:
  - title: League champions
    style: gold
    teams:
      - name: Garrison
        year: 2026
      - name: Alex
        year: 2025
      - name: Jonah
        year: 2024
  - title: Toilet Bowl losers
    style: bowl
    teams:
      - name: Mason
        year: 2026
      - name: Zack
        year: 2025
      - name: David A.
        year: 2024
# The brackets. Add a score to each team as results come in, and set
# "advances: true" on the team that moves on (in the Toilet Bowl, the loser).
# Then put that team's name in the final.
# Once the final is set, list its two teams under "finalists" and the home
# page shows only that game.
bracket_when: Final · Week 16
brackets:
  - name: The Playoffs
    style: gold
    rule: Win and you play for the title
    semis:
      - - name: PJ 3000
          crest: PJ
          record: 22-4
          score: "142.5"
          advances: true
        - name: Cincinnati Chuds
          crest: CC
          record: 16-10
          score: "127.3"
      - - name: Watson, We Have A Problem
          crest: W
          record: 14-12
          score: "126.5"
        - name: Taylor Trash
          crest: TT
          record: 15-12
          score: "161.9"
          advances: true
    final_name: Championship
    final_week: Week 16
    final:
      - name: PJ 3000
      - name: Taylor Trash
    finalists:
      - name: Taylor Trash
        crest: TT
        record: 17-12
        score: "125.7"
        advances: true
      - name: PJ 3000
        crest: PJ
        record: 23-5
        score: "124.7"
    note: "Taylor Trash are the 2026 champions! The Lions defense scored exactly the 10 points they needed on Monday night."
  - name: The Toilet Bowl
    style: bowl
    rule: Lose and you keep going
    semis:
      - - name: The Pittsy Party
          crest: PP
          record: 12-16
          score: "100.5"
          advances: true
        - name: "#2 A-hole"
          crest: "#2"
          record: 6-20
          score: "113.3"
      - - name: Now Here's a Guy
          crest: NG
          record: 12-16
          score: "131.6"
        - name: Hallin Gibblets
          crest: HG
          record: 11-17
          score: "98.3"
          advances: true
    final_name: Toilet Bowl final
    final_week: Week 16
    final:
      - name: The Pittsy Party
      - name: Hallin Gibblets
    finalists:
      - name: Hallin Gibblets
        crest: HG
        record: 11-19
        score: "98.5"
        advances: true
      - name: The Pittsy Party
        crest: PP
        record: 13-17
        score: "129.3"
    note: Hallin Gibblets are the 2026 Toilet Bowl loser.
hide:
  - navigation
  - toc
---

<div class="cp-cols" markdown>

<div class="cp-col" markdown>

## League *standings*

| AFC | Record |
|---|---:|
| Taylor Trash | 17-12-0 |
| Watson, We Have A Problem | 14-13-0 |
| The Pittsy Party | 13-17-0 |
| Hallin Gibblets | 11-19-0 |
| #2 A-hole | 7-20-0 |

| NFC | Record |
|---|---:|
| PJ 3000 | 23-5-0 |
| Cincinnati Chuds | 16-11-0 |
| THE Mac Daddy | 15-12-0 |
| Now Here's a Guy | 13-16-0 |
| The Jerry-Go-Round | 12-16-0 |

Final 2026 standings.
{ .cp-note }

[Weekly highs and lows](league/weekly-scores.md){ .cp-more }

[All-time standings](league/champions.md#all-time-standings){ .cp-more }

</div>

<div class="cp-col cp-feed" markdown>

## The *rulebook*

- :material-clipboard-list-outline: **[League Basics](rules/basics.md)**  
  How the league is set up and how rules change
- :material-scoreboard-outline: **[Scoring](rules/scoring.md)**  
  Points for offense, kicking and defense
- :material-football-helmet: **[Rosters](rules/rosters.md)**  
  Starting spots, bench and lineup locks
- :material-account-group-outline: **[Draft](rules/draft.md)**  
  Date, format and time per pick
- :material-swap-horizontal: **[Waivers & Trades](rules/waivers-trades.md)**  
  Bidding, deadlines and trade approval
- :material-tournament: **[Playoffs](rules/playoffs.md)**  
  The play-in, bracket and Toilet Bowl
- :material-cash-multiple: **[Dues & Payouts](rules/dues-payouts.md)**  
  What it costs and what you can win (not filled in yet)
- :material-whistle-outline: **[Conduct](rules/conduct.md)**  
  Fair play, penalties and disputes (not filled in yet)

</div>

<div class="cp-col" markdown>

## Season *calendar*

| 2026 | Event |
|---|---|
| Aug 31 | [Draft](rules/draft.md) |
| Oct 31 | [Trade deadline](rules/waivers-trades.md#trades) |
| Week 13 | Regular season ends |
| Week 14 | [Play-in game](rules/playoffs.md#play-in-game) |
| Week 15 | Semifinals |
| Week 16 | Championship |

## Rule *changes*

**2026:** The regular season now ends in Week 13, and Week 14 is a play-in game for the last playoff spot.

[All rule changes](league/rule-changes.md){ .cp-more }

</div>

</div>
