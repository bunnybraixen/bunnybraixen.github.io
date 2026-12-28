# Portafolio de BunnyBraixen

[English version](README.en.md)

Mi portafolio personal, publicado con GitHub Pages en **[bunnybraixen.github.io](https://bunnybraixen.github.io)**.

## Qué tiene

- Una portada con tarjetas de mis proyectos: BunnyHub, CoreStream, Khironexx, BunnyYTList, BunnyJobs, FOShopping, Smash Chiledle y BunnyBoard.
- Al abrir un proyecto se ve un carrusel de capturas y pestañas con el resumen, qué incluye y las tecnologías, con enlaces al repositorio y a la página en vivo cuando la hay.
- Español e inglés: recuerda el idioma elegido y, la primera vez, usa el del navegador.

## Cómo está hecho

Un solo `index.html` con HTML, CSS y JavaScript, sin compilación ni dependencias (solo las fuentes de Google Fonts). Las capturas van en `img/`.

Para agregar o cambiar un proyecto:

- Sus textos en español e inglés están en la lista `PROJECTS` de `index.html`.
- Sus capturas van en `img/` con un prefijo y un número (por ejemplo `b1.png`, `b2.png`). La extensión se detecta sola (png, jpg, jpeg o webp).
- Un proyecto con `imgs.count = 0` se abre sin carrusel.
