# clothZ&foldZ System Workflow & Operational Architecture

## 1. End-to-End System Workflow Overview

The clothZ&foldZ operational pipeline translates raw unsorted wardrobe items into a structured, highly optimized storage layout. The workflow executes across five distinct processing phases:

```
+-------------------+      +-------------------+      +-------------------+
|     PHASE 1       |      |     PHASE 2       |      |     PHASE 3       |
| Garment Audit &   | ===> | Folding Execution | ===> | Spatial Drawer    |
| Safety Screening  |      | Engine            |      | Integration       |
+-------------------+      +-------------------+      +-------------------+
                                                            │
                                                            ▼
                           +-------------------+      +-------------------+
                           |     PHASE 5       |      |     PHASE 4       |
                           | Seasonal Rotation | <=== | Accessory Pairing |
                           | & Maintenance     |      | & DIY Construction|
                           +-------------------+      +-------------------+
```

---

## 2. Phase-by-Phase Operational Execution

### Phase 1: Garment Audit & Safety Screening

Before folding, each item passes through a safety decision matrix to protect fabric integrity:

```
                  [ Input Garment ]
                          │
         Is item a Sock / Underwear Pair?
                ├── YES ──> Check Elastic Health: Avoid cuff inversion folds.
                │           Select KonMari Sock Fold or Tri-Fold.
                │
         Is item a Graphic Tee?
                ├── YES ──> Protect Print: Lay face-down on initial flat lay.
                │           Fold sleeves over back to avoid cracking print.
                │
         Is item a Heavy Sweater?
                └── YES ──> Avoid Hangers: Weight causes shoulder bumps/stretching.
                            Select Retail Folding or Shelf Stacking.
```

---

### Phase 2: Folding Execution Engine Workflows

The system routes garments into dedicated folding pipelines based on optimization goals:

#### Pipeline A: Underwear & Boxer Briefs (KonMari vs. Ranger Roll)
1. **KonMari Drawer Method (Daily Storage)**:
   * Lay flat crotch-side up -> Fold left 1/3 inward -> Fold right 1/3 inward -> Fold bottom up 1/3 pleating crotch -> Fold top down to form self-standing square.
2. **Ranger Roll Method (Travel / Compact)**:
   * Lay flat -> Flip top waistband 2.5 inches inside-out -> Fold left 1/3 -> Fold right 1/3 -> Roll tightly from leg hem up -> Flip exposed pocket over roll to lock.

#### Pipeline B: Socks (Elastic-Preservation Workflow)
1. **Texcyle / KonMari Elastic-Safe Fold**:
   * Align pair flat heel-to-heel -> Fold toes up 1/3 -> Fold in half -> File vertically on edge.
   * *System Rule*: Do NOT flip cuff inside out over pair (destroys elastic threads over time).

#### Pipeline C: T-Shirts & Graphic Tees (3-Second Speed vs. File Fold)
1. **3-Second Pinch Fold (High Volume)**:
   * Align collar left -> Pinch Point A (shoulder) & Point B (midbody) -> Cross arm to Point C (hem) -> Lift & tuck opposite sleeve.
2. **KonMari Graphic Tee Fold (Drawer Visibility)**:
   * Lay face-down -> Fold left 1/3 + sleeve -> Fold right 1/3 + sleeve -> Fold in half leaving 1-inch gap -> Fold in thirds -> Stand on edge.

---

### Phase 3: Spatial Drawer Integration & Volume Formulas

The spatial calculation engine computes drawer occupancy using the following geometric models:

1. **Available Drawer Volume ($V_{net}$)**:
   $$V_{net} = (W_{drawer} \times D_{drawer} \times H_{drawer}) \times 0.85$$
2. **Vertical File Packing Formula**:
   $$\text{Max Items per Row} = \lfloor W_{drawer} / W_{unit} \rfloor$$
   $$\text{Max Rows per Drawer} = \lfloor D_{drawer} / D_{unit} \rfloor$$
   $$\text{Total Drawer Capacity} = \text{Max Items per Row} \times \text{Max Rows per Drawer}$$

---

### Phase 4: Storage Accessory & DIY Construction Workflows

#### Workflow 4.1: DIY Felt Accordion Organizer Assembly
1. **Material Prep**: Prepare 5 pre-cut stiff felt sheets ($8\times 12\text{ inches}$).
2. **Glue Grid Line Application**:
   * Sheet 1 to Sheet 2: Apply 2 vertical lines of hot glue ($3\text{ inches}$ from edges).
   * Sheet 2 to Sheet 3: Apply 3 vertical lines of hot glue (center + edges).
   * Alternate 2-line and 3-line patterns through Sheet 5.
3. **Cutting & Assembly**: Cut stack horizontally in half -> Apply 3 glue lines to top of lower stack -> Press upper stack on top -> Pull sides outward to expand expandable accordion cells.

#### Workflow 4.2: DIY Cardboard Folding Board Construction
1. Cut 6 panels of rigid corrugated cardboard ($10\times 12\text{ inches}$ each).
2. Arrange in a $3\times 2$ grid (Total width: $30\text{ inches}$, Total height: $24\text{ inches}$).
3. Tape vertical seams between Column 1 and Column 2, and between Column 2 and Column 3 using heavy-duty duct tape (leaving $2\text{ mm}$ expansion gap).
4. Tape horizontal seam between bottom-center panel and top-center panel. Leave side panels unhinged horizontally.

---

### Phase 5: Seasonal Rotation & Maintenance Workflow

```
[ End of Season ]
        │
        ▼
1. Pre-Cleanout Audit (Eco-Cleanout Rule: Donate, Repair, Recycle)
        │
        ▼
2. Wash & Dry Off-Season Textiles (Prevents moth attraction to body oils)
        │
        ▼
3. Fold via Ranger Roll or Flat Compression Stacking
        │
        ▼
4. Pack in Airtight Vacuum-Sealed Bags or Under-Bed Storage Containers
        │
        ▼
5. Label Container with Seasonal Tag & Set Calendar Reminder for Next Rotation
```
