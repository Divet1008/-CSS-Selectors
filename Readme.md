# CSS Selectors Assignment

A foundational web development project demonstrating the use of various CSS selectors—including element, class, ID, descendant, attribute, and pseudo-class selectors—without relying on inline CSS.

## Project Structure

```text
├── index.html   # Main HTML document containing semantic headings, paragraphs, links, and lists
├── style.css    # External stylesheet demonstrating targeted CSS selectors
└── README.md    # Project documentation
```

## Features & CSS Concepts Demonstrated

This project recreates a specific layout and color scheme using pure external CSS:

1. **Element Selectors (`body`, `p`):**
   * Applies the coral-orange background (`#ff7f50`) to the page body.
   * Sets default white styling and font sizing to standard `<p>` elements.

2. **Class Selectors (`.head`):**
   * Applies consistent dark blue (`#00008b`) text styling across multiple heading levels (`<h1>`, `<h2>`, and `<h4>`).

3. **ID Selectors (`#bglime`, `#para`):**
   * Highlights the `<h2>` element with a lime-green background (`#66ff66`).
   * Overrides the default `<p>` element styling on a specific paragraph using higher CSS specificity.

4. **Descendant Selectors (`h2 span`, `p span`, `ul li`):**
   * Targets specific inline `<span>` words inside headings and paragraphs to apply contrasting colors and font sizes without adding extra classes.

5. **Attribute Selectors (`a[href*="..."]`):**
   * Styles anchor (`<a>`) tags uniquely based on substrings in their `href` URLs—avoiding inline styles, classes, or IDs on the links.

6. **Structural Pseudo-Class Selectors (`ol li:nth-child(n)`):**
   * Targets the 2nd (`blue`) and 3rd (`red`) items in the ordered list (`<ol>`) purely by their document position.

## How to Run

1. Download or clone the repository files (`index.html` and `style.css`) into the same directory.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).