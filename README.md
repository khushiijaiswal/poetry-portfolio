# Khushi Jaiswal | Poetry Portfolio

A personal poetry portfolio website, built with plain HTML, CSS and JavaScript (no frameworks, no build step).

**Live site:** add your GitHub Pages link here

## Features
- Poem list with large editorial titles, the first line of each poem and reading time
- Full-screen reading mode with a scroll progress bar
- Previous / next poem links, plus keyboard shortcuts (left and right arrows, Esc to close)
- Shareable link for every poem, with a "Copy link" button
- Typing animation that cycles through lines from the poems
- "Read a random poem" button
- Soft glow that follows the cursor (turned off for visitors who prefer reduced motion)
- Light and dark theme
- About section
- Responsive layout for phones, tablets and desktops

## Built with
- HTML5
- CSS3 (custom properties, radial gradients, grid, flexbox)
- Vanilla JavaScript
- Google Fonts: Fraunces and Newsreader

## Project structure
```
index.html   page structure
style.css    all styling and the light / dark theme
script.js    poems, reading mode, typing effect and interactions
README.md    this file
```

## Run locally
Download or clone the repository and open `index.html` in any browser. An internet connection is needed to load the Google Fonts.

## Deploy with GitHub Pages
1. Push the files to a public repository.
2. Go to **Settings, then Pages**.
3. Under **Build and deployment**, choose the `main` branch and the `/ (root)` folder, then save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME`.

## Add or edit a poem
Open `script.js` and find the `POEMS` list at the top. Each poem looks like this:

```js
{id:"poem-name", title:"Poem Name", text:"First line\nSecond line\n\nNew stanza"}
```
- `id`: lowercase letters and hyphens only; it becomes the poem's link.
- `\n` starts a new line and `\n\n` starts a new stanza.
- Start a line with two spaces to indent it.

## Change the colors
In `style.css`, edit the values in the `:root` blocks at the top (`--bg`, `--ink`, `--rose`, `--peri`). There is one set for dark mode and one for light mode.

## About
Written, designed and built by Khushi Jaiswal. The poems are original work. Please do not copy or republish them without permission.
