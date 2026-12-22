# Benchside

**Webcam play for physical Pokémon TCG decks.** You point a phone or webcam down at your playmat, get matched with another player, and play paper Pokémon TCG over live video. Coin flips and shuffle checks use shared randomness that neither player can rig.

🔗 **Live prototype:** https://xiledshinobi.github.io/benchside/

> ⚠️ This is an early prototype. There are no accounts, moderation or age checks yet. For now, use private rooms with people you know.

---

## Features

- **Quick match.** Pairs you with another player queued for the same format (Standard, Expanded or Casual).
- **Private rooms.** Create a room and share its 4-letter code with a friend.
- **Peer-to-peer video and audio.** Streams go directly between the two players and don't pass through a server.
- **Prize and turn tracking.** Both screens stay in sync, with undo.
- **Fair coin flips.** Both players add to the randomness, and both screens show the same proof code.
- **Shuffle checks.** Either player can request one. The app makes up random pile-shuffle and cut steps that the deck owner has to do on camera.
- **Deck count requests.** Ask your opponent to count their deck face-down on camera.
- **Match recording.** Saves your opponent's video to your device, and tells them they're being recorded.
- **Game log and chat.**
- **Phone-friendly.** Lets you switch between the front and back camera, and keeps the screen awake during a match.

## How the anti-cheat works

### Commit-reveal randomness

A normal "random" button can't be trusted when one player's device generates the result. Benchside uses a **commit-reveal protocol**, so neither player controls the outcome:

1. **Player A** generates a secret random value `rA` and sends only its SHA-256 hash, `H(rA)`. This is the *commitment*.
2. **Player B** generates `rB` and sends it in the open.
3. **Player A** reveals `rA`.
4. **Player B** checks that `H(rA)` matches the commitment. If it doesn't, the result is thrown out and both players see a warning.
5. Both devices compute the result from `SHA-256(rA | rB)` and show the same **proof code**.

A can't change `rA` after seeing `rB` because it's locked in by the hash. B can't aim for a result because B never sees `rA` before sending `rB`.

### Shuffle checks

Stacking a deck only works if you know what will happen to it next. A shuffle check uses the shared randomness above to generate steps that nobody can predict:

1. Shuffle face-down on camera for 10+ seconds.
2. Deal into **5–8 piles**. The number is random.
3. Pick the piles up in a **random order**.
4. Move a **random number of cards (10–40)** from the top to the bottom.
5. Draw straight from the top on camera.

A deck stacked before the check doesn't survive steps that hadn't been decided yet.

## Tech

- A single static HTML file with no build step and no backend.
- [PeerJS](https://peerjs.com/) handles WebRTC signaling. It uses the free public PeerJS server and Google's STUN servers.
- The Web Crypto API provides SHA-256 hashing and secure random numbers.
- MediaRecorder saves match recordings and the Screen Wake Lock API keeps the screen on.

## Run it yourself

The camera and Web Crypto only work on **https** or **localhost**.

- **GitHub Pages:** Fork this repo, go to **Settings → Pages**, and deploy from the `main` branch.
- **Locally:** Run `python3 -m http.server` in the repo folder and open `http://localhost:8000`.

To test, open the site on two devices, create a private room on one, and join with the code on the other.

## Known limitations

- **Small matchmaking queue.** There are 6 slots per format on a public signaling server, so it's best-effort.
- **Strict networks may block video.** Some campus or work Wi-Fi blocks peer-to-peer connections. A TURN relay server would fix this.
- **Reports stay on your device.** There's no moderation backend yet.
- **No accounts, age checks or reputation system yet.**
- **Hidden information isn't verified.** Hands are on the honor system, the same as in person.

## Roadmap

- [ ] Backend for accounts, reports and a real matchmaking queue
- [ ] TURN server for restrictive networks
- [ ] Age verification and moderation tools
- [ ] Player reputation and match history
- [ ] Card recognition to check registered decklists
- [ ] Support for other TCGs (Lorcana, Magic, Yu-Gi-Oh!)

## Disclaimer

Benchside is a fan-made project and is **not affiliated with, endorsed by or sponsored by** Nintendo, The Pokémon Company, Creatures Inc. or GAME FREAK. Pokémon is a trademark of its respective owners. The project uses no official card images, logos or game assets, and players use their own physical cards.

## Author

Made by **Adam Kotynski** ([@XiledShinobi](https://github.com/XiledShinobi)), Information & Cybersecurity Technology student at East Carolina University.
