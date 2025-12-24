# Architecting Modern UIs: A Three-Stage Render Pipeline

This document outlines a modular architecture for web development called the **Three-Stage Render Pipeline**. This approach separates the process of creating a user interface into distinct, manageable stages, making the codebase cleaner, more scalable, and easier for teams (including AI-assisted ones) to collaborate on.

The pipeline consists of the following stages:
1.  **`Json2Html`**: Transforms raw data into semantic HTML.
2.  **`Html2Functional`**: Adds layout and interactive behavior to the HTML.
3.  **`FunctionalCss2Final`**: Applies the final visual polish and theme.

## The Pipeline Explained

This model ensures a clean separation of concerns, where each file has a single, well-defined responsibility.

| Stage                | Input                | Process                                          | Output                 | Key Concerns                        |
| :------------------- | :------------------- | :----------------------------------------------- | :--------------------- | :---------------------------------- |
| **`Json2Html`**      | Raw JSON Data        | Data-to-Markup Transformation (e.g., Juris.js)   | Semantic HTML          | Structure, Accessibility, Meaning   |
| **`Html2Functional`**| Semantic HTML        | Apply Layout (CSS) & Behavior (JS)               | Interactive Wireframe  | Layout, Positioning, State, Events  |
| **`FunctionalCss2Final`**| Interactive Wireframe| Apply Theming & Aesthetics                       | Final, Polished UI     | Color, Typography, Spacing, Polish  |

---

## Code Example: An Interactive Product Grid

Here is a complete code breakdown for a product grid with hover-activated tooltips, structured according to the pipeline.

### Stage 1: `Json2Html` (Data and Structure)

The process starts with raw data and generates a pure, semantic HTML file.

#### **Input Data (`products.json`)**
```json
[
  {
    "id": "p1",
    "name": "The Artisan Chair",
    "image": "https://images.unsplash.com/photo-1598300042247-d088f8ab3a91?w=600&q=80",
    "stock": 12,
    "materials": "Oak, Linen"
  },
  {
    "id": "p2",
    "name": "Minimalist Lamp",
    "image": "https://images.unsplash.com/photo-1543198126-a8ad3424f469?w=600&q=80",
    "stock": 8,
    "materials": "Aluminum, LED"
  },
  {
    "id": "p3",
    "name": "Ceramic Vase Set",
    "image": "https://images.unsplash.com/photo-1612113429399-2a2f49b9d33c?w=600&q=80",
    "stock": 31,
    "materials": "Stoneware Clay"
  }
]
```

#### **Generated Structure (`index.html`)**
This HTML file links to the stylesheets and scripts from the subsequent stages.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product Grid</title>
    <!-- Stage 2: Layout & Functionality -->
    <link rel="stylesheet" href="styles.iw.css">
    <!-- Stage 3: Polished UI Theme -->
    <link rel="stylesheet" href="styles.pui.css">
</head>
<body>
    <h1>Our Products</h1>
    <div class="product-grid">
        <!-- Items generated from JSON -->
        <div class="product-card" data-product-id="p1">
            <img src="https://images.unsplash.com/photo-1598300042247-d088f8ab3a91?w=600&q=80" id="anchor-p1" alt="The Artisan Chair">
            <div class="tooltip" data-tooltip-for="anchor-p1">
                <h4>The Artisan Chair</h4>
                <p>In Stock: <strong>12</strong></p>
                <p>Materials: Oak, Linen</p>
            </div>
        </div>
        <!-- ... more items ... -->
    </div>
    <!-- Stage 2: Behavior Script -->
    <script src="app.js"></script>
</body>
</html>
```

---

### Stage 2: `Html2Functional` (Layout and Behavior)

This stage makes the application work. It consists of a CSS file for layout (`.iw.css`) and a JavaScript file for interactivity.

#### **Layout: `styles.iw.css` (Interactive Wireframe)**
This file handles all layout and positioning, using modern CSS features like Grid and Anchor Positioning. It contains no aesthetic styling.
```css
/* === LAYOUT: Defines the main grid structure === */
.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    padding: 2rem;
}

/* === ANCHORING: Defines the anchor relationship for tooltips === */
[id^="anchor-"] {
    anchor-name: --product-image;
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.tooltip {
    position: absolute;
    left: anchor(--product-image right);
    top: anchor(--product-image top);
    margin-left: 12px;
}

/* === FUNCTIONAL VISIBILITY & STATE === */
.tooltip { display: none; }
.tooltip.is-visible { display: block; }
```

#### **Behavior: `app.js`**
This script manages user interaction by toggling classes. It does not directly manipulate styles.
```javascript
document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('.product-card').forEach(card => {
        const tooltip = card.querySelector('.tooltip');
        if (!tooltip) return;

        card.addEventListener('mouseenter', () => tooltip.classList.add('is-visible'));
        card.addEventListener('mouseleave', () => tooltip.classList.remove('is-visible'));
    });
});
```

---

### Stage 3: `FunctionalCss2Final` (Theming and Polish)

This final stage applies the visual "skin" to the functional wireframe.

#### **Aesthetics: `styles.pui.css` (Polished UI)**
This file is purely for aesthetics: colors, fonts, shadows, and animations. It does not contain layout rules.
```css
/* === GLOBAL THEME & TYPOGRAPHY === */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
:root {
    --brand-primary: oklch(65% 0.2 260);
    --text-color: #2d3748;
    --surface-bg: #ffffff;
    --border-color: #e2e8f0;
}
body {
    font-family: 'Inter', sans-serif;
    background-color: #f7fafc;
    color: var(--text-color);
}

/* === COMPONENT STYLING: Product Card === */
.product-card {
    background: var(--surface-bg);
    border: 1px solid var(--border-color);
    border-radius: 16px;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.product-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1);
}

/* === COMPONENT STYLING: Tooltip === */
.tooltip {
    background-color: #2d3748;
    color: white;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    animation: fadeIn 200ms ease-out forwards;
}

/* === AESTHETIC ANIMATION === */
@keyframes fadeIn {
    from { opacity: 0; transform: scale(0.95); }
    to { opacity: 1; transform: scale(1); }
}
```

---

## Advanced Example: Adding a Filterable Search Bar

This section demonstrates how to extend the pipeline to handle a more complex component: a filterable search bar that dynamically filters the product grid.

### Stage 1: `Json2Html` (Extended Structure)

The HTML generation now includes a search input field.

```html
<div class="search-container">
    <label for="search-input">Filter Products</label>
    <input type="text" id="search-input" placeholder="e.g., Chair, Lamp...">
</div>

<div class="product-grid">
    <!-- Product cards are generated here as before -->
</div>
```

### Stage 2: `Html2Functional` (Extended Layout and Behavior)

#### **Extended Layout: `styles.iw.css`**
Add layout for the search container and a functional state for hiding filtered items.

```css
/* === SEARCH CONTAINER LAYOUT === */
.search-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 1rem 2rem;
}

/* === FUNCTIONAL STATE: Hidden items === */
.product-card.is-hidden {
    display: none;
}
```

#### **Extended Behavior: `app.js`**
Add filtering logic that toggles the `.is-hidden` class based on search input.

```javascript
document.addEventListener('DOMContentLoaded', () => {
    // ... (existing tooltip logic) ...

    const searchInput = document.getElementById('search-input');
    const productCards = document.querySelectorAll('.product-card');

    searchInput.addEventListener('input', (event) => {
        const searchTerm = event.target.value.toLowerCase();

        productCards.forEach(card => {
            const tooltip = card.querySelector('.tooltip');
            const productName = tooltip.querySelector('h4').textContent.toLowerCase();
            const productInfo = tooltip.querySelector('p').textContent.toLowerCase();
            
            const isMatch = productName.includes(searchTerm) || productInfo.includes(searchTerm);

            if (isMatch) {
                card.classList.remove('is-hidden');
            } else {
                card.classList.add('is-hidden');
            }
        });
    });
});
```

### Stage 3: `FunctionalCss2Final` (Extended Polish)

#### **Extended Aesthetics: `styles.pui.css`**
Add smooth transitions for filtering and style the search input.

```css
/* === SEARCH INPUT STYLING === */
#search-input {
    font-size: 1rem;
    padding: 0.5rem 1rem;
    border: 1px solid var(--border-color);
    border-radius: 8px;
    width: 100%;
    max-width: 400px;
    transition: border-color 0.2s ease;
}

#search-input:focus {
    outline: none;
    border-color: var(--brand-primary);
}

/* === SMOOTH FILTERING ANIMATION === */
.product-card {
    transition: opacity 0.4s ease, transform 0.3s ease, box-shadow 0.3s ease;
}

.product-card.is-hidden {
    opacity: 0;
    transition: opacity 0.4s ease;
}
```

---

## Complete Live Demo

Below is a complete, self-contained HTML file that demonstrates the entire pipeline in action. This file can be saved and opened directly in a modern browser.

**Note:** CSS Anchor Positioning requires browser support. In Chrome/Edge, enable "Experimental Web Platform features" at `chrome://flags`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product Grid - Three-Stage Pipeline Demo</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">

    <style>
        /* ================================================= */
        /*  START: styles.iw.css (Interactive Wireframe)     */
        /* ================================================= */

        /* === LAYOUT: Defines the main grid structure === */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            padding: 2rem;
        }

        .product-card {
            display: flex;
            flex-direction: column;
            position: relative; 
        }

        /* === ANCHORING: Defines the anchor relationship for tooltips === */
        [id^="anchor-"] {
            anchor-name: --product-image;
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .tooltip {
            position: absolute;
            left: anchor(--product-image right);
            top: anchor(--product-image top);
            margin-left: 12px;
            max-width: 200px;
        }

        /* === FUNCTIONAL VISIBILITY: The "off" state for the tooltip === */
        .tooltip {
            display: none;
        }

        /* === STATE: The "on" state, controlled by JavaScript === */
        .tooltip.is-visible {
            display: block;
        }

        /* === SEARCH CONTAINER LAYOUT === */
        .search-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 1rem 2rem;
        }

        /* === FUNCTIONAL STATE: Hidden items === */
        .product-card.is-hidden {
            display: none;
        }

        /* =============================================== */
        /*  END: styles.iw.css (Interactive Wireframe)     */
        /* =============================================== */


        /* =========================================== */
        /*  START: styles.pui.css (Polished UI)        */
        /* =========================================== */

        /* === GLOBAL THEME & TYPOGRAPHY === */
        :root {
            --brand-primary: oklch(65% 0.2 260);
            --text-color: #2d3748;
            --surface-bg: #ffffff;
            --border-color: #e2e8f0;
            --shadow-color: 220 3% 15%;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7fafc;
            color: var(--text-color);
            margin: 0;
        }

        h1 {
            text-align: center;
            padding: 2rem 1rem 0;
            color: var(--brand-primary);
        }

        /* === COMPONENT STYLING: Product Card === */
        .product-card {
            background: var(--surface-bg);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            box-shadow: 0 4px 6px -1px hsla(var(--shadow-color) / 0.1), 0 2px 4px -1px hsla(var(--shadow-color) / 0.06);
            overflow: hidden;
            transition: opacity 0.4s ease, transform 0.3s ease, box-shadow 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px hsla(var(--shadow-color) / 0.1), 0 4px 6px -2px hsla(var(--shadow-color) / 0.05);
        }

        .product-card img {
            border-bottom: 1px solid var(--border-color);
        }

        .product-card.is-hidden {
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        /* === COMPONENT STYLING: Tooltip === */
        .tooltip {
            background-color: #2d3748;
            color: white;
            padding: 0.75rem 1rem;
            border-radius: 8px;
            font-size: 0.875rem;
            line-height: 1.4;
            z-index: 10;
            animation: fadeIn 200ms ease-out forwards;
        }

        .tooltip h4 {
            margin: 0 0 0.25rem;
            font-weight: 700;
        }

        .tooltip p {
            margin: 0;
            opacity: 0.9;
        }

        /* === SEARCH INPUT STYLING === */
        #search-input {
            font-size: 1rem;
            padding: 0.5rem 1rem;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            width: 100%;
            max-width: 400px;
            transition: border-color 0.2s ease;
        }

        #search-input:focus {
            outline: none;
            border-color: var(--brand-primary);
        }

        label {
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        /* === AESTHETIC ANIMATION === */
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        /* ========================================= */
        /*  END: styles.pui.css (Polished UI)        */
        /* ========================================= */
    </style>
</head>
<body>
    <h1>Our Products</h1>
    
    <div class="search-container">
        <label for="search-input">Filter Products</label>
        <input type="text" id="search-input" placeholder="e.g., Chair, Lamp...">
    </div>

    <div class="product-grid">
        <!-- Item 1 -->
        <div class="product-card" data-product-id="p1">
            <img src="https://images.unsplash.com/photo-1598300042247-d088f8ab3a91?w=600&q=80" id="anchor-p1" alt="The Artisan Chair">
            <div class="tooltip" data-tooltip-for="anchor-p1">
                <h4>The Artisan Chair</h4>
                <p>In Stock: <strong>12</strong></p>
                <p>Materials: Oak, Linen</p>
            </div>
        </div>
        <!-- Item 2 -->
        <div class="product-card" data-product-id="p2">
            <img src="https://images.unsplash.com/photo-1543198126-a8ad3424f469?w=600&q=80" id="anchor-p2" alt="Minimalist Lamp">
            <div class="tooltip" data-tooltip-for="anchor-p2">
                <h4>Minimalist Lamp</h4>
                <p>In Stock: <strong>8</strong></p>
                <p>Materials: Aluminum, LED</p>
            </div>
        </div>
        <!-- Item 3 -->
        <div class="product-card" data-product-id="p3">
            <img src="https://images.unsplash.com/photo-1612113429399-2a2f49b9d33c?w=600&q=80" id="anchor-p3" alt="Ceramic Vase Set">
            <div class="tooltip" data-tooltip-for="anchor-p3">
                <h4>Ceramic Vase Set</h4>
                <p>In Stock: <strong>31</strong></p>
                <p>Materials: Stoneware Clay</p>
            </div>
        </div>
    </div>

    <script>
        // =================================== */
        //  START: app.js (Behavior)           */
        // =================================== */
        document.addEventListener('DOMContentLoaded', () => {
            // Tooltip functionality
            const productCards = document.querySelectorAll('.product-card');

            productCards.forEach(card => {
                const tooltip = card.querySelector('.tooltip');
                if (!tooltip) return;

                card.addEventListener('mouseenter', () => {
                    tooltip.classList.add('is-visible');
                });

                card.addEventListener('mouseleave', () => {
                    tooltip.classList.remove('is-visible');
                });
            });

            // Search/filter functionality
            const searchInput = document.getElementById('search-input');

            searchInput.addEventListener('input', (event) => {
                const searchTerm = event.target.value.toLowerCase();

                productCards.forEach(card => {
                    const tooltip = card.querySelector('.tooltip');
                    const productName = tooltip.querySelector('h4').textContent.toLowerCase();
                    const productInfo = tooltip.textContent.toLowerCase();
                    
                    const isMatch = productName.includes(searchTerm) || productInfo.includes(searchTerm);

                    if (isMatch) {
                        card.classList.remove('is-hidden');
                    } else {
                        card.classList.add('is-hidden');
                    }
                });
            });
        });
        // ================================= */
        //  END: app.js (Behavior)           */
        // ================================= */
    </script>
</body>
</html>
```

---

## Benefits of the Three-Stage Pipeline

The separation of concerns provided by this architecture offers several key advantages.

### **For Development Teams**

The pipeline allows different specialists to work independently on their areas of expertise. A data engineer can focus on the `Json2Html` transformation, a UX engineer can work on the layout in `styles.iw.css`, and a visual designer can refine the aesthetics in `styles.pui.css` without interfering with each other's work.

### **For Maintainability**

When a bug occurs or a feature needs to be added, the modular structure makes it immediately clear which file needs to be modified. Layout issues are confined to `.iw.css`, visual inconsistencies to `.pui.css`, and interaction problems to `app.js`.

### **For AI-Assisted Development**

Design tools and AI assistants can better understand the role of each file when they follow clear naming conventions like `.iw.css` and `.pui.css`. An AI can be instructed to "only modify the layout" or "only adjust the color scheme," and it will know exactly which file to target.

### **For Progressive Enhancement**

The pipeline naturally supports progressive enhancement. The HTML from Stage 1 is semantic and accessible even without CSS or JavaScript. Stage 2 adds functionality that works even if Stage 3 fails to load. This ensures a baseline experience for all users, regardless of their browser capabilities or network conditions.

### **For CSS Web 2026**

As modern CSS features like Anchor Positioning, Container Queries, and Scroll-Driven Animations become standard, the `.iw.css` file becomes more powerful. Complex layouts that previously required JavaScript can now be handled declaratively in CSS, reducing the JavaScript bundle size and improving performance.

---

## File Naming Convention Summary

| File Extension | Purpose | Contains | Does NOT Contain |
| :------------- | :------ | :------- | :--------------- |
| `.iw.css` | Interactive Wireframe | Layout, positioning, functional states | Colors, fonts, shadows, decorative styles |
| `.pui.css` | Polished UI | Colors, typography, spacing, animations | Layout logic, positioning, display rules |
| `.js` | Behavior | Event handlers, state management, class toggling | Direct style manipulation, layout calculations |

---

## Conclusion

The Three-Stage Render Pipeline represents a modern approach to web development that embraces the evolving capabilities of CSS while maintaining a clear separation of concerns. By dividing the development process into `Json2Html`, `Html2Functional`, and `FunctionalCss2Final`, teams can work more efficiently, maintain code more easily, and create more performant web applications.

This architecture is particularly well-suited for the "CSS Web 2026" era, where the browser's native capabilities are increasingly powerful, and the role of JavaScript shifts from "doing everything" to "managing state and orchestrating interactions."

---

**Document created by Manus AI**  
**Date:** December 24, 2025
