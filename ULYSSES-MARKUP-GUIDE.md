# Ulysses Markup Guide for History Book

With the fixed `.ulstyle` file, you can now use **normal Ulysses markup** and get automatic page breaks! Here's how:

## Simple Structure in Ulysses

Just use H1 headings in this order, and the CSS will automatically handle page breaks and formatting:

```markdown
# Your History Book Title

This is your title page. Any text here will be centered.

# Dedication

To those who came before us
and those who will follow

# Table of Contents

Preface
**Part I: Ancient Times**
    Chapter 1: The Beginning
    Chapter 2: Early Civilizations
**Part II: Medieval Period** 
    Chapter 3: The Middle Ages
    Chapter 4: Renaissance

# Preface

This book explores the fascinating journey...

Your preface content here.

# Part I: Ancient Civilizations

This creates a part divider page.

# Chapter 1: The Beginning

## The Dawn of Civilization

Your chapter content starts here. The first paragraph after a heading has no indent.

This paragraph will be indented normally.

### Subsection Title

More content here.

> This is a blockquote for historical quotes.

# Chapter 2: Early Civilizations

## Agriculture and Settlement

Content for chapter 2...

# Part II: Medieval Period

Another part divider.

# Chapter 3: The Middle Ages

Content continues...
```

## How It Works

The CSS automatically detects:

1. **1st H1** = Title page (centered, large, page break after)
2. **2nd H1** = Dedication (centered, italic, new page)
3. **3rd H1** = Table of Contents (new page)
4. **4th H1** = Preface (new page) 
5. **5th+ H1s** = Parts and Chapters (each on new page)

## Key Points

- **Use only H1 for major sections** (Title, Dedication, TOC, Preface, Parts, Chapters)
- **Use H2 and H3 within chapters** for subsections
- **Normal Ulysses markup** for everything else (bold, italic, lists, quotes)
- **No HTML needed** - just write naturally in Ulysses!

## Installation

1. **Double-click** `historybook.ulstyle` in Finder
2. Ulysses should import it automatically
3. In Ulysses export panel, select **"History Book"** style
4. Export to EPUB or DOCX

## Testing

Try a simple test with just:

```markdown
# My Test Book

Test title page

# Dedication  

Test dedication

# Chapter 1

## First Section

This should start on a new page!
```

The fixed `.ulstyle` file should now work perfectly with normal Ulysses markup!