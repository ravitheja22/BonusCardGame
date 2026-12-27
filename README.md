# Bonus card game

A trick-taking card game for 2–8 players. Bid exactly how many tricks you'll
take and earn a **+10 bonus**. Overbid and you get **−10**. Underbid and you
keep just the tricks you took.

**Play:** https://ravitheja22.github.io/BonusCardGame/

## How to play

- One standard 52-card deck, no jokers, Ace high.
- Rounds of 1, 2, 3, … cards, up to a max based on player count
  (2–5 players → 10, 6 → 8, 7 → 7, 8 → 6). The game ends after the max round.
- After dealing, a random card from the remaining deck is flipped — its suit
  is **trump** for the round, and that card is out of play.
- Bidding starts left of the dealer and goes around; bids are visible and
  lock once made. There's no restriction on the total of all bids. You can
  bid 0 — take 0 tricks and you score 10.
- Play starts left of the dealer; the trick winner leads the next trick.
  The first lead of a round can't be trump (unless the leader has only trump).
- Follow suit if you can. If you can't, you may **cut** with trump or
  discard anything. Highest trump wins the trick, otherwise the highest
  card of the led suit.
- Scoring each round: exact bid = tricks + 10 · overbid = −10 flat ·
  underbid = tricks taken. Highest total after the last round wins;
  ties share the win.

## Modes

- **Play vs robots** — you plus AI opponents, 2–8 total seats.
- **Play with friends** — create a room, share the code or invite link,
  add robots to fill seats if you like, and start when everyone's in.
  Mixed humans + robots works. If someone disconnects mid-game, a robot
  takes over their seat.

## How multiplayer works

Peer-to-peer (PeerJS/WebRTC), host-authoritative: the host's device runs
the game and must keep the tab open. Guests send bid/play intents; the host
validates them and sends each player only their own hand. No account, no
server, nothing stored. PeerJS is inlined in `index.html` — there are no
third-party scripts, so privacy-blocking browsers can't break joining.

If a join fails, check the room code, make sure the host's tab is open and
in the foreground, and try switching networks if either side is on a VPN or
strict work/school Wi-Fi. The join error screen has a diagnostics button
that reports whether your browser can gather direct and relay candidates.

## Files

- `index.html` — the whole game, one self-contained file.
- `sw.js` + `manifest.webmanifest` + `icon.svg` — offline/PWA support.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

## Offline play (airplane mode)

Bonus is a PWA. Open it once while online (ideally **Add to Home Screen**),
and solo-vs-robots then works fully offline — settings and an in-progress
solo game are kept on the device. Friend rooms need internet; offline, the
game says so instead of hanging.

Updates: the service worker (`sw.js`) precaches the game under a cache name
stamped by `build.py` from a hash of the sources, so every push gets a fresh
cache. `index.html` is stale-while-revalidate — an online reload serves the
cached game instantly and fetches the newest build in the background, so the
next load is current. You are never stuck on a stale build for more than one
extra load.
