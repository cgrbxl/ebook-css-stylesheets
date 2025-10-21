# History Book Branch

This branch contains specialized CSS styling for the history book project. It's based on the enhanced Kindlle2.css but with specific adaptations for historical content.

## Branch Purpose
- Develop and test CSS specifically for the history book
- Experiment with styles in Ulysses before finalizing
- Track book-specific design decisions and iterations

## Files in This Branch

### `historybook.css`
Main stylesheet with history book specific enhancements:
- **Enhanced chapter styling**: Centered, uppercase titles with letter spacing
- **Historical quotes**: Improved blockquotes with attribution styling
- **Timeline support**: Special list styling for chronological content
- **Figure enhancements**: Better handling for maps, charts, historical images
- **Historical notes**: Styled sidebar content for additional context

### `historybook.ulstyle`
Ulysses style package for testing in the app before export.

## Key Enhancements for History Books

### Typography
- Larger, more prominent chapter titles
- Underlined section headers for time periods/events
- Better spacing for readability of dense historical content

### Content-Specific Features
- **Blockquotes**: Enhanced for historical quotes with attribution
- **Timelines**: Special `.timeline` class with bullet points and date styling
- **Figures**: Optimized for maps, charts, and historical images
- **Sidebars**: `.aside` styling for historical context and notes

### Testing in Ulysses
1. Install `historybook.ulstyle` in Ulysses
2. Apply to your history book content
3. Test different content types (quotes, timelines, figures)
4. Export samples to check ebook reader compatibility
5. Iterate on the CSS based on results

## Workflow
1. Make changes to `historybook.css`
2. Test in Ulysses with the `.ulstyle` file
3. Export test chapters to EPUB/Kindle
4. Refine based on reader testing
5. Commit changes when satisfied
6. Eventually merge successful changes back to appropriate main branches

## Commit Progress
Track your iterations and what works/doesn't work here as you develop the perfect style for your history book.