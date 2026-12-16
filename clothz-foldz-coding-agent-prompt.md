# Hyper-Detailed AI Coding Agent Prompt: clothZ&foldZ Web Application

> **Instructions for the AI Coding Agent**: You are acting as a Senior Lead Full-Stack Engineer and UI/UX Specialist. Your goal is to build a production-ready, highly responsive, single-file interactive web application named **clothZ&foldZ**. The application must be contained entirely in one standalone file (`index.html` or `clothz-foldz-app.html`) using semantic HTML5, modern CSS3 (or Tailwind CSS via CDN), and vanilla ES6+ JavaScript.

---

## 1. Executive Project Brief & System Goal

**Application Name**: `clothZ&foldZ`  
**Purpose**: An interactive garment folding directory, step-by-step visualizer, drawer layout calculator, and storage accessory optimization suite grounded strictly in tested wardrobe organization methods.

### Core Deliverable Requirements
* **Single-File Execution**: Zero build tools or Node package dependencies required. Must run natively in any modern web browser.
* **Strict Source Grounding**: All folding techniques, storage accessory specs, and garment parameters must be driven by the embedded master JSON dataset provided in Section 4.
* **Zero Placeholder Policy**: All UI components, search filters, calculators, and modals must be fully functional upon load.

---

## 2. Target Architecture & Component Layout

The single-page application must feature a responsive top navbar, hero header, tabbed navigation, and 5 primary view modules:

```
+-----------------------------------------------------------------------------------+
|                            clothZ&foldZ Header & Search Bar                      |
+-----------------------------------------------------------------------------------+
|  [ 🔍 Search Garment/Method ]  [ Filter: All Garments ▾ ]  [ Filter: Technique ▾ ]|
+-----------------------------------------------------------------------------------+
|  (Tab 1) Garment & Fold Directory                                                 |
|  (Tab 2) Interactive Step-by-Step Fold Visualizer                                 |
|  (Tab 3) Drawer & Closet Layout Calculator                                        |
|  (Tab 4) Storage Accessory & DIY Guide                                            |
|  (Tab 5) Seasonal Wardrobe Rotation Planner                                       |
+-----------------------------------------------------------------------------------+
|                                 Active Module View                                |
+-----------------------------------------------------------------------------------+
```

---

## 3. Detailed Functional Modules to Implement

### Module 1: Garment & Folding Method Directory (`#directory-view`)
* **Search & Multi-Filter Engine**: Live text filter across garment names, folding techniques, and source titles. Filter tags for: *Space-Saving Rating*, *Elastic-Safe*, *Speed (< 10s)*, *Travel-Ready*.
* **Interactive Method Cards**: Display garment icon, fold name, category tag, difficulty badge, estimated execution time, and primary storage accessory recommendation.
* **Detail Modal**: Clicking a card opens a modal displaying full step-by-step text instructions, source attribution, and a button to load the method directly into the **Fold Visualizer**.

### Module 2: Interactive Step-by-Step Fold Visualizer (`#visualizer-view`)
* **Interactive Step Carousel / Wizard**: Step-by-step navigation (Previous / Next / Auto-Play slideshow).
* **Visual Representation**: CSS-rendered vector/canvas diagram or animated step boxes representing fold orientation (e.g., Left 1/3, Right 1/3, Bottom Tuck).
* **Pro-Tips & Warnings**: Callout badges highlighting key preservation rules (e.g., *"Do not flip sock cuff inside-out to prevent elastic degradation"* for KonMari sock fold).

### Module 3: Drawer & Closet Layout Calculator (`#calculator-view`)
* **Dimensional Inputs**: Drawer Width, Depth, and Height (in cm or inches).
* **Garment Mix Selector**: Input quantities for T-Shirts, Socks, Boxer Briefs, Underwear, Sweaters.
* **Optimization Engine**:
  * Calculates total drawer volume used vs. remaining space.
  * Recommends vertical file-folding vs. stacking based on drawer height.
  * Suggests exact divider layout (e.g., *"Needs two 16-cell fabric boxes + 8cm open lane for rolled shirts"*).
* **Visual Drawer Grid Preview**: Interactive CSS grid rendering top-down representation of drawer footprint and item allocation.

### Module 4: Storage Accessory & DIY Guide (`#accessories-view`)
* **Accessory Catalog**: Detailed specs for 16/24-cell fabric dividers, double hanging rods (42" height), clear acrylic bins, short-hang modular shelves, and under-bed storage containers.
* **DIY Felt Accordion Divider Generator**: Interactive tool where user inputs drawer depth/width, generating exact felt sheet cut-dimensions (e.g., 8x12 in) and hot-glue grid placement diagrams.
* **DIY Folding Board Blueprint**: Interactive schematic showing 3x2 cardboard hinged panel dimensions (10x12 in panels) for homemade t-shirt folders.

### Module 5: Seasonal Wardrobe Rotation Planner (`#rotation-view`)
* **Phase Checklist**: Pre-Cleanout audit -> Sort (Keep/Donate/Recycle) -> Eco-wash -> Container Packing -> Placement.
* **Interactive Container Tagging**: Add off-season items to virtual vacuum-sealed bags or under-bed bins with custom labels and reminder dates for seasonal rotation.

---

## 4. Master Embedded JSON Dataset

Embed the following complete dataset inside the JavaScript state engine:

```json
[
  {
    "id": "boxer-briefs-konmari",
    "garment": "Boxer Briefs",
    "technique": "KonMari Drawer Method",
    "difficulty": "Easy",
    "time_sec": 15,
    "tags": ["Space-Saving", "Drawer-Optimized", "Vertical-File"],
    "accessory": "16-Cell / 24-Cell Fabric Drawer Organizer",
    "source": "HOW TO FOLD MEN'S BOXER BRIEFS: 2 METHODS",
    "steps": [
      "Lay boxer briefs flat on a smooth surface, crotch-side facing up.",
      "Fold left side inward 1/3 toward the center centerline.",
      "Fold right side over the left side, forming a uniform long rectangle.",
      "Fold bottom hem up 1/3 toward the top, pleating crotch corners inward.",
      "Fold top waistband down to create a self-standing rectangular package."
    ]
  },
  {
    "id": "boxer-briefs-ranger",
    "garment": "Boxer Briefs",
    "technique": "Ranger Roll / Military Fold",
    "difficulty": "Medium",
    "time_sec": 20,
    "tags": ["Travel-Ready", "Compact-Roll", "Non-Unraveling"],
    "accessory": "Luggage Packing Cubes / Travel Duffel",
    "source": "HOW TO FOLD MEN'S BOXER BRIEFS: 2 METHODS",
    "steps": [
      "Lay flat with waistband closest to you.",
      "Invert elastic waistband, flipping top 2.5 inches inside-out.",
      "Fold left 1/3 inward, then right 1/3 over center.",
      "Roll tightly from leg openings up toward the waistband.",
      "Pull exposed inside-out waistband pouch over the entire roll to lock."
    ]
  },
  {
    "id": "socks-konmari",
    "garment": "Socks",
    "technique": "KonMari Sock Fold (Elastic-Safe)",
    "difficulty": "Easy",
    "time_sec": 10,
    "tags": ["Elastic-Safe", "Vertical-File", "Quick"],
    "accessory": "24-Cell Fabric Divider or DIY Felt Accordion",
    "source": "How to Fold Socks without Stretching the Elastic - Texcyle",
    "steps": [
      "Lay both socks flat directly on top of each other, heels aligned.",
      "Fold toe section upward 1/3 toward the cuff.",
      "Fold once more or in half so socks form a small upright rectangle.",
      "Store standing vertically on edge in drawer grid without stretching cuff."
    ]
  },
  {
    "id": "socks-square-cross",
    "garment": "Socks",
    "technique": "Square Cross Method",
    "difficulty": "Medium",
    "time_sec": 25,
    "tags": ["Ultra-Neat", "Stackable", "Space-Saving"],
    "accessory": "Acrylic Shallow Drawer Trays",
    "source": "6 Ways to Fold Socks / Atoms Sock Guide",
    "steps": [
      "Lay Sock 1 vertically flat, heel side facing up.",
      "Lay Sock 2 horizontally across Sock 1, forming a perpendicular '+' cross.",
      "Fold Sock 1 toe section up over center and tuck over Sock 2.",
      "Fold Sock 1 cuff section over center.",
      "Fold Sock 2 toe and cuff sections over center, tucking ends into the top pocket."
    ]
  },
  {
    "id": "tshirt-pinch",
    "garment": "T-Shirts",
    "technique": "3-Second Speed Pinch Fold",
    "difficulty": "Advanced",
    "time_sec": 3,
    "tags": ["Speed (< 10s)", "Retail-Standard", "Stackable"],
    "accessory": "Open Dresser Drawers / Closet Shelves",
    "source": "How to Fold T-Shirts FAST: Pinch fold explained",
    "steps": [
      "Lay shirt flat horizontally with collar to your left.",
      "Pinch Point A (shoulder seam halfway to collar) with left hand.",
      "Pinch Point B (middle parallel line down shirt) with right hand.",
      "Cross left hand over right to pinch Point C (bottom hem).",
      "Uncross arms, lift shirt, and tuck loose sleeve under as you lower onto surface."
    ]
  },
  {
    "id": "tshirt-konmari",
    "garment": "T-Shirts / Graphic Tees",
    "technique": "KonMari File Fold",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": ["Print-Preservation", "Vertical-File", "Space-Saving"],
    "accessory": "Deep Dresser Drawers with Acrylic Dividers",
    "source": "How to Fold Graphic Tees Without Damaging the Print",
    "steps": [
      "Lay shirt face down on flat surface, smoothing out graphic print.",
      "Fold left side inward 1/3 and fold sleeve flat across back.",
      "Fold right side inward 1/3 to form a uniform rectangular column.",
      "Fold top collar down to hem leaving a 1-inch gap at bottom.",
      "Fold in thirds upward so shirt stands vertically on edge."
    ]
  },
  {
    "id": "jeans-retail",
    "garment": "Jeans / Pants",
    "technique": "Retail Jean Stack Fold",
    "difficulty": "Easy",
    "time_sec": 15,
    "tags": ["Stackable", "Wrinkle-Free", "Retail-Standard"],
    "accessory": "Short-Hang Modular Shelves (Organized Living)",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "steps": [
      "Button/zip fly, align legs flat, and smooth crotch point flat.",
      "Tuck protruding crotch triangle inward to form a straight vertical edge.",
      "Fold leg hem bottom up approx 4-6 inches.",
      "Fold leg column in half upward to stop just below waistband.",
      "Fold top waistband section back over to form a clean, smooth display edge."
    ]
  },
  {
    "id": "fitted-sheet-hack",
    "garment": "Bedding / Sheets",
    "technique": "1-Minute Simplified Pocket Fold",
    "difficulty": "Medium",
    "time_sec": 45,
    "tags": ["Compact-Storage", "Pocket-Lock", "Linen-Closet"],
    "accessory": "Pillowcase Storage Sleeves / High Closet Shelves",
    "source": "Easy Fitted Sheet Hack in Under 1 Minute",
    "steps": [
      "Lay sheet flat, flip bottom corners inside-out and tuck into top matching corners.",
      "Fold sheet lengthwise into fourths to create a long rectangular strip.",
      "Fold top third down to form a top envelope pocket.",
      "Fold bottom third up and tuck securely inside the top envelope pocket."
    ]
  }
]
```

---

## 5. Technology Stack & Implementation Rules

1. **HTML Structure**: Semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
2. **Styling & Theme**:
   * Include Tailwind CSS via CDN (`https://cdn.tailwindcss.com`) or embed custom CSS using CSS Custom Properties (`--primary: #1e293b; --accent: #0284c7; --bg: #f8fafc;`).
   * Clean typography, dark mode toggle support, and fully responsive layout (mobile breakpoint: 640px).
3. **JavaScript Architecture**:
   * Single global state object `const AppState = { items: [], filtered: [], activeTab: 'directory', visualizerIndex: 0 }`.
   * Reactive DOM render functions for each tab.
   * Event delegation for dynamic click handlers.

---

## 6. Definition of Done & Quality Checks

* [ ] The web app code is completely self-contained in a single file.
* [ ] All 5 modules are functional with smooth UI transitions.
* [ ] Live search filters cards instantly without page reloads.
* [ ] Step-by-step visualizer advances and decrements steps correctly with progress indicators.
* [ ] Layout calculator correctly computes item capacity based on drawer dimensions.
* [ ] Code is free of syntax errors, unescaped characters, or broken DOM selectors.
