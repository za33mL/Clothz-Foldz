---
name: clothz-foldz-agent-skill
description: "AI Agent skill for analyzing garment types, extracting folding & storage methods, calculating drawer capacity, and recommending organizational accessories based on grounded wardrobe sources."
allowed_tools:
  - semantic_search
  - execute_command
  - write_to_file
  - view_file
  - list_dir
category: domain-specialist
---

# clothZ&foldZ AI Agent Skill Specification

## 1. Skill Overview & Purpose

The `clothz-foldz-agent-skill` equips an AI coding or agentic assistant with domain-specific capabilities for garment organization, textile-safe folding execution, drawer footprint optimization, and storage accessory matching. 

### Trigger Conditions
Activate this skill when the user requests:
* Extraction or categorization of garment folding methods from wardrobe sources.
* Calculation of drawer space efficiency or optimal grid divider layouts.
* Recommendations for storage tools (fabric boxes, acrylic dividers, double rods, DIY felt dividers).
* Automated creation of wardrobe management apps, interactive guides, or organization workflows.

---

## 2. Input Parameter Schema

```json
{
  "type": "object",
  "properties": {
    "garment_category": {
      "type": "string",
      "enum": ["all", "underwear", "socks", "t-shirts", "pants_jeans", "sweaters", "bedding"],
      "default": "all",
      "description": "Target garment classification to filter analysis."
    },
    "optimization_goal": {
      "type": "string",
      "enum": ["max_space", "speed", "elastic_preservation", "print_protection", "travel_compact"],
      "default": "max_space",
      "description": "Primary goal governing technique selection."
    },
    "drawer_dimensions": {
      "type": "object",
      "properties": {
        "width_cm": { "type": "number", "default": 60.0 },
        "depth_cm": { "type": "number", "default": 40.0 },
        "height_cm": { "type": "number", "default": 15.0 }
      },
      "description": "Physical interior dimensions of target storage drawer."
    },
    "output_format": {
      "type": "string",
      "enum": ["markdown_report", "json_dataset", "interactive_app_spec"],
      "default": "markdown_report"
    }
  },
  "required": ["garment_category", "optimization_goal"]
}
```

---

## 3. Step-by-Step Execution Pipeline

### Phase 1: Source Extraction & Mapping (`extract_garment_matrix`)
1. Call `semantic_search` across notebook sources for queries: `"folding methods"`, `"drawer organizers"`, `"sock folding elastic"`, `"closet design guide"`.
2. Extract all distinct records matching the strict four-attribute relational tuple:
   `Tuple = (Garment_Type, Technique_Name, Step_Sequence, Storage_Accessory_Recommendation)`
3. Map source citations explicitly to each extracted technique.

### Phase 2: Textile Preservation & Goal Filtering (`filter_techniques`)
1. If `optimization_goal == "elastic_preservation"`:
   * **REJECT** any method that stretches outer sock cuffs or flips elastics inside-out (e.g., Military Sock Roll, Flip-and-Tuck).
   * **SELECT** KonMari Sock Fold, Tri-Fold, or Flat Stack.
2. If `optimization_goal == "print_protection"`:
   * **SELECT** KonMari Graphic Tee File-Fold with graphics face-down on initial flat lay.
3. If `optimization_goal == "travel_compact"`:
   * **SELECT** Ranger Roll / Military Fold with inverted waistbands.

### Phase 3: Spatial Drawer Geometry Calculation (`calculate_layout`)
1. Compute Drawer Floor Area: $A_{drawer} = Width \times Depth$.
2. Compute Drawer Usable Volume: $V_{drawer} = A_{drawer} \times Height$.
3. Compute Item Unit Footprint:
   * *Vertical File-Folded T-Shirt*: $10\text{ cm (W)} \times 15\text{ cm (D)} \times 12\text{ cm (H)}$ ($V_{unit} = 1800\text{ cm}^3$).
   * *KonMari Sock Pair*: $6\text{ cm (W)} \times 8\text{ cm (D)} \times 6\text{ cm (H)}$ ($V_{unit} = 288\text{ cm}^3$).
   * *Ranger Rolled Boxer Briefs*: $5\text{ cm (Dia)} \times 12\text{ cm (L)}$ ($V_{unit} = 235.6\text{ cm}^3$).
4. Calculate Max Item Packing Capacity: $N_{max} = \lfloor V_{drawer} / V_{unit} \rfloor \times 0.85$ (incorporating 15% clearance allowance).

### Phase 4: Storage Accessory & DIY Matching (`match_accessories`)
1. **Underwear & Socks**: Match with 16-cell or 24-cell collapsible fabric dividers ($32\times 32\times 10\text{ cm}$) or calculate DIY Felt Accordion cut-list.
2. **Short Hang Garments (Shirts/Jackets)**: Recommend double-hanging rod system set at 42-inch height off floor.
3. **Bulky Knits / Denim**: Recommend short-hang 5-shelf modular stackable units or clear acrylic shelf dividers.
4. **Bedding Sets**: Recommend Pillowcase Envelope Tuck placed on top closet shelf.

### Phase 5: Deliverable Generation & Formatting (`publish_deliverable`)
1. Author output cleanly in native Markdown using structured tables, numbered process steps, and blockquote callouts.
2. Verify all factual assertions against source text passages.
3. Write final output file to `/workspace/out/`.

---

## 4. Error Handling & Quality Enforcement Rules

* **Rule 1 (Strict Grounding)**: Never recommend a fold method, product SKU, or dimension not derived from notebook sources or valid geometric formulas.
* **Rule 2 (No Character Box Drawings)**: Never generate ASCII or box-drawing diagrams (`+---+`, `|`). All layout grids must be represented using native Markdown tables.
* **Rule 3 (No Bracketed Citations in File Artifacts)**: Omit `[1]` citation markers in downloadable Markdown files. Use inline source titles instead.
