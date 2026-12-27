# Buscador

Buscador web rápido que abre tus consultas en Google, con fondo personalizable y la piel del sistema de diseño de RuisuTech ([kit.ruisu.tech](https://kit.ruisu.tech)): cuarto oscuro, acento azul y tipografías Cormorant Garamond, Plus Jakarta Sans y JetBrains Mono.

- **Demo:** https://buscador.ruisu.tech/
- **Repositorio:** https://github.com/RuisuTech/Buscador

## Estructura

- `index.html` — Página principal: buscador, metadatos SEO/Open Graph, controles de tema/fondo y pie del ecosistema.
- `styles.css` — Tokens y componentes visuales del kit RuisuTech.
- `PixelYelanLite.png` — Imagen de fondo predeterminada (también usada como `og:image`).
- `robots.txt` — Índice abierto para buscadores y referencia al sitemap.
- `sitemap.xml` — Sitemap con la URL canónica.
- `README.md` — Este archivo.

## Uso

Abre `index.html` en un navegador (o la demo), escribe tu consulta y pulsa **Enter** o **Buscar**. Google se abrirá en una pestaña nueva.

- **Cargar ejemplo**: rellena el buscador con una consulta de prueba.
- `/` enfoca el buscador y `Escape` lo limpia.
- El botón de **tema** alterna entre oscuro y claro; se recuerda en `localStorage`.
- El botón de **fondo** permite subir una imagen propia; también se guarda en `localStorage`.
- Todo funciona sin registro, sin dependencias y sin build.

## Diseño y SEO

- Paleta del kit: noche `#080b12`, tinta `#eef2fb`, lectura `#b6c2d9`, tenue `#8b9ab4` y acento azul `#60a5fa`.
- `title`, `description`, `canonical`, Open Graph, Twitter Card, favicon SVG y JSON-LD (`WebApplication`).
- Accesible por teclado, foco visible, objetivos táctiles y respeto a `prefers-reduced-motion`.
