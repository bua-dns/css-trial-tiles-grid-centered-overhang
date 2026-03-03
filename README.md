# Tile Grid Experiments: Flexbox vs. CSS Grid

This project documents a focused comparison of **Flexbox** and **CSS Grid** for building responsive tile/card layouts with minimal CSS complexity.

## What Was Tested

- Wrapping tile layouts with an arbitrary number of cards
- Content-independent tile sizing using a min/max strategy
- Responsive behavior with as few media queries as possible
- Card structure with consistent sections (`header`, `body`, `footer`)
- Equal visual image headers despite source images with different aspect ratios
- Centering behavior for rows that are not completely filled (typically the last row)

## Criteria

The exploration was guided by these practical criteria:

1. **Scalable wrapping** for any number of tiles
2. **Predictable tile width** independent of text length
3. **Clean responsive behavior** without JavaScript
4. **Low CSS complexity** (economic, readable rules)
5. **Optional centering** of incomplete rows, especially the last row

## Files and Variants

- `testfile-flex.html`: Flexbox baseline (non-centered)
- `testfile-grid.html`: Grid baseline with row-filling behavior
- `testfile-flex-centered.html`: Flexbox variant with centered incomplete rows
- `testfile-grid-centered.html`: Grid-centered experiment (documents current CSS limits)

## Key Findings

### 1) Equal image headers are straightforward

Using a fixed-ratio header box (`16:9`) plus `object-fit: cover` on images reliably normalizes mixed image proportions.

### 2) Grid is best for fully filled rows (except possibly the last)

For row-filling behavior, Grid performed best with flexible tracks (e.g. `minmax(..., 1fr)`), because columns naturally distribute available width across each row.

### 3) Flexbox is best for centering incomplete rows without stretching

With fixed tile width (`flex: 0 0 ...`) and `justify-content: center`, Flexbox cleanly centers rows with fewer items while keeping all cards equally wide.

### 4) Important Grid limitation

Pure CSS Grid cannot generically center **only** the last incomplete row while keeping other full rows in a different alignment mode. Achieving that exact behavior typically requires:

- JavaScript, or
- CSS hacks tied to known column counts (`:nth-child` / `:nth-last-child` patterns + media queries)

## Best Solutions (Recommended)

- **If priority is fully filled rows:** use **CSS Grid** (`testfile-grid.html` style)
- **If priority is centered incomplete rows with fixed card width:** use **Flexbox** (`testfile-flex-centered.html` style)
- **If both are required perfectly at once:** expect trade-offs or use JS / controlled CSS hacks

## Bottom Line

There is no single pure-CSS layout mode that gives all desired behaviors simultaneously without trade-offs. In this exploration:

- **Grid** is strongest for structural row filling
- **Flexbox** is strongest for natural centering of incomplete rows

Choosing the “best” solution depends on which behavior is more important for the interface.
