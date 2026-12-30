# Tycoons & Thieves: TV test

A test version of [Tycoons & Thieves](https://geekshel.github.io/tycoons-and-thieves/), the property board game with crime cards, with the board on a TV. It has its own saves and its own copy on each device, apart from the finished game.

Created by ShelGeek. Free to play, no account, no ads, and nothing is sent anywhere.

- **The TV** shows the board, the dice, the moves, the crime scenes and the sound, every player's cash and whose turn it is. It has no seat, keeps no save, and never gets anyone's secret cards.
- **Each phone** shows its own player's money, land, secret cards and buttons.

## Play
1. Open this page once with internet on the TV's own browser and on every phone. Wait until it says it opens without internet.
2. Put them all on the same Wi-Fi. From here on it needs no internet. On Android 17 or newer, allow Nearby devices for the browser on each phone.
3. On one phone: New game, On several phones, then "Show the board on a TV", and scan the code on the TV.
4. The other phones tap Join a game, and scan with the first phone.

`?tv` after the address makes any browser the board, and `?phone` makes a TV's browser a phone.

## How the TV links
The TV shows one code. The phone reads it and then "knocks" on the TV over the home network, in a pattern that carries the phone's answer, so nothing has to be typed or scanned on the TV (`js/net/knock.js`, `js/net/tvlink.js`). After that it is an ordinary direct link between two browsers (WebRTC), with no server.

The host's phone runs the rules. It waits until the TV has shown a move before the next one. If the TV goes away, the game goes on and each phone can show the board itself.

## The picture
`js/three/gfx.js` has three levels for a TV: best, light and lighter. When the page opens it draws the board a few times, measures the speed and picks one. If it is still too slow, the flat board takes over. Menu on the TV shows the real speed and lets you choose.

## Making a new version
Change the files, run `node tools/release.mjs 0.2.1` with the new version number, and commit.

## Credits and licences
See [CREDITS.md](CREDITS.md).
