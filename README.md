# CSS_BOX Starter Kit

A starter kit for static HTML, CSS, and JavaScript built with the CSS_BOX approach. Build your site pages here as static HTML, then copy the styles and scripts into a [Twee](https://github.com/TwistedAndy/wp-theme) WordPress theme. Both packages share the same rules and folder layout.

Read the full overview:
[CSS_BOX: A better way to organize CSS on large projects](https://toniievych.medium.com/css-box-a-better-way-to-organize-css-on-large-projects-88b72841a4f6).

## The approach in short

- Every independent page section or component is a **block**. Its root element has one class that ends in `_box` (such as `.media_box`).
- Each block has one stylesheet in `template/styles/blocks/<name>.scss`. Keep all its styles inside `.<name>_box`.
- Inner elements use short, one-word classes such as `.title`, `.items`, `.item`, and `.button`.
- Blocks use `is_*` and `has_*` modifiers (`.is_dark`, `.has_top`). Inner elements use `<element>_<modifier>` modifiers (`.button_outline`) and single-word states (`.active`).
- Colors, sizes, and spacing use CSS custom properties in `template/styles/includes/properties.scss`.
- JavaScript behavior lives in small modules registered with `Twee.addModule()`, one behavior per file.

Read [AGENTS.md](AGENTS.md) before you add a block, class, or custom property. It lists the complete rules and examples for both developers and AI agents.

## Folders

All starter kit files live in the `template` folder:

| Path | Contents |
| --- | --- |
| `index.html` | Sample page with a header, heading, media block, and footer. |
| `styles/includes/` | Breakpoints, Sass functions, mixins, and CSS custom properties. |
| `styles/base/` | Fonts, reset, form fields, page layout, section schemes, and global classes. |
| `styles/elements/` | Shared Sass placeholders such as `%image` or `%play`. |
| `styles/blocks/` | One stylesheet per block. |
| `styles/theme.scss` | Entry stylesheet that compiles into `build/theme.css`. |
| `scripts/` | Loader (`app.js`) and behavior modules, bundled into `build/scripts.js`. |
| `plugins/` | Third-party libraries: jQuery, Better Carousel, and Bigger Picture. |
| `images/` | Images (`pic_*`) and SVG icons (`ico_*`). |
| `build/` | Generated files. Do not edit them manually. |

## Installation

Install [Node.js](https://nodejs.org/) 16 or newer. Clone the repository, then install packages inside `template`:

```bash
cd template
npm install
```

## Commands

Run these commands inside `template`:

| Command | Action |
| --- | --- |
| `npm run watch` | Rebuild styles and scripts automatically on file changes. |
| `npm run styles` | Build `build/theme.css`. |
| `npm run scripts` | Build `build/scripts.js`. |
| `npm run imagemin` | Compress images in `images/`. Needs `imagemin-cli` installed globally. |
| `npm run svgo` | Minify SVG icons in `images/`. Needs `svgo` installed globally. |

`gulpfile.js` defines the folder paths.

## Adding a block

1. Check if an existing block fits the design. Reuse it with a modifier or custom property when possible.
2. Add the HTML in `index.html` (or a new page) with one `.<name>_box` class on the root element.
3. Add styles in `styles/blocks/<name>.scss`, scoped inside `.<name>_box`.
4. Add a module in `scripts/<name>.js` only if the block needs JavaScript behavior.
5. Run `npm run styles` (and `npm run scripts` if you changed JavaScript), then check desktop, tablet, and phone views.

## Moving to WordPress

The [Twee](https://github.com/TwistedAndy/wp-theme) WordPress theme keeps the same `styles` and `scripts` folders inside `assets/`. Copy a block's files there. The theme builds one stylesheet per block and loads it only on pages that use that block.

## About

Author: Andrii Toniievych

Contact: [toniyevych@gmail.com](mailto:toniyevych@gmail.com)

Feel free to contact me if you have any questions.

## License

This starter kit uses the [MIT License](LICENSE).
