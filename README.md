# Splai Dance Hall — The Road to Official Dancer

A browser-based English-learning graphic adventure for Year 6, built with plain HTML, CSS and JavaScript. Designed for GitHub Pages.

## Run locally

Open `index.html` in a modern browser. No build step or dependencies are required. Google Fonts are loaded online; the game itself works without a build tool.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `splai-dance-hall`.
2. Upload `index.html`, `style.css`, `app.js` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages section.

## Current MVP features

- English-language game interface (British English).
- Customisable dancer avatar: stage name, hair, top and trainers.
- Six career ranks and XP progression.
- Academy hub with Reception and Main Studio locations.
- Point-and-click objects with discovery clues.
- Adaptive question selection using learner skill history and current progression.
- Four English skill areas: grammar, vocabulary, communication and reading.
- Individual progress and a local crew XP counter.
- Progress saved in browser `localStorage`.
- Responsive layout for desktop, laptop and tablet.

## Important limitations of this first version

- `localStorage` is local to one browser profile and device. It does not synchronise student progress between devices.
- The crew score is a local demonstration counter, not a live class leaderboard. A shared class leaderboard needs a backend (for example, Firebase or Supabase) and a teacher-controlled class code.
- The current game uses a starter question bank and a simple adaptive selection rule. It is not yet a full assessment engine.
- Music/audio playback, voiced dialogue, animated scene navigation, extra rooms and the final audition are planned for later iterations.

## Project structure

```text
splai-dance-hall/
├── index.html   # Screens and game interface
├── style.css    # Visual design and responsive layout
├── app.js       # Game state, questions, progression and interactions
└── README.md    # Setup and publishing instructions
```

## Privacy

The game does not send student names or progress to a server. The stage name and game data are stored only in the browser's local storage. For classroom use, consider using nicknames rather than full names. Clearing browser data or switching devices may remove or hide local progress.


## Visual assets – first art pass

The `assets/` folder now contains the illustrated Reception background and six individual character concept crops (Alex, Jay, Mia, Leo, Sam and DJ Max), plus the original character-sheet reference. The Reception screen uses `assets/reception-background.png`, and Sam appears in the Reception dialogue card. These are first-pass concept assets; character crops retain the sheet background and should be refined into transparent sprites before final animation.
