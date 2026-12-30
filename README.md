# Miranda Sans

**[Try Miranda Sans and download it for free](https://thunatype.com/typefaces/miranda-sans)** | [Get it on Google Fonts](https://fonts.google.com/specimen/Miranda+Sans) | [Fonts that pair well with it](https://thunatype.com/guides/miranda-sans-font-pairings)

Miranda Sans is a contemporary, slightly techy sans serif typeface, designed to be easy to read on screens.

It has closed shapes, a consistent rhythm and predictable behavior across weights, which makes it suitable for interfaces, long-form text and editorial design.

Miranda Sans is available as a variable font and includes carefully crafted static instances for environments where variable fonts are not supported.

<br>

[![Miranda Sans Image 1](documentation/article/image-1.png)](https://thunatype.com/typefaces/miranda-sans)

## Information

- Variable font with a continuous weight axis
- Optimized for screen readability
- Balanced proportions and closed apertures
- Carefully tuned spacing and kerning
- Common Latin ligatures
- Broad Latin language support

## Example images
[![Miranda Sans Image 2](documentation/article/image-2.png)](https://thunatype.com/typefaces/miranda-sans)

[![Miranda Sans Image 3](documentation/article/image-3.png)](https://thunatype.com/typefaces/miranda-sans)

[![Miranda Sans Image 4](documentation/article/image-4.png)](https://thunatype.com/typefaces/miranda-sans)

[![Miranda Sans Image 5](documentation/article/image-5.png)](https://thunatype.com/typefaces/miranda-sans)

## Variable font

Miranda Sans is provided as a [variable font](https://github.com/maxthunberg/miranda-sans/tree/main/fonts/variable) with a `wght` axis, allowing precise control over typographic weight while reducing file size and complexity.

Variable fonts enable smoother typographic hierarchies and more flexible design systems compared to traditional static fonts.

## Static fonts

[Static instances](https://github.com/maxthunberg/miranda-sans/tree/main/fonts/ttf) are included for compatibility with older environments and workflows that do not support variable fonts.

## Download webfonts (.woff2) 
Ready to use on your website. [Download via this link](https://github.com/maxthunberg/miranda-sans/tree/main/fonts/webfonts).

## Usage

### CSS example

```css
@font-face {
  font-family: "Miranda Sans";
  font-style: normal;
  font-weight: 400 700;
  font-display: swap;
  src: url("MirandaSans[wght].woff2") format("woff2");
}

body {
  font-family: "Miranda Sans", Arial, Helvetica, sans-serif;

  // CSS below is recommended for better rendering
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```
Here are all styles supported by Miranda Sans:

| Roman (upright) name | Italic name          | Weight
| -------------------- | -------------------- | ------------
| Regular              | Italic               | 400
| Medium               | Medium Italic        | 500
| SemiBold             | SemiBold Italic      | 600
| Bold                 | Bold Italic          | 700

## Building the fonts

The fonts are built from the Glyphs sources in `sources/` with [gftools](https://github.com/googlefonts/gftools). The Python packages needed are listed in `requirements.txt`.

Create a virtual environment and install the packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then run the build script. The virtual environment must be activated first, as the script does not do this itself:

```bash
source .venv/bin/activate
./scripts/build_fonts.sh
```

The script builds the variable, static (TTF and OTF) and web fonts, applies fixes to font metadata and naming, and runs FontBakery checks on the variable and static TTF fonts.

**Note:** The script deletes and replaces existing font files in `fonts/`.

## About designer

Miranda Sans is designed by [Max Thunberg](https://thunatype.com/about) at [thuna type](https://thunatype.com), a small Swedish type foundry.

