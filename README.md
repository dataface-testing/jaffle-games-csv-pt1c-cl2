# Jaffle Games — analytics extracts

Nightly CSV extracts for Jaffle Games, a ~180-person studio shipping and
operating live-service games across an eight-title portfolio on six
storefronts (Steam, PlayStation, Xbox, Switch, iOS, Android). Revenue comes
from premium unit sales, in-app purchases, and season passes.

`data/` holds one CSV per source table; `data/README.md` is the data
dictionary. History runs 2025-08-01 to 2026-08-05.

Reports leadership keeps asking for:

- monthly active players and net revenue by title
- studio revenue by stream (premium, IAP, season pass) by month
- payer concentration (how much of IAP revenue the top players account for)
- retention by acquisition channel (organic vs paid social)
- release health: crash rate and engagement around each release

## Boards

The boards in `charts/` are published to dbt Charts Cloud:
<https://dbtcharts.com/pt1c-02cl2/jaffle-games-csv-pt1c-cl2/>
(org `pt1c-02cl2`, project `jaffle-games-csv-pt1c-cl2`). They read the CSVs in
`data/` directly, so no warehouse connection is needed. To ship a change, push to
`main`, then run `dct cloud project sync`.
