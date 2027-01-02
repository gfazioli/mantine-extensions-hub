---
name: mantine-extensions
description: >
  Read this before building or restyling a page in a React project that uses Mantine (@mantine/core
  in package.json): a landing page, a hero, a section of a home page, a player, a dashboard. It
  says which ready-made component does the job, so that nothing showy is written by hand, and when
  Mantine alone is enough. Covers audio and video players, waveforms, logo strips and marquees, 3D
  and tilting cards, flip cards, page-turning books, cover flow, wallets of payment cards and
  tickets, animated backgrounds, stars, confetti, glass, animated text and borders, clocks,
  countdowns, iOS wheel pickers, before and after sliders, split panes, draggable windows, product
  tours, JSON viewers, QR codes, LEDs, spinners, activity rings, voice and AI orbs, dark mode
  transitions, Finder-like tables, a macOS dock. Also for moving between a Mantine core component
  and a Mantine Extension (@gfazioli/mantine-*).
license: MIT
---

# Mantine Extensions

React components for Mantine 9, one npm package each. They add what Mantine does not have, or take one of its components further. Mantine ships its own Marquee, Splitter, Tour, Tilt, CompareSlider, FloatingWindow, QRCode, JsonViewer and more: often that is the right answer.

## 1. Check the project

Read `package.json`.

- No `@mantine/core`: do not add Mantine for one effect. Say so, and solve the request with what the project has.
- `@mantine/core` below 9: the extensions need 9. Tell the user, do not upgrade on your own.
- Note the exact 9.x version: some core components are recent (Splitter 9.3, Tour and JsonViewer 9.7, Tilt, CompareSlider, QRCode, Stat.Countdown and useCountdown 9.9).

## 2. Choose

Break the request into the pieces of interface it needs. For each one, look it up in the catalogue below and compare both sides:

1. **Mantine is enough**: one of its components does the job. Use it and install no extension. This also settles a tie. A few live in their own package, with their own stylesheet: `@mantine/carousel`, `@mantine/code-highlight`, `@mantine/dates`, `@mantine/notifications`.
2. **An extension fits**: use it. A player, a waveform, an animated background or a 3D effect that you would draw with your own markup and CSS is this case, not the first: the hand-made one does not play, does not respect reduced motion, and has to be maintained.
3. **Neither fits**: build it with Mantine's components and hooks. Do not bend an extension into something else.

For an open request, pick the one or two extensions that carry the idea. A page where everything moves is worse than a page with one good effect.

## 3. Read before writing

Do not write props from memory, and do not copy them from a Mantine component of the same name: they differ (see *Migrating*). Use the first source you have:

1. The `mantine-extensions` MCP server. The catalogue below is what its `list_extensions` returns, so start at `get_extension`: once for the imports, a first example and the outline, then with a `section`, or `get_extension_props`.
2. `https://mantine-extensions.vercel.app/llms/mantine-<name>.md`, one page per extension.
3. After installing, the types in `node_modules/@gfazioli/mantine-<name>/dist/types`.

For Mantine itself: https://mantine.dev/llms.txt.

## 4. Install

- Use the project's package manager, and add only the packages you use: `npm install @gfazioli/mantine-<name>`. Add too what the extension's page lists under *Requires* and the project lacks (`dayjs` for Clock, `@tabler/icons-react` for a few others): not every package manager installs it for you.
- Import the stylesheet once, where the app imports Mantine's, after it. Without it the component renders unstyled, and nothing else warns you:

  ```tsx
  import '@mantine/core/styles.css';
  import '@gfazioli/mantine-marquee/styles.css';
  ```

  If the app imports `@mantine/core/styles.layer.css`, use `styles.layer.css` here too.
- With React Server Components (the Next.js App Router), a file that uses a compound part (`Split.Pane`, `Audio.Waveform`), a hook or a callback needs `'use client'`.
- Style with the theme: `color`, `radius` and `size` take theme keys, and `classNames`, `styles` and `vars` work as in Mantine. Check both color schemes.
- Images, tracks and videos in the documentation's examples are placeholders: use the project's own files.

Then run the project's type check. Tell the user in one line what you chose and why, including when the answer was Mantine alone.

## Migrating

To move a component from Mantine core to an extension or back, read [references/migrate.md](references/migrate.md): the names, units and defaults that differ.

## Catalogue

<!-- catalogue:start (written by `yarn agent-kit:skill` in the Hub's repository) -->

- **Audio** (`@gfazioli/mantine-audio`)
  Choose it when a page plays sound and should look like the rest of the app: a player with a waveform, a live spectrum, speed and volume, captions, or your own controls on the headless useAudio hook.
  Mantine is enough when the browser’s own <audio controls> in a Card will do. Mantine has no audio player.
- **Book** (`@gfazioli/mantine-book`)
  Choose it when pages have to turn like paper, dragged from anywhere on the page: a magazine, a brochure, a comic, a portfolio, a storybook.
  Mantine is enough when the content is read one slide after the other (@mantine/carousel) or page by page (Pagination).
- **BorderAnimate** (`@gfazioli/mantine-border-animate`)
  Choose it when one element has to draw the eye with a moving border (beam, glow, pulse, draw, dash), or a border has to show progress.
  Mantine is enough when a static border, a color or a shadow says it: Paper, Card or Button with their own variants.
- **Clock** (`@gfazioli/mantine-clock`)
  Choose it when the page shows a time of day (an analog face, a digital clock, several time zones), or a countdown on a clock face.
  Mantine is enough when it is a plain countdown on Mantine 9.9 or later: useCountdown or Stat.Countdown. To enter a time, TimeInput or TimePicker of @mantine/dates.
- **Compare** (`@gfazioli/mantine-compare`)
  Choose it when a before and after needs a diagonal divider, a label on each side, a divider that sweeps on its own or limits on its range, or the app runs Mantine 9.0 to 9.8.
  Mantine is enough when a plain left and right or top and bottom comparison is all it takes: CompareSlider.
- **CoverFlow** (`@gfazioli/mantine-cover-flow`)
  Choose it when people choose one of many things they recognise by the cover (albums, books, templates, themes), on a 3D shelf that is a form control with a value.
  Mantine is enough when the slides are content to read one after the other: @mantine/carousel.
- **DepthSelect** (`@gfazioli/mantine-depth-select`)
  Choose it when a few rich cards (plans, versions, steps) are browsed one at a time as a stack that recedes in depth, like Time Machine.
  Mantine is enough when the options are short labels (SegmentedControl, Select) or have to be compared side by side (SimpleGrid of Card, Radio.Card).
- **Device** (`@gfazioli/mantine-device`)
  Choose it when an interface is shown on the thing it runs on: a phone, tablet, laptop, watch, browser or window around live components, for a landing page, a preview of a theme or a responsive view.
  Mantine is enough when it is a plain screenshot with a border: Image in a Paper. The bar of a window is a drawing here: for one to drag, resize and close, see Mantine Window (@gfazioli/mantine-window).
- **DotMap** (`@gfazioli/mantine-dot-map`)
  Choose it when data belongs to places in the world: values by country, offices or servers, routes between cities, on a dotted map of the world or of one continent, with tooltips, keyboard access and an optional legend.
  Mantine is enough when people compare a few countries by number: BarChart of @mantine/charts, or Table. For streets, zoom or panning neither fits: use a map library.
- **DynamicIsland** (`@gfazioli/mantine-dynamic-island`)
  Choose it when something keeps running while people move around the app (an upload, a timer, a track, an agent) and belongs in one pill in the header that opens into controls.
  Mantine is enough when it is a message that comes and goes (@mantine/notifications) or progress inside the page (Progress).
- **Flip** (`@gfazioli/mantine-flip`)
  Choose it when a card has two faces and turns over to show the other: a credit card, a profile, sign in and sign up.
  Mantine is enough when the second content can open below (Collapse), beside (HoverCard, Popover) or in its own tab (Tabs).
- **Glass** (`@gfazioli/mantine-glass`)
  Choose it when a toolbar, a tab bar or a button floats over a photo, a video or moving content and should refract it, like Apple’s Liquid Glass.
  Mantine is enough when a blur is enough (Overlay with blur, or backdrop-filter on Paper), or what is behind is a flat color, where glass shows nothing.
- **JsonTree** (`@gfazioli/mantine-json-tree`)
  Choose it when the data is a live JavaScript value (Dates, Maps, Sets, functions), or has to be searched or edited in place.
  Mantine is enough when it is JSON to read: JsonViewer of @mantine/code-highlight. To type JSON in a form, JsonInput.
- **Led** (`@gfazioli/mantine-led`)
  Choose it when a status light, a panel of them, a dot matrix or a seven-segment display is part of the design: consoles, dashboards, devices.
  Mantine is enough when a dot beside an avatar or a word is all you need: Indicator, or Badge with variant="dot".
- **LensSelect** (`@gfazioli/mantine-lens-select`)
  Choose it when items grow under the pointer like the macOS Dock: a dock, a rating, a row of days, a compact timeline.
  Mantine is enough when the magnification adds nothing: SegmentedControl, Rating or Slider.
- **ListViewTable** (`@gfazioli/mantine-list-view-table`)
  Choose it when a list should feel like the Finder: columns people reorder and resize by dragging, pinned columns, sorting, row selection and a context menu, on data you hand it whole.
  Mantine is enough when the table is read-only: Table. For filters, pagination, grouping, cell editing or thousands of virtualized rows neither fits: use a data grid built on TanStack Table.
- **Marquee** (`@gfazioli/mantine-marquee`)
  Choose it when the strip sits over a photo or a gradient, runs on a tilted 3D plane or a rotating ring, changes direction at a breakpoint, or should stop for reduced motion and keyboard focus.
  Mantine is enough when it is a plain strip of logos or text on a solid background: Marquee of @mantine/core, with nothing to install.
- **Mask** (`@gfazioli/mantine-mask`)
  Choose it when part of the content shows through a soft spotlight that follows the pointer or stays still: a reveal, a zoom, a focus effect.
  Mantine is enough when the whole block is dimmed or hidden: Overlay, Spoiler or Transition.
- **OnboardingTour** (`@gfazioli/mantine-onboarding-tour`)
  Choose it when the tour is part of the design (focus effects, a blurred backdrop, a stepper, responsive popovers), its steps carry typed data, you need to know whether it was finished or skipped, or an element is highlighted without a tour.
  Mantine is enough when a sequence of popovers with the default look fits: Tour of @mantine/core.
- **Orb** (`@gfazioli/mantine-orb`)
  Choose it when a voice or AI feature needs a face that shows whether it is idle, listening, thinking or speaking, and moves with the sound.
  Mantine is enough when the app is only waiting for something: Loader.
- **Parallax** (`@gfazioli/mantine-parallax`)
  Choose it when a card tilts like an Apple TV poster, with light, a moving shadow, layers that float and springs, or has to answer touch and the keyboard.
  Mantine is enough when a hover tilt with a glare and a few layers is enough, on Mantine 9.9 or later: Tilt.
- **Picker** (`@gfazioli/mantine-picker`)
  Choose it when values are chosen on a wheel, as on iOS, above all on touch: a time, a date, a duration, several columns side by side.
  Mantine is enough when a list, a calendar or typing is quicker: Select, NumberInput, or DatePicker and TimePicker of @mantine/dates.
- **QRCode** (`@gfazioli/mantine-qr-code`)
  Choose it when the code is part of the brand (rounded or dotted modules and corners, a color for each part, a logo cut out of the modules), people download or copy it as an image, or the app runs Mantine 9.0 to 9.8.
  Mantine is enough when a square code will do, in a color of yours and with a logo on it: QRCode of @mantine/core.
- **Reflection** (`@gfazioli/mantine-reflection`)
  Choose it when an image or any element should be mirrored on the floor below it, with a fade, a blur or a water ripple.
  Mantine is enough when a shadow is enough: the shadow prop of Paper or Card.
- **RingsProgress** (`@gfazioli/mantine-rings-progress`)
  Choose it when several goals are shown at once as concentric rings, like the Apple Watch, with an entrance, gradients, a glow or a label in the middle.
  Mantine is enough when there is one value, or sections of one ring: RingProgress or SemiCircleProgress.
- **Scene** (`@gfazioli/mantine-scene`)
  Choose it when a hero, a landing page or an empty state needs an atmosphere behind it: gradients, glows, a mesh, stars, snow, confetti, an aurora or a globe, in layers.
  Mantine is enough when the background is a photo (BackgroundImage), a color or one CSS gradient.
- **SchemeToggle** (`@gfazioli/mantine-scheme-transition`)
  Choose it when the light and dark switch should be a moment: the new scheme spreads over the page from the button that was pressed.
  Mantine is enough when the scheme can change at once: an ActionIcon or a Switch with useMantineColorScheme.
- **SelectStepper** (`@gfazioli/mantine-select-stepper`)
  Choose it when people step through a short, ordered list of values with two arrows, one shown at a time: a size, a quality, a month.
  Mantine is enough when the values are numbers (NumberInput), have to be seen together (SegmentedControl) or are many (Select).
- **Spinner** (`@gfazioli/mantine-spinner`)
  Choose it when the wait needs its own look: segments of a chosen shape, a neon glow, a gradient, a progress value, several spinners in one.
  Mantine is enough when any spinner will do: Loader, or LoadingOverlay over a block.
- **Split** (`@gfazioli/mantine-split-pane`)
  Choose it when the resizer is part of the design, or panes need snap points or a layout that follows the breakpoints, or come from a configuration.
  Mantine is enough when panes share the room in proportion, or one keeps a fixed width beside them: Splitter.
- **TextAnimate** (`@gfazioli/mantine-text-animate`)
  Choose it when text itself moves: it enters by letter, word or line, types itself, scrambles, counts, flips like an airport board or rotates between phrases.
  Mantine is enough when only a number rolls to a new value (RollingNumber), or a whole block fades in (Transition).
- **Video** (`@gfazioli/mantine-video`)
  Choose it when a video should have controls in the theme of the app, captions, picture in picture, a background mode, or your own controls on the headless useVideo hook.
  Mantine is enough when the browser’s own <video controls> or an embedded YouTube player inside AspectRatio will do. Mantine has no video player.
- **Wallet** (`@gfazioli/mantine-wallet`)
  Choose it when people pick one of a few things they know by sight (payment cards, tickets, boarding passes, memberships) from a stack: it comes out with its details, and the choice can be a field of a form.
  Mantine is enough when the options are rows of text and an icon (Radio.Card, Select), or a single card is shown and nothing is chosen (Card).
- **WidgetGrid** (`@gfazioli/mantine-widget-grid`)
  Choose it when people arrange a dashboard themselves and the app saves it: tiles they drag, resize in whole cells, remove, and add back from a gallery, by pointer, touch or keyboard, with undo.
  Mantine is enough when the page is arranged in code: Grid or SimpleGrid. When a place on the grid means a day or an hour, @mantine/schedule.
- **Window** (`@gfazioli/mantine-window`)
  Choose it when the app has desktop-style windows: a title bar, resizing from any edge, snapping, position and size kept across reloads, several windows arranged together.
  Mantine is enough when it is one light panel that people drag: FloatingWindow. If it has to block the page, Modal.

<!-- catalogue:end -->
