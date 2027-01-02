# Esports Tournament Hub

A browser-based tournament manager by [Digdarsak Panda](https://github.com/digdarsak). It takes a roster from registration through a live points auction to a Valorant bracket or BGMI standings.

[Explore the hub](https://digdarsak.github.io/esports-tournament-hub/) · [Follow the BGMI demo](https://digdarsak.github.io/esports-tournament-hub/demo-preview.html)

![Esports Tournament Hub](identity/arena.webp)

## Try it without an account

- **Valorant** — open How it works and pick two semifinal winners, then a champion. Change a semifinal pick and the final resets because one of its teams has changed. The sample uses the tournament bracket engine and keeps decisions in memory.
- **BGMI** — walk through a fictional event with 33 players, eight squads and three matches. The walkthrough replays captured test states. It never sends live bids.
- **Hosting** is currently private. Participants use event links shared by the organiser.

## Design and engineering

| Problem | Implementation |
| --- | --- |
| Keep the projected auction clock consistent | A Firestore listener receives the lot deadline. Each display calculates the countdown locally, avoiding a database write on every tick. |
| Handle delayed profile loads | The bid and clock can render before player details. The screen ignores callbacks from earlier player subscriptions. |
| Advance a tournament | Match inputs come from seeded slots or the winners and losers of previous matches. The engine supports byes, upper and lower brackets, map vetoes and best-of-three or best-of-five series. |
| Publish results quickly | The BGMI standings and the portrait PNG share one scoring function. Canvas draws a 1080 × 1350 image with local fonts and uploaded logos. |

## Hosting

The live pages are in the [esports-tournament-hub folder](https://github.com/digdarsak/digdarsak.github.io/tree/main/esports-tournament-hub) on the account site. This project still serves the shared artwork, map images, poster fonts and walkthrough data. Keep its Pages deployment enabled so existing links redirect and those files remain available. Free Fire is listed as coming soon.

## Running and testing

Serve the project directory with a local HTTP server such as `python3 -m http.server 8000` and open `http://localhost:8000/`. The public walkthrough is available at `/demo-preview.html`.

The checked-in frontend points to the live project. Use a separate Firebase project or emulator for integration tests. Configure Firebase Authentication and Firestore in both entry points before making test writes. Access must be enforced by Firestore rules. Client-side button visibility is only a usability measure.

The organiser's browser processes bids and closes lots, so keep it online and the auction tab open. Test on separate devices before running an event. The demo does not measure network latency.

## Credits

Built by Digdarsak Panda (IKARIX). Independent community project, unaffiliated with Riot Games or KRAFTON. Game names and third-party artwork belong to their respective owners. The original landing illustrations are AI-generated. Font licences are included in `poster-fonts/`.
