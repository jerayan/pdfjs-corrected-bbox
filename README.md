# PDF.js with Glyph Path Extraction

Modified PDF.js (version 3.8.162) with added `getGlyphPaths()` API for extracting accurate vector-based bounding boxes from glyph contours.

## Features

- **`getGlyphPaths({ viewport, granularity })`** - New API method on `PDFPageProxy`
  - `granularity: "char"` - Returns bounding boxes for individual glyphs
  - `granularity: "item"` - Returns bounding boxes for text spans (merged glyphs)
  
- **Vector-based bounding boxes** - Calculated from actual glyph path contours, not font metrics
- **Path data extraction** - SVG path data (`pathData`) for each glyph/span
- **Unicode support** - Proper Unicode character mapping with `displayText` for private use area characters
- **Span ID tracking** - Groups glyphs by their original text span

## Usage

```javascript
const page = await pdf.getPage(1);
const viewport = page.getViewport({ scale: 2 });

// Get individual glyph bounding boxes
const glyphBBoxes = await page.getGlyphPaths({ viewport, granularity: 'char' });

// Get text span bounding boxes
const spanBBoxes = await page.getGlyphPaths({ viewport, granularity: 'item' });

// Each result contains:
// - pdfRect: [minX, minY, maxX, maxY] in PDF coordinates
// - text: Original text content
// - displayText: Display text (U+XXXX for private use area chars)
// - pathData: SVG path data string
// - quad: [x1,y1, x2,y2, x3,y3, x4,y4] in viewport pixels
// - isPath: boolean indicating vector path source
```

## Requirements

- Use with `disableFontFace: true` option for best results with custom fonts

```javascript
const pdf = await pdfjsLib.getDocument({ 
  url: 'document.pdf', 
  disableFontFace: true 
}).promise;
```

## Based on

- [PDF.js](https://github.com/nicscott9/pdfjs-dist-3.8.162) version 3.8.162
- Original PDF.js by Mozilla: https://mozilla.github.io/pdf.js/

## License

Apache License 2.0 (same as original PDF.js)
