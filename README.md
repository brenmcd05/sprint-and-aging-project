# Sprint Speed and Aging

## Question
How does MLB sprint speed change with age, and does it differ by position?

## Data
Baseball Savant sprint speed leaderboards, 2021-2026 (3,441 player-seasons).

## Method
- Used SQL (SQLite) to match each player's season with his next one
- Kept pairs with at least 30 competitive runs in both seasons
- Averaged the year-to-year change by age, for ages with 20 or more players
- Added up the yearly changes to build an aging curve
- Compared catchers, infielders and outfielders, with rough 95% intervals

## Findings
- Players lost speed at every age from 21 to 35, about 0.15 ft/sec per year
- The curve falls about 2.3 ft/sec from age 21 to 36
- All position groups declined, and the intervals overlap, so the data shows no clear difference between them

![Aging curve](aging_curve.png)

## Limitations
- Players who decline sharply may lose playing time and drop out of the data, so true aging could be steeper
- Some ages have small samples, such as 21 and 35
- Players appear more than once, so the intervals are approximate
- Designated hitters are excluded from the position comparison

## Files
- `Sprint speed and aging.ipynb`: full analysis, including the SQL queries

## Next steps
Add earlier seasons and fit a mixed-effects model with a baseline for each player.
