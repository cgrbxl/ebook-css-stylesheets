# History Book Structure Guide

This guide shows how to structure your history book content to work with the `historybook.css` stylesheet for proper Kindle formatting.

## Book Structure Order

1. **Title Page** → 2. **Dedication** → 3. **Table of Contents** → 4. **Preface** → 5. **Part I** → 6. **Chapter 1** → 7. **Chapter 2** → ... → 8. **Part II** → 9. **Chapter 3** → ...

Each section automatically starts on a new page.

## HTML Structure Examples

### 1. Title Page
```html
<div class="title-page">
  <h1>Your History Book Title</h1>
  <p class="subtitle">A Comprehensive Study</p>
  <p class="author">By Your Name</p>
</div>
```

### 2. Dedication Page
```html
<div class="dedication">
  <p>To those who came before us<br>
  and those who will follow</p>
</div>
```

### 3. Table of Contents
```html
<div class="table-of-contents">
  <h1>Contents</h1>
  <ul>
    <li>Preface</li>
    <li class="part-entry">Part I: Ancient Times</li>
    <li class="chapter-entry">Chapter 1: The Beginning</li>
    <li class="chapter-entry">Chapter 2: Early Civilizations</li>
    <li class="part-entry">Part II: Medieval Period</li>
    <li class="chapter-entry">Chapter 3: The Middle Ages</li>
    <li class="chapter-entry">Chapter 4: Renaissance</li>
  </ul>
</div>
```

### 4. Preface
```html
<div class="preface">
  <h1>Preface</h1>
  <p>This book explores the fascinating journey of human history...</p>
  <p>Each chapter builds upon the previous...</p>
</div>
```

### 5. Part Dividers
```html
<div class="part-divider">
  <h1>Part I</h1>
  <p class="part-title">Ancient Civilizations</p>
</div>
```

### 6. Chapters
```html
<div class="chapter">
  <h1 class="chapter-title">Chapter 1</h1>
  <h2>The Dawn of Civilization</h2>
  
  <p>The first paragraph has no indent...</p>
  <p>Subsequent paragraphs are indented normally...</p>
  
  <h3>Subsection Title</h3>
  <p>First paragraph after heading has no indent...</p>
  
  <blockquote>
    <p>"History is written by the victors."</p>
  </blockquote>
  
  <p>This paragraph after blockquote has no indent...</p>
  <p>This one is indented normally...</p>
</div>
```

## Key CSS Classes

### Required Structure Classes
- `.title-page` - Title page with centered content
- `.dedication` - Dedication page
- `.table-of-contents` - Table of contents with special list styling
- `.preface` - Preface section
- `.part-divider` - Part divider pages (Part I, Part II, etc.)
- `.chapter` - Chapter sections

### Content Classes
- `.subtitle` - Subtitle on title page
- `.author` - Author name on title page
- `.part-title` - Part title/description
- `.chapter-title` - Chapter title (alternative to h1)
- `.part-entry` - TOC entries for parts (bold)
- `.chapter-entry` - TOC entries for chapters (indented)

## Ulysses Implementation

In Ulysses, use these markup patterns:

### Title Page
```
Title Page
==========

# Your History Book Title

*A Comprehensive Study*

**By Your Name**
```

### Dedication
```
Dedication
==========

*To those who came before us  
and those who will follow*
```

### Chapter Structure
```
Chapter 1
=========

## The Dawn of Civilization

The first paragraph...

Regular paragraph with indent...

### Subsection

Content here...

> "Historical quote here"

More content...
```

## Testing Workflow

1. Apply the `historybook.ulstyle` in Ulysses
2. Structure your content using the classes above
3. Export a test chapter to EPUB
4. Test in Kindle Previewer for both KF8 and MOBI formats
5. Adjust CSS if needed and re-test

The stylesheet ensures each major section starts on a new page and follows Kindle formatting standards while maintaining professional typography throughout.