# Futo-Themes

**Now that we can make our own themes I'm keen to optimise this keyboard even further for E-ink.**

Black-and-white, square-keyed themes for [FUTO Keyboard](https://keyboard.futo.org), designed for e-ink screens: no shadows, no gradients, no greys on the keys, and a mid-grey swipe trail so it's visible without leaving much smear.

## Themes

| Theme | Uses images? | Look |
|---|---|---|
| **E-Ink_7** | Yes (9-slice border PNGs) | White keys with black outlines. Functional keys get a heavier outline, enter and active shift are solid black, as are held keys. Transparency at top of keys prevents top row being cropped on Hanvon Clear7. |
| **E-Ink_Black** | No, colours only | White keys on a black surface, so the gaps between keys form the outlines. Square corners come from `roundedness = 0`. Scales to any screen. |
Both use [NV Jost Regular](https://github.com/nicoverbruggen/ebook-fonts).

## Installing

1. Download the theme's `.zip` from this repo.
2. Open the [FUTO theme editor](https://keyboard.futo.tech/theme-editor) and choose **File > Import**.
3. Check the preview and make sure there are no errors (especially contrast errors).
4. Use or publish it from there. FUTO's [theme docs](https://docs.keyboard.futo.tech/theme/advanced) cover the rest.

## Making the keyboard shorter

Themes can't change keyboard height, but FUTO's own settings can. Under **Settings > Keyboard & Typing**:

- **Resizing Keyboard:** adjust the height and width.
- **Number Row:** turn it off to save a row.
- **Action and Suggestions Bar:** turn it off to save the bar above the keys.

## How the theme files work (what the editor doesn't explain well)

A theme is a `theme.txt` plus any images and a font, zipped together.

**Colours**
- Colours come in pairs: `primary` and `on_primary`. The `on_` colour is the text or icon drawn on top of the other one.
- Without custom borders, `keyboard_container` is the key fill and `on_keyboard_container` is the label colour.
- `keyboard_surface` is the keyboard background (the gaps between keys show this).
- `primary` is the focused long-press option, and I believe it is also the swipe trail colour.
- `keyboard_container_pressed` is the fill of a pressed key.

**Custom borders (E-Ink Square)**
- A matchrule picks which keys get which image. **Only the first matching rule applies**, so more specific rules (anything with `pressed`) go above general ones.
- Selectors used here: `normal` (letters), `functional` (darker keys), `action` (enter), `stickyon` (active shift), `spacebar`, `popup`, `morekeysbox`, `morekey`, `pressed`.
- In each `[[asset.border]]` block, `foreground_tint` is the label and icon colour on that key. If a label vanishes, it probably matches the key fill.
- Border images are 9-sliced so they stretch to any key size, and `slicing` sets where the corners end. `padding` positions the label inside the key.
- If the first row's top outline gets clipped by the top of the keyboard view, leave transparent space above the line inside the image.

## Licence

The themes in this repo are released under [CC0 1.0](LICENSE): do whatever you like, no attribution needed.

The [NV Jost font](https://github.com/nicoverbruggen/ebook-fonts) is © Nico Verbruggen and is licensed separately under the [SIL Open Font License 1.1](fonts/OFL.txt).
