# Contributing to scverse.org

See the [README](README.md) for the repository layout and how to run the site locally.
This file covers conventions that aren’t obvious from the code.

## Images and dark mode

The site follows the reader’s light/dark preference (Bootstrap sets `color-scheme: light dark` on the page).
Images should work on both backgrounds.

### SVGs

SVGs follow the colour scheme of the page that embeds them, via [`light-dark()`][light-dark], not `@media (prefers-color-scheme: …)`.
Not every renderer supports `light-dark()` (librsvg and resvg don’t, and they are what turn SVGs into thumbnails, previews and PNGs), so each SVG works without it and shows its light-mode colours:

1. Put the **light-mode colours** in a `<style>` block, in presentation attributes (`fill="#000"`), or both.
   Don’t put colours in inline `style="…"` attributes: they override the `<style>` block, so dark mode couldn’t change them.
2. Put the **dark-mode overrides** in an `@supports (color: light-dark(#000, #fff))` block in the same `<style>`.
   Renderers that don’t support `light-dark()` skip the whole block.
   (Repeating the declaration, as in `stroke: #000; stroke: light-dark(…)`, is not enough: resvg then draws no stroke at all.)
3. Inside that block, set `color-scheme: light dark` on the `svg`.
   Without it, an SVG shown via `<img>` or as a CSS background stays in light mode.

Use one class per colour role:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="…">
  <style>
    .outline { stroke: #000 }
    .rule { stroke: #888 }
    .accent { fill: #a00 }
    @supports (color: light-dark(#000, #fff)) {
      svg { color-scheme: light dark }
      .outline { stroke: light-dark(#000, #fff) }
      .rule { stroke: light-dark(#888, #aaa) }
      .accent { fill: light-dark(#a00, #f55) }
    }
  </style>
  …
</svg>
```

For generated figures you’d rather not edit by hand, you can match elements by their light colour instead of a class: `[fill="#ffffff"] { fill: light-dark(#ffffff, #1d1f27) }` (see [`scanpy_holoviews_overview.svg`](static/img/blog/scanpy_holoviews_overview.svg)).

**Single-colour (symbolic) icons** use `currentColor`, so they take the text colour when inlined into HTML.
When the SVG is the document itself (an `<img>`, a favicon, a file opened directly), there is no text colour to take, so set one:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="…" fill="currentColor">
  <style>@supports (color: light-dark(#000, #fff)) { svg:root { color-scheme: light dark; color: light-dark(#000, #fff) } }</style>
  …
</svg>
```

Icons used as a CSS `mask` (the `.i-zulip` etc. classes in [`main.scss`](assets/main.scss)) get their colour from CSS, so their own colours only matter when the file is used any other way.

**Thin outlines** shown at small sizes antialias to a blur once they get thinner than a pixel.
Logos and icons with an outline can keep it at least 1px wide below the size where that happens:

```css
/* stroke width / viewBox width = 1/94, so below ~94px the outline is under a pixel */
@media (max-width: 93px) { .outline { vector-effect: non-scaling-stroke } }
```

Inside an SVG, `max-width` refers to the size the SVG is drawn at, not to the page.

**Check** a new or changed SVG in a browser in both modes, and with `rsvg-convert` or `resvg` for the fallback.
Neither supports CSS variables either, so don’t use `var(--…)` for colours.

**Duplicates:** Hugo leaves symlinks in `static/` out of the build, and the templates check icons with `fileExists`, which doesn’t see Hugo mounts.
So an icon that reuses another image (like [`snapatac2.svg`](static/img/icons/snapatac2.svg), a copy of the scverse logomark) has to be a copy.
Update both when the original changes.

### Raster images in blog posts

Plots with a white background glare in dark mode.
Add the `dark-invert` class to such an image, and in dark mode it is shown with inverted lightness and the same hues (`filter: invert(1) hue-rotate(180deg)`, defined in [`blog.scss`](assets/sections/blog.scss)):

```html
<img src="/img/blog/my_plot.webp" class="dark-invert" style="max-width: 100%;" alt="…" />
```

This suits plots, line art and diagrams.
Don’t use it on photos, logos or anything with colours that carry meaning (e.g. a colour scale, or a brand colour), because the hues come out only approximately right.
For those, make the image work on both backgrounds instead, e.g. as an SVG as described above, or with a transparent background and colours that read on both.

[light-dark]: https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark
