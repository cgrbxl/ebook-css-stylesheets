# Ebook CSS Stylesheets

Cross-platform CSS stylesheets optimized for ebook readers (EPUB3, Kindle KF8, MOBI).

## Project Structure

```
├── .github/
│   └── copilot-instructions.md  # AI coding assistant guidelines
├── Soma.css                     # Base Soma blueprint (original)
├── Kindlle2.css                 # Extended version with layout helpers
└── README.md
```

## Stylesheets

### Soma.css
The original Soma blueprint by Jiminy Panoz - a clean, minimal foundation for ebook typography that works across all major reading systems.

### Kindlle2.css  
Extended version with additional layout helpers, page-break utilities, and enhanced formatting options for complex ebook layouts.

## Version Management Strategy

This repository uses branches to manage different formatting approaches:

- `main` - Current stable versions
- `minimalist` - Stripped-down versions for simple books
- `enhanced` - Feature-rich versions with advanced layout options
- `kindle-optimized` - Versions specifically tuned for Kindle devices
- `epub-only` - EPUB3-focused versions without Kindle constraints

## Usage

1. Choose the appropriate stylesheet based on your ebook's complexity
2. For simple text-heavy books: Use `Soma.css`  
3. For books with complex layouts: Use `Kindlle2.css`
4. Customize typography by modifying the mathematical line-height calculations
5. Test across target reading systems (Kindle, Apple Books, Adobe Digital Editions)

## Key Features

- **Cross-platform compatibility**: Works on EPUB3, Kindle KF8, and legacy MOBI
- **Mathematical typography**: Precise line-height and spacing calculations
- **Responsive design**: Adapts to different screen sizes and orientations
- **Vendor prefix coverage**: Full browser/reader compatibility
- **Page break control**: Robust pagination for chapter breaks and front matter

## Development

See `.github/copilot-instructions.md` for detailed development guidelines including:
- Typography system patterns
- Cross-platform compatibility requirements  
- Critical rendering constraints
- Class naming conventions

## Testing

Test stylesheets across these platforms:
- Kindle (KF8 and MOBI formats)
- Apple Books (EPUB3)
- Adobe Digital Editions (EPUB3)
- Google Play Books (EPUB3)
- Various mobile devices and screen sizes