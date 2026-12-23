# Dummy Data Acceptance Tests

## Authentication

- Valid dummy credentials create a local signed-in session.
- Invalid credentials show an inline error without changing session state.
- Logging out hides the demo balance and restores login controls.

## Sportsbook

- Selecting an odd adds it to the bet slip.
- Removing an item updates the selection count.
- Placing a demo bet requires a signed-in session.
- Invalid, zero, and over-balance stakes are rejected.
- A valid stake reduces the dummy available balance and creates an activity item.

## Casino

- Opening a game while signed out requests the dummy login.
- Each casino card opens its matching playable local demo.
- Slot spins settle matches and update the balance.
- Blackjack supports deal, hit, stand, dealer resolution, and settlement.
- Roulette, baccarat, crash, and dice generate a visible result and ledger activity.
- A game refuses a stake above the available dummy balance.

## Local state

- Refreshing the page preserves the dummy session, balance, and activity.
- Resetting dummy data restores a $10,000 balance and removes test activity.
- No request is made to a payment, gaming, identity, or external API.
