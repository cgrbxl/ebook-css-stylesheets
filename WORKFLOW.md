# Ebook CSS Version Management Workflow

## Branch Strategy

### Main Branch (`main`)
- Current stable versions of all stylesheets
- Production-ready code
- Tested across all target platforms

### Feature Branches

#### `minimalist`
For simple, text-heavy books:
- Stripped-down Soma.css
- Minimal layout helpers
- Focus on typography and readability
- Smaller file size

#### `enhanced` 
For complex layouts and rich content:
- Extended Kindlle2.css features
- Advanced page layout utilities
- Multiple cover page options
- Enhanced typography controls

#### `kindle-optimized`
Kindle-specific optimizations:
- KF8/MOBI specific features
- Kindle rendering optimizations
- Video element handling
- Font rendering fixes

#### `epub-only`
EPUB3-focused without Kindle constraints:
- Modern CSS3 features
- Advanced typography
- No legacy MOBI limitations
- Enhanced accessibility

## Workflow Commands

### Switch between versions:
```bash
# Work on minimalist version
git checkout minimalist

# Work on enhanced version  
git checkout enhanced

# Work on Kindle-optimized version
git checkout kindle-optimized

# Work on EPUB-only version
git checkout epub-only

# Return to main
git checkout main
```

### Create a new version:
```bash
# Create new experimental branch
git checkout -b experimental-layout main

# Make changes, test, commit
git add .
git commit -m "Add experimental layout features"

# Merge back to appropriate branch when ready
git checkout enhanced
git merge experimental-layout
```

### Release management:
```bash
# Tag stable releases
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```

## Testing Checklist

Before merging to main:
- [ ] Test in Kindle Previewer (KF8 and MOBI)
- [ ] Test in Apple Books
- [ ] Test in Adobe Digital Editions  
- [ ] Test on mobile devices
- [ ] Validate CSS syntax
- [ ] Check cross-browser compatibility