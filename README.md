# District XII.II

A calm reflection game about climate adaptation and citizen engagement, set on the real map of Budapest's District XII.

The mayor has gone on vacation and you run the district. Each of its 18 neighbourhoods has a challenge. There is no perfect solution, only "good enough" and then a bit better. The game also has a kill switch: players vote, and when enough votes are cast the game switches itself off.

**Play it:** https://&lt;user&gt;.github.io/district-xii-ii/ (best in landscape, on a phone, tablet or computer)

This is a prototype for a class presentation and playable demo, not a finished game. After the how-to-play, a postcard from the mayor stands in for the level gameplay, which is still being designed.

## Made by

Sedna Tabares and Joel Arango, MA Interaction Design, MOME (Moholy-Nagy University of Art and Design), Budapest, 2026.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The app: intro, onboarding, departure board, Settings, kill switch, credits, sound and music |
| `game.html` | The game board. The app opens it in a frame, so it must stay next to `index.html` |
| `assets/map.svg` | The Budapest map used in the intro |
| `assets/favicon.svg` | The tab icon (the yellow dot from the logo) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Plain HTML, CSS and JavaScript, with no framework and no build step. All sound and music is generated in the browser, so there are no audio files.

## Run it on your computer

Open a terminal in this folder and run:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. Double-clicking `index.html` mostly works too, but the Adobe fonts only load from an address allowed in the Adobe Fonts web project, so you will see the free fallback fonts.

## Privacy

Nothing is collected or sent anywhere. Settings, the vote and the scores are saved only in the browser on your device (keys starting with `d12.`). Clearing the site's data resets them.
