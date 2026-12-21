# Land Baron

A property-trading board game in a single HTML file. Roll dice around a square board, buy streets, collect rent, build houses and hotels, bid in auctions, and trade deeds until everyone else goes bankrupt. You can play against computer opponents, pass one device between friends, or host an online room.

The city, the street names and all the card text are original. The mechanics follow the classic property-trading game.

---

## Contents

1. [Quick start](#quick-start)
2. [Files](#files)
3. [Game modes](#game-modes)
4. [How to play](#how-to-play)
5. [House rules](#house-rules)
6. [The board](#the-board)
7. [Cards](#cards)
8. [Using the interface](#using-the-interface)
9. [Keyboard shortcuts](#keyboard-shortcuts)
10. [Computer players](#computer-players)
11. [Saving and resuming](#saving-and-resuming)
12. [Online play](#online-play)
13. [Accessibility](#accessibility)
14. [Code layout](#code-layout)
15. [Testing the rules in Node](#testing-the-rules-in-node)
16. [Compatibility and limits](#compatibility-and-limits)
17. [Troubleshooting](#troubleshooting)

---

## Quick start

1. Double-click `Land-Baron.html` to open it in any modern browser (Chrome, Edge, Firefox or Safari).
2. Type your name, pick a piece and a color.
3. Press **Play vs computer** to start straight away against three computer players, or **Pass & play** to set up a table yourself.
4. Press **Space** (or the gold button) to roll.

You don't need to install anything. Everything except online play works offline. The Archivo font loads from Google Fonts when you're online, and the page falls back to your system font when you're not.

---

## Files

| File | What it is |
|---|---|
| `Land-Baron.html` | The game: markup, styles, rules engine, computer players and UI in one file. |
| `Land-Baron.before-ui.html` | Backup taken just before the UI/UX overhaul. It has the same rules with the older interface. |
| `Land-Baron.original.html` | The first version, from before the rules rebuild. |
| `README.md` | This document. |

---

## Game modes

| Mode | Start it with | Who plays |
|---|---|---|
| **Play vs computer** | Home screen, gold button | You against three computer players. Starts immediately with default rules. |
| **Pass & play** | Home screen | Several people take turns on one device. Add players and/or computers in the lobby (2–6 seats). |
| **Host online** | Home screen | You host a room with a 6-character code. Friends join from their own device; empty seats can be filled with computers. |
| **Join** | Home screen, enter a room code | Join a friend's online room. |

The lobby shows each seat and the house rules. In pass & play you can add more people with their own piece and color. You can add a computer player to any seat and remove any seat except the host's.

---

## How to play

### Goal
Be the last player who isn't bankrupt. With a time limit, the richest player by net worth wins when time runs out.

### A turn
1. **Roll** two dice and move clockwise.
2. **Doubles** let you roll again. Three doubles in a row send you straight to detention.
3. **Resolve the space** you land on (see below).
4. **Manage**: build, sell, mortgage, redeem or trade.
5. **End your turn.**

### Landing on a space
- **Unowned deed:** buy it at the list price. If you don't, it goes to auction (when auctions are on) and everyone can bid.
- **Someone else's deed:** pay them rent. Mortgaged deeds charge no rent.
- **Your own deed:** nothing happens.
- **Tax:** pay the amount shown to the city.
- **Fortune / Community Fund:** draw a card and follow it.
- **Go to Detention:** go straight to detention. You don't pass Gate of Dawn or collect $200.
- **Civic Plaza / Parking:** a free rest stop, unless the Parking jackpot rule is on.

### Gate of Dawn
Collect **$200** each time you pass or land on it. With the *Double on Gate* rule, landing exactly on it pays $400.

### Rent
| Deed | Rent |
|---|---|
| Street, no set | Base rent from the deed card |
| Street, full color set, no buildings | Double the base rent |
| Street with 1–4 houses or a hotel | The amount on the deed card for that level |
| Terminals | $25 / $50 / $100 / $200 when the owner has 1 / 2 / 3 / 4 terminals |
| Utilities | 4× the dice roll, or 10× if one player owns both |

### Building
- You must own **every street in a color set** before you can build on it.
- Build **evenly**: each street in the set needs one house before any gets a second.
- Four houses become a **hotel** when you build again.
- The bank has only **32 houses and 12 hotels**. The side panel shows how many are left.
- You can't build on a set while any of its streets is mortgaged.
- You build on your own turn, before or after rolling.

### Selling and mortgaging
- **Sell buildings** back for half their cost, evenly (most developed street first).
- **Mortgage** a deed for half its price. To mortgage a street, first sell the buildings on its set.
- **Redeem** a mortgage for the mortgage value plus 10%.

### Debts and bankruptcy
When you owe more than you have, the game pauses on a debt panel:
- **Raise and pay**: auto-raise mortgages your least valuable deeds first, then sells buildings from the cheapest sets, until the debt is covered.
- **Choose what to sell**: opens your properties so you decide yourself.
- **Declare bankruptcy**: only possible when selling everything still wouldn't cover the debt. If you owe a player, they take all your cash, deeds and release cards. If you owe the city, your deeds go up for auction.

### Detention
While detained you can:
- roll for doubles (if you roll doubles, you're out and you move by that roll),
- pay $50 bail before rolling, or
- use a release card.

After three missed rolls you pay $50 and move. You still collect rent while detained.

### Auctions
- Everyone with enough cash bids at once. Bidding opens at $10.
- Each bid resets the timer to at least 8 seconds. When the timer runs out, the highest bid wins.
- **Pass** to drop out. Once you lead, you can't pass.

### Trading
- Trade deeds, cash and release cards with any player between moves, including computer players.
- Deeds in a set with buildings can't be traded; sell the buildings first.
- Offers stay open until they're accepted, rejected, withdrawn or no longer valid. You can **counter** an offer.

---

## House rules

Set these in the lobby (host only):

| Setting | Default | Effect |
|---|---|---|
| Starting cash | $1,500 | Anywhere from $100 to $100,000. |
| Time limit | None | 30, 60 or 90 minutes. When time runs out, the richest player by net worth wins. |
| Auctions | On | Deeds nobody buys go to auction. When off, an unbought deed stays with the city. |
| Quick start | Off | Each player is dealt two random streets at list price before the first roll. |
| Parking jackpot | Off | Taxes, fees and bail collect in a pot that the next player to land on Civic Plaza wins. |
| Double on Gate | Off | Landing exactly on Gate of Dawn pays $400 instead of $200. |

**Net worth** = cash + deed value (half if mortgaged) + what the buildings cost.

---

## The board

40 spaces: 22 streets in 8 color sets, 4 terminals, 2 utilities, 3 Fortune and 3 Community Fund spaces, 2 taxes and 4 corners.

| Set | Streets | Price | House cost |
|---|---|---|---|
| Copper | Copper Row, Foundry Lane | $60 | $50 |
| Harbor | Harbor Walk, Tide Court, Mariner Square | $100–120 | $50 |
| Gallery | Gallery Street, Mosaic Terrace, Velvet Quarter | $140–160 | $100 |
| Citrus | Citrus Market, Saffron Court, Sunset Arcade | $180–200 | $100 |
| Ember | Ember Avenue, Brickworks, Crimson Heights | $220–240 | $150 |
| Golden | Golden Gardens, Amber Hills, Solstice Park | $260–280 | $150 |
| Fern | Fern District, Juniper Grove, Evergreen Point | $300–320 | $200 |
| Crown | Azure Towers, Crown Summit | $350–400 | $200 |

| Other spaces | |
|---|---|
| Terminals | North, East, South and West Terminal, $200 each |
| Utilities | Waterworks and Power Grid, $150 each |
| Taxes | City Tax $200, Luxury Tax $100 |
| Corners | Gate of Dawn (start), Detention / Visiting, Civic Plaza / Parking, Go to Detention |

---

## Cards

Each deck has 16 cards, shuffled at the start and reshuffled when it runs out.

- **Fortune**: mostly movement. Advance to a named space, go to the nearest terminal (pay double rent) or utility (pay 10× a fresh roll), go back three spaces, small payments and rewards, repairs ($25 a house, $100 a hotel), pay each rival $50, a release card, or go to detention.
- **Community Fund**: mostly money. Grants, refunds, fees, collect $10 from each rival, repairs ($40 a house, $115 a hotel), a release card, go to detention, or a trip to Gate of Dawn or Golden Gardens.

You keep a release card until you use it or trade it.

---

## Using the interface

### Home screen
- A dawn skyline in the board's set colors sits beside the start form.
- **Piece** and **Color** are visual pickers. Your choice is remembered next time.
- **Continue last game** appears when there's an autosave, showing the players and how long ago it was saved.
- **Load a save file** opens a `.json` save made with the Save button.

### Game screen (desktop)
- **Board** on the left, sized to fit the window height, so the whole board is always visible.
- **Side panel** on the right: players in turn order, bank stock, your buttons, trade offers and the activity log.
- **Top bar**: game mode, Rules, Sound, **Fast bots**, Save and Leave.

### Reading the board
- **Color bands** sit on each street's inner edge, facing the center, as on a real board. Houses (green) and hotels (red) sit in the band. A **★** marks a set that has a single owner.
- **Owned spaces** are tinted in the owner's color with a strip on the outer edge. The tag shows the rent someone would pay right now.
- **Mortgaged** spaces are greyed out and hatched.
- **Pieces** stand just inside the track, beside their space, so they never cover a name. They slide space by space as they move. A ring marks the current player's space, and the space they land on pulses.
- **Money changes** float up from a piece: green for money in, red for money out.
- Click any space for its full deed, owner, current rent and who's standing there.

### Center panel
- The current player with their cash, the dice with their total, and a **Doubles** tag.
- The action for this moment: roll, buy or auction, card, auction bidding, debt, or end turn.
- The three latest events, each dotted in the color of the player involved.
- A **Your turn** banner appears when play passes to a player on this device.

### Side panel
- **Player cards**: piece, name, cash (with a short-lived +/− change), status (Playing now, Thinking…, In detention, Bankrupt), a net-worth bar against the leader, and a **property strip**. The strip shows each set the player has a foothold in: filled squares are owned, outlined ones aren't. A number shows houses, **H** a hotel, hatching a mortgage, and a gold outline a complete set. Click a square to open that deed.
- **Manage properties**: your deeds grouped by set, with build, sell, mortgage and redeem buttons, plus **Build on whole set**.
- **Trade**: propose deals. Open offers appear as cards with Accept, Reject, Counter and Withdraw.

### Phones and narrow windows (under 900px)
- The board spans the full width.
- The controls (deed card, buttons, auction, debt) move to a **bottom bar** that stays on screen while you scroll down to the players and log.
- The top bar shrinks to icons.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| **Space** / **Enter** | Roll, confirm a card, pay a debt, end your turn (whatever the gold button does) |
| **B** | Buy the deed you landed on |
| **A** | Send it to auction (or pass, when auctions are off) |
| **Esc** | Close a dialog |
| **Tab** / arrow keys | Move between controls; arrow keys change the piece and color pickers |

Shortcuts don't fire while you're typing in a field or while a dialog is open.

---

## Computer players

Computer players think like real players and act through the same rules as people:

- **Buying**: they keep a cash reserve sized to the most dangerous rent on the board, and pay more for deeds that complete or block a set.
- **Auctions**: each sets a private limit based on the deed's value to them, with some randomness, then bids in steps.
- **Building**: they redeem mortgages on their sets first, then build evenly when they can afford it above their reserve.
- **Trading**: they look for deals that complete one of their sets, prefer swaps that also help the other side, and add cash to make it fair. They accept offers only when the deal scores well for them, and they won't hand you a full set cheaply.
- **Detention**: early in the game they pay to get out; late in the game they stay in and keep collecting rent.
- **Debts**: they auto-raise when they can, and go bankrupt only when they must.

**Fast bots** (top bar) runs computer turns 2.5× faster. It doesn't speed up the game clock, auctions or your own moves. The setting is remembered.

---

## Saving and resuming

- **Autosave**: games on this device (pass & play, vs computer, and the host side of an online game) save to the browser's local storage at most once a second. **Continue last game** on the home screen brings it back. A finished game clears the autosave.
- **Save button**: downloads a `land-baron-save.json` file you can load on any device with **Load a save file**.
- **Online saves**: when you load a save from an online game, you can reopen the same room so friends can rejoin, or continue with everyone's turns on this device.
- Leaving a game from the top bar keeps the autosave.

---

## Online play

- Online play is peer-to-peer over WebRTC using [PeerJS](https://peerjs.com/) (loaded from unpkg). The host's browser runs the game; other players send their moves to it.
- The host shares the 6-character room code (or an invite link when the file is served from a web address).
- Players who drop out can rejoin from the same browser with the same name. While someone is disconnected the game pauses, and the host can let a computer take over their seat.
- The table chat shows in the side panel during online games.
- Online play needs an internet connection on every device. The host's tab must stay open.
- Inside the Claude artifact viewer, online play and the Save button are hidden, because the sandbox blocks WebRTC and downloads.

---

## Accessibility

- Every control can be reached and used by keyboard, with a visible focus ring.
- Board spaces have spoken labels that include owner, buildings and rent.
- A hidden live region reads out each new event from the activity log.
- Dialogs move focus into themselves and return it where it was when they close.
- Touch targets are at least 44px on narrow screens.
- With **Reduce motion** turned on in your operating system, sliding, dice tumbling, floats and banners are switched off.

---

## Code layout

Everything is in `Land-Baron.html`, in this order:

1. **`<style>`**: the visual system (dark teal page, dawn-gold accent, cream board). The board uses container-query units (`cqw`) so it scales with its own size.
2. **Markup**: header, home screen, lobby, game layout (`#board`, `#side`, `#dock`), modal, toast, screen-reader live region.
3. **Rules engine** (between `/*RULES-BEGIN*/` and `/*RULES-END*/`): board data, cards, state, a seeded random number generator, every rule, and the computer players. It has **no DOM access**. The only entry points are:
   - `action(state, playerId, {type, ...})`: validates and applies one move; throws an error with a readable message if the move isn't allowed.
   - `tick(state, ms)`: advances rolling, movement, auctions and the clock.
   - `botStep(state, ms)`: lets computer players decide and act.
4. **App and network**: game creation, PeerJS host and client, broadcasting a public view of the state.
5. **Storage**: autosave, save files, migration of older saves.
6. **Sound**: small Web Audio tones.
7. **UI**: icons and piece art (`ICONS`, `TOKEN_ART`), lobby, board tiles, the pieces layer (`placePieces`), center panel (`centerParts`), side panel, effects, modals, keyboard handling.
8. **Start-up**: pickers, skyline, the 110ms game loop.

Rendering is a plain function of state: `broadcast()` copies the public state to `V` and calls `render()`, which updates only the tiles and panels that changed.

Pieces are stored as the emoji in `TOKENS` (🚗 🎩 🐕 🚢 🎸 🚀) so saves and online peers stay compatible. The UI draws each one as an SVG piece.

---

## Testing the rules in Node

The rules block has no DOM access, so Node can load it and play bot-only games:

```js
// sim.mjs: run with  node sim.mjs Land-Baron.html
import { readFileSync } from 'node:fs';
import vm from 'node:vm';
const src = readFileSync(process.argv[2], 'utf8');
const rules = src.slice(src.indexOf('/*RULES-BEGIN*/'), src.indexOf('/*RULES-END*/'));
const ctx = vm.createContext({ crypto: globalThis.crypto, console });
vm.runInContext(rules + '\nthis.api={newState,seatBot,start,tick,botStep,live,net};', ctx);
const { newState, seatBot, start, tick, botStep, live } = ctx.api;
for (let g = 0; g < 20; g++) {
  const s = newState();
  for (let k = 0; k < 4; k++) seatBot(s);
  start(s);
  let t = 0;
  while (s.stage === 'game' && t++ < 400000) { tick(s, 110); botStep(s, 110); }
  console.log('game', g, s.stage, 'turns', s.turns, 'left', live(s).map(p => p.name).join(', '));
}
```

The rules must stay between the two markers, with no DOM or `window` references, so this harness keeps working.

---

## Compatibility and limits

- Works in current Chrome, Edge, Firefox and Safari (desktop and mobile). It uses CSS container queries, `color-mix()` and `dvh` units, so very old browsers may show a rougher layout.
- 2–6 players per game.
- Autosave uses `localStorage`. Private windows, or browsers with storage disabled, won't keep games between visits; use the Save button instead.
- Online play needs internet and depends on the public PeerJS server.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Online play is unavailable" | You're offline, or PeerJS couldn't load. Use Play vs computer or Pass & play. |
| "Room was not found" | Check the code; the host must keep the game open. |
| A friend can't rejoin with their name | They must rejoin from the same browser they first joined from. Otherwise they need a new name. |
| The game is paused | Someone disconnected. Wait for them, or (as host) let a computer play for them. |
| Computer turns feel slow | Turn on **Fast bots** in the top bar. |
| No "Continue last game" button | The autosave was cleared (finished game or cleared browser data), or the browser blocks storage. |
| Buttons look plain or the font changes | You're offline and Archivo couldn't load. The game falls back to the system font and works the same. |
