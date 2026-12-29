# Study World

A cozy, game-like study app. You study inside your own illustrated study room. Every study session turns into something you can collect and decorate the room with.

**Try it:**
- **Full version (AI tutor, account saving, leaderboard):** https://claude.ai/artifact/1S95bdjdwY9JzwKZuquDzc
- **GitHub demo (saves in your browser):** https://aditipanchagnula-byte.github.io/study-world/

![The Study World study room](docs/study-room.png)

## How it works

Your study room is the home screen. Click the floor to walk your character around, or click something in the room to use it.

| In the room | What it does | What you collect |
|---|---|---|
| **Desk globe** → Study Flights | Spin the globe and pick a real flight. The flight's length is your study time. You sit in a plane seat with a tray table and real-looking weather out the window. | A **boarding pass** pinned to your wall |
| **Window** → Destination Spots | Pick a place in the world and a hideout that fits it, like a glass igloo in Finland or a café in Kyoto. | A **souvenir** from that place for the shelf under your window |
| **Library sign** → Library | A whiteboard lesson with a tutor who talks through each step out loud. You can cut in with questions by voice. | A **book** on your bookshelf |
| **Laptop** → Classes | Add your classes and exam dates. | |
| **Wardrobe** | Dress up your character. | |

Each session ends with a photo and a short reflection. Tap any boarding pass, book or souvenir later to see when you studied, how long, your breaks, your notes and the study chat.

![The souvenir shelf](docs/souvenir-shelf.png)

## Unlocks

- You start as a study **owl**. A new study animal unlocks at 25 hours (Library Cat), then every 10 hours after that: fox, bunny, raccoon, panda, hedgehog, penguin and tortoise.
- Clothes and accessories unlock at 1 hour, 5 hours, then every 5 hours up to 100 hours. Badges give extra accessories.
- A global leaderboard ranks study hours (full version).

## Features

- Breaks you can end anytime. Break time is recorded in your session results.
- Sessions and reflections save automatically, even if the page refreshes mid-session.
- Every session is time-stamped in your local time.
- Upload photos to passes, books and souvenirs, and crop them.
- A different AI study guide for each place (full version).

## Demo vs. full version

The GitHub demo runs everything that happens on your own device: the room, flights, destinations, timers, breaks, unlocks and the wardrobe. Progress is saved in your browser only.

These features use Claude and work only in the full version:
- the AI tutor and study guides
- signing in and saving to an account
- the leaderboard
- studying with friends

## Built with

A single HTML file with hand-drawn SVG scenes and plain JavaScript. It uses [D3](https://d3js.org/) and [TopoJSON](https://github.com/topojson/topojson) for the globe and [PDF.js](https://mozilla.github.io/pdf.js/) for reading uploaded notes. The map data comes from Natural Earth via [world-atlas](https://github.com/topojson/world-atlas).

Made by Aditi Panchagnula.
