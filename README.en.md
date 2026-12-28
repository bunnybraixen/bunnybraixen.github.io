# BunnyBraixen's portfolio

[Versión en español](README.md)

My personal portfolio, published with GitHub Pages at **[bunnybraixen.github.io](https://bunnybraixen.github.io)**.

## What's in it

- A home page with cards for my projects: BunnyHub, CoreStream, Khironexx, BunnyYTList, BunnyJobs, BunnyBoard, Smash Chiledle and FOShopping.
- Opening a project shows a screenshot carousel and tabs with the overview, what's inside and the tech, with links to the repository and to the live site when there is one.
- Spanish and English: it remembers the chosen language and, the first time, uses the browser's.

## How it's built

A single `index.html` with HTML, CSS and JavaScript, with no build step or dependencies (only Google Fonts). Screenshots go in `img/`.

To add or change a project:

- Its Spanish and English texts are in the `PROJECTS` list in `index.html`.
- Its screenshots go in `img/` with a prefix and a number (for example `b1.png`, `b2.png`). The extension is detected automatically (png, jpg, jpeg or webp).
- A project with `imgs.count = 0` opens without a carousel.
