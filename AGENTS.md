## Core rules

Treat these as mandatory:

1. **Reuse blocks before creating new ones.** Start from the closest canonical `.<name>_box` (e.g. `.post_box`) and adapt it with modifiers and CSS custom properties. Create a new `.<name>_box` only when the DOM structure, responsibility, or interaction model is substantially different - never for color, spacing, image, text, alignment, or item-count differences alone.
2. **One `.<name>_box` per element and per file; scope everything under it.** An element may have at most one class ending in `_box` (never `class="media_box heading_box"`). Each stylesheet in `styles/blocks/<name>.scss` declares exactly one `.<name>_box` root, and every block-specific selector, variable, state, and responsive rule belongs under it. Nest blocks only inside dedicated wrapper blocks (`.wrapper_box`, `.tabs_box`, `.modal_box`).
3. **Follow the three modifier and state groups strictly.**
   - **Block modifiers (`is_*`, `has_*`)** - on `_box` elements only (plus `body.is_locked`). Use `is_<word>` for a block's color scheme, layout variant, or dynamic state (`.is_dark`, `.is_reversed`, `.is_compact`, `.is_visible`, `.is_hidden`), and `has_<word>` for explicit spacing, boundaries, or optional features (`.has_top`, `.has_bottom`, `.has_border`, `.has_overlay`). Never use `box_*`.
   - **Element modifiers (`<element>_<modifier>`)** - on inner elements only, always beside the base class with a single-word suffix. Use them for static layout, visual, column, icon, or responsive variants (`.button_outline`, `.items_3`, `.contents_heading`, `.content_compact`, `.background_desktop`, `.background_mobile`). Add one only when there are at least two variants and it changes actual layout, styling, or behavior - never semantic-only labels like `.items_services`.
   - **Element states (single plain word)** - on inner elements only, with no prefix. Use them for runtime or behavioral states toggled by JavaScript or server state (`.active`, `.disabled`, `.selected`, `.loading`, `.opened`, `.collapsed`, `.expanded`, `.hidden`, `.carousel`). Never put plain state classes on a `_box`.
4. **Reuse global classes first; `@extend` only opt-in placeholders.** Reuse global classes from `styles/base/base.scss` (`.fixed`, `.contents`, `.content`, `.items`, `.item`, `.buttons`, `.button`, `.background`) as defaults - do not `@extend` their placeholders in blocks. Reserve `@extend` for opt-in placeholders in `styles/elements/` (`%image`, `%loader`, `%play`, `%toggle`, `%video_iframe`). Extract a pattern to `elements/` when repeated in more than two blocks; add a new global class to `base.scss` only with explicit user confirmation.
5. **Reuse CSS custom properties and inherit defaults.** Search `styles/includes/properties.scss` before writing a literal and reuse the matching semantic token, accepting slight design discrepancies to fit the grid and properties system. Set `--theme-*` only in `:root`; change colors on a section or block by setting its `--color-*` variables. Keep single-use values as plain literals, do not restate inherited defaults, and override derived `:root` tokens (`--gap-grid-x`/`--gap-grid-y`, `--button-*`, `--field-*`, `--shadow-*`) directly when changing them on a block.

## Blocks and elements

### Blocks

- Every independent section or component uses a lowercase `.<name>_box` class, matching its file and top-level SCSS selector:

  ```text
  .pricing_box -> styles/blocks/pricing.scss -> .pricing_box { ... }
  ```

- Use singular names for one entity or detail view (`.product_box`, `.post_box`) and plural names for collections (`.products_box`, `.posts_box`, `.cards_box`).
- Never use `_box` for an ordinary inner wrapper.
- Blocks are normally siblings. Nest blocks only inside dedicated wrapper blocks (`.wrapper_box`, `.tabs_box`, `.modal_box`); nested blocks must remain separate elements.

### Canonical blocks

Search for and reuse these before inventing a synonym (e.g. reuse `.posts_box` with `.items_featured` or `.media_box` with `.is_reversed` instead of `.featured_posts_box` or `.reverse_media_box`):

| Block | Purpose |
| --- | --- |
| `.header_box` | Site or page header. |
| `.footer_box` | Site or page footer. |
| `.heading_box` | Normal page or section heading. |
| `.hero_box` | Large heading/intro, usually with a background image. |
| `.media_box` | Image/media on one side and text on the other. |
| `.content_box` | Simple text-content section. |
| `.posts_box` | Post or article collection. |
| `.products_box` | Product collection. |
| `.cards_box` | Generic cards or feature tiles. |
| `.terms_box` | Taxonomy or term collection. |
| `.category_box` | Category-specific section or page. |
| `.comments_box` | Comments or reviews. |
| `.faq_box` | Frequently asked questions. |
| `.message_box` | Centered message with an optional logo/image above it. |
| `.contact_box` | Contact information. |
| `.breadcrumbs_box` | Breadcrumb navigation. |
| `.subscribe_box` | Subscription CTA. |
| `.form_box` | Form wrapper. |
| `.modal_box` | Modal wrapper that can wrap inner blocks (such as `.form_box`). |
| `.wrapper_box` | Wrapper block that wraps other blocks alongside a sidebar, filters, or widgets. |
| `.tabs_box` | Wrapper block that wraps other blocks inside tabbed panels. |
| `.post_box` / `.article_box` | Single post/article with additional formatting; match the project's existing name. |
| `.product_box` | Single product or top product-detail section. |

### Inner elements and roles

- Use short, one-word classes without repeating the block name (`.pricing_box .title`, never `.pricing_title`, `.pricing__title`, or `.pricing-box__title`). Use plural for a collection wrapper and singular for each item (`.items` / `.item`):
  - **text**: `.title`, `.subtitle`, `.heading`, `.caption`, `.label`, `.text`, `.content`, `.contents`, `.details`
  - **collections**: `.items`, `.item`, `.list`, `.sections`, `.section`, `.tabs`, `.tab`
  - **media**: `.image`, `.images`, `.media`, `.video`, `.icon`, `.background`
  - **actions**: `.buttons`, `.button`, `.links`, `.link`
  - **forms**: `.field` (control wrapper), `.options`, `.option`
  - **layout**: `.wrapper`, `.container`, `.fixed`, `.sidebar`
- Write plain tags without classes where the tag identifies itself (`h1`–`h6`, `p`, `em`, `strong`, `ul`, `ol`, `li`, `a`, `blockquote`, `table`) and style them under their parent (`.details h3`, `.content p`). Keep headings (`h1`–`h6`) unclassed.
- Add a class to a semantic tag only when needed for shared styling across tags (e.g. `<label class="label">` when non-`<label>` captions also take `.label`).
- **Card roles**:
  - Titles: `<a class="title">` when linked, or bare `<h3>` when non-linked (never `.card_title`).
  - Copy: `.text` for short plain text; `.content` for formatted or WYSIWYG text.
  - Supporting labels: `.caption` or `.label` (preserving real `<label>` semantics in forms).
  - Read-more link: `.link` on an explicit `<a>`.

### Standard section markup

Usual order inside `.fixed` is `.contents`, `.items`, then `.buttons` (omit unneeded parts):

```html
<section class="cards_box is_dark has_top">
	<div class="fixed">
		<div class="contents">
			<h2>Section title</h2>
			<div class="content">
				<p>Supporting text.</p>
			</div>
		</div>

		<div class="items items_3">
			<div class="item active">
				<a class="image" href="#">
					<img src="images/pic_example.jpg" width="640" height="480" alt="Description">
				</a>
				<div class="details">
					<a href="#" class="title">Item title</a>
					<div class="text">Item text.</div>
				</div>
			</div>
		</div>

		<div class="buttons">
			<a class="button button_outline" href="#">View all</a>
		</div>
	</div>
</section>
```

## Modifiers and states

| Kind | Allowed on | Form | When to use |
| --- | --- | --- | --- |
| Block modifier (`is_*`) | `_box` root (and `body.is_locked`) | `is_<word>` | Color scheme, layout/size variant, or block-level dynamic state |
| Block modifier (`has_*`) | `_box` root only | `has_<word>` | Explicit spacing, section border, or optional block feature |
| Element modifier | Inner element only | `<element>_<modifier>` | Static layout, visual, column, icon, or responsive variant |
| Element state | Inner element only | `<state>` (single word) | Runtime or behavioral state toggled by JS or server state |

### Built-in modifiers and states

Reuse these before adding a block-local modifier:

| Group | Classes | Purpose |
| --- | --- | --- |
| Global block schemes (`layout.scss`) | `.is_dark`, `.is_light` | Switch section background and `--color-*` palette. |
| Global spacing & borders (`layout.scss`) | `.has_top`, `.has_bottom`, `.has_border` | Mark explicitly defined spacing (default scale `1`, or with inline `--gap-scale-*`) and add a bottom divider border. |
| Common block variants & states | `.is_reversed`, `.is_full`, `.is_card`, `.is_compact`, `.is_sticky`, `.is_fixed`, `.is_visible`, `.is_hidden`, `.is_collapsed`, `.is_menu`, `.is_search`, `.has_overlay` | Scoped layout variants and block states (`.modal_box.is_visible`, `.widget_box.is_hidden`, `.media_box.is_reversed`, `.header_box.is_sticky`). |
| Page scroll lock (`layout.scss`) | `body.is_locked` | Locks body scroll while a modal or mobile menu is open (`Twee.lockScroll()`). |
| Global element modifiers (`base.scss`) | `.contents_heading`, `.content_compact`, `.items_1`–`.items_6`, `.button_outline`, `.button_secondary`, `.button_tertiary`, `.button_white`, `.button_black`, `.background_desktop`, `.background_mobile` | Side-by-side heading/buttons, clamped expandable content, responsive grid columns, button variants, and desktop/mobile background media. |
| Block-local element modifiers | `.media_video`, `.items_<mode>`, `.item_<variant>`, `.button_<icon>` | Scoped variants under `.<name>_box` (only when 2+ variants exist). |
| Element states | `.active`, `.disabled`, `.selected`, `.loading`, `.opened`, `.collapsed`, `.expanded`, `.hidden`, `.carousel` | Runtime/behavioral states on inner elements (`.item.active`, `.item.opened`, `.button.loading`, `.button.hidden`, `.content.collapsed`, `.content.expanded`, `.items.carousel`, `li.submenu.opened`). `.carousel` is also the selector the `carousel` module binds to. |

### Modifier rules

- Keep the base class alongside every modifier or state (`class="button button_outline"`, not `class="button_outline"`).
- Use one word after `is_`, `has_`, or `<element>_`. Split combined concepts into two modifiers (`class="items items_featured items_large"`, not `.items_featured_large`).
- Add a modifier only when 2+ variants exist. When most elements share a style, make it the base default and apply the modifier only to exceptions.
- When every child in a collection shares a modifier, put it on the wrapper (`class="items items_cards"`), not on each `.item`.
- Keep WordPress, WooCommerce, plugin, and library classes (`.sub-menu`, `.gform_wrapper`, `.better_container`) and script hooks intact; they may remain at the top level of a stylesheet outside a box.

### Section themes and spacing

- Define any new global color scheme once as `.is_<scheme>` in `styles/base/layout.scss`, overriding only `--color-*` variables.
- `.has_top` and `.has_bottom` mark explicitly defined spacing and disable automatic spacing rules (such as top spacing on the first section or after `.is_dark`, `.is_light`, or `.has_border`).
  - Alone, they apply full spacing (`--gap-scale-*: 1`).
  - For another scale (`0` = none, `0.5` = half), pair them with inline `--gap-scale-top` / `--gap-scale-bottom`: `<section class="posts_box has_top" style="--gap-scale-top: 0.5">`.
- Use `.has_border` for section dividers; do not reimplement them in blocks.
- In the theme, `tw_block_attributes()` outputs these classes and `--gap-scale-*` inline styles from block settings.

## CSS custom properties and units

### Naming and grammar

Project-owned variables use lowercase kebab-case with a type-first grammar: `--<type>-<role>[-<qualifier>]` (e.g. `--width-gallery`, `--height-logo`, `--gap-features`; never `--gallery-width` or camelCase). Append qualifiers in semantic order: role, then variant/state/axis (`--theme-primary-alt`, `--button-border-disabled`, `--gap-grid-x`).

| Type | Purpose | Examples |
| --- | --- | --- |
| `font` | Font families | `--font-main`, `--font-heading` |
| `size` / `line` | Typography font size and line height (not layout dimensions) | `--size-content`, `--line-content` |
| `theme` | Global source color constants (`:root` only) | `--theme-primary`, `--theme-secondary`, `--theme-tertiary` |
| `color` | Contextual colors consumed by styles and overridable per section | `--color-background`, `--color-heading`, `--color-primary` |
| `button` / `field` | Control color/border/text tokens and states (sizing/spacing uses `--height-*`, `--gap-*`, `--size-*`, `--line-*`) | `--button-border-active`, `--field-text-disabled` |
| `shadow` | Shadow scale | `--shadow-small`, `--shadow-regular`, `--shadow-large` |
| `gap` | Spacing, axis/position, or section gap scale multiplier (`--gap-scale-*`) | `--gap-grid-x`, `--gap-section-side`, `--gap-field-y`, `--gap-scale-top` |
| `offset` | Positional offsets | `--offset-top`, `--offset-section-top` |
| `height` / `width` / `radius` | Physical dimensions and radii | `--height-image`, `--width-item`, `--radius-regular` |
| `columns` | Grid column count | `--columns-count` |
| `mask` | Mask image source | `--mask-image` |

### Variable rules

- **Colors**: Declare `--theme-*` constants in `:root` only - never redefine them anywhere. Map them to `--color-*` in `styles/includes/properties.scss`. Consume `--color-*` in styles and override `--color-*` on sections or blocks. A block with its own fixed scheme, like a dark footer, sets its `--color-*` variables to `--theme-*` values on its root (`--color-text: var(--theme-white)`); this reads `--theme-*` and never redefines it. Use `--theme-*` directly only when an element must ignore section themes. Use `primary`, `secondary`, and `tertiary` with `-alt` and `-text` variants for accents.
- **Derived `:root` tokens**: `--gap-grid-x`/`--gap-grid-y`, `--gap-buttons-x`/`--gap-buttons-y`, `--gap-table-x`/`--gap-table-y`, `--height-field`, `--width-icon`, `--button-*`, `--field-*`, and `--shadow-*` resolve at `:root`. Override the derived token directly on a block or scheme rather than expecting a base-token override (`--gap-grid`, `--color-*`) to recalculate it.
- **Reuse vs. literals**: Reuse an existing token whenever its semantic role matches (accepting slight design discrepancies). Keep single-use values as plain literals. Create a block-scoped variable only when reused across rules/breakpoints in that block; do not prefix it with the block name or invent `--margin-*`/`--padding-*`/`--space-*` systems.
- **Ordering**: In `styles/includes/properties.scss`, group variables by type in the table order above, base before derived, separated by comments and blank lines. Within any selector or breakpoint, place custom properties before ordinary CSS declarations. Preserve third-party variables as they are.

### Spacing and variable ownership

| Relationship | Owner | Tokens / Modifiers |
| --- | --- | --- |
| Section top/bottom padding | Section root | `--gap-section`, `--gap-scale-top`/`--gap-scale-bottom`, `--gap-section-top`/`--gap-section-bottom` (read-only computed), `--offset-section-top`/`--offset-section-bottom`, `.has_top`/`.has_bottom` |
| Section side padding | Section root | `--gap-section-side` (do not duplicate on `.fixed`) |
| Content width | `.fixed` | `--width-fixed` or scoped `max-width` |
| Major section parts | `.contents`, `.items`, `.buttons` | `--gap-contents` |
| Rich-text children | `.content` | `--gap-content`, `--gap-heading`, `--gap-list`, `--gap-table` |
| Collection gutters | `.items` | `--gap-grid-x`, `--gap-grid-y` |
| Repeated item width | `.<name>_box` (defaults) or `.items` (overrides) | `.items_1`–`.items_6` on `.items`, default `--columns-count` on `.<name>_box`, or `--columns-count`/`--width-item` on `.items` when overriding `.items_*` |
| Card/item padding | `.item` | `--gap-card` |
| Split-layout columns | Owning inner layout | `--gap-section-inner` |
| Button spacing/padding | `.buttons`, `.button` | `--gap-buttons-x`, `--gap-buttons-y`, `--gap-button` |
| Form fields | Field/group owner | `--gap-field`, `--gap-field-x`, `--gap-field-y` |

### Units

- Use `rem()` for **font sizes**, **line heights**, and **control element sizes** (buttons, input fields). Prefer shared typography tokens when available.
- Media queries are in `rem`, but the mixins convert the breakpoint themselves: pass a breakpoint variable (`@include media_min($tablet_small)`), never `rem()`.
- Use `px` in all other cases.

## Components and patterns

### Content and collections

- **`.contents`**: Groups section heading (`h1`–`h3`) and optional `.content`.
  - `.contents_heading` places title/intro on one side and `.buttons` (placed inside `.contents`) on the other, stacking on smaller screens.
  - When buttons belong below `.items`, put them in a separate `.buttons` wrapper after `.items` (in the theme, extract `$block['contents']['buttons']` and render via `tw_block_buttons()`).
- **`.content`**: Body copy / WYSIWYG output. `.content_compact` clamps height with a toggle (`content.js` toggles `.collapsed` / `.expanded`).
- **`.items` / `.item`**: `.items` sets `--width-item: calc(100% / var(--columns-count))`.
  - `.items_1` stays 1 column everywhere; `.items_2` applies above `tablet_small`; `.items_3`–`.items_6` apply above `desktop_small` (`.items_5`/`.items_6` show 4 columns below `desktop_large`).
  - Put `.items_*` modifiers on `.items` (never on the block or `.item`). Add `.carousel` on `.items` for sliders (`class="items items_3 carousel"`).
  - If a scoped CSS Grid replaces shared `.items` flex geometry, explicitly reset inherited item width, margins, and flex rules.
  - Use block-local `.card` only for deliberate non-standard card/menu tiles.

### Buttons and forms

- Wrap actions in `.buttons` and put `.button` on every button/action link alongside any variant (`.button_outline`, `.button_secondary`, `.button_tertiary`, `.button_white`, `.button_black`).
- Customize buttons under the owning block via button variables - never copy the global button implementation.
- In authored `.form_box`, use `.items` and `.item` for the base form layout: wrap the fields group in `.items` (using `.items_*` or `--columns-count` for multi-column fields), wrap each field in `.item`, use `<label class="label">`, and wrap the control in `.field`. Preserve vendor form classes and hooks.

### Images, backgrounds, icons, and assets

- Asset prefixes: `pic_` for images (`pic_hero.jpg`), `ico_` for SVG interface icons (`ico_search.svg`). Include `alt`, `width`, and `height` (empty `alt` only for decorative images).
- Wrap ordinary images in `.image`. For fixed aspect ratios, use `.image { @extend %image; }` inside the block and set percentage `--height-image`.
- For full-bleed section background media (`<img>` or `<video>`), use global `.background` with `.background_desktop` / `.background_mobile` when separate assets are needed.
- **Inline icons** (buttons, links, text): draw on `::before` or `::after` using `--mask-image` in `currentColor` with no empty element (`%button_icon_before`/`%button_icon_after` for buttons; `--mask-image` set by class or inline via `tw_image_attribute()`).
- **Standalone icon tiles**: use `<div class="icon" style="--mask-image: ..."></div>` (via `tw_image_attribute()` in the theme) and draw the mask on `.icon::before`.
- Use `<img>` instead of a mask when an icon must preserve multiple colors.

### Menus and modals

- **WordPress menus**: Keep `.navigation` (`#main-menu`) > `ul.menu` > `li.submenu.active` > `ul.sub-menu` markup. Mobile script toggles `.opened` on open `li` and `.parent` on ancestors. Keep menu styles under `.header_box` (`styles/blocks/header.scss`) and preserve IDs, `aria-controls`, and JS hooks.
- **Modals**: Each modal uses `.modal_box` with a unique `id="modal_<name>"` and toggles `.is_visible`. Place all modal roots at the end of the page after main content and footer.

## SCSS rules

```scss
.cards_box {
	--height-image: 62.5%;
	--columns-count: 3;

	.image {
		@extend %image;
	}

	.item {
		padding: var(--gap-card);
	}

	@include desktop_small {
		--columns-count: 2;
	}

	@include tablet_small {
		--columns-count: 1;
	}
}
```

- Declare exactly one `.<name>_box` per stylesheet file (`styles/blocks/<name>.scss`). Never put unscoped block-specific selectors (`.title`, `.item`, `.image`) in a block or global file, and never extend another `_box` or import one block file into another.
- An outer wrapper block may adjust a nested block root's layout, visibility, or inherited variables, but must not reach into the nested block's inner elements.
- Nest 2–3 levels deep inside a block (excluding `@include` mixins); use 4 only with a solid reason.
- Name the parent in child selectors (`& > .caption`, not `> .caption`). Nest child elements and states inside their parent (`.link { .title {} }`, `&.opened { .item {} }`; `&:hover > .buttons` is allowed).
- Comments: max two lines, placed above what they explain.
- Never use `!important` except to override WordPress/plugin inline styles.
- **Responsive & interaction mixins**: use `desktop_large`, `desktop_small`, `tablet_large`, `tablet_small`, `phone_large`, `phone_small`, `media_min($breakpoint)` (starts 1px above `$breakpoint` to avoid overlap), `hover`, and `hoverless`. Do not write raw pixel breakpoints (except WordPress admin bar `782` and `600`).

## JavaScript modules

Behavior uses `Twee.addModule(key, selector, callback, deps, multiple)` (`scripts/app.js` in template; `assets/plugins/app` in theme):

```js
Twee.addModule('faq', '.faq_box', function($, wrapper) {

	wrapper.on('click', '.title', function() {
		var item = $(this).closest('.item');
		item.toggleClass('opened').siblings().removeClass('opened');
	});

});
```

- **Arguments**: `key` = unique behavior name (`faq`, `carousel`); `selector` = `_box` root, shared selector, or `html` for page-wide behavior; `callback($, wrapper)` has `this` as the raw element; `deps` = required module keys or library globals (checked on `DOMContentLoaded` and `load`); `multiple` = allow re-running on the same element (`false` default). Triggers `twee_init_<key>` after running.
- **Rules**:
  - One behavior per module, one module per file (`scripts/<key>.js`, bundled into `build/scripts.js` via `npm run scripts`).
  - Scope queries and delegated events to `wrapper` (`$('.item', wrapper)`, `wrapper.on('click', '.title', ...)`). Even `html`-bound modules must delegate to specific targets (`wrapper.on('click', '[data-modal]', ...)`).
  - Toggle box modifiers/states with `is_*` (`wrapper.addClass('is_menu')`) and inner element states with plain words (`button.addClass('loading')`).
  - Use classes for module roots and structural targets (`.faq_box`, `.title`, and `.carousel`, which is an element state on `.items` that the `carousel` module binds to); read behavior options and cross-element targets from `data-*` attributes (`data-modal`, `data-loader`), not visual modifier classes.
  - Read URLs and visible text from `tw_template` (registered via `localize` in `functions.php`); never hardcode them in JS.
  - Use `Twee` helpers: `debounce()`, `throttle()`, `lockScroll()`, `unlockScroll()`, `runOnce()`, `setCookie()`, `getCookie()`. After injecting markup, call `Twee.runModules(wrapper)`.
  - Communicate between modules via jQuery events on shared elements (`open`/`close` on `.modal_box`; `reset`/`loaded` on loader sections; `form_success`/`form_error` on forms) and listen for WP/Woo events where triggered (`$(document.body).on('updated_cart_totals', ...)`).
- **Theme plugins**: Page-specific modules or third-party libraries live in `assets/plugins/<name>/` with an `index.php` returning `['script' => [...], 'deps' => ['app']]`, loaded where needed via `tw_asset_enqueue('<name>')`. Keep library files unmodified and put module glue in a separate file beside them.

### Libraries

Use these two libraries for carousels and popups; never add another carousel or lightbox library:

- **Carousels**: [Better Carousel](https://github.com/TwistedAndy/better-carousel). Add `.carousel` to `.items` (`class="items items_3 carousel"`); the `carousel` module starts a carousel on each `.carousel`. Item CSS sets the axis and alignment, and a `data-carousel` attribute changes the options (see the library docs). Files: `plugins/better-carousel.min.js` and `scripts/carousel.js` in template; the `better` plugin (`assets/plugins/better/`, `tw_asset_enqueue('better')`) in theme.
- **Popup images and videos**: [Bigger Picture](https://github.com/TwistedAndy/bigger-picture). The module, bound to `html`, opens links to images, video files, and YouTube or Vimeo videos in a popup, grouping the other visible media links of the same section into a gallery; links with `download` stay links. Files: `plugins/bigger-picture.min.js`, `plugins/bigger-picture.css`, and `scripts/picture.js` (module `picture`) in template; the `bigger` plugin (`assets/plugins/bigger/`, module `bigger`, `tw_asset_enqueue('bigger')`) in theme.
- Update a library by copying its release files from its repository; never edit the `.min.js` or library `.css` files.

## File locations and verification

| Purpose | Location |
| --- | --- |
| Page HTML | `*.html` |
| Block styles | `styles/blocks/<name>.scss` |
| Shared placeholders | `styles/elements/<element>.scss` |
| Global element classes | `styles/base/base.scss` |
| Section layout, schemes, and spacing modifiers | `styles/base/layout.scss` |
| Variables, functions, and mixins | `styles/includes/*.scss` |
| JavaScript modules | `scripts/<module>.js` |
| Third-party libraries | `plugins/*` (unmodified release files) |
| Theme libraries & conditional modules | `assets/plugins/<name>/` (with `index.php`) |
| Images and icons | `images/*` (`pic_*`, `ico_*`) |
| Generated output | `build/*` (never edit manually) |

Keep platform-specific styles in their integration stylesheet (e.g. `styles/woo/*`). Keep dynamic inline CSS limited to per-instance custom properties (`--mask-image`, `--gap-scale-top`, `--gap-scale-bottom`).

### Pre-handoff checklist

1. Semantic HTML, sensible heading levels, `alt`/`width`/`height`, ARIA, IDs, `data-*`, and WP/Woo/JS hooks are preserved.
2. All core rules above hold (single `.<name>_box` per element, scoped styles, 3 modifier/state groups, no `box_*`, no redundant `@extend` of global classes, `rem()`/`px` units, tokens reused properly).
3. Desktop, tablet, phone layouts, realistic content lengths, keyboard navigation, and interactive states were inspected.
4. `build/*` was not edited manually; `npm run styles` (and `npm run scripts` when JS changed) succeeds, and `git diff --check` is clean.

## References

- [CSS_BOX article](https://toniievych.medium.com/css-box-a-better-way-to-organize-css-on-large-projects-88b72841a4f6)
- [CSS_BOX discussion](https://www.reddit.com/r/css/comments/1apomz1/css_box_a_better_way_to_write_css/)
