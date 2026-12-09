# CSS_BOX Rules

All starter kit files live in `template/`. Run all `npm` commands inside `template/`.

- **Block**: an independent page section or component with one `.<name>_box` class on its root element.
- **CSS custom properties** (called **custom properties** below): `--*` properties defined in `template/styles/includes/properties.scss`.

## Core rules

1. **Reuse blocks first.** Start from the closest standard block and adjust it with modifiers and custom properties. Create a new block only when the HTML structure, role, or behavior differs — never for color, spacing, text, image, alignment, or column count alone.
2. **One `_box` class per element and per file.** Put at most one `.<name>_box` class on an element (never `class="media_box heading_box"`). Put each block in `template/styles/blocks/<name>.scss` under one `.<name>_box` root. Nest blocks only inside `.wrapper_box`, `.tabs_box`, or `.modal_box`.
3. **Follow the three modifier and state groups.** Put `is_*` and `has_*` only on `_box` roots (plus `body.is_locked`). Put `<element>_<modifier>` and single-word states only on inner elements. Never use `box_*`.
4. **Use global classes first; `@extend` only non-global placeholders.** Use global classes from `layout.scss` and `base.scss` (`.fixed`, `.contents`, `.content`, `.items`, `.item`, `.buttons`, `.button`, `.background`) directly in HTML. Do not `@extend` their placeholders in blocks. Use `@extend` only for placeholders without a global class in `template/styles/elements/` (such as `%image`, `%loader`, `%play`, `%toggle`, `%video_iframe`, `%button_icon_before`, `%button_icon_after`).
5. **Reuse custom properties and inherit defaults.** Check `template/styles/includes/properties.scss` before writing a raw value. Define `--theme-*` only in `:root`, change block colors with `--color-*`, and override derived `:root` custom properties directly.

## Blocks and elements

### Block naming

- Match the lowercase class, file name, and top-level SCSS selector:
  `.pricing_box` -> `template/styles/blocks/pricing.scss` -> `.pricing_box { ... }`.
- Use singular names for one item or detail view (`.product_box`, `.post_box`) and plural names for collections (`.products_box`, `.posts_box`, `.cards_box`).
- Never use `_box` on an ordinary inner wrapper.
- Keep blocks as siblings. Inside `.wrapper_box`, `.tabs_box`, or `.modal_box`, put nested blocks on separate elements.

### Standard blocks

Reuse these before inventing a new name (for example, `.posts_box` with `.items_featured` instead of `.featured_posts_box`, or `.media_box` with `.is_reversed` instead of `.reverse_media_box`):

| Block | Purpose |
| --- | --- |
| `.header_box` | Site or page header |
| `.footer_box` | Site or page footer |
| `.heading_box` | Standard page or section heading |
| `.hero_box` | Large intro section, usually with background media |
| `.media_box` | Media on one side, text on the other |
| `.content_box` | Simple text section |
| `.posts_box` | Post or article list |
| `.products_box` | Product list |
| `.cards_box` | Generic cards or feature tiles |
| `.terms_box` | Category, tag, or term list |
| `.category_box` | Category section or page |
| `.comments_box` | Comments or reviews |
| `.faq_box` | Frequently asked questions |
| `.message_box` | Centered message with optional image or logo |
| `.contact_box` | Contact details |
| `.breadcrumbs_box` | Breadcrumb navigation |
| `.pagination_box` | Page number links |
| `.subscribe_box` | Subscription call to action |
| `.form_box` | Form wrapper |
| `.widget_box` | Sidebar or filter widget |
| `.modal_box` | Modal dialog wrapping content or blocks |
| `.wrapper_box` | Wrapper beside a sidebar, filters, or widgets |
| `.tabs_box` | Wrapper holding blocks in tabbed panels |
| `.post_box` / `.article_box` | Single post or article (match project name) |
| `.product_box` | Single product or product-detail header |

### Inner elements

- Use short, one-word classes without the block name (`.pricing_box .title`, never `.pricing_title` or `.pricing__title`).
- Use plural for wrappers and singular for items (`.items` / `.item`):
  - **Text**: `.title`, `.subtitle`, `.heading`, `.caption`, `.label`, `.text`, `.content`, `.contents`, `.details`
  - **Collections**: `.items`, `.item`, `.list`, `.sections`, `.section`, `.tabs`, `.tab`
  - **Media**: `.image`, `.images`, `.media`, `.video`, `.icon`, `.background`
  - **Actions**: `.buttons`, `.button`, `.links`, `.link`
  - **Forms**: `.field` (control wrapper), `.options`, `.option`
  - **Layout**: `.wrapper`, `.container`, `.fixed`, `.sidebar`
- Leave plain semantic tags unclassed (`h1`–`h6`, `p`, `em`, `strong`, `ul`, `ol`, `li`, `a`, `blockquote`, `table`) and style them under their parent (`.details h3`, `.content p`). Keep `h1`–`h6` unclassed.
- Add a class to a semantic tag only when different tags share the style (such as `<label class="label">`).
- **Card roles**: `<a class="title">` for linked titles; bare `<h3>` for unlinked titles (never `.card_title`); `.text` for short plain text; `.content` for rich text; `.caption` or `.label` for supporting labels; `.link` on an `<a>` for read-more links.

### Standard section HTML

Inside `.fixed`, place `.contents`, `.items`, then `.buttons` (omit unneeded parts):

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

| Group | Target | Format | Built-in classes |
| --- | --- | --- | --- |
| Block `is_*` | `_box` root (and `body.is_locked`) | `is_<word>` | Schemes (`layout.scss`): `.is_dark`, `.is_light`. Variants and states: `.is_reversed`, `.is_full`, `.is_card`, `.is_compact`, `.is_sticky`, `.is_stuck`, `.is_fixed`, `.is_visible`, `.is_hidden`, `.is_collapsed`, `.is_menu`, `.is_search`. Scroll lock: `body.is_locked`. |
| Block `has_*` | `_box` root only | `has_<word>` | Spacing and divider (`layout.scss`): `.has_top`, `.has_bottom`, `.has_border`. Feature: `.has_overlay`. |
| Element modifier | Inner element only | `<element>_<modifier>` | Global (`base.scss`): `.contents_heading`, `.content_compact`, `.items_1`–`.items_6`, `.button_outline`, `.button_secondary`, `.button_tertiary`, `.button_white`, `.button_black`, `.background_desktop`, `.background_mobile`. Local examples: `.media_video`, `.items_<mode>`, `.item_<variant>`, `.button_<icon>`. |
| Element state or JS hook | Inner element only | `<word>` | Runtime states: `.active`, `.disabled`, `.selected`, `.loading`, `.opened`, `.collapsed`, `.expanded`, `.hidden`. JS hook: `.carousel`. |

### Rules

- Always keep the base class with every modifier or state (`class="button button_outline"`, not `class="button_outline"`).
- Use one word after `is_`, `has_`, or `<element>_`. Split combined ideas into two classes (`class="items items_featured items_large"`, not `.items_featured_large`).
- Add a modifier only when two or more variants exist and it changes layout, style, or behavior. Never add label-only classes such as `.items_services`. Make the common look the default.
- Put a shared item modifier on the wrapper (`class="items items_cards"`), not on each `.item`.
- Keep WordPress, WooCommerce, plugin, and library classes (`.sub-menu`, `.gform_wrapper`, `.better_container`) and JS hooks unchanged. Put their top-level styles in `template/styles/base/` or integration stylesheets (such as `template/styles/woo/`), not in `template/styles/blocks/`.

### Section schemes and spacing

- Define any new global color scheme once as `.is_<scheme>` in `template/styles/base/layout.scss` by overriding `--color-*` custom properties.
- `.has_top` and `.has_bottom` set explicit spacing and turn off automatic spacing rules (such as top spacing on the first section or after `.is_dark`, `.is_light`, or `.has_border`).
- Alone, `.has_top` and `.has_bottom` apply full spacing (`--gap-scale-*: 1`). For another scale (`0` = none, `0.5` = half), set `--gap-scale-top` or `--gap-scale-bottom` inline: `<section class="posts_box has_top" style="--gap-scale-top: 0.5">`.
- Use `.has_border` for section dividers. Do not write custom dividers inside blocks.

## CSS custom properties and units

### Naming and order

Use lowercase kebab-case with the type first: `--<type>-<role>[-<part>]` (such as `--width-gallery`, `--height-logo`, `--gap-features`; never `--gallery-width` or camelCase). Order extra parts as role, then variant, state, or axis (`--theme-primary-alt`, `--button-border-disabled`, `--gap-grid-x`).

In `template/styles/includes/properties.scss`, group custom properties in this exact order (base before derived), separated by comments and blank lines:

| Type | Purpose | Examples |
| --- | --- | --- |
| `font` | Font families | `--font-main`, `--font-heading` |
| `size`, `line` | Font size and line height (not layout dimensions) | `--size-content`, `--line-content` |
| `theme` | Global color constants (`:root` only) | `--theme-primary`, `--theme-secondary`, `--theme-tertiary` |
| `color` | Contextual colors overridden per block or scheme | `--color-background`, `--color-heading`, `--color-primary` |
| `button`, `field` | Control colors, borders, and states (sizes use `--height-*`, `--gap-*`, `--size-*`, `--line-*`) | `--button-border-active`, `--field-text-disabled` |
| `shadow` | Shadow presets | `--shadow-small`, `--shadow-regular`, `--shadow-large` |
| `gap` | Spacing, axis gaps, and scale multipliers (`--gap-scale-*`) | `--gap-grid-x`, `--gap-section-side`, `--gap-field-y`, `--gap-scale-top` |
| `offset` | Positional offsets | `--offset-top`, `--offset-section-top` |
| `height`, `width` | Physical heights and widths | `--height-image`, `--width-item` |
| `columns` | Grid column count | `--columns-count` |
| `radius` | Border radii | `--radius-small`, `--radius-regular`, `--radius-large` |
| `mask` | Mask image source | `--mask-image` |

### Rules

- **Colors**: Define `--theme-*` only in `:root`. Map them to `--color-*` in `properties.scss`, then read and override `--color-*` in blocks and schemes. A block with a fixed palette (such as a dark footer) sets its `--color-*` to `--theme-*` on its root (`--color-text: var(--theme-white)`). Read `--theme-*` directly only when an element must ignore section schemes. Use `primary`, `secondary`, and `tertiary` (with `-alt` and `-text`) for accents.
- **Derived `:root` properties**: Properties resolved at `:root` (`--gap-grid-x`, `--gap-grid-y`, `--gap-buttons-x`, `--gap-buttons-y`, `--gap-table-x`, `--gap-table-y`, `--height-field`, `--width-icon`, `--button-*`, `--field-*`, `--shadow-*`) do not update if you change their base property on a block. Override the derived property directly.
- **Reuse and literals**: Reuse a matching custom property even if the design differs slightly. Keep single-use values as plain literals and do not repeat inherited defaults. Add a block-local custom property only when reused across rules or breakpoints in that block; omit the block name prefix, and never invent `--margin-*`, `--padding-*`, or `--space-*` names.
- **Placement**: Put custom properties before regular CSS rules inside any selector or breakpoint. Keep third-party custom properties unchanged.

### Spacing ownership

| Space | Owner | Custom properties or modifiers |
| --- | --- | --- |
| Section top and bottom | Section root | `--gap-section`, `--gap-scale-*`, `--gap-section-top` / `--gap-section-bottom` (read-only), `--offset-section-*`, `.has_top`, `.has_bottom` |
| Section sides | Section root | `--gap-section-side` (do not duplicate on `.fixed`) |
| Content width | `.fixed` | `--width-fixed` or scoped `max-width` |
| Major section parts | `.contents`, `.items`, `.buttons` | `--gap-contents` |
| Rich-text children | `.content` | `--gap-content`, `--gap-heading`, `--gap-list`, `--gap-table` |
| Grid gutters | `.items` | `--gap-grid-x`, `--gap-grid-y` |
| Item width | `.<name>_box` or `.items` | `.items_1`–`.items_6` on `.items`, default `--columns-count` on `.<name>_box`, or `--columns-count` / `--width-item` on `.items` |
| Card padding | `.item` | `--gap-card` |
| Split-layout gap | Inner layout | `--gap-section-inner` |
| Buttons | `.buttons`, `.button` | `--gap-buttons-x`, `--gap-buttons-y`, `--gap-button` |
| Form fields | Field or group | `--gap-field`, `--gap-field-x`, `--gap-field-y` |

### Units

- Use `rem()` for font sizes, line heights, and control sizes (buttons, inputs). Prefer shared typography custom properties.
- Pass Sass breakpoint variables directly to mixins (`@include media_min($tablet_small)`), never `rem()`. Mixins convert them to `rem`.
- Use `px` for all other lengths.

## Components and patterns

### Content and collections

- **`.contents`**: Wraps heading (`h1`–`h3`) and optional `.content`. Add `.contents_heading` to place heading and text beside `.buttons` (inside `.contents`); they stack on smaller screens. Put section-end buttons in a separate `.buttons` after `.items`.
- **`.content`**: Body or rich text. Add `.content_compact` to limit height with a toggle (`content.js` toggles `.collapsed` and `.expanded`).
- **`.items` and `.item`**: `.items` sets `--width-item: calc(100% / var(--columns-count))`. Put `.items_1`–`.items_6` on `.items` only (`.items_1` is always 1 column; `.items_2` applies above `$tablet_small`; `.items_3`–`.items_6` apply above `$desktop_small`, with `.items_5` and `.items_6` using 4 columns below `$desktop_large`). Reset inherited width, margins, and flex rules if a block switches `.items` to CSS Grid. Use block-local `.card` only for non-standard cards or menu tiles.

### Buttons and forms

- Wrap actions in `.buttons` and put `.button` on every button or action link with any variant class.
- Customize block buttons via `--button-*` custom properties. Never copy global button styles.
- In custom `.form_box` HTML, use `.items` (with `.items_*` or `--columns-count`) for field groups, `.item` per field, `<label class="label">`, and `.field` around the control. Keep form plugin classes and hooks unchanged.

### Images, backgrounds, and icons

- Prefix images with `pic_` (`pic_hero.jpg`) and SVG icons with `ico_` (`ico_search.svg`). Set `alt`, `width`, and `height` on every `<img>` (empty `alt=""` only for decorative images).
- Wrap regular images in `.image`. For fixed aspect ratios, add `.image { @extend %image; }` inside the block and set `--height-image` as a percentage.
- Use global `.background` for full-bleed background `<img>` or `<video>`, with `.background_desktop` and `.background_mobile` for separate files.
- Draw inline icons (buttons, links, text) on `::before` or `::after` using `--mask-image` in `currentColor`, with no empty element. On buttons, extend `%button_icon_before` or `%button_icon_after`.
- For standalone icon tiles, use `<div class="icon" style="--mask-image: ..."></div>` and draw the mask on `.icon::before`.
- Use `<img>` instead of a mask for multi-color icons.

### Menus and modals

- **Menus**: Keep `.navigation` (`#main-menu`) > `ul.menu` > `li.submenu.active` > `ul.sub-menu`. Keep menu styles in `template/styles/blocks/header.scss` and preserve IDs, `aria-controls`, and JS hooks (`header.js` toggles `.opened` on open `li` and `.parent` on ancestors).
- **Modals**: Give each `.modal_box` a unique `id="modal_<name>"` and toggle `.is_visible`. Place all `.modal_box` roots at the end of the page after main content and footer.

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

- Declare one `.<name>_box` root per file in `template/styles/blocks/<name>.scss`. Never write unscoped element selectors (`.title`, `.item`, `.image`), `@extend` another `_box`, or import one block file into another.
- Move a repeated pattern to `template/styles/elements/` when more than two blocks use it. Add a new global class to `template/styles/base/base.scss` only after user approval.
- A wrapper block may style a nested block root's layout, visibility, or custom properties, but must not target its inner elements.
- Nest 2–3 levels inside a block (excluding `@include`); use 4 only with a clear reason.
- Name the parent in direct-child selectors (`& > .caption`, not `> .caption`). Nest child elements and states inside their parent (`.link { .title {} }`, `&.opened { .item {} }`; `&:hover > .buttons` is allowed).
- Keep comments to 2 lines maximum, placed above the code.
- Never use `!important`, except to override WordPress or plugin inline styles.
- Use mixins from `template/styles/includes/mixins.scss`: `desktop_large`, `desktop_small`, `tablet_large`, `tablet_small`, `phone_large`, `phone_small`, `media_min($breakpoint)` (starts 1px above `$breakpoint`), `media_max($breakpoint)`, `hover`, and `hoverless`. Never write raw pixel breakpoints (except WordPress admin bar `782` and `600`).

## JavaScript modules

Register behavior with `Twee.addModule(key, selector, callback, deps, multiple)` (loader lives in `template/scripts/app.js`):

```js
Twee.addModule('faq', '.faq_box', function($, wrapper) {

	wrapper.on('click', '.title', function() {
		var item = $(this).closest('.item');
		item.toggleClass('opened').siblings().removeClass('opened');
	});

});
```

- **Parameters**: `key` (unique name), `selector` (`_box` root, shared selector, or `html`), `callback($, wrapper)` (`this` is the DOM element), `deps` (module keys or window globals, checked on `DOMContentLoaded` and `load`), `multiple` (re-run on same element; default `false`). Each run triggers `twee_init_<key>`.
- **One behavior per file**: Put each module in `template/scripts/<name>.js` (bundled into `template/build/scripts.js` via `npm run scripts`).
- **Scope to `wrapper`**: Run queries and delegated events inside `wrapper` (`$('.item', wrapper)`, `wrapper.on('click', '.title', ...)`). Delegate `html` modules to specific targets (`wrapper.on('click', '[data-modal]', ...)`).
- **Classes and `data-*`**: Toggle `is_*` on `_box` roots (`wrapper.addClass('is_menu')`) and plain words on inner elements (`button.addClass('loading')`). Use classes for structural targets (`.faq_box`, `.title`, `.carousel`), and read options or cross-element targets from `data-*` attributes (`data-modal`, `data-loader`).
- **Config and helpers**: Read URLs and UI text from `tw_template`; never hardcode them. Use `Twee` helpers (`debounce()`, `throttle()`, `lockScroll()`, `unlockScroll()`, `runOnce()`, `setCookie()`, `getCookie()`). Call `Twee.runModules(wrapper)` after adding HTML.
- **Events**: Communicate across modules with jQuery events on shared elements (`open` / `close` on `.modal_box`; `reset` / `loaded` on loader sections; `form_success` / `form_error` on forms). Listen for WordPress and WooCommerce events where needed (such as `updated_cart_totals` on `document.body`).

### Libraries

Use these two libraries only. Never add another carousel or lightbox library.

- **Carousels**: [Better Carousel](https://github.com/TwistedAndy/better-carousel). Add `.carousel` to `.items` (`class="items items_3 carousel"`). Item CSS sets axis and alignment; `data-carousel` sets options. Files: `template/plugins/better-carousel.min.js`, `template/scripts/carousel.js`.
- **Popup images and videos**: [Bigger Picture](https://github.com/TwistedAndy/bigger-picture). `template/scripts/picture.js` binds to `html` and opens image, video, YouTube, and Vimeo links in a popup gallery grouped by section. Links with `download` stay normal links. Files: `template/plugins/bigger-picture.min.js`, `template/plugins/bigger-picture.css`, `template/scripts/picture.js`.
- Update libraries by replacing release files from their repository. Never edit `.min.js` or library `.css` files.

## File locations

| Purpose | Location |
| --- | --- |
| Page HTML | `template/*.html` |
| Block styles | `template/styles/blocks/<name>.scss` |
| Shared placeholders | `template/styles/elements/<element>.scss` |
| Global element classes | `template/styles/base/base.scss` |
| Page layout, schemes, and spacing | `template/styles/base/layout.scss` |
| Custom properties, functions, and mixins | `template/styles/includes/*.scss` |
| JavaScript modules | `template/scripts/<name>.js` |
| Third-party libraries | `template/plugins/*` (unmodified release files) |
| Images and icons | `template/images/*` (`pic_*`, `ico_*`) |
| Generated output | `template/build/*` (never edit manually) |

Put platform-specific styles in integration stylesheets (such as `template/styles/woo/*`). Limit inline `style` attributes to per-instance custom properties (`--mask-image`, `--gap-scale-top`, `--gap-scale-bottom`).

### Moving to WordPress (Twee)

This starter kit and the [Twee](https://github.com/TwistedAndy/wp-theme) WordPress theme are separate packages that share the same CSS_BOX rules:

- In Twee, `styles/` and `scripts/` live under `assets/`.
- Page-specific modules and libraries live in `assets/plugins/<name>/` (loaded via `tw_asset_enqueue('<name>')`), including `better` (Better Carousel) and `bigger` (Bigger Picture).
- Twee PHP helpers (`tw_block_attributes()`, `tw_block_buttons()`, `tw_image_attribute()`) output the same block classes and inline custom properties.

## Pre-handoff checklist

1. Keep semantic HTML, valid heading levels, `alt`, `width`, `height`, ARIA attributes, IDs, `data-*` attributes, and WordPress, WooCommerce, or JS hooks.
2. Check all five core rules, modifier groups, `rem()` / `px` units, and custom property reuse.
3. Test desktop, tablet, and phone layouts, realistic text lengths, keyboard navigation, and interactive states.
4. Confirm `template/build/*` was not edited manually, run `npm run styles` (and `npm run scripts` if JavaScript changed) in `template/`, and check that `git diff --check` is clean.

## References

- [CSS_BOX article](https://toniievych.medium.com/css-box-a-better-way-to-organize-css-on-large-projects-88b72841a4f6)
- [CSS_BOX discussion](https://www.reddit.com/r/css/comments/1apomz1/css_box_a_better_way_to_write_css/)
