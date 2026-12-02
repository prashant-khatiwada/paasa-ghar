# Paasa Ghar

Paasa Ghar is a two-player race game for the browser. Two players race their pieces round a cross-shaped cloth board and into the centre. The game uses the Rang and Bajrang rules, with cowrie shell or stick dice.

## Play

Open the GitHub Pages link for this repository, or open `index.html` in a modern browser. Everything runs in the page, so no server is needed. Online play needs an internet connection. https://prashant-khatiwada.github.io/paasa-ghar/

On the menu, choose:

1. **Dice:** Cowrie shells or Stick dice. Stick dice is the default.
2. **How to play:**
   - **Play vs Computer.** You play against the computer.
   - **Two players, one screen.** Both players share one device. Turn swing turns the view to the player whose turn it is. You can switch it off.
   - **Host online game.** Share the room code that appears.
   - **Read the rules.** The rules window lists every rule.
3. **Join an online room.** Enter a room code to play or watch.

## Rang and Bajrang

- Each player has eight pieces: four big Rang (R1 to R4) and four small Bajrang (B1 to B4).
- The pieces form a line in base. Only the piece at the front of the line can come out.
- Rang go home before Bajrang.
- Rang and Bajrang never share a square.
- A captured piece goes to the back of its line and must travel the whole track again.
- The first player with all eight pieces in the centre wins.

## Online play

- Players connect directly through WebRTC. A public PeerJS signalling server (`0.peerjs.com`) helps the two browsers find each other.
- The first guest plays as Crimson. Up to four more browsers can watch with the same room code. Viewers can see the game but cannot move.
- The host's browser runs the rules. If the host closes the tab or the phone sleeps, the game stops for everyone.
- Some networks block direct connections, including some office, school and mobile networks. On those networks the game cannot connect. A TURN relay server would fix this. This version does not include one.
- If a connection drops, rejoin with the same room code.

## Browser support

Tested in Chrome, in desktop-size and phone-size windows. Not yet tested on real phones or on iOS Safari. Vibration works only on Android.

## Files

- `index.html`: the whole game in one file. Three.js and PeerJS are included.
- `LICENSE`: MIT license for the game.
- `THIRD_PARTY_NOTICES.txt`: licenses for the bundled libraries.

## Credits

Built with [three.js](https://threejs.org) and [PeerJS](https://peerjs.com). Their licenses are in `THIRD_PARTY_NOTICES.txt`.

## License

Released under the MIT License. See `LICENSE`.
