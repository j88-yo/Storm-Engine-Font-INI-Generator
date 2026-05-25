# INI Font Markup Generator
For games based on the Storm Engine.

---

## The set consists of two tools:

1. A Photoshop macro that creates a PSD font atlas.
2. An INI generator that creates glyph layout markup for `Fonts.ini`.

---

## General workflow

1. Run the Photoshop macro.
2. Choose the font, texture size, font size, and paddings.
3. Get a PSD with arranged glyphs.
4. If needed, manually adjust individual glyphs, effects, color, or shadows.
5. Export the texture as PNG or TGA with an alpha channel.
6. Run the INI generator.
7. Select the exported texture.
8. Tune symbol detection if the generator found an incorrect number of rectangles.
9. Generate the INI block.
10. Insert the generated section into `Fonts.ini`.

---

## Photoshop macro

The macro creates a new PSD document and places glyphs in the required order.

### The document contains:

- a bottom `Background` layer;
- a main group named after the selected font;
- inside it, groups `line 1`, `line 2`, `line 3`, and so on;
- each glyph on a separate text layer.

All layers remain editable. You can change color, layer style, shadow, outline, and manually move individual glyphs or rows.

---

## Photoshop macro parameters

**Name**  
Name of the new PSD document.

**Width / Height**  
Font texture size in pixels. Recommended size for large fonts: `2048x1024`.

**Font**  
A font from the Photoshop/Windows list.

**Font Size**  
Glyph size in pixels. For `2048x1024`, a typical starting value is `80`.

**Padding**  
Inner spacing around each glyph during layout.

**Spacing X**  
Horizontal spacing between glyphs.

**Spacing Y**  
Vertical spacing between glyph rows.

---

## Important Photoshop recommendations

If glyphs are too close to each other, increase `Spacing X`.

If rows are too close, increase `Spacing Y`.

For large fonts, it is better to work with a `2048x1024` texture. On smaller textures such as `1024x512`, some fonts can produce 1-pixel differences. In-game this may look like uneven text lines. On large textures this effect is usually barely visible.

---

## Texture export

The INI generator requires a texture with a transparent background or a valid alpha channel.

### Supported formats:

- PNG;
- TGA.

If exporting PNG, the background must be transparent.

If exporting TGA, the alpha channel must be correct.

You may keep a black background in PSD for convenience, but during INI generation glyphs must be detected by alpha.

---

## INI generator

The INI generator analyzes the texture alpha channel, finds glyph rectangles, and creates a layout block for `Fonts.ini`.

The generator reads glyphs left to right, top to bottom.

It is important that glyph order on the texture matches the expected order.

---

## INI generator parameters

**Texture file**  
PNG or TGA file used to build INI markup.

**Font name in INI**  
Section name that will be created in the INI file.

**Texture path in INI**  
Texture path written to the `Texture` parameter.

**Alpha sensitivity**  
Integer from `0` to `255`. Higher values reduce influence of semi-transparent pixels.

If shadows or soft edges are included too much, increase the value. If weak glyph pixels are not detected, decrease it.

**Merge glyph parts by X**  
Merges nearby horizontal parts of one glyph. Useful for quotes or ellipsis when split into multiple rectangles.

**Merge line parts by Y**  
Merges nearby vertical parts of one glyph or one line. Useful for symbols like `:`, `;`, `ё`, `Ё`, quotes, and similar cases.

**Space width**  
Written to INI as `Spacebar`.

**Symbol interval**  
Written to INI as `Symbol_interval`.

`Spacebar` and `Symbol_interval` can be adjusted manually in the INI file.

---

## What is created after generation

After successful generation, next to the texture you get:

- an INI file with markup;
- a preview image with red rectangles.

Preview is used for validation: each glyph must be enclosed by exactly one correct rectangle.

---

## Typical issues

### Fewer symbols found than expected

Usually means several neighboring glyphs merged into one rectangle.

### What to do:

- open preview;
- find where one red frame captured two glyphs at once;
- reduce X or Y merge;
- or increase spacing between glyphs in Photoshop.

### More symbols found than expected

Usually means one glyph split into multiple rectangles.

### Common examples:

- ellipsis `...` split into three dots;
- quotes split into two parts;
- `ё` or `Ё` detached from dots;
- `:` or `;` split into parts.

### What to do:

- open preview;
- find extra rectangles;
- increase X or Y merge;
- or manually move glyph parts closer in Photoshop.

### Generator found only 1 symbol

Usually means background is not transparent, or alpha channel is missing/incorrect.

### What to do:

- check PNG/TGA;
- make sure transparent gaps exist between glyphs;
- remove black background before PNG export;
- verify TGA alpha channel.

### Glyphs jump vertically in game

### Check:

- use `Sharp` antialiasing in Photoshop;
- glyphs should be evenly aligned by rows;
- preview should not show overlapping rectangles;
- prefer larger textures, for example `2048x1024`.

### Hyphen or dash looks wrong

Games may use different dash symbols:

- regular hyphen `-`;
- short dash `–`;
- long dash `—`.

All are supported. If one looks wrong, check its rectangle in preview and coordinates in INI. If needed, move the symbol slightly up or down in Photoshop based on preview and in-game result.

### Quotes look incorrect

Game texts may use different symbols: `'`, `` ` ``, `"`, `“`, `”`, `„`, `«`, `»`.

If an incorrect quote appears in game, first verify which exact symbol is in the dialogue text.

---

## Recommended validation order

1. Generate PSD.
2. Export PNG or TGA with alpha channel.
3. Run the INI generator.
4. Check preview.
5. Fix found issues.
6. Regenerate INI.
7. Connect font in game.
8. Check in dialogues:

- Russian letters;
- lowercase and uppercase letters;
- commas, periods, quotes;
- hyphens and dashes;
- spaces and letter interval.

---

## Recommended starting settings

### For Photoshop macro:

- texture: `2048x1024`;
- font size: `80`;
- Padding: `3`;
- Spacing X: `10`;
- Spacing Y: `25`.

### For INI generator:

- alpha sensitivity: `4`;
- merge X: `9`;
- merge Y: `9`;
- space width: `17`;
- symbol interval: `1`.

---

**GitHub:** https://github.com/j88-yo/

**Discord:** https://discord.gg/corsairs-ship-pack-772863144691105816

Made by johnny88 / v1.0
