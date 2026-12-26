# Moving between Mantine core and an extension

Nine extensions have a core component that does a similar job. The names look alike and the units, defaults or directions often differ: go through the row of each prop the code uses.

Before moving **to an extension**, name the feature that needs it. If there is none, stay on core. Before moving **back to core**, check that the code uses nothing from the "Lost" line, and that the installed Mantine 9.x has the component.

In both directions: change the import, add or remove the package and its `styles.css` import, map the props, move `classNames`, `styles` and `theme.components` entries to the selectors of the new component, then run the type check and look at the page. A prop missing here is documented in the extension's page (`get_extension_props`) or on mantine.dev.

## Marquee ⇄ @gfazioli/mantine-marquee

Core since 9.0. The extension accepts every core prop, so the import can change alone. To keep the same look, check these:

| Core | Extension |
| --- | --- |
| `duration` in **milliseconds**, 100000 by default | `duration` in **seconds**, 20 by default: divide by 1000, and set `duration={100}` where it was left out |
| `fadeEdges` on by default | off by default: add `fadeEdges` |
| `fadeEdgeSize` 5% by default | 11% (`xs`) by default: `fadeEdgeSize="5%"` |
| `repeat` 4 by default | 2 by default: add it where the content is narrower than the box |
| `fadeEdgeColor="red"` is the CSS color | the theme's red |

Back to core: multiply `duration` by 1000, `vertical` becomes `orientation="vertical"`, and `gap` and the orientation take one value, not a breakpoint map.
Lost: `variant="isometric"` and `"circle"`, the fade over a photo or a gradient (core paints a color), elliptical and four-sided fades, stopping for reduced motion and for keyboard focus, right-to-left.

## Splitter ⇄ @gfazioli/mantine-split-pane

Core since 9.3. **`orientation` means the opposite**: in core it is the direction of the panes, in `Split` the direction of the divider.

| Core Splitter | Split |
| --- | --- |
| `orientation="horizontal"` (default, side by side) | `orientation="vertical"` (default) |
| `orientation="vertical"` (stacked) | `orientation="horizontal"` |
| handles are drawn between the panes | write `<Split.Resizer />` between the panes, or set `autoResizers` |
| `Splitter.Pane` `defaultSize`, `min`, `max`: a number is a **percentage** | `Split.Pane` `initialWidth`, `minWidth`, `maxWidth` (`initialHeight`, `minHeight`, `maxHeight` when stacked): a number is **pixels**, so 50 becomes `"50%"` |
| beside a fixed pane (`"240px"`), a number is a share of **what is left** | keep `"240px"`, and give the other pane `grow` instead of a size: as `"100%"` it would squeeze the fixed one |
| `sizes={[50, 50]}`: numbers are **shares** | `sizes={['50%', '50%']}`: numbers are **pixels**. Beside a fixed pane use `grow`, as above, not a percentage |
| `onSizeChange` on every move, each size in the unit it was declared in | `onSizesChanging` on every move, `onSizesChange` at the end, **always in pixels**: do not put them back into `sizes` as percentages |
| `splitterRef` | `splitRef` |
| `onCollapseChange(index, collapsed)` on the splitter | `onCollapseChange(collapsed)` on the pane |
| `handleColor`, `lineSize`, `withHandle` | `color`, `size`, `withKnob` |

Lost going back: snap points, breakpoint maps for orientation and sizes, `Split.Dynamic`, resizer variants and gradients, `collapsedSize`.

## Tour ⇄ @gfazioli/mantine-onboarding-tour

Core since 9.7. Core takes the steps as children, the extension as data, and wraps the part of the page it explains.

| Core Tour | OnboardingTour |
| --- | --- |
| `<Tour.Step target="#save" title="Save">text</Tour.Step>` | `{ id: 'save', target: '#save', title: 'Save', content: 'text' }` in the `tour` array; without `target`, the child with `data-onboarding-tour-id="save"` |
| `active` | `started` |
| `onClose` | `onOnboardingTourEnd`; `onOnboardingTourComplete` and `onOnboardingTourSkip` tell the two endings apart |
| `step`, `defaultStep`, `onStepChange`, `onStepOpen`, `onStepClose` | same names |
| `spotlightPadding`, `spotlightRadius` | `cutoutPadding`, `cutoutRadius` |
| `closeOnEscape`, `closeOnOverlayClick`, `mode`, `stepTransitionDuration` | same names; the move between steps is 300 ms in core, off here |
| the target cannot be clicked, unless `withOverlayInteraction` | the target can be clicked, unless `focusRevealProps={{ disableTargetInteraction: true }}` |

Lost going back: focus effects, the blurred backdrop, the stepper, functions as `title` or `content`, typed step data, `loop`, `OnboardingTour.FocusReveal` on its own.

## FloatingWindow ⇄ @gfazioli/mantine-window

Core since 9.0. Core is a bare surface you mount and unmount; `Window` has its title bar and stays mounted.

| Core FloatingWindow | Window |
| --- | --- |
| `{visible && <FloatingWindow>}` with your own close button | `opened`, `onClose`, `title` |
| `initialPosition={{ top, left }}` | `defaultY`, `defaultX` |
| `w`, or `dimensions={{ initialWidth, initialHeight, minWidth, … }}` | `defaultWidth`, `defaultHeight`, `minWidth`, `maxWidth`, `minHeight`, `maxHeight` |
| `<FloatingWindow.ResizeHandle />` | built in: `resizable="both"`, `"horizontal"`, `"vertical"` or `"none"` |
| `enabled={false}` | `draggable="none"` |
| `dragHandleSelector` | `draggable="header"`; `data-no-window-drag` on what must not drag |
| `constrainToViewport` | on by default (`keepInBounds`) |
| `setPositionRef` | controlled `x` and `y` |
| always fixed to the viewport | the same, or inside its parent with `withinPortal={false}` |

Lost going back: the title bar, collapse, eight resize handles, snapping and zones, `Window.Group`, `persistState`, the ScrollArea.

## Tilt ⇄ @gfazioli/mantine-parallax

Core since 9.9.

| Core Tilt | Parallax |
| --- | --- |
| `maxRotate`: the angle at the edge, 15 by default | `threshold`: the whole swing, so **twice** the angle at the edge, 40 by default: `maxRotate={15}` is `threshold={30}` |
| `withGlare` | `glareEffect glareType="spot"` |
| `transitionDuration` (the moves, 150 ms) | `hoverTransitionDuration` |
| `resetTransitionDuration` (the return) | `transitionDuration` |
| `perspective`: a number is rem-scaled | a number is px |
| `Tilt.Layer` `depth`, `shift` (20 by default) | `Parallax.Layer` `depth`, `shift` (write `shift={20}`: left out, the layer follows the rotation) |
| `trackWindow`, `resetOnLeave`, `radius` | same names; `Parallax` also resets when the pointer leaves the window |

Lost going back: the light, the shadow, springs, `hoverScale`, touch and keyboard, `onRotationChange`, `disabled`, resting poses.

## CompareSlider ⇄ @gfazioli/mantine-compare

Core since 9.9.

| Core CompareSlider | Compare |
| --- | --- |
| `before`, `after` | `leftSection`, `rightSection` |
| `orientation="horizontal"`, `"vertical"` | `angle={0}`, `angle={90}` |
| `changePositionOnHover` | `variant="hover"`, with `withHandle` to keep the handle |
| a press anywhere moves the divider | `changePositionOnPress` |
| `keyboardStep` 5 by default | 1 by default |
| the height comes from `h` or a style | `aspectRatio`, `"16/9"` by default |
| square corners | rounded, `md` by default: `radius={0}` |
| `position`, `defaultPosition`, `onPositionChange`, `handle`, `withHandle`, `transition`, `disabled` | same names |

Lost going back: diagonal dividers, labels, `autoPlay`, drag bounds, `handleOnly`.

## QRCode ⇄ @gfazioli/mantine-qr-code

Core since 9.9. Same name, so rename one import if both are in a file.

| Core QRCode | Extension |
| --- | --- |
| `margin`, 4 modules by default | `quietZone`, 1 by default: `quietZone={4}` for the same code, and always on a dark page |
| `size` in rem or CSS, 160 by default | the same, and `xs` to `xl` |
| `bg`, `bdrs` style props | `background`, `radius` |
| `color` black by default | `dark` by default |
| `logo` | `logo`, or `image` with a URL, which stays in the downloaded file (for PNG, JPEG and WebP, if its server allows CORS) |
| `encodeQR` | `getQRCodeMatrix` |
| `theme.components.QRCode` | `theme.components.GfQRCode` |

Lost going back: `dotStyle`, `cornerStyle`, the logo cut out of the modules, `useQRCodeDownload`.

## JsonViewer ⇄ @gfazioli/mantine-json-tree

Core since 9.7, in `@mantine/code-highlight`.

| JsonViewer | JsonTree |
| --- | --- |
| `value` | `data` |
| the root is open and shows its children (`defaultExpandDepth` 1 by default) | **closed** by default: `defaultExpanded maxDepth={1}` for the same view |
| `defaultExpandDepth={3}` | `defaultExpanded maxDepth={3}`; 0 becomes 1, since core never closes the root |
| `expandedPaths`, `onExpandedPathsChange` | `expanded`, `onExpandedChange`: the paths are written differently, start from `root` |
| `onValueSelect(path[], value)` | `onNodeClick(path, value)`, the path as a string |
| `withTypes`, `withSize` | `showValueTypes`, `showItemsCount` |
| `withControls`, `withCopyButton`, `withCopy` | `withExpandAll`, `withCopyAll`, `withCopyToClipboard` |
| `withLineNumbers` | `showLineNumbers` |
| `highlightItems` map | `highlightNode` function |
| `fontSize`, `radius` | `size`, `borderRadius` |
| `indentWidth` 16 by default | 32 by default |
| `maxDisplayLength` 100 by default | off by default: set it for long lists |
| the root has no name | it is called `root`: `rootName={false}` |

Lost going back: search, editing, Dates, Maps, Sets, functions and other values JSON cannot hold, the title bar, indent guides.

## useCountdown and Stat.Countdown ⇄ @gfazioli/mantine-clock

Core since 9.9.

| Core `useCountdown` | `useClockCountDown` |
| --- | --- |
| `targetDate` | same name |
| `countStart` in milliseconds | `hours`, `minutes`, `seconds` |
| `autoStart`: on for `targetDate`, **off** for `countStart` | `enabled`: **on** by default in both cases |
| `interval` | `updateFrequency` |
| `onComplete`, `onTick` | `onCountDownCompleted`, `onTick` |
| `count`, `formatted.hours` | `totalMilliseconds`, `hours`; `formatted` is a string here |
| `start` also resumes, and runs again after the end; `stop` | `start`, `resume`, `pause`; `start` after the end needs `restartOnStart` |
| `reset` stops | `reset` starts again when `enabled` |

`Stat.Countdown` (`value`, `format`, `onFinish`) becomes `Clock.Countdown` (`targetDate`, `format`, `onCountDownCompleted`). Core rounds up to the next second: add `roundUp` for the same digits.
Lost going back: a countdown on a clock face, a displayed countdown from a duration.
