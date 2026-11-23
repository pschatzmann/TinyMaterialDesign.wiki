# Themes and Fonts

Every widget takes its colors, corner radii, spacing and text fonts from a
single `MaterialTheme<RGB_T>`. Change the theme and the whole UI follows.
This chapter covers what a theme contains, how to pick or customize one,
and how to replace the default bitmap fonts.

## Table of contents

- [What a theme contains](#what-a-theme-contains)
- [Choosing a theme](#choosing-a-theme)
  - [Light and dark](#light-and-dark)
  - [Seed-hue presets](#seed-hue-presets)
  - [Switching the theme at runtime](#switching-the-theme-at-runtime)
- [Customizing colors](#customizing-colors)
- [Shape, spacing and ripple](#shape-spacing-and-ripple)
- [Fonts](#fonts)
  - [Typography slots](#typography-slots)
  - [Using TinyFonts](#using-tinyfonts)
  - [Per-label fonts](#per-label-fonts)
  - [Notes](#notes)

## What a theme contains

`MaterialTheme<RGB_T>` (see `src/TinyMaterialDesign/Theme/MaterialTheme.h`)
bundles four parts:

| Member | Type | Purpose |
|--------|------|---------|
| `colors` | `ColorScheme<RGB_T>` | Material 3 color roles (`primary`, `onPrimary`, `surface`, `outline`, ...) |
| `shape` | `ShapeTokens` | Corner radii `small`, `medium`, `large` and `full` (pills, circular thumbs) |
| `typography` | `Typography<RGB_T>` | The four font slots `label`, `body`, `title` and `headline` |
| `spacing` | `int32_t` | Spacing unit in pixels (default `8`) |

`enableRipple` is a fifth, related setting - see
[Shape, spacing and ripple](#shape-spacing-and-ripple).

Widgets never hard-code colors. They read the roles of their theme, so a
button, a card and a dialog on the same screen always agree.

## Choosing a theme

The header provides ready-made themes. Each one is a function template
that takes the pixel format as its template argument:

| Function | Scheme |
|----------|--------|
| `defaultTheme<RGB_T>()` | Material 3 baseline, light |
| `defaultDarkTheme<RGB_T>()` | Material 3 baseline, dark |
| `blueTheme<RGB_T>()` / `blueDarkTheme<RGB_T>()` | Blue seed hue (210°) |
| `greenTheme<RGB_T>()` / `greenDarkTheme<RGB_T>()` | Green seed hue (140°) |
| `redTheme<RGB_T>()` / `redDarkTheme<RGB_T>()` | Red seed hue (10°) |
| `orangeTheme<RGB_T>()` / `orangeDarkTheme<RGB_T>()` | Orange seed hue (30°) |

Pass the theme to `App` (or to `Screen`) to set it up front:

```cpp
#include <TinyMaterialDesign.h>

App<RGB565> app(DefaultBoard, defaultDarkTheme<RGB565>());
```

If you do not pass a theme, `App` uses `defaultTheme<RGB565>()`.

### Light and dark

Each preset comes as a light/dark pair. Use the `*DarkTheme` variant when
the screen should be dark, for example `blueDarkTheme<RGB565>()`. The
palette changes, but the widgets, shapes and fonts stay the same.

### Seed-hue presets

The named presets are built with `colorSchemeFromHue()` from
`Theme/MaterialColors.h`. You can call it directly to get a scheme for any
hue, which is useful for a brand color:

```cpp
MaterialTheme<RGB565> theme = defaultTheme<RGB565>();
theme.colors = colorSchemeFromHue<RGB565>(270.0f, /*dark=*/false);  // violet
```

### Switching the theme at runtime

`Screen::setTheme()` stores the new theme and pushes it into every widget
the screen owns, including fixed widgets and an open dialog. Widgets that
are already on screen are recolored on the next redraw.

```cpp
MaterialTheme<RGB565> theme = defaultTheme<RGB565>();

void applyTheme(bool dark) {
  theme = dark ? greenDarkTheme<RGB565>() : greenTheme<RGB565>();
  appBar.setColorOverride(theme.colors.primary, theme.colors.onPrimary);
  app.screen().setTheme(theme);
}
```

`Screen` keeps its own copy of the theme, so changing your global `theme`
variable alone is not enough - call `setTheme()` as shown above. Widgets
with an explicit override (such as the `AppBar` above, set with
`setColorOverride()`) keep that override, so update them yourself.
`kitchen-sink.ino` shows the full pattern.

Read the active theme with `app.theme()` or `app.screen().theme()`.

## Customizing colors

Start from a preset and replace the roles you want to change:

```cpp
MaterialTheme<RGB565> theme = defaultTheme<RGB565>();
theme.colors.primary = RGB565(0x1E, 0x88, 0xE5);
theme.colors.onPrimary = RGB565(0xFF, 0xFF, 0xFF);
```

Available roles are `primary`, `onPrimary`, `primaryContainer`,
`onPrimaryContainer`, `secondary`, `onSecondary`, `secondaryContainer`,
`onSecondaryContainer`, `error`, `onError`, `background`, `onBackground`,
`surface`, `onSurface`, `surfaceVariant`, `onSurfaceVariant` and `outline`.

For a single widget only, use its own `setColorOverride()` instead of
changing the theme.

## Shape, spacing and ripple

```cpp
theme.shape.medium = 12;        // corner radius used for medium shapes
theme.spacing = 6;              // spacing unit in pixels
theme.enableRipple = false;     // skip the touch ripple on constrained targets
```

- `shape.small`, `shape.medium` and `shape.large` are the Material 3 shape
  scale in pixels. `shape.full` (default `1000`) makes a fully rounded
  shape; it is clamped to half the widget's size when drawn.
- `enableRipple` controls the circle that grows from the touch point on
  `Button` taps. Turn it off on very small displays or slow boards to save
  the per-frame update and redraw.

## Fonts

The text of all widgets is drawn with the fonts of the theme's `typography`.
Each role is one slot:

| Typography slot | Used by |
|-----------------|---------|
| `label` | buttons, chips, text fields, chart axes, captions (`TypographyRole::kLabel`) |
| `body` | card and dialog text, chart title and footer (`TypographyRole::kBody`) |
| `title` | card, dialog and app bar titles (`TypographyRole::kTitle`) |
| `headline` | large standalone headings (`TypographyRole::kHeadline`) |

### Typography slots

The default theme uses TinyGPU's bitmap fonts:

| Slot | Default font |
|------|--------------|
| `label` | `Font5x7` |
| `body` | `Font8x8` |
| `title` | `Font12x12` |
| `headline` | `Font16x24` |

Each slot is a pointer to a `tinygpu::IFont<RGB_T>`. Any font that
implements this interface can be assigned to a slot.

### Using TinyFonts

To use other fonts, assign them to the slots of a theme.
[TinyFonts](https://github.com/pschatzmann/TinyFonts) gives smooth,
anti-aliased text; its generated fonts are a drop-in replacement.

```cpp
#include <TinyMaterialDesign.h>
#include <TinyFontsGPU.h>    // TinyFonts with the bundled Lato fonts

tinyfonts::TinyGPUFont<RGB565> small(tinyfonts::Lato12);
tinyfonts::TinyGPUFont<RGB565> big(tinyfonts::Lato32);

MaterialTheme<RGB565> theme = defaultTheme<RGB565>();
theme.typography.label = &small;
theme.typography.body = &small;
theme.typography.headline = &big;

App<RGB565> app(DefaultBoard, theme);   // every widget uses the theme's fonts
```

Keep the font objects alive for as long as the theme is used, for example
as globals, as in the snippet above.

### Per-label fonts

A single `Label` can get its own font. A font set on the label takes
priority over the theme's typography role:

```cpp
label.setFont(&big);
```

Passing `nullptr` removes the override, and the label goes back to the
theme's font for its role.

### Notes

- TinyFonts glyphs are sized when the font is generated. For larger text use
  a larger font rather than scaling.
- Fonts are proportional and are not changed at runtime.
- Build with the `TinyFonts` library next to this one (Arduino) or link the
  CMake target `TinyFonts::TinyFonts` (desktop). See the
  [TinyFonts documentation](https://github.com/pschatzmann/TinyFonts/wiki)
  for the font converter and the list of fonts.
