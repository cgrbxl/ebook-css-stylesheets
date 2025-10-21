# Simple Ulysses Workflow - Sheet-Based Page Breaks

## The Solution: Each Sheet = New Page

The CSS now automatically creates a **page break for each new sheet** in Ulysses! No special classes needed.

## How to Structure Your Book in Ulysses

Create **separate sheets** for each major section:

### Sheet 1: Title
```markdown
# My History Book

*A Comprehensive Study*

**By Your Name**
```

### Sheet 2: Dedication  
```markdown
# Dedication

*To those who came before us  
and those who will follow*
```

### Sheet 3: Table of Contents
```markdown
# Table of Contents

Preface  
**Part I: Ancient Times**  
&nbsp;&nbsp;&nbsp;&nbsp;Chapter 1: The Beginning  
&nbsp;&nbsp;&nbsp;&nbsp;Chapter 2: Early Civilizations  
**Part II: Medieval Period**  
&nbsp;&nbsp;&nbsp;&nbsp;Chapter 3: The Middle Ages
```

### Sheet 4: Preface
```markdown
# Preface

This book explores the fascinating journey of human history...
```

### Sheet 5: Part I
```markdown
# Part I: Ancient Civilizations

*The dawn of human society*
```

### Sheet 6: Chapter 1
```markdown
# Chapter 1: The Beginning

## The Dawn of Civilization

Your chapter content starts here...

### Subsection Title

More content...

> Historical quote here
```

### Sheet 7: Chapter 2
```markdown
# Chapter 2: Early Civilizations

## Agriculture and Settlement

Content continues...
```

## Key Points

✅ **Each sheet automatically starts a new page**  
✅ **Use normal Ulysses markup** - no HTML needed  
✅ **First sheet gets special title page formatting**  
✅ **All H1s are centered and formatted as section headers**  
✅ **H2 and H3 work normally within chapters**  

## Testing

1. Import the updated `historybook.css` directly in Ulysses
2. Create your sheets as shown above
3. Export to EPUB
4. Test in Kindle Previewer

This approach is much simpler - just organize your content into logical sheets and let the CSS handle the page breaks automatically!