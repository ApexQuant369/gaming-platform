# Demo Guide

## Player experience

Open `apps/player-web/dist/index.html` in a modern browser. The navigation, category filters, game-launch feedback, account dialogs, responsible-play controls, and bet slip are interactive.

### Dummy account

- Email: `demo@apexplay.test`
- Password: `Demo123!`
- Starting balance: `$10,000.00` in local demo funds

### Suggested test flow

1. Log in with the dummy account.
2. Open Sportsbook and add one or more prices to the bet slip.
3. Enter a demo stake and place the simulated bet.
4. Select the account balance to inspect the updated balance and local activity history.
5. Open a casino game to record a sandbox game session.
6. Use **Reset dummy data** to restore the starting state.

### Playable casino demos

- Neon Fortune, Temple Vault, and Wild Buffalo: three-reel slots
- Blackjack Noir: deal, hit, stand, dealer play, and settlement
- Roulette Royale: red/black selection and animated wheel result
- Baccarat Studio: simplified player/banker round
- Turbo Crash: rising multiplier with manual cash-out
- Golden Dice: under/over-seven prediction

Each round uses local simulated results, updates the shared dummy balance, and writes an activity record. The random results are intentionally not certified for real wagering.

## Operations experience

Open `apps/admin-web/dist/index.html` in a modern browser. Use the left navigation to review representative player, ledger, risk, provider, report, and audit workflows.

## Presentation notes

- All names, events, odds, balances, activity, and operational records are synthetic.
- No registration, wager, deposit, withdrawal, or real-money transaction is performed.
- Provider launch actions intentionally stop at the sandbox boundary.
- Dummy state is stored only in the current browser and can be reset from the account dialog.
- The operator must supply final branding and approved legal, promotional, privacy, and responsible-gaming content.
