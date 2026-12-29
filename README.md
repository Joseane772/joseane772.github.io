# joseane772.github.io

Source of my personal portfolio site, live at **https://joseane772.github.io/**.

It brings together my projects, experience, skills and coursework from the University of Aveiro (BSc in Computer and Informatics Engineering, MSc in Computer and Telematics Engineering).

## What is on the site

- **About**: who I am and what I am looking for.
- **Experience**: my MSc dissertation on 5G network orchestration, the Deloitte Tech Experience programme and the Sky Careers technical assessment.
- **Projects**: cards linking to the repositories on this account, with live demos where they exist (City Builder, Mão Solidária).
- **Now**: a small board of what I am working on, what is next and what is done. Cards can be dragged between columns and filtered by area.
- **Skills** and **Education**, including the full coursework grouped by theme.
- A downloadable CV in [`assets/`](assets/).

## How it is built

Plain HTML, CSS and JavaScript, with no framework and no build step.

| File | What it holds |
| --- | --- |
| `index.html` | All the content and sections |
| `style.css` | Layout, type and colours |
| `script.js` | Scroll reveals (IntersectionObserver), the tilt effect on cards and the Now board (drag and drop, filters) |
| `assets/` | The downloadable CV |

Animations are switched off when the visitor's system asks for reduced motion (`prefers-reduced-motion`).

To update the Now board, edit the `boardItems` list at the top of the board section in `script.js`. Each card has a `status` of `todo`, `doing` or `done`.

## Run it locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch. Pushing to `main` updates the live site.
