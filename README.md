# NSE Explosive Move Radar

Public, static dashboard for the private NSE cash-equity scanner.

- BUY and SELL candidates
- WATCH, PREPARE and ENTRY stages
- Search, direction/stage filters and sorting
- Refreshes published JSON data every 30 seconds

## Privacy boundary

The scanner engine, credentials, Telegram bot token/chat ID and private research code remain in the private repository. This public repository is intended to contain only the dashboard and published signal snapshots.

## Data status

The dashboard expects `data/latest.json`. Live publishing from the private scanner is not yet connected. Do not treat an empty dashboard as a no-signal result.

## Enable GitHub Pages

The Pages workflow deploys this repository using GitHub Actions. In Settings → Pages, choose **GitHub Actions** as the build and deployment source.

## Data limitations

Yahoo Finance/yfinance is unofficial and may be delayed, throttled or incomplete. GitHub Actions scheduling is best-effort, not guaranteed real-time. Signal levels are references, not trade instructions.
