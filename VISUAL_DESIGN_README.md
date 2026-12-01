# Ozprey — Visual Design

Ozprey is a personal portfolio built around expressive typography, moving
letterforms, and collections of films, music, and books. Its visual character
combines an editorial layout with the atmosphere of a personal archive:
large letters, generous empty space, fine rules, handwritten marks, and
interactive objects that invite exploration.

This README describes the current design in the repository. The shared
design tokens live in [layout.css](src/routes/layout.css).

## Color and canvas

The foundation is a dark charcoal canvas with warm ivory text. A sparse grid
of small dots adds texture across the background. Bright turquoise marks
handwriting, selected items, and interaction details.

| Role | Value | Design token | Use |
| --- | --- | --- | --- |
| Charcoal | `#181818` | `--bg` | Page background and dark ink on pale surfaces |
| Warm ivory | `#EFE5DA` | `--fill` | Text, letter outlines, rules, and navigation surfaces |
| Turquoise | `#01CBC8` | `--heart` | Handwritten accents, active filters, and selected states |
| Background dots | `rgba(49, 49, 49, 0.916)` | `--bgdot` | Subtle radial dots repeated on a `17px × 17px` grid |

Muted labels and dividers use opacity or mixtures of the main colors. Film
artwork and book covers bring their own colors into the otherwise restrained
palette. Music introduces copper and gold through its mirror ball and record
details.

## Typography

Type provides both the visual identity and the information hierarchy.

| Typeface or artwork | Role | Visual effect |
| --- | --- | --- |
| Melodrama | Main headings, large numbers, and collection titles | Expressive serif forms with strong contrast between thick and thin strokes |
| Familjen Grotesk | Body copy, navigation labels, controls, and chart annotations | Clear, compact text that supports the larger display type |
| Clarity Signature | Film titles on the disc-case sticker and beneath the 3D stage | A personal, handwritten quality |
| Custom SVG lettering | Home artwork, the About menu link, the film title, and signatures | Individually drawn shapes that can reveal, move, and transform |

Display headings are often oversized, closely spaced, and set with tight line
heights. Smaller uppercase labels use wider tracking. Collection totals use
large serif numerals, while metadata stays small and quieter. Filled letters
and outline letters recur throughout the design.

## Composition and interface

The portfolio gives each major visual room to occupy the screen. The home
page is a fixed, full-viewport composition; collection pages begin with large
title scenes and continue into charts, objects, and searchable lists.

Fine horizontal rules separate titles, statistics, and archive rows. Most
sections share the page background, keeping the dotted canvas continuous.
Controls use compact labels, simple borders, and turquoise feedback. Cover
art, the music hover card, and the 3D objects provide more concentrated areas
of detail.

Film, music, and book pages share a panel system. In landscape orientation,
panels sit horizontally and move between full-screen views, with small
navigation dots showing the active panel. In portrait orientation, the
sections form a vertical page.

## Home and opening sequence

The opening is a typographic sequence: a centered ivory window expands,
cycles through different S letterforms, and is followed by a drawn signature.
Ripples behind the window introduce the site's interest in motion and touch.

The home scene presents scattered, oversized serif glyphs at different
rotations. Some are outlines; others contain grainy ivory-to-dark gradients
and small sparkling highlights. The arrangement feels like an experimental
type specimen spread across the canvas.

Pointer movement produces a soft liquid distortion and fading outline
traces. Wheel and touch gestures also influence the artwork. Landscape and
portrait screens use separate SVG compositions so the arrangement fits each
orientation. The active home variant is `traces`; alternate wall renderers
and a photographic cat-film intro remain available in the source.

## Navigation and page transitions

An animal-shaped icon in the upper-right corner opens the navigation and
morphs when toggled. The navigation occupies a transparent layer over the
page. A turquoise About link draws itself stroke by stroke near the center.

Along the bottom, small squares grow into bars for Home, Blogs, and Dataviz.
The Dataviz bar expands into Films, Books, and Music. On the home page, the
bars are outlined and fill with ivory on hover or keyboard focus; other
pages use ivory surfaces with dark labels. Current-page labels are
underlined.

Route changes use a charcoal curtain accompanied by many fine, flowing ivory
lines. The sweep travels horizontally on larger layouts and from bottom to
top on portrait phones, connecting navigation to the same drawn language as
the lettering.

## Films

The film collection begins with large custom FILM lettering, an ivory-to-black
gradient, and turquoise signature and heart strokes. A ruled summary strip
places watching totals beneath the title.

The next scene pairs an interactive clear 3D jewel case with a calendar
abacus. The case contains a printed disc and a paper sticker with a
handwritten title, metadata, and a barcode. Dragging turns the case; clicking
opens or closes it. Selecting a film bead updates the artwork and details.

The abacus uses one rod per month and places beads along each rod by watched
date. Bead brightness reflects personal ratings, and favorites carry hearts.
Its rods turn from vertical to horizontal in a narrow chart container.

Later panels show release-decade columns, draggable fish-shaped director
markers, a production-country map, and a searchable film list. These views
retain the shared serif headings, fine rules, and turquoise selection
states. The charts also act as filters for exploring the archive.

## Music

The music page opens with a rotating copper mirror ball, warm golden
reflections, and a large MUSIC title layered across the scene. Listening
totals sit below it in a ruled strip.

A 3D vinyl record and sleeve sit beside an orbital listening chart. Albums
or singles appear as planets: their orbit represents the latest listen, and
their size represents play count. Hovering or focusing an item reveals an
illustrated card with artwork and listening details.

Release-decade and release-year charts, top-ten rankings, and the music list
continue the archive layout. The warm materials give this section its own
atmosphere while the typography and page structure keep it connected to the
rest of the portfolio.

## Books

The books page uses a large Melodrama title, a small turquoise line drawing
of an open book, short captions, and a strip of reading totals.

Its main visual is an interactive shelf. Narrow outlined spines stand along
a shared baseline, ordered by publication year; their heights represent
page counts. Hovered or selected spines lift and turn turquoise. Dashed
spines indicate books without a recorded page count. Selecting a spine
shows its cover and details beside the shelf.

Author and publication-decade charts lead into a searchable index with small
covers, compact metadata, and thin row dividers. Collection, author, decade,
and genre filters connect the shelf and index into one browsing experience.

## Writing and About

Individual essay pages use a magazine-like layout: a large uppercase serif
title, a pale outlined issue number, introductory copy, thin rules, and a
reading column beside small margin labels.

The About page's editorial biography and the blog index's large title and
essay-list layout are currently commented out. Their retained source shows
the same typography and ruled structure, but those page bodies are not
currently rendered. The About design also retains an experimental fisheye
surface component.

## Motion and responsive behavior

Motion carries the design's recurring gestures: writing, revealing,
morphing, drifting, and handling physical objects. Letter entrances are
staggered, rules draw across their sections, and interactive artwork reacts
to movement. The 3D materials add reflections, thickness, and surface detail.

Responsive layouts change the composition as well as its scale. Wide
workspaces pair objects with charts; narrow portrait layouts stack them.
Summary statistics reduce their column count, archive rows simplify their
metadata, and the home artwork changes with orientation. Font sizes and
spacing use fluid viewport-based values with minimum and maximum sizes.

Reduced-motion preferences shorten the opening and remove or settle many
animations, including the menu morphs and page sweep. The home wall retains
an SVG fallback if WebGL fails, and the 3D film stage can show a poster
fallback. Interactive charts and objects include keyboard controls and
labels; several controls use turquoise focus outlines.

## Design source map

| Area | Source |
| --- | --- |
| Shared palette, fonts, and canvas | [layout.css](src/routes/layout.css) |
| Home layout and letter effects | [Home.svelte](src/lib/home/Home.svelte), [WallAlternate.svelte](src/lib/home/wall/WallAlternate.svelte) |
| Opening sequence | [SWindowLoader.svelte](src/lib/home/loaders/SWindowLoader.svelte) |
| Handwriting and navigation bars | [HandwrittenMenu.svelte](src/lib/navigation/HandwrittenMenu.svelte), [MorphingMenu.svelte](src/lib/navigation/MorphingMenu.svelte) |
| Route transition | [PageTransition.svelte](src/lib/navigation/PageTransition.svelte) |
| Collection panel layout | [MoviePanels.svelte](src/routes/movies/MoviePanels.svelte) |
| Film collection | [Movies page](src/routes/movies/+page.svelte) |
| Listening collection | [Music page](src/routes/music/+page.svelte) |
| Reading collection | [Books page](src/routes/books/+page.svelte) |
| Essay layout | [Essay page](src/routes/blog/%5Bslug%5D/+page.svelte) |

For installation and development commands, see the [main README](README.md).
