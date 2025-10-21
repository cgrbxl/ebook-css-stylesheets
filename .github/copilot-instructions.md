# Ebook CSS Stylesheet Project

This project contains CSS stylesheets optimized for ebook readers, particularly EPUB and Kindle formats. The stylesheets are based on the "Soma" blueprint by Jiminy Panoz for cross-platform ebook compatibility.

## Core Architecture

### Cross-Platform Compatibility Strategy
- **Multi-format support**: Styles target EPUB3, Kindle KF8, and legacy MOBI formats
- **Device-specific media queries**: `@media amzn-kf8` and `@media amzn-mobi` for Kindle optimization
- **Vendor prefix patterns**: Always include `-webkit-`, `-moz-`, `-ms-`, and `-epub-` prefixes for properties like `hyphens`, `region-break-before`

### Typography System
- **Base font stack**: Prioritizes classic serif fonts starting with "Minion Pro", falling back to system fonts
- **Precise line-height calculations**: Uses exact decimal values (e.g., `1.04347826`) for mathematical typographic rhythm
- **Hyphenation control**: Disable hyphenation on headings with full prefix coverage: `adobe-hyphenate: none; -ms-hyphens: none; -moz-hyphens: none; -webkit-hyphens: none; -epub-hyphens: none; hyphens: none`

### Page Break Management
- **Multi-property approach**: Always specify both legacy and modern page break properties:
  ```css
  page-break-before: always;
  break-before: page;
  -webkit-region-break-before: always;
  -epub-region-break-before: page;
  ```
- **Chapter structure**: Use `.chapter-start`, `.chapter`, and semantic class patterns for consistent pagination

### Reader-Specific Adaptations
- **Kindle constraints**: KF8 minimum line-height is 1.2; hide video elements completely
- **MOBI fallbacks**: Use keyword font sizes (`xx-large`, `x-large`) instead of em units
- **Small screen handling**: Responsive adjustments for devices under 420px width

## Development Patterns

### Class Naming Conventions
- **Semantic structure**: `.chapter-title`, `.personal-text`, `.preface-page` for document flow
- **Layout helpers**: `.center-vertical`, `.page-break`, `.title-fullpage` for formatting
- **Content types**: `.cover`, `.epub-cover` for media elements

### CSS Organization
1. **Namespace declarations** for XHTML and EPUB
2. **Minimalistic reset** for consistent baseline
3. **Base typography** with precise mathematical spacing
4. **Content-specific styles** (blockquotes, lists, figures)
5. **Media queries** for device adaptation
6. **Layout helpers** for page structure
7. **Fallback styles** for single-file exports

### Critical Constraints
- **Font rendering**: Avoid `text-rendering: optimizeLegibility` - causes missing glyphs on Kindle
- **Video handling**: Always hide video elements in Kindle media queries
- **Margin calculations**: Use percentage-based margins (5%) for consistent indentation across devices

When modifying styles, always test compatibility across EPUB, KF8, and MOBI formats. Maintain the mathematical precision of line-height and spacing calculations to preserve typographic rhythm.