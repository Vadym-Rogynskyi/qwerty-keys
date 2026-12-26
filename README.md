# Why Q Is Next to W

Your keyboard was laid out for a machine with metal arms, 150 years ago. Jam one, then see how far your fingers really travel.

**Live site:** https://vadym-rogynskyi.github.io/qwerty-keys/

![Screenshot of Why Q Is Next to W](cover.jpg)

## What it does

- Typewriter whose arms collide when you type too fast
- Finger-travel meter that compares three layouts on your own words
- Heat map of your sentence
- Story told on typed pages
- What historians agree on and what they do not

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
