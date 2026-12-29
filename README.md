# The Gold Standard Roadshow - public schedule site

Public site listing upcoming roadshow buying events. Presented by Relic Collectors.

## How it stays current with nobody watching it

1. `shows.json` is the only thing that ever changes. The page reads it on every load.
2. A daily automated task reads the New Roadshow posts in the #roadshow-planning Slack channel, rebuilds `shows.json`, and pushes it here. GitHub Pages republishes automatically.
3. The page itself is the last line of defense: it hides any show whose end date has passed, any show missing a city, venue, address or dates, and any show more than 180 days out. A bad row can never render.

## Data contract (shows.json)

Each show: `slug, city, state, venue, address, start (YYYY-MM-DD), end (YYYY-MM-DD)`.
Published fields only. Never include buyer or event associate names, hotel costs, or sleeping room nights.

## Watchdog rules applied by the daily task

- Start date parses to the past by more than 30 days: assume a year typo, roll forward one year, publish, and alert.
- Show does not run Tuesday to Saturday: publish nothing for it, alert.
- Missing or partial street address: publish nothing for it, alert.
- A New Roadshow post that cannot be parsed: alert with a link to the post.
- Site list vs channel drift: alert.
- All clean: no message is sent to anyone.

## Style rule

No em dashes or en dashes anywhere in this repository: not in copy, data, code comments or commit messages.
