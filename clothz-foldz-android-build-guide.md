# clothZ&foldZ — Android Build Guide

**A single, implementation-ready specification for rebuilding the clothZ&foldZ wardrobe system as a native Android app.**

| Field | Value |
| :--- | :--- |
| Document | Android Build Guide, v1.0 |
| Prepared | 2026-12-03 |
| Web reference | `clothz-foldz-app.html` — 41 techniques, 164 steps, 5 modules, 19 garment shapes, 26 fold overlays |
| Target | Android, Kotlin + Jetpack Compose |
| Form factors | Phones, tablets, foldables, ChromeOS |
| Delivery | Offline-first, no account, no network permission |
| Content | Bundled read-only JSON + local preference store |
| Status | Complete specification; ready to hand to an Android team |

---

## Table of contents

0. [How to use this document](#0-how-to-use-this-document)
1. [Product definition](#1-product-definition)
2. [Platform and architecture](#2-platform-and-architecture)
3. [Design system](#3-design-system)
4. [Information architecture and navigation](#4-information-architecture-and-navigation)
5. [Content model and dataset contract](#5-content-model-and-dataset-contract)
6. [Screen specifications](#6-screen-specifications)
7. [Illustration system](#7-illustration-system)
8. [Geometry engine](#8-geometry-engine)
9. [Accessories and DIY module](#9-accessories-and-diy-module)
10. [Seasonal rotation and reminders](#10-seasonal-rotation-and-reminders)
11. [Persistence, backup and migration](#11-persistence-backup-and-migration)
12. [Accessibility](#12-accessibility)
13. [Performance](#13-performance)
14. [Testing and verification](#14-testing-and-verification)
15. [Delivery plan](#15-delivery-plan)
16. [Post-v1 roadmap](#16-post-v1-roadmap)
17. [Content governance](#17-content-governance)
- [Appendix A — Canonical dataset JSON](#appendix-a---canonical-dataset-json)
- [Appendix B — Computed inventory](#appendix-b---computed-inventory)
- [Appendix C — String catalogue](#appendix-c---string-catalogue)
- [Appendix D — Geometry golden vectors](#appendix-d---geometry-golden-vectors)
- [Appendix E — Web-to-Android port map](#appendix-e---web-to-android-port-map)

---

## 0. How to use this document

This is a build specification, not a mood board. It carries every decision needed to ship: product scope, architecture, exact colours, per-screen behaviour, illustration geometry, calculator formulas with worked numbers, persistence schema, accessibility rules, test vectors and the full 41-record content set.

Read sections 1–6 before writing code. Section 7 is required before assigning illustration work. Section 8 is the contract for the calculator and must be covered by unit tests. Appendix A is the dataset that ships in `app/src/main/assets/techniques.json`.

### 0.1 Canonical sources

| Source | What it fixes |
| :--- | :--- |
| `clothz-foldz-app.html` | Shipped behaviour, visual design, all 41 records, illustration geometry, packing algorithm |
| `clothz-foldz-project-overview.md` | Vision, 41 techniques / 10 categories / 9 accessories, personas, accessory matrix, architecture layers |
| `clothz-foldz-system-workflow.md` | Five-phase rotation, preservation logic, volume formulas, DIY build sequences |
| `clothz-foldz-coding-agent-prompt-v2.md` | Original AppState contract, view requirements, 12-record seed dataset, unit volumes |
| `clothz-foldz-enhancement-recommendations.md` | Post-v1 roadmap: AR, 3D, QR/NFC, PDF export, eco analytics |

Where this document and the HTML disagree, the HTML wins for behaviour and the corpus wins for domain claims. No third-party or legacy implementation is a source; do not import one.

### 0.2 Scope

**In scope for v1:** the five modules, technique detail, the fold visualiser, the drawer geometry engine, the accessory matcher, DIY blueprints, the rotation planner, offline persistence and local reminders.

**Out of scope for v1:** user accounts, cloud sync, social features, shopping links, camera AR, 3D rendering, inventory scanning. These are mapped to the roadmap in section 16.

### 0.3 Definition of done

A build is shippable when: all 41 records render and validate; all five modules work in aeroplane mode; the calculator reproduces every golden vector in Appendix D; TalkBack can complete the core tasks; no screen overflows at 320 dp; and cold start reaches a usable directory within 1.5 s on a mid-range API 31 device.

---

## 1. Product definition

### 1.1 Vision

clothZ&foldZ turns wardrobe clutter into a measured system. It pairs 41 source-grounded folding techniques with textile-preservation rules, drawer geometry, accessory matching and seasonal rotation, so a person can fold once, store correctly and find anything without unpacking a drawer.

The Android app is a pocket reference used beside an open drawer. It must work with no signal, one hand and a drawer-sized attention span. Speed of retrieval beats depth of reading: search, scan, fold.

### 1.2 Personas and jobs

| Persona | Situation | Job to be done | Primary modules |
| :--- | :--- | :--- | :--- |
| Small-space apartment dweller | One drawer, shared closet, no room for mistakes | Fit more into the same footprint; file-fold vertically; double hanging capacity | Directory, Geometry, Accessories |
| Travel and packing optimiser | Suitcase, limited weight, repeated hotel moves | Roll compactly so nothing unravels in transit | Directory filters, Visualizer |
| DIY home organiser | Cardboard, felt and glue, minimal budget | Build a folding board and felt accordion to the correct dimensions | Accessories, DIY |
| Textile preservation enthusiast | Graphic tees, wool knits, elastic-heavy socks | Avoid print cracks, shoulder bumps and dead elastane | Directory, detail sheet, Visualizer |
| Seasonal rotator | Twice-yearly switch of coats and woolens | Store the off-season correctly and remember what is where | Rotation |

### 1.3 Product principles

1. **Source-grounded.** Every technique carries a source title. Do not add a technique, dimension or product that is not in the dataset or derived from the formulas in section 8.
2. **Preserve before compact.** If a fold saves space but destroys elastic, print or knit shape, the preservation class wins.
3. **Show the fold, do not lecture it.** The plate is the primary answer; text is the annotation.
4. **Measured, not guessed.** Geometry outputs are deterministic and reproducible to one decimal.
5. **Offline by default.** No network permission. The dataset is bundled and versioned.
6. **One hand, dark room, drawer open.** Large touch targets, high contrast, no hover-only affordances, no light theme.

### 1.4 Success criteria

| Criterion | Target |
| :--- | :--- |
| Find a technique by garment or keyword | ≤ 3 taps or one query, results under 150 ms |
| Open a technique from the directory | ≤ 2 interactions, sheet transition under 250 ms |
| Step through a fold | One thumb, 44 dp minimum controls, state survives rotation and process death |
| Calculator response | Under 16 ms recompute for the default load; plan redraw at 60 fps |
| Cold start to usable directory | ≤ 1.5 s on a mid-range API 31 device |
| Offline | 100% of v1 features work in aeroplane mode |
| Accessibility | TalkBack labels for every control and plate; zero critical Accessibility Scanner findings |
| Data integrity | 41 unique ids, all enums valid, 3–5 steps per record, validated at build time |

### 1.5 Vocabulary

| Term | Meaning |
| :--- | :--- |
| **Technique** | One folding method: 3–5 ordered steps, one garment, one preservation class. |
| **Plate** | The square technical drawing that illustrates one step. |
| **Fold overlay** | The crease lines, arrows and letter callouts drawn on top of a garment shape. |
| **File folding** | Storing folded items upright, edge-out, so each can be removed without disturbing neighbours. |
| **Flat stack** | Horizontal stacking when the drawer is too shallow (below 12 cm) for upright files. |
| **Usable volume** | Gross drawer volume multiplied by the 0.85 fill allowance. |
| **Cell** | One compartment of a 16- or 24-cell fabric divider. |
| **Rotation** | The seasonal cycle of audit, wash, fold, pack, label. |

---

## 2. Platform and architecture

### 2.1 Delivery options

| Option | Description | Verdict |
| :--- | :--- | :--- |
| **A. Native Kotlin + Compose** | Rebuild screens and the illustration engine with Compose Canvas; bundle the dataset as JSON | **Recommended.** Best performance, accessibility, typography, reminders and maintainability |
| B. WebView shell | Wrap the existing HTML in one Activity, bundle assets | Fastest parity, but weak accessibility, no native reminders, variable SVG glow performance, and the file becomes a black box |
| C. Kotlin Multiplatform | Share domain and geometry with a future iOS app | Sensible after Android ships; not justified for a single-platform v1 unless iOS is committed |

This guide specifies Option A. Option B is acceptable only as an internal demo and must not be published.

### 2.2 Stack

| Layer | Choice |
| :--- | :--- |
| Language | Kotlin 2.x, JVM target 17 |
| UI | Jetpack Compose, Material 3, Compose BOM (latest stable at kickoff) |
| Navigation | Navigation Compose with type-safe routes |
| State | ViewModel + `StateFlow<UiState>`, immutable models, unidirectional events |
| Serialization | kotlinx.serialization JSON |
| Persistence | Preferences DataStore for rotation and preferences; dataset read-only from assets |
| Background | WorkManager for rotation reminders; notification permission on API 33+ |
| Illustrations | Compose Canvas with data-driven paths; optional flattened vectors for complex shapes |
| Testing | JUnit 5, Turbine, Robolectric, Compose UI Test, Roborazzi, Android Lint, Detekt |
| Build | Gradle Kotlin DSL, version catalog, baseline profile, R8 |

| SDK | Value |
| :--- | :--- |
| `compileSdk` | 36 (verify the current Play requirement at kickoff) |
| `targetSdk` | 36 |
| `minSdk` | 26 (java.time, adaptive icons, notification channels) |
| Supported widths | Phone 320–599 dp, tablet 600–839 dp, expanded 840+ dp, posture-aware foldables |

### 2.3 Package layout

Single `:app` module, package `com.clothzfoldz.app`:

- `data/content` — asset loader, JSON models, content repository, validation
- `data/rotation` — DataStore store, container models, reminder scheduler
- `domain` — geometry engine, packing engine, divider rules, preservation logic, filters
- `ui/theme` — colours, type, shapes, effects
- `ui/components` — top bar, navigation, cards, chips, callouts, meter, plate, plan, sheets
- `ui/directory` — list screen, filters, technique sheet
- `ui/visualizer` — plate stage, step rail, autoplay controller
- `ui/geometry` — inputs, stats, plan, table
- `ui/accessories` — accessory grid, DIY blueprints
- `ui/rotation` — phases, container log, season, reminders
- `ui/navigation` — destinations, scaffold, deep links
- `MainActivity`, `ClothZApp`, `AppViewModel` (only if cross-screen state is needed)

Keep geometry and content pure Kotlin with no Android imports so they run as JVM unit tests and can be reused later.

### 2.4 Gradle starting point

`app/build.gradle.kts` (trimmed; versions live in `libs.versions.toml`):

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)
}

android {
    namespace = "com.clothzfoldz.app"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.clothzfoldz.app"
        minSdk = 26
        targetSdk = 36
        versionCode = 1
        versionName = "1.0.0"
        resourceConfigurations += listOf("en")
    }

    buildFeatures { compose = true }
    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}

dependencies {
    implementation(platform(libs.compose.bom))
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.lifecycle.runtime.compose)
    implementation(libs.androidx.navigation.compose)
    implementation(libs.compose.material3)
    implementation(libs.compose.material.icons.extended)
    implementation(libs.kotlinx.serialization.json)
    implementation(libs.androidx.datastore.preferences)
    implementation(libs.androidx.work.runtime.ktx)
    implementation(libs.androidx.core.splashscreen)

    testImplementation(libs.junit.jupiter)
    testImplementation(libs.truth)
    testImplementation(libs.kotlinx.coroutines.test)
    testImplementation(libs.turbine)
    androidTestImplementation(platform(libs.compose.bom))
    androidTestImplementation(libs.compose.ui.test.junit4)
    debugImplementation(libs.compose.ui.tooling)
    testImplementation(libs.robolectric)
    testImplementation(libs.roborazzi)
}
```

Also add `androidx.compose.material3:material3-window-size-class` and `androidx.window:window` for adaptive layout. Do not add Retrofit, OkHttp, Firebase or any analytics SDK.

### 2.5 Manifest and permissions

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- No INTERNET permission: the app is offline by design. -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:name=".ClothZApp"
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.ClothZFoldZ.Starting">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize"
            android:theme="@style/Theme.ClothZFoldZ.Starting">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="clothzfoldz" android:host="technique" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

Backup rules include the DataStore file so rotation survives device migration. Nothing sensitive is stored beyond container labels.

### 2.6 Layers and data flow

1. **Content layer.** `ContentRepository` parses `assets/techniques.json` once at start, validates it (section 5.3) and exposes an immutable `List<Technique>`.
2. **Domain layer.** Pure functions: `filterTechniques`, `computeGeometry`, `layoutPlan`, `dividerRecommendation`, `recommendMethod`. No Android dependencies.
3. **State layer.** Each screen has a ViewModel exposing `StateFlow<UiState>` and accepting sealed `UiEvent`s. Rotation uses a DataStore-backed repository. Process death restores through `SavedStateHandle`.
4. **UI layer.** Compose collects with `collectAsStateWithLifecycle`, renders, sends events. No business logic in composables.
5. **Background layer.** `ReminderWorker` reads containers from DataStore and posts a notification when the next rotation date is due.

Content is read-only; filters never mutate the master list. Calculator inputs are UI state; derived geometry is computed with `derivedStateOf` or in the ViewModel and never stored.

### 2.7 State contract

```kotlin
enum class Destination { Directory, Visualizer, Geometry, Accessories, Rotation }

data class DirectoryUiState(
    val query: String = "",
    val category: String = "all",
    val difficulty: String = "all",
    val tag: String = "all",
    val results: List<Technique> = emptyList(),
    val total: Int = 0
)

data class VisualizerUiState(
    val technique: Technique,
    val stepIndex: Int = 0,
    val playing: Boolean = false
)

data class GeometryUiState(
    val widthCm: Float = 60f,
    val depthCm: Float = 40f,
    val heightCm: Float = 15f,
    val quantities: Map<String, Int> = mapOf(
        "tshirts" to 6, "socks" to 12, "underwear" to 10,
        "jeans" to 2, "sweaters" to 1
    ),
    val result: GeometryResult
)

data class RotationUiState(
    val season: String = "Summer",
    val containers: List<RotationContainer> = emptyList(),
    val draftName: String = "",
    val draftContents: String = "",
    val draftDate: LocalDate? = null
)
```

Do not duplicate navigation selection in every screen. Pass the selected technique id and step index through routes, and keep autoplay transient inside the Visualizer ViewModel.

### 2.8 Offline and security

- Bundle all content; no remote calls; no WebView.
- Validate JSON before exposing it. A malformed record must fail the build or show a recoverable content error, never half a catalogue.
- Compose text is not HTML, so no runtime escaping is needed. Never render untrusted HTML.
- Container labels are user input: cap at 80 characters, display as plain text.
- No analytics, advertising id or location.

---

## 3. Design system

### 3.1 Colour tokens

Midnight only. Do not implement a light theme or dynamic colour. Use these exact values.

| Token | Hex | Compose role |
| :--- | :--- | :--- |
| `void` | `#04050A` | App background base, navigation bar |
| `ink` | `#070910` | Deepest surface, plate background |
| `panel` | `#0A0D16` | Card and panel base |
| `panel2` | `#0D111C` | Elevated panel |
| `raise` | `#121726` | Inputs, raised rows |
| `line` | `#1D2438` | Default 1 dp border |
| `lineSoft` | `#141A29` | Dividers |
| `lineBright` | `#58729C` | Garment outlines, strong hairlines |
| `text` | `#E8EEF7` | Primary text |
| `muted` | `#8B93A8` | Secondary text |
| `dim` | `#5D6578` | Tertiary labels only, never body copy |
| `cyan` | `#00F0FF` | Primary accent, selection, fold crease |
| `magenta` | `#FF2BD6` | Travel/roll direction, warnings, accent word |
| `lime` | `#C6FF2E` | Preservation-safe, callouts |
| `violet` | `#9A6BFF` | Print-safe, perpendicular folds |
| `amber` | `#FFB020` | Elastic stress, sweater/denim plan blocks |

Alpha roles: cyan surface wash 7–14%, magenta wash 10–14%, lime wash 12%. Borders at 100% token; glows between 22% and 45% opacity. The root background layers three radial gradients over `void`: cyan at 10% top-left, magenta at 9% top-right, violet at 7% bottom-centre. Draw them once in the root, never per screen.

Preservation chips:

| Class | Accent | Copy |
| :--- | :--- | :--- |
| Elastic-Safe | lime | Elastane keeps its recovery: no cuff inversion, no band stretching. |
| Elastic-Stress | amber | Loads the elastic band on every cycle. Correct for travel, wrong for daily storage. |
| Print-Safe | violet | The graphic stays face-down through the first folds, so no crease crosses the print. |
| Knit-Safe | cyan | Weight rides on the fold line instead of the shoulder, so no bumps or stretched necks. |
| Shape-Safe | magenta | Preserves garment structure - cup shape, leather curve, collar roll. |
| Neutral | line/muted | No specific preservation constraint applies to this method. |

### 3.2 Typography

The web build uses the platform sans for titles and body, and a monospace stack for labels. On Android use `FontFamily.Default` (Roboto) for display and body, and `FontFamily.Monospace` for labels. Optionally bundle an OFL mono such as IBM Plex Mono for a closer match; never bundle a proprietary font.

| Style | Size | Weight | Tracking | Line height | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Display | 28–52 sp responsive | 700 | −3% | 102% | Screen h1, e.g. "Every fold, indexed." |
| Title | 22 sp | 700 | −2% | 110% | Technique sheet title |
| Heading | 16 sp | 650–700 | 0 | 130% | Panel headings |
| Body | 14 sp | 400 | 0 | 155% | Steps, paragraphs |
| Lede | 15 sp | 400 | 0 | 155% | Module introductions, muted |
| Callout | 13 sp | 400 | 0 | 150% | Preservation, pro tip, warnings |
| Mono label | 10 sp | 500 | 3 sp | 140% | Eyebrows, panel notes, buttons |
| Micro mono | 9.5 sp | 500 | 1.1 sp | 130% | Chips, tags |

Rules: never letter-space body copy; track only uppercase mono labels. Titles are sentence case with exactly one accented word. Do not underline titles; the web accent is a hand-drawn stroke under one word, replaced on Android by a 2 dp cyan baseline segment beneath the accent word.

### 3.3 Spacing, radius, elevation

- Base unit 4 dp. Steps in use: 4, 8, 10, 12, 14, 16, 18, 20, 22, 26, 30.
- Screen padding: 20 dp compact, 24 dp medium, 32 dp expanded.
- Panel padding 18 dp, card body 14 dp, grid gap 16 dp.
- Radius: 2 dp for inputs and small controls; 0 dp for cards and panels, with a 16 dp cut at the top-right (the web signature); 22 dp cut on the sheet's top-right.
- Borders: 1 dp hairline in `line`; focus and selection 1 dp `cyan`; callouts use a 2 dp left border.
- Elevation: prefer borders and background shifts to shadows. The web card uses `0 18px 40px -28px #000` plus an inset white 3% top highlight. In Compose, use `shadow(18.dp, ambientColor = Color.Black.copy(alpha = .35f))` sparingly and a 1 dp top highlight via `drawWithContent`.

Notched shape:

```kotlin
fun notchedShape(cut: Dp = 16.dp): Shape = GenericShape { size, _ ->
    val c = cut.toPx()
    moveTo(0f, 0f)
    lineTo(size.width - c, 0f)
    lineTo(size.width, c)
    lineTo(size.width, size.height)
    lineTo(0f, size.height)
    close()
}
```

### 3.4 Signature effects and how to build them

| Effect | Web behaviour | Android implementation |
| :--- | :--- | :--- |
| Neon glow | `box-shadow` ring plus blur on active tabs, primary buttons, plate neckline | Second stroke at 25–35% alpha with 4 dp blur via `Modifier.drawBehind`; `RenderEffect.createBlurEffect` on API 31+, layered strokes below. Never blur text. |
| Blueprint grid | Repeating 30-unit grid at 5.5% inside the plate | Canvas lines at 30 units × scale, `Color(0xFF78A0C8).copy(alpha = .055f)`, 0.5 dp |
| Notched cards | CSS `clip-path` | `notchedShape` above; clip before background and border |
| Corner ticks | Four L-shaped plate brackets | Canvas lines inset 12 units, 16 long, 1 dp cyan at 55% |
| Uppercase mono labels | Letter-spaced mono | `letterSpacing = 3.sp` at 10 sp; keep labels short |
| Gradient background | Three fixed radial gradients | Root `Box` with three radial brushes over `void`; no per-screen gradients |
| Scrim | 70% black plus blur | `ModalBottomSheet` scrim, or `Color.Black.copy(alpha = .72f)` with optional blur |

### 3.5 Component inventory

| Web component | Android component | Notes |
| :--- | :--- | :--- |
| Top bar with mark, wordmark, subtitle, tally | `TopAppBar` plus custom brand row | Hide the tally (41 / 10 / 9) below 600 dp |
| Module tabs | `NavigationBar` compact, `NavigationRail` at 600 dp+ | Five destinations, cyan selected indicator |
| Search field | `OutlinedTextField` with search icon and clear action | Filter as the user types, debounce 120 ms |
| Filter selects | Three menus: category, difficulty, tag | "All categories", "All difficulties", "All tags" |
| Technique card | `Card` with notched shape, Canvas art, kicker, title, garment/difficulty, 3 tag chips, preservation chip | Art shows the final step |
| Primary/secondary buttons | `Button` / `OutlinedButton`, mono uppercase | 44 dp minimum, 48 dp preferred |
| Chips | `Surface` with 1 dp border, 9.5 sp mono | Non-interactive except filters |
| Callout | Row with 2 dp left border and 7% tint | Lime, magenta, violet, amber variants |
| Meter | Canvas track 8 dp high, gradient fill | Above allowance reads "OVER ALLOWANCE" |
| Plate stage | Canvas in a 200-unit coordinate system, bordered square | Section 7 |
| Step rail | `LazyColumn` of numbered rows, left indicator | Selected row tinted cyan 8% |
| Stat tiles | 4-up wide, 2×2 compact | Mono label over 20–24 sp value |
| Plan drawing | Canvas top-down proportional layout | Section 8.6 |
| Accessory card | Card with number, name, spec, pairs-with, use, source | 3 columns wide, 1 compact |
| Phase timeline | Vertical numbered list 01–05 | Numbers in 28 sp low-opacity cyan |
| Container row | Name, contents/date line, remove action | Swipe optional; explicit button required |
| Technique sheet | `ModalBottomSheet` compact, two-pane dialog expanded | Header first, then plate and steps |
| Toast | `Snackbar`, short duration | Mono uppercase |

### 3.6 Responsive rules

| Width | Layout |
| :--- | :--- |
| < 600 dp | Single column, bottom navigation, sheet detail, 20 dp margins, 1-up cards, stacked calculator |
| 600–839 dp | Navigation rail, 2-up cards, side-by-side calculator, sheet capped at 640 dp |
| ≥ 840 dp | Expanded rail, adaptive grid (268 dp minimum card), two-pane dialog, wider plan |
| Foldable | Respect `WindowSizeClass`; tabletop posture may put the plate above and steps below |
| Landscape phone | Plate and step rail side by side when height ≥ 480 dp, otherwise rail below |

Use `WindowSizeClass`, never a phone/tablet boolean.

### 3.7 Motion

| Interaction | Specification |
| :--- | :--- |
| Tab change | 180 ms cross-fade plus 8 dp vertical offset |
| Card press | 120 ms scale to 0.985, border to cyan |
| Sheet open | 220 ms slide, 180 ms scrim fade |
| Step change | 160 ms cross-fade of the overlay, optional 6 dp lift |
| Autoplay | 2,300 ms per step, stops on the last step, manual interaction stops it |
| Meter fill | 260 ms to the new width |
| Reduced motion | Disable autoplay animation, meter animation and plate transitions; keep instant state changes |

### 3.8 Iconography and branding

- Wordmark: "clothZ&foldZ" with Z cyan and Z magenta. The ampersand appears only in the wordmark; elsewhere write "and".
- Mark: three stacked fold lines in a notched square, 34 × 34 dp, 1 dp cyan border, cyan/magenta gradient wash.
- Launcher: adaptive icon, `void` background, cyan fold mark with a magenta corner accent, plus a monochrome layer for themed icons.
- Splash: AndroidX SplashScreen, `void` background, centred mark, no spinner, under 500 ms.

---

## 4. Information architecture and navigation

### 4.1 Destinations

Five equal destinations, no hamburger, no nested stacks in v1:

| # | Route | Title | Purpose |
| :--- | :--- | :--- | :--- |
| 01 | `directory` | Every fold, indexed. | Browse, search and filter all 41 techniques |
| 02 | `visualizer` | Watch the fold form. | Step through the selected technique |
| 03 | `geometry` | Measure the drawer, not the mess. | Volume, capacity, packing plan, divider |
| 04 | `accessories` | The right tool, matched. | 9 accessories plus 2 DIY blueprints |
| 05 | `rotation` | Store the season, not the pile. | Five-phase workflow and container log |

The web app keeps the current tab in the URL hash and remembers the selected technique across tab switches. Android equivalents: a `NavHost` with the five routes, plus `SavedStateHandle` for the selected technique id and step index so the visualizer reopens where it was.

### 4.2 Entry points and back behaviour

| Action | Behaviour |
| :--- | :--- |
| Cold start | Directory, scrolled to top, filters reset |
| Process restore | Restore route, selected technique, step index, calculator inputs, rotation draft |
| Card tap | Open technique sheet over the directory; back closes the sheet |
| "Launch in interactive visualizer" | Switch to Visualizer with that technique at step 1 |
| Deep link `clothzfoldz://technique/{id}` | Open the technique sheet; unknown id falls back to the directory with a snackbar |
| Back from a non-directory tab | Return to Directory, not exit |
| Back at Directory | Exit |

Do not use a drawer. Do not add a settings screen in v1; the only preference is the rotation season.

### 4.3 Screen states

Every screen must define four states and keep the dark shell visible throughout:

| State | Directory | Visualizer | Geometry | Accessories | Rotation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Loading | Skeleton cards (not a spinner) | Skeleton plate | Skeleton stats | Skeleton grid | Skeleton log |
| Empty | "NO METHODS MATCH THAT QUERY. TRY CLEARING A FILTER." | Not possible with valid content | Zero quantities: plan hides, stats zero | Never empty | "NO CONTAINERS LOGGED FOR THIS ROTATION." |
| Error | Content error card with retry | Same | Same | Same | DataStore read error, in-memory fallback |
| Content | Grid of 41 | Plate plus rail | Inputs plus plan | 9 cards plus blueprints | Phases plus log |

Because content is bundled, loading and error states are effectively instantaneous; implement them anyway so a corrupt asset cannot produce a blank screen.

### 4.4 Navigation chrome

- **Compact:** `NavigationBar` with five items, 80 dp height, labels always visible in 9.5 sp mono.
- **Medium/expanded:** `NavigationRail` with labels beside icons.
- Keep the top brand row on all sizes; it carries the wordmark and tally and is part of the identity.
- The selected tab is cyan with a 1 dp top indicator; unselected icons are `muted`.
- Do not animate the navigation bar on scroll. It is always present.

---

## 5. Content model and dataset contract

### 5.1 Technique schema

`assets/techniques.json` is an array of 41 objects. Every field is required except `shapeOpts`.

| Field | Type | Constraint | Example |
| :--- | :--- | :--- | :--- |
| `id` | string | unique, kebab-case, stable | `tshirt-pinch` |
| `garment` | string | display name | `T-Shirt` |
| `category` | enum | one of the 10 categories | `Shirts` |
| `technique` | string | unique display name | `3-Second Speed Pinch Fold` |
| `difficulty` | enum | `Easy`, `Medium`, `Advanced` | `Advanced` |
| `time_sec` | int | 2–90 | `3` |
| `preserve` | enum | one of the 6 preservation classes | `Neutral` |
| `tags` | string[] | 1–4 tags from the 35-tag inventory | `["Speed (< 10s)", "Retail-Standard"]` |
| `accessory` | string | matched storage tool or location | `Open Shelves / Drawers` |
| `source` | string | source title, never a URL alone | `How to Fold T-Shirts FAST: Pinch fold explained` |
| `shape` | enum | one of the 19 shape keys | `tee` |
| `shapeOpts` | object? | shape-specific flags | `{ "cuff": true }` |
| `steps` | array | 3–5 items, ordered | see below |
| `steps[].t` | string | imperative instruction, one sentence | `Lay the shirt face down...` |
| `steps[].o` | enum | one of the 26 overlay keys | `pinch` |
| `pro_tip` | string | one sentence, non-obvious advice | `The pinch is a lever, not a squeeze...` |

`shapeOpts` is used by exactly two records: the dress-shirt record (`longsleeve` with `cuff: true`) and the shorts record (`pants` with `short: true`). All other records omit it.

### 5.2 Enumerations

```kotlin
val Categories = listOf(
    "Shirts", "Socks", "Underwear", "Pants", "Knitwear",
    "Outerwear", "Bedding", "Accessories", "Activewear", "Loungewear"
)
val Difficulties = listOf("Easy", "Medium", "Advanced")
val PreservationClasses = listOf(
    "Elastic-Safe", "Elastic-Stress", "Print-Safe",
    "Knit-Safe", "Shape-Safe", "Neutral"
)
```

Category distribution is fixed: Shirts 7, Socks 6, Underwear 6, Pants 5, Knitwear 4, Outerwear 4, Bedding 4, Accessories 3, Activewear 1, Loungewear 1. Difficulty is Easy 22, Medium 16, Advanced 3. Preservation is Neutral 21, Elastic-Safe 10, Knit-Safe 4, Shape-Safe 3, Elastic-Stress 2, Print-Safe 1.

### 5.3 Validation

Validate at build time (a Gradle task or unit test) and again at load time. Reject the whole asset if any check fails; do not render a partial catalogue.

1. Exactly 41 records.
2. All ids unique and URL-safe (deep links depend on it).
3. All technique names unique.
4. Every enum value in range.
5. `steps.size in 3..5`.
6. Every `steps[].o` key exists in the overlay registry; every `shape` exists in the shape registry.
7. Every tag appears in the 35-tag inventory; no empty tags.
8. Every `source` is non-blank.
9. `time_sec` between 2 and 90.
10. No duplicate ids after Unicode normalisation.
11. Total step count is 164 (8 records with 3 steps, 25 with 4, 8 with 5).

Expose failures as a single recoverable error screen with the offending record id, plus a "Copy diagnostics" action in debug builds only.

### 5.4 Loading and immutability

`ContentRepository` reads the asset once, decodes with `Json { ignoreUnknownKeys = false }`, validates, then publishes `List<Technique>`. Filters return new lists that reference the same immutable records. Never mutate a record for UI state (for example, never write the current step into the technique).

### 5.5 Filtering contract

Text search is case-insensitive and matches across the concatenation of: garment, technique, category, accessory, source, all tags, and every step instruction. It is a substring match, not fuzzy. Filters combine with AND; search combines with filters using AND.

Result count shown as "N / 41 methods". Empty results render the empty state, never a zero-height grid.

---

## 6. Screen specifications

### 6.1 Module 01 — Directory

**Header**

- Eyebrow: `MODULE 01 / GARMENT & FOLD DIRECTORY` in 10 sp mono, cyan, 0.3 em tracking.
- Title: "Every fold, **indexed**." with "indexed" in cyan and a hand-stroke underline in the web; 2 dp cyan baseline segment on Android.
- Lede: "Forty-one source-grounded techniques across ten garment classes. Filter by category, difficulty or preservation tag, then open a method to inspect its fold sequence step by step."

**Controls** (one row wide, stacked compact)

1. Search field, placeholder "Search technique, garment, accessory...", leading magnifier, clear button when non-empty, `imeAction = Search`, `singleLine = true`.
2. Category menu: "All categories" plus the 10 values.
3. Difficulty menu: "All difficulties" plus Easy, Medium, Advanced.
4. Tag menu: "All tags" plus the 35 tags sorted alphabetically.
5. Count badge: "**N** / 41 methods".

Debounce search by 120 ms. Keep filters when navigating away and back within the session. Do not persist filters across cold start in v1.

**Grid**

- Compact: 1 column. Medium: 2. Expanded: adaptive, minimum 268 dp, 16 dp gaps.
- Animate reflow with `animateItem()`; do not animate the initial layout.

**Card anatomy** (top to bottom)

1. Art area: 4:2.5 aspect, `ink` background, 5.5% blueprint grid, garment shape at 90% opacity, final-step overlay at 80%, 1 dp `line` border. Art is decorative and excluded from the accessibility tree; the card label carries the meaning.
2. Kicker row: category in cyan 9.5 sp mono, time in dim mono, right-aligned ("12s").
3. Title: 15 sp, 650 weight, max two lines.
4. Garment · difficulty: 11.5 sp muted.
5. Up to three tag chips, 9.5 sp mono, 1 dp `line` border.
6. Footer: "VIEW METHOD →" in 9.5 sp cyan mono on the left, preservation chip on the right.

Cards are buttons, 44 dp minimum height, ripple disabled in favour of a border and scale change.

**Sorting:** dataset order is curated, not alphabetical. Do not add a sort control in v1.

**Empty state:** full-width panel, 26 dp padding, mono uppercase "NO METHODS MATCH THAT QUERY. TRY CLEARING A FILTER." plus a "Clear filters" text button.

### 6.2 Technique sheet

One surface, two presentations:

- Compact (< 600 dp): `ModalBottomSheet`, 92% height, drag handle hidden, close button in the top bar.
- Medium/expanded: centred `Dialog` at 960 dp max width, two panes.

**Content order** (critical for mobile reading order — header before the split)

1. Crumb bar: "Directory / **Category** / id" in 9.5 sp mono, close button 44 × 44 dp.
2. Chips: difficulty (cyan), time (neutral), preservation (class colour).
3. Title: technique name, 22–30 sp, 700.
4. Subtitle: "Garment · Category" in 13 sp muted.
5. Tag chips: all tags, wrapped.
6. Left pane: plate of step 01 with the plate label `FIG. {ID}`; caption "Step 01 / N" plus the source title.
7. Preservation callout in the class colour.
8. Right pane: ordered step list (01, 02, ...), pro-tip callout in lime, accessory match, source, and a primary button "Launch in interactive visualizer →".
9. Footer nothing. No share, no favourite, no print in v1.

**Behaviour:** opening sets the active technique and resets the visualizer step to 1. Closing returns focus to the originating card. Back closes the sheet before leaving the tab. The scrim dismisses on tap but never on drag in compact mode (to avoid accidental loss while reading).

### 6.3 Module 02 — Visualizer

**Header:** eyebrow `MODULE 02 / STEP-BY-STEP VISUALIZER`; title "Watch the **fold** form."; lede "Each plate is drawn to the same 200-unit scale: crease lines in cyan, travel direction in magenta, callouts in lime. Step through the sequence or let it play."

**Control row:** technique dropdown grouped by category (all 41, ordered by category then dataset order), preservation chip, difficulty chip, "N sec" chip.

**Stage:** square plate capped at 660 dp, centred, 1 dp `line` border, `ink` background, blueprint grid, corner ticks, plate label bottom-left (`STEP 03 / 05`), scale bar bottom-right. Plate transition is a 160 ms cross-fade; never animate crease drawing in v1.

**Toolbar:** Prev (disabled at first), Next step (primary, disabled at last), Auto-play toggle, progress bar (step/total), counter "03 / 05". Keyboard: Left/Right arrows step, matching the web; Space may also toggle autoplay on hardware keyboards; Esc closes an open sheet. Autoplay advances every 2,300 ms, stops at the last step, and any manual step or technique change stops it. Pause label switches to "Pause" while playing.

**Figure caption:** `FIG. {ID}` and the source title, 9.5 sp mono, separated by a hairline.

**Side rail:**

1. Panel "**Sequence** / N steps" with a numbered list; the current row is tinted cyan 8% and marked `aria-current`.
2. Preservation callout.
3. Panel "**Step** 03" with the instruction, hairline, "PRO TIP" label and text, hairline, "ACCESSORY" label and value, and a ghost button "Full method sheet".

On compact, the sequence list collapses to a horizontal strip of step numbers above the instruction panel; the plate stays first.

### 6.4 Module 03 — Geometry

**Header:** eyebrow `MODULE 03 / DRAWER GEOMETRY`; title "Measure the **drawer**, not the mess."; lede describing the 85% allowance, capacity, plan and divider output.

**Inputs**

| Input | Range | Step | Default |
| :--- | :--- | :--- | :--- |
| Width | 10–300 cm | 0.5 | 60 |
| Depth | 10–300 cm | 0.5 | 40 |
| Height | 4–80 cm | 0.5 | 15 |
| T-Shirt qty | 0–200 | 1 | 6 |
| Sock pair qty | 0–200 | 1 | 12 |
| Boxer brief qty | 0–200 | 1 | 10 |
| Jeans stack qty | 0–200 | 1 | 2 |
| Sweater qty | 0–200 | 1 | 1 |

Each quantity row shows a colour swatch, the unit name, and its dimensions "15 × 12 × 8 cm / 1,440 cm³" beneath. Numeric fields use `KeyboardType.Number`, clamp on focus loss, and never allow empty strings to become zero silently (show 0 but keep the last valid value for undo).

**Readout:** four stat tiles — Drawer volume, Usable @ 85%, Load volume, Utilisation %. Format integers with thousands separators; utilisation to one decimal. Utilisation is computed against gross volume and capped at 100 for display; the allowance badge is driven by the same number.

**Fill panel:** 8 dp meter; note reads "OVER ALLOWANCE" above 85, otherwise "WITHIN ALLOWANCE". Recommended layout callout: "Flat stack (drawer height below 12 cm)" or "KonMari vertical file folding (drawer height 12 cm or above)". Divider callout in magenta. Capacity warning callout in lime when any quantity exceeds its cell capacity, listing the offending unit names and "exceed the projected cell count for this footprint."

**Plan panel:** "**Plan** / top-down, single layer", note "DRAWER 60 × 40 CM". Canvas with proportional rectangles, dimension ticks, wrapped legend, and a magenta dashed band reading "N ITEM(S) SPILL TO A SECOND LAYER" when the packer overflows.

**Breakdown table:** Category, Qty, Cell capacity, Volume, Status. Status chip: "over capacity" (magenta), "fits" (lime), "n/a" when the unit is taller than the drawer.

**Responsive:** compact stacks input, readout, plan, table; medium places input left and readout/plan right; expanded adds the table beneath the plan without horizontal scrolling. Never allow the table to clip; use a vertical row layout under 480 dp.

### 6.5 Module 04 — Accessories

**Header:** eyebrow `MODULE 04 / ACCESSORY MATCHING`; title and lede describe matching tools to garment classes plus two DIY builds.

**Accessory grid:** 9 cards, each with an index (01–09), name, "Pairs with" line, specification, use, and source. 3 columns expanded, 2 medium, 1 compact. The index is decorative and must not be read by TalkBack.

**DIY section:** two blueprint panels, each with a technical drawing, a cut list, and an assembly sequence.

1. **Felt accordion divider** — top view, 4 columns × 5 rows, cell opening 8 × 6 in, zigzag glue joints, pull/expand arrows. Cut list: six 12 × 9 in stiff felt sheets, nine 9 in zip ties or hot-glue seams. Assembly: mark at 3 in intervals, cut slots halfway, interlock, glue the outer frame, expand to fit the drawer.
2. **Folding board** — 3 × 2 grid, three 10 × 12 in panels, two 10 × 1 in hinge strips, tape both faces, add a centre guide line. Sequence: lay the shirt face down, fold sleeves to the centre, close the left panel, close the right panel, fold the bottom up.

Both drawings are decorative; the cut list and steps carry the information in text.

### 6.6 Module 05 — Rotation

**Header:** eyebrow `MODULE 05 / SEASONAL ROTATION`; title "Store the **season**, not the pile."; lede "A five-phase rotation closes the loop: audit, wash, fold, pack, label. Log the containers you actually fill so the next rotation is a lookup instead of a search."

**Phase workflow:** vertical list 01–05, number in 28 sp cyan at 22% opacity, title 15 sp, description 12.5 sp muted. The five phases are canonical:

| # | Phase | Description |
| :--- | :--- | :--- |
| 01 | Pre-cleanout audit | Sort every item into keep, repair, donate or recycle. Nothing enters storage before it passes this gate. |
| 02 | Wash and dry | Launder all off-season textiles. Body oils left in the fibre are what attract moths during storage. |
| 03 | Fold for compression | Ranger roll for soft goods, flat compression stacks for rigid items. Travel folds go in the containers. |
| 04 | Pack airtight | Vacuum bags for coats and woolens, under-bed bins for everything that cannot take compression. |
| 05 | Label and schedule | Tag every container with its season and contents, then set the calendar reminder for the next rotation. |

**Container log:** name field ("Under-bed bin 02"), contents field ("Woolens, scarves"), date field (next rotation), primary button "Log container". Each row shows name, "tags · next rotation date", and a Remove button with an accessible label. Empty state as specified. Adding with a blank name shows an inline error, not a snackbar.

**Season:** Spring, Summer, Autumn, Winter. Default Summer. Changing it does not clear the log.

**Storage rule callout (lime):** "Never compress a down coat past firmness, and never store a woolen unwashed: both failure modes are permanent."

---

## 7. Illustration system

### 7.1 Why parametric, not 41 drawings

All 41 techniques reuse 19 garment silhouettes and 26 fold overlays composed on one coordinate grid. This keeps the package small, guarantees consistent line weight, and lets the visualizer draw any step deterministically from `(shape, overlay)`. Port the same model to Compose Canvas; do not redraw 164 bespoke plates.

### 7.2 Plate geometry

| Element | Specification |
| :--- | :--- |
| Coordinate system | `viewBox 0 0 200 200`, 1 unit = 1 drawing unit |
| Garment box | x 54→146 (width 92), y 34→170 (height 136) |
| Blueprint grid | 30-unit spacing, `#78A0C8` at 5.5% alpha, 0.5 unit |
| Frame | 1 unit `line`, no fill |
| Corner ticks | four L brackets, inset 12 units, 16 units long, cyan 55%, 1 unit |
| Plate label | 7.5 unit mono, bottom-left, dim |
| Scale bar | 40 units long, bottom-right, with "40 CM" label |
| Garment stroke | 1.6 units `lineBright`, fill at 6–10% of the garment accent |
| Crease line | 1.2 units cyan, dash 5 4 |
| Travel arrow | 1.4 units magenta, arrowhead 5 × 4 |
| Callout | lime, 7 unit mono, circle radius 7 at the anchor |
| Step ghost | previous-step outline at 18% alpha, same coordinates |

Draw order: grid, previous-step ghost, garment, overlay, frame, ticks, labels.

### 7.3 Shape registry (19)

| Key | Garment | Used by | Defining features |
| :--- | :--- | :--- | :--- |
| `tee` | T-shirt | 5 | Short sleeves, crew neck, straight hem |
| `longsleeve` | Dress shirt | 2 | Long sleeves, collar, placket; `cuff: true` adds cuff lines |
| `sock` | Sock pair | 6 | Two stacked sock outlines, ribbed cuff, heel and toe curves |
| `briefs` | Boxer briefs | 5 | Waistband, two leg openings, centre seam |
| `bra` | Bra | 1 | Two cups, centre gore, shoulder straps, band |
| `pants` | Trousers | 5 | Waistband, two legs, centre crease; `short: true` truncates the legs |
| `sweater` | Pullover knit | 3 | Ribbed cuffs and hem, wide body |
| `cardigan` | Cardigan | 1 | Open front, two front panels, buttons |
| `hoodie` | Hoodie | 2 | Hood, drawstrings, kangaroo pocket, ribbed cuffs |
| `jacket` | Jacket | 1 | Collar, zip line, two pockets |
| `coat` | Long coat | 1 | Long sleeves, lapels, double-breasted buttons, belt |
| `sheet` | Flat sheet | 1 | Folded rectangle with hem lines |
| `duvet` | Duvet | 2 | Thick rectangle, quilt lines, corner folds |
| `towel` | Towel | 1 | Rectangle with end bands |
| `tie` | Necktie | 1 | Tapered blade, knot, tail |
| `scarf` | Scarf | 1 | Long rectangle with fringe |
| `belt` | Belt | 1 | Coiled strap, buckle |
| `gymkit` | Gym kit | 1 | Top plus shorts bundled |
| `pajama` | Pyjama set | 1 | Top plus trousers |

Each shape is a pure function `(opts) -> Path` in the garment box. Keep the stroke width and fill rules identical across shapes so a plate never looks like it came from another app.

### 7.4 Overlay registry (26 used, plus idle)

| Key | Meaning | Primary marks |
| :--- | :--- | :--- |
| `idle` | No fold yet | None |
| `lay` | Lay flat | Down arrows, "FLAT LAY" |
| `pinch` | Pinch points A/B/C | Three lime circles, dashed triangle |
| `diagonal` | Diagonal self-fold | One diagonal crease plus arrow |
| `vthird-l` | Left third inward | Vertical crease at one-third, left arrow |
| `vthird-r` | Right third inward | Vertical crease at two-thirds, right arrow |
| `vthirds` | Both thirds inward | Two vertical creases, arrows both sides, 3A/3B tags |
| `half-v` | Fold in half vertically | Centre vertical crease, arrow |
| `hthird-t` | Top third down | Horizontal crease at one-third, down arrow |
| `hthird-b` | Bottom third up | Horizontal crease at two-thirds, up arrow |
| `half-h` | Fold in half horizontally | Centre horizontal crease, arrow |
| `quarter` | Fold into quarters | Both centre creases, two arrows |
| `roll` | Roll into a cylinder | Spiral dashed arrow |
| `coil` | Coil and tuck | Circular arrow plus tuck arrow |
| `file` | File upright | Upward arrow into vertical slot |
| `stack` | Stack flat | Down arrow onto stack lines |
| `compress` | Compress | Inward arrows both sides |
| `cross` | Cross arms | Two opposed diagonal arrows |
| `sleeve-x` | Sleeves crossed | Two diagonal arrows over the chest |
| `pocket-tuck` | Tuck into pocket | Arrow entering an opening outline |
| `quad` | Fold into quadrants | Two crossed creases plus four arrows |
| `hood-tuck` | Tuck into hood | Arrow into hood cavity |
| `envelope` | Envelope fold | Three flaps, fold order numbers |
| `pillowcase` | Pillowcase pack | Arrow into a case outline |
| `nest` | Nest one item in another | Two outlines, inset arrow |
| `board` | Folding board | Board outline plus hinge arrows |
| `hang` | Hang | Hook and hanger outline |

Several overlays include a letter or number tag (A, B, C, 1/3, 3A, 3B). Do not translate these tags; they are geometric annotations, not prose.

### 7.5 Colour semantics inside a plate

- Cyan: crease and structure. Never use cyan for a warning.
- Magenta: direction of travel and roll. Never use magenta for a safe state.
- Lime: callouts, pinch points, preservation-safe notes.
- Violet: perpendicular or print-side annotations when a plate needs a fourth accent.
- Garment fill: 6–10% of the accent, stroke `lineBright`; never a saturated garment body.

### 7.6 Porting to Compose Canvas

1. Implement `PlateView(technique, stepIndex, modifier)` with `Canvas` and a fixed `200f` coordinate space scaled by `min(size.width, size.height) / 200f`. Centre the result.
2. Represent every shape as a list of `Path` operations in drawing units. Convert the web path strings once, offline, into Kotlin `Path` builders; do not parse SVG at runtime.
3. Represent overlays as pure data: creases (line segments), arrows (start, end, control), tags (anchor, text, align). Draw them with three small functions so all 26 overlays share style.
4. Text inside the plate uses `drawText` with the mono font at 7–7.5 units, converted to sp after the scale is known. Keep annotations legible at 320 dp; if a plate is smaller than 280 dp, hide the scale bar before shrinking the garment.
5. Disable anti-alias shimmer by snapping 1-unit lines to half-pixel positions after scaling.
6. Expose a `contentDescription` that names the technique and step, e.g. "T-shirt, step 3 of 4: lift the pinched points". The plate is an image with a text alternative, not a silent canvas.

**Performance:** cache composed overlay paths per `(shape, overlay, size)` in a small LRU. Do not allocate `Path` objects inside the draw scope.

**Do not:** use raster images, emoji, icon fonts, gradients inside the garment fill, or drop shadows on crease lines. The plates are technical drawings, not illustrations.

### 7.7 App mark and empty-state art

The brand mark (three stacked folds in a notched square) is the only logo. Empty states use the blueprint grid and a single dashed outline, never a cartoon. Do not commission mascots or 3D renders.

---

## 8. Geometry engine

### 8.1 Purpose and contract

The engine answers four questions deterministically:

1. How much usable volume does this drawer have?
2. How many of each folded unit fit in one layer?
3. What does a single-layer top-down plan look like?
4. What divider configuration does this load imply?

Everything is pure Kotlin with float or double maths, no Android imports, and no rounding until display. The same inputs must always produce the same plan, independent of map iteration order.

### 8.2 Unit catalogue

| id | Name | Note | w (cm) | d (cm) | h (cm) | Volume (cm3) | Colour token |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| tshirts | T-Shirt | vertical file | 15 | 12 | 8 | 1,440 | cyan |
| socks | Sock pair | KonMari block | 8 | 8 | 6 | 384 | lime |
| underwear | Boxer brief | folded packet | 10 | 10 | 5 | 500 | magenta |
| jeans | Jeans stack | retail fold | 30 | 20 | 6 | 3,600 | violet |
| sweaters | Sweater | shelf stack | 30 | 25 | 10 | 7,500 | amber |

Volumes are the product of the three dimensions, not independent measurements.

### 8.3 Core formulas

```
V        = W x D x H
usable   = V x 0.85
used     = sum(qty_i x volume_i)
pct      = min(100, used / V x 100)
areaPct  = min(100, sum(qty_i x w_i x d_i) / (W x D) x 100)
capacity_i = (H >= h_i) ? floor(W / w_i) x floor(D / d_i) : 0
fit_i      = qty_i <= capacity_i
method     = H < 12 ? "Flat stack" : "KonMari vertical file folding"
```

Notes that must not be "fixed" accidentally:

- **Utilisation is against gross volume**, not usable volume. This is why a load can read 91.5% and still be over the 85% allowance. The meter and badge intentionally use the same number so they never disagree.
- **Capacity ignores height beyond a fit check.** Capacity is a one-layer cell count. It does not multiply by the number of vertical layers.
- **The 85% allowance is a display boundary**, not a hard cap. Overflow is reported separately.
- **Height below 12 cm switches the recommended method to flat stacking**, but does not change capacity maths. This matches the web behaviour and the domain rule.

### 8.4 Divider rule

Count cell-based items: cells = qty_socks + qty_underwear.

```
cells24 = floor(cells / 24)
rest    = cells - cells24 x 24
cells16 = rest > 0 ? ceil(rest / 16) : 0
```

Output: "No cell-based divider required for this load." when cells is 0; otherwise join with " + " the parts "Nx 24-cell divider", "Nx 16-cell divider" (each only when non-zero), then append "one open lane for the remaining categories".

Examples: 22 cells gives no 24-cell and two 16-cell dividers. 30 cells gives one 24-cell plus one 16-cell. 48 cells gives two 24-cell and no 16-cell. 60 cells gives two 24-cell plus one 16-cell.

### 8.5 Single-layer packing algorithm

The plan is illustrative, deterministic and shelf-based. It is not a bin-packing optimisation; do not replace it without also changing the labels, because the copy promises a single layer plus spill.

```kotlin
class Shelf(var x: Float, val y: Float, val h: Float)
data class Placed(val x: Float, val y: Float, val w: Float, val h: Float, val unitId: String)

fun layoutPlan(result: GeometryResult, padX: Float = 26f, padY: Float = 24f): Plan {
    val scale = min(400f / result.W, 285f / result.D)
    val w = result.W * scale
    val d = result.D * scale
    val vbW = max(w + padX * 2, 460f)
    val x0 = (vbW - w) / 2f
    val y0 = padY

    val order = result.rows.sortedWith(
        compareByDescending<Row> { it.unit.d }.thenByDescending { it.unit.w }
    )
    val shelves = mutableListOf<Shelf>()
    val placed = mutableListOf<Placed>()
    var overflow = 0

    for (row in order) {
        if (row.qty == 0) continue
        val iw = row.unit.w * scale
        val id = row.unit.d * scale
        repeat(row.qty) {
            var shelf = shelves.firstOrNull { it.x + iw <= w + 0.01f && id <= it.h + 0.01f }
            if (shelf == null) {
                val y = shelves.lastOrNull()?.let { it.y + it.h } ?: 0f
                if (y + id > d + 0.01f) { overflow++; return@repeat }
                shelf = Shelf(0f, y, id).also { shelves.add(it) }
            }
            placed += Placed(shelf.x, shelf.y, iw, id, row.unit.id)
            shelf.x += iw
        }
    }
    return Plan(placed, overflow, shelves, scale, w, d, vbW, x0, y0)
}
```

Rules:

1. Sort units by depth descending, then width descending. This is what lets jeans form a deep shelf and socks reuse its leftover width.
2. Reuse the **first** shelf that has horizontal room and sufficient depth. Do not create a new shelf while an existing one fits.
3. A new shelf starts at the bottom edge of the previous shelf, never in a gap above it.
4. Items that would start past the drawer depth are counted as overflow and are not drawn. They are reported as "spill to a second layer", not as "does not fit".
5. Drawer rectangle is #060910, cyan stroke 1.2 at 55%. Item fill is the unit colour at 18%, stroke at 70%, width 0.7.
6. Legend wraps at 92-unit intervals, maximum width vbW minus 2 x padX; text is 7-unit mono uppercase with the quantity.
7. Dimension ticks sit 8 units outside the drawer: width above, depth rotated on the left.

### 8.6 Worked example - default load

Inputs 60 x 40 x 15 cm; quantities 6 / 12 / 10 / 2 / 1.

| Quantity | Value |
| :--- | ---: |
| Gross volume | 36,000 cm3 |
| Usable at 85% | 30,600 cm3 |
| Load volume | 32,948 cm3 |
| Utilisation | 91.5% |
| Planar coverage | 100% |
| Capacities | T-shirts 12, socks 35, underwear 24, jeans 4, sweaters 2 |
| Overflow | none at unit level |
| Method | Vertical file folding (H >= 12) |
| Divider | two 16-cell dividers plus one open lane |

The load is over the 85% allowance but every unit is within its one-layer cell capacity, so the panels read "OVER ALLOWANCE" and no capacity warning appears. Both statements are correct and must stay separately worded.

### 8.7 Edge cases

| Case | Required behaviour |
| :--- | :--- |
| Zero quantities | Stats show 0 cm3 and 0.0%; plan shows an empty drawer with dimensions; divider says no divider required |
| Height below the tallest unit | That unit's capacity is 0 and it shows "n/a"; a quantity above 0 triggers the capacity warning naming it |
| Width or depth smaller than a unit | Floor yields 0, so capacity is 0; no division by zero anywhere |
| Negative or blank input | Clamp quantities to 0, dimensions to the minimum; keep the last valid value for restore |
| Huge load | Utilisation caps at 100; overflow counts; the plan stays readable rather than drawing outside the drawer |
| Non-integer dimensions | Keep one decimal in display, full precision in maths |
| Rotation or process death | Inputs and derived result restore exactly; no recompute drift |

### 8.8 Domain API

```kotlin
data class Unit(val id: String, val name: String, val note: String,
                val w: Int, val d: Int, val h: Int, val v: Int)

data class Row(val unit: Unit, val qty: Int, val capacity: Int,
               val volume: Int, val fitsHeight: Boolean, val fit: Boolean)

data class GeometryResult(
    val W: Int, val D: Int, val H: Int,
    val volume: Int, val usable: Int, val used: Int,
    val pct: Float, val areaPct: Float,
    val rows: List<Row>, val method: String,
    val divider: String, val overflow: List<String>
)

fun computeGeometry(w: Int, d: Int, h: Int, quantities: Map<String, Int>): GeometryResult
fun layoutPlan(result: GeometryResult): Plan
fun dividerRecommendation(cells: Int): String
```

Use Int for centimetre dimensions and volumes; Float only for percentages. If you allow half-centimetre inputs, switch dimensions to Float but keep displayed volumes rounded.

### 8.9 Test obligations

Every formula in 8.3 to 8.5 needs a unit test; Appendix D lists golden vectors that must match to one decimal. Add property tests: capacity is monotonically non-decreasing in width and depth; utilisation is monotonic in quantity; overflow is zero when total planar area is under the drawer area for a single unit type.

---

## 9. Accessories and DIY module

### 9.1 The nine accessories

| # | Tool | Pairs with | Specification | Function | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | Collapsible Fabric Dividers (16/24-cell) | Socks, underwear, ties, accessories | 32 x 32 x 10 cm modular cellular grid | One folded item per cell; stops file-folded neighbours collapsing when one is removed | 12 Pocket Drawer Box / 4 Pack Sock Dividers / Takealot 3 Grid |
| 02 | DIY Accordion Felt Dividers | Undergarments, socks, beanies | 8 x 12 in stiff felt sheets, hot-glue grid | Expands like an accordion to fit any drawer width at near-zero cost | How To DIY A Sock And Underwear Drawer Organizer |
| 03 | Double Hanging Rod System | T-shirts, dress shirts, folded-pant hangers | Secondary rod at 42 in off the floor | Doubles vertical hang capacity for short garments with no new footprint | Closet Design Guide - Organized Living / Wdrobe / Ideal House |
| 04 | Short-Hang Modular Shelving | Sweaters, denim, heavy knits | 5-shelf stackable column, 12-14 in spacing | Keeps heavy knits off hangers so shoulders do not stretch | Closet Design Guide - Organized Living / Miller Metcalfe |
| 05 | Clear Acrylic / Plastic Bins | T-shirts, accessories, small apparel | Transparent open-front bins | Establishes a visual boundary while keeping horizontal file visibility | 5 Brilliant Storage Ideas We're Borrowing from the Neat Method |
| 06 | DIY Clothes-Folding Board | T-shirts, graphic tees, long sleeves | 3 x 2 grid, 10 x 12 in panels, taped hinges | Produces uniform 10 x 12 in folds in under five seconds | DIY Clothes-Folding Board - Make Magazine |
| 07 | Pillowcase Storage Sleeves | Bedding sets, fitted and flat sheets | One complete set per matching pillowcase | Creates stackable linen packages that pull out as a whole set | Closet Organization Ideas That Work in Real South African Bedrooms |
| 08 | Vacuum Bags and Under-Bed Bins | Off-season coats, heavy woolens | Airtight sealed compression | Protects off-season textiles from dust, pests and moisture under the bed | The Ultimate Guide to Seasonal Wardrobe Rotation / Squarespace Cleanout |
| 09 | S-Hooks and Velvet Hangers | Denim, delicate tops, camisoles | Non-slip velvet, belt-loop hooks | Hangs denim by the belt loop and holds delicates without shoulder puckering | Best Ideas and Inspiration for Organizing Your Small Closet / Wdrobe |

### 9.2 Matching logic

For v1, matching is editorial, not computed: each technique names its accessory directly in the accessory field, and the accessory screen lists the nine tools with their pairs-with line. Do not invent a scoring model. If a later version needs matching, derive it from category overlap plus preservation class, and always show the reason.

### 9.3 Felt accordion blueprint

- Top view, 4 columns x 5 rows, cell opening 8 x 6 in, zigzag glue joints.
- Pull and expand arrows on the short axis.
- Cut list: six 12 x 9 in stiff felt sheets, hot glue, optional 9 in zip ties for hinges.
- Assembly: mark 3 in intervals, cut halfway slots, interlock, glue the outer frame, expand to fit the drawer, check that a folded sock clears the cell height.

### 9.4 Folding board blueprint

- Three 10 x 12 in panels with two 10 x 1 in hinge strips; tape both faces so the hinge cannot tear.
- Grid is 3 x 2 when open; centre guide line in cyan.
- Sequence: shirt face down, sleeves to centre, left panel, right panel, bottom up.
- Note in the UI: "Panel thickness adds 4 mm per side; size the board 1 cm under the drawer width."

### 9.5 Screen composition

Header, nine-card grid, then two blueprint panels each with drawing, cut list and numbered assembly. Keep the accessory index and the DIY steps as text; the drawings are decorative and must not be the only carrier of instructions.

---

## 10. Seasonal rotation and reminders

### 10.1 The five phases

The phases are fixed copy (section 6.6). They are a checklist, not a wizard: all five are visible at once, and the user may log containers without completing them. Do not add checkboxes in v1; the value is the reference text plus the log.

### 10.2 Storage rules to surface

- Never compress a down coat past firmness.
- Never store a woolen unwashed; body oils attract moths.
- Elastic-heavy items stay uncompressed and unstressed.
- Bedding goes in matched sets so a change is one pull.
- Label every container with season and contents.

These appear as callouts on the rotation screen and in the relevant technique sheets.

### 10.3 Container log

```kotlin
@Serializable
data class RotationContainer(
    val id: String,           // UUID
    val name: String,         // 1..80 chars
    val contents: String,     // 0..160 chars
    val nextRotation: String, // ISO-8601 date, yyyy-MM-dd, may be empty
    val season: String,       // Spring | Summer | Autumn | Winter
    val createdAt: Long
)
```

The web log stores name, contents and date per container, persisted to localStorage under the key czf.rotation.v1, and it survives reloads. Android must match the observable behaviour: add, list newest-first, remove by id, persist across process death and reinstall-with-backup.

Validation: trimmed name required; contents optional; date optional but must parse if present; season from the current selection.

### 10.4 Reminders

Use WorkManager with a single daily worker that checks due dates. One worker is simpler than hundreds of per-container requests and is easier to cancel.

- Schedule: daily at 09:00 local, with a 1-hour flex window.
- Trigger: nextRotation is today or earlier and no notification has been sent for that date.
- Channel: "Rotation reminders", importance default, no sound override.
- Copy: title "Rotation due: {container}", body "{contents} - {season}".
- Tap: open the Rotation destination.
- Permission: request POST_NOTIFICATIONS on API 33+ when the user saves the first dated container, with a rationale. Never on first launch.
- If permission is denied, keep the log working and show an inline note, not a blocking dialog.

Do not add exact alarms; this is not time-critical. Do not add cloud push.

### 10.5 Season behaviour

Changing the season updates the selector and new containers default to it. It does not archive or clear existing containers; the log is a record, not a filter in v1.

---

## 11. Persistence, backup and migration

### 11.1 What persists

| Data | Store | Key or file |
| :--- | :--- | :--- |
| Rotation containers | Preferences DataStore | rotation_containers_json (string) |
| Current season | Preferences DataStore | rotation_season (string) |
| Last selected technique | SavedStateHandle, session only | route argument |
| Calculator inputs | SavedStateHandle, session only | primitive keys |
| Filters and search | ViewModel, session only | in-memory |
| Dataset | Read-only asset | assets/techniques.json |

Nothing else. No database is justified for one small JSON list.

### 11.2 Serialization

Serialize the container list as a JSON array string in one preference. On read: absent means empty list; malformed means log, fall back to empty, and do not overwrite the raw value until the user makes a change, so a future fix can recover it. Cap the list at 200 containers.

### 11.3 Migration

Include a version in the stored JSON wrapper from day one:

```json
{ "version": 1, "containers": [] }
```

A reader accepts v1 and future versions it understands; unknown versions render read-only with a notice. Do not silently drop fields.

### 11.4 Backup

- Set android:allowBackup to true.
- Include the DataStore file in data_extraction_rules and backup_rules.
- No sensitive data, so no exclusion list beyond transient caches.
- Test restore with adb backup on API 30 and with cloud backup on a physical device.

### 11.5 Web-to-Android continuity

There is no web-to-Android import in v1. If it is added later, accept a JSON array exported from the web log and validate it with the same schema before merging; never merge by name alone.

---

## 12. Accessibility

### 12.1 Targets

WCAG 2.2 AA where applicable, Android Accessibility Scanner clean, and TalkBack able to complete four core tasks: find a technique, read its steps, run the calculator, add and remove a container.

### 12.2 Colour and contrast

- text on void is 15.4:1; muted on void is 6.9:1; dim on panel is 3.6:1 and is therefore labels-only, never body or essential values.
- cyan on void is 12.8:1; magenta is 5.2:1; lime is 14.6:1; amber is 9.3:1. All pass for large text and UI components; magenta body copy at 12 sp is borderline, so never use it for paragraphs.
- Never encode state by colour alone: over-capacity rows carry the text "over capacity"; preservation chips carry the class name; the meter carries a numeric percentage.

### 12.3 Touch and focus

- Minimum touch target 44 x 44 dp, with 8 dp between adjacent targets.
- All controls reachable by keyboard or D-pad in a logical order: header, tabs, filters, results, then content.
- Focus ring: 2 dp cyan outline with a 2 dp offset.
- The technique sheet traps focus while open and restores it to the originating card on close.
- No hover-only information and no long-press-only actions.

### 12.4 Semantics

| Element | Semantics |
| :--- | :--- |
| Brand row | heading "clothZ and foldZ", subtitle "Wardrobe systems, version 1" |
| Screen title | heading, one per screen |
| Technique card | button, label "{technique}. {garment}, {category}, {difficulty}, {time} seconds. {preservation class}." |
| Plate | image with content description "{garment}, step {n} of {total}: {instruction}" |
| Step list | ordered list semantics, current item selected |
| Progress | progress bar with step and total |
| Meter | progress bar 0 to 100 with the percentage as state description |
| Chips | read as text, not buttons, except filter chips |
| Callouts | grouped text with a heading label such as "Preservation" or "Pro tip" |
| Toast | live region, polite |

Do not read decorative indexes (01 to 09 on accessories) or plate labels twice.

### 12.5 Dynamic type and layout

- Support font scale up to 2.0 without clipping. Titles wrap, chips wrap, the calculator switches to one column, and the plan keeps its aspect ratio and moves below the stats.
- Minimum 1.3 line height multiplier on all body text.
- Never truncate a step instruction; let the row grow.
- At 320 dp width, tab labels stay visible (two-line labels allowed) and the filter row becomes a horizontal scroll of chips rather than a clipped row.

### 12.6 Motion and haptics

Respect the system animator duration scale and the Compose reduced-motion signal. Autoplay never starts automatically. Haptics: one 10 ms tick on step change if system haptics are on; none elsewhere.

---

## 13. Performance

### 13.1 Budgets

| Metric | Budget | How to verify |
| :--- | :--- | :--- |
| Cold start to interactive directory | 1.5 s | Macrobenchmark, API 31 mid-range |
| Warm start | 400 ms | Macrobenchmark |
| Directory scroll | 60 fps, no dropped frames over 2 s | JankStats / Macrobenchmark |
| Filter recompute | 150 ms for 41 records | Unit benchmark |
| Geometry recompute | 16 ms | Unit benchmark |
| Plan redraw | 16 ms per frame | Compose tracing |
| APK size | Under 12 MB | Bundle analysis |
| Memory | Under 120 MB peak | Profiler |

### 13.2 Techniques

1. **Parse once.** Decode the 41 records at application start on a background dispatcher; expose a `StateFlow` that is already populated. The dataset is roughly 40 KB, so parsing is under 20 ms; do not add a database.
2. **No network.** Removing the INTERNET permission also removes TLS init, DNS and cookie code from the cold-start path.
3. **Baseline profile.** Generate one for directory scroll, sheet open and visualizer stepping. Include it in release.
4. **R8 and resource shrinking.** Keep the serialization rules; use `@Keep` only on serializable models if needed.
5. **Canvas discipline.** Build paths once per size; no allocation inside onDraw; avoid `drawText` measurement per frame by caching text layouts for plate labels.
6. **Lists.** `LazyVerticalGrid` with stable keys (technique id) and `contentType` per card. Do not nest scrollable containers.
7. **State stability.** UI models are immutable data classes of primitives and strings; avoid passing the whole repository into composables.
8. **Images.** There are none to decode. Do not add raster art.

### 13.3 Startup order

1. Install splash screen.
2. Start content load on `Dispatchers.Default`.
3. Build the theme and navigation shell.
4. When content is ready, show the directory and remove the splash.
5. Read DataStore asynchronously; the rotation screen shows a skeleton until it resolves.

Never block the first frame on DataStore.

---

## 14. Testing and verification

### 14.1 Test pyramid

| Layer | Scope | Tools |
| :--- | :--- | :--- |
| Unit | geometry, divider, filters, validation, formatting | JUnit 5, Truth |
| Data | asset parses, schema valid, 41 records, enums, tag inventory | JUnit 5 |
| UI | card tap, filter, sheet open/close, step navigation, calculator edit, add/remove container | Compose UI Test, Robolectric |
| Visual | screenshot of each screen at 3 widths plus sheet and plan | Roborazzi |
| Accessibility | content descriptions, focus order, touch targets | Accessibility Scanner, Compose semantics assertions |
| Performance | cold start, scroll, recompute | Macrobenchmark, JankStats |

### 14.2 Mandatory unit tests

```kotlin
@Test fun defaultLoadMatchesGoldenVector()
@Test fun utilisationCapsAtOneHundred()
@Test fun capacityIsZeroWhenUnitTallerThanDrawer()
@Test fun dividerSplitsIntoTwentyFourAndSixteenCellUnits()
@Test fun dividerIsEmptyWhenNoCellItems()
@Test fun planOverflowsWhenAreaExceedsSingleLayer()
@Test fun planReusesShelfWidthForShallowerUnits()
@Test fun filtersCombineWithAnd()
@Test fun searchMatchesStepText()
@Test fun datasetHasFortyOneUniqueIds()
@Test fun everyOverlayKeyIsRegistered()
@Test fun everyShapeKeyIsRegistered()
@Test fun everyTagIsInTheInventory()
```

### 14.3 Golden vectors

Appendix D is the contract. A build that fails any row is not releasable. Keep the vectors in a JSON fixture shared by unit tests and a debug screen so designers can see the same numbers.

### 14.4 UI flows to automate

1. Launch, see 41 cards, count badge reads 41 / 41.
2. Search "sock", expect 6 cards.
3. Filter category Socks and difficulty Easy, expect the intersection.
4. Clear filters, open the first card, read the title, close with back.
5. In the sheet, tap "Launch in interactive visualizer"; step forward to the end; Next disables.
6. Enable autoplay, wait one tick, confirm the step advanced; manually step, confirm autoplay stopped.
7. Calculator: change width to 80, confirm utilisation changes and the plan redraws; set a quantity to 200, confirm the capacity warning appears.
8. Rotation: add a container with a date, kill and relaunch, confirm it is still listed; remove it, confirm the empty state.
9. Deep link to a valid id opens the sheet; an invalid id opens the directory.

### 14.5 Device matrix

| Class | Example | Why |
| :--- | :--- | :--- |
| Small phone | 360 x 640 dp, API 26 | Minimum layout, font scale 1.0 and 2.0 |
| Modern phone | 412 x 915 dp, API 34 | Default target |
| Large phone / foldable closed | 480 x 800 dp | Two-line tabs |
| Tablet | 800 x 1280 dp | Rail, two-pane sheet |
| Foldable open | 673 x 841 dp | Posture and resize |
| ChromeOS | 1280 x 800 dp | Window resize, mouse and keyboard |

Test dark mode only; there is no light theme. Test with system font scale at 1.0, 1.3 and 2.0.

### 14.6 Release checklist

- Data validation test green, 41 records, 164 steps.
- Golden vectors green.
- Accessibility Scanner: zero critical findings.
- TalkBack pass on the four core tasks.
- No INTERNET permission in the merged manifest.
- Baseline profile installed.
- Screenshots reviewed at 360, 412, 800 and 1280 dp.
- Rotation persists across process death and device backup restore.
- Notification permission rationale present; denial path tested.
- ProGuard rules verified on a release build.

---

## 15. Delivery plan

Estimates assume one experienced Android engineer plus part-time design review.

| Milestone | Scope | Exit criteria | Estimate |
| :--- | :--- | :--- | :--- |
| M0 Foundations | Project setup, theme tokens, typography, navigation shell, dataset asset and validation | App builds, 41 records parse, empty screens navigate | 3–4 days |
| M1 Directory | Grid, search, three filters, count, card art plumbing, empty state | All 41 cards render; search and filters match the web counts | 5–7 days |
| M2 Technique sheet and visualizer | Sheet, step rail, plate renderer for all shapes and overlays, autoplay, keyboard | Every record opens and every step draws a correct plate | 8–12 days |
| M3 Geometry | Engine, tests, inputs, stats, meter, plan, table | Golden vectors pass; plan matches the web at 3 sizes | 5–7 days |
| M4 Accessories and DIY | Nine cards, two blueprint panels, cut lists | Content complete; drawings legible at 320 dp | 3–4 days |
| M5 Rotation and reminders | Phases, log, season, DataStore, WorkManager, permission flow | Persistence and reminder tests pass | 4–5 days |
| M6 Hardening | Accessibility, performance, visual regression, release config | Release checklist complete | 5–7 days |

Total: roughly 6–8 weeks for one engineer. The illustration port (M2) is the critical path; start it in parallel with M1 by converting shapes first, overlays second.

### 15.1 Sequencing notes

- Build the plate renderer before the sheet, so the sheet and visualizer share one component from day one.
- Do not postpone accessibility to M6; write content descriptions with each component.
- Convert all 19 shapes before starting the 26 overlays; a shape bug repeats across many plates.
- Freeze the dataset at M1. Content edits after M2 force re-verification of plates.

---

## 16. Post-v1 roadmap

The corpus proposes five enhancements. Map them to Android as follows; none belong in v1.

| # | Enhancement | Android approach | Complexity | Guardrail |
| :--- | :--- | :--- | :--- | :--- |
| 1 | AR folding assistant | CameraX plus on-device ML Kit or MediaPipe; overlay guide points A/B/C on the preview | High | Requires CAMERA permission, contradicting the offline no-permission promise. Ship as an optional module with a clear permission rationale. |
| 2 | 3D drawer renderer | SceneView or a custom OpenGL/Filament scene; extrude the plan into boxes | Medium | The 2D plan remains the source of truth; 3D must not change the numbers. |
| 3 | QR / NFC inventory | ML Kit barcode scanning or NFC reader; store a container id, resolve locally | Low | No cloud lookup. QR codes encode only the local id. |
| 4 | Parametric cut-list export | Generate PDF via Android `PdfDocument` and SVG text via a small writer; share sheet | Medium | Export must be 1:1 scale and include unit labels. |
| 5 | Eco-longevity analytics | Local counters: elastic-safe folds used, items stored, months extended; simple charts in Compose Canvas | Low | No network, no account, no comparative claims without a cited basis. |

Additional Android-native opportunities after v1: a home-screen widget showing the current season and next rotation date; a Wear tile for step-by-step folding; a KMP shared domain module if iOS is committed.

---

## 17. Content governance

### 17.1 Rules for adding a technique

1. The method must come from a named source; record the title in `source`.
2. Assign exactly one category, one difficulty, one preservation class, and one shape that already exists (or add a shape deliberately).
3. Write 3–5 steps, each one imperative sentence, each with an overlay key that describes the physical action.
4. Tag with existing tags where possible. Adding a tag requires updating the inventory and the filter menu.
5. Do not duplicate an existing technique name or id.
6. Re-run validation, screenshot the new card and each plate, and review at 320 dp.
7. Update the counts in the tally and this document.

### 17.2 Preservation decision tree

Use this when a new method could be classed two ways:

1. Does it invert a cuff, stretch a waistband, or hang elastic under load? → **Elastic-Stress** if occasional (travel), **Elastic-Safe** if it avoids all three.
2. Does any crease cross a printed area on the face? → **Print-Safe** only if the print stays face-down through the first folds.
3. Does the garment hang or stack by its shoulders? → **Knit-Safe** only if weight rides the fold line.
4. Does it preserve a moulded shape (bra cup, lapel, leather curve)? → **Shape-Safe**.
5. Otherwise → **Neutral**.

Never assign a class the method does not earn; the chip copy is a promise.

### 17.3 Localisation readiness

- All user-facing copy lives in `strings.xml`; no string concatenation for sentences with variables.
- Plate annotation tags (A, B, C, 1/3) are not localised.
- Category and preservation names are content, not UI strings: keep them in the dataset until a translated dataset exists.
- Allow 30% string growth in German and 40% in Finnish when reviewing layouts.
- Do not translate the wordmark.

### 17.4 Review checklist for content changes

- Source present and specific.
- Preservation class justified in one sentence.
- Steps are physically possible with two hands.
- Overlay matches the described motion.
- Time estimate plausible for a first attempt.
- Accessory is real and matches the nine-tool list or a documented drawer/shelf type.
- No shopping links, no prices, no brand promotion.

---

## Appendix A - Canonical dataset JSON

This is the exact dataset that ships in `app/src/main/assets/techniques.json`. Field names use the web schema (`time_sec`, `pro_tip`); either keep them verbatim or map them in the serializer, but do not rename fields in the asset and the model inconsistently.

```json
[
  {
    "id": "tshirt-pinch",
    "garment": "T-Shirt",
    "category": "Shirts",
    "technique": "3-Second Speed Pinch Fold",
    "difficulty": "Advanced",
    "time_sec": 3,
    "tags": [
      "Speed (< 10s)",
      "Retail-Standard",
      "Stackable"
    ],
    "preserve": "Neutral",
    "accessory": "Open Shelves / Drawers",
    "source": "How to Fold T-Shirts FAST: Pinch fold explained",
    "shape": "tee",
    "steps": [
      {
        "t": "Lay the shirt face down, collar to your left, and smooth both sleeves outward.",
        "o": "lay"
      },
      {
        "t": "Pinch Point A at the shoulder seam and Point B at mid-body, then cross your right hand to Point C at the hem.",
        "o": "pinch"
      },
      {
        "t": "Lift the pinched points together and let the shirt fold itself along the diagonal shoulder line.",
        "o": "diagonal"
      },
      {
        "t": "Tuck the loose sleeve behind the fold and set the bundle down as a clean rectangle.",
        "o": "vthird-r"
      }
    ],
    "pro_tip": "The pinch is a lever, not a squeeze: keep the fabric taut between A, B and C or the fold lands crooked."
  },
  {
    "id": "tshirt-konmari",
    "garment": "Graphic Tee",
    "category": "Shirts",
    "technique": "KonMari File Fold (Print-Safe)",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": [
      "Print-Preservation",
      "Vertical-File",
      "Space-Saving"
    ],
    "preserve": "Print-Safe",
    "accessory": "Deep Drawers with Acrylic Dividers",
    "source": "How to Fold Graphic Tees Without Damaging the Print",
    "shape": "tee",
    "steps": [
      {
        "t": "Lay the shirt face down so the graphic never takes a crease in the first fold.",
        "o": "lay"
      },
      {
        "t": "Fold the left side and sleeve inward one third, keeping the sleeve flat against the back.",
        "o": "vthird-l"
      },
      {
        "t": "Fold the right side and sleeve inward one third to form a uniform column.",
        "o": "vthird-r"
      },
      {
        "t": "Fold the collar down toward the hem, stopping one inch short to leave a hinge gap.",
        "o": "hthird-t"
      },
      {
        "t": "Fold the remaining column in thirds upward so the tee stands on its edge.",
        "o": "hthird-b"
      }
    ],
    "pro_tip": "Keeping the print face-down for the first two folds prevents vinyl and screen prints from cracking across sharp creases."
  },
  {
    "id": "tshirt-ranger",
    "garment": "T-Shirt",
    "category": "Shirts",
    "technique": "Tee Ranger Roll",
    "difficulty": "Medium",
    "time_sec": 18,
    "tags": [
      "Travel-Ready",
      "Compact-Roll",
      "Non-Unraveling"
    ],
    "preserve": "Neutral",
    "accessory": "Luggage Packing Cubes",
    "source": "The Right Way to Fold Your Clothes",
    "shape": "tee",
    "steps": [
      {
        "t": "Lay the tee flat, face down, with the hem closest to you.",
        "o": "lay"
      },
      {
        "t": "Fold each side inward one third so the body becomes a straight column.",
        "o": "vthirds"
      },
      {
        "t": "Fold the sleeves back along the column so no fabric sticks out.",
        "o": "vthird-r"
      },
      {
        "t": "Roll tightly from the hem toward the collar.",
        "o": "roll"
      },
      {
        "t": "Tuck the collar edge under the last turn to lock the roll shut.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "Roll from hem to collar, never the reverse, so the collar acts as the locking flap."
  },
  {
    "id": "tshirt-board",
    "garment": "T-Shirt",
    "category": "Shirts",
    "technique": "Folding Board Method",
    "difficulty": "Easy",
    "time_sec": 5,
    "tags": [
      "Speed (< 10s)",
      "Uniform",
      "DIY-Friendly"
    ],
    "preserve": "Neutral",
    "accessory": "DIY Clothes-Folding Board",
    "source": "DIY Clothes-Folding Board - Make Magazine",
    "shape": "tee",
    "steps": [
      {
        "t": "Centre the tee face down on the 3 x 2 panel board with the collar at the top edge.",
        "o": "board"
      },
      {
        "t": "Flip the left panel over the centre, then the right panel over the left.",
        "o": "vthirds"
      },
      {
        "t": "Fold the bottom third up over the body.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the top third down and slide the finished rectangle out of the board.",
        "o": "hthird-t"
      }
    ],
    "pro_tip": "Tape the seams with a 2 mm expansion gap so the hinge flexes instead of tearing the cardboard."
  },
  {
    "id": "tshirt-retail",
    "garment": "T-Shirt",
    "category": "Shirts",
    "technique": "Retail Shelf Fold",
    "difficulty": "Easy",
    "time_sec": 9,
    "tags": [
      "Retail-Standard",
      "Stackable",
      "Wrinkle-Free"
    ],
    "preserve": "Neutral",
    "accessory": "Short-Hang Modular Shelves",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "tee",
    "steps": [
      {
        "t": "Lay the tee face down and smooth every seam flat with the heel of your hand.",
        "o": "lay"
      },
      {
        "t": "Fold one side back one third, then fold the sleeve back on itself.",
        "o": "vthird-l"
      },
      {
        "t": "Repeat on the opposite side to build a symmetrical rectangle.",
        "o": "vthird-r"
      },
      {
        "t": "Fold the hem up to the chest line, then fold once more so the collar sits face-up on top.",
        "o": "half-h"
      }
    ],
    "pro_tip": "Store the finished block collar-out on the shelf: that edge is the only one a shopper ever lifts."
  },
  {
    "id": "shirt-longsleeve",
    "garment": "Long-Sleeve Shirt",
    "category": "Shirts",
    "technique": "Cuff-Align Sleeve Fold",
    "difficulty": "Medium",
    "time_sec": 15,
    "tags": [
      "Wrinkle-Free",
      "Sleeve-Safe",
      "Stackable"
    ],
    "preserve": "Neutral",
    "accessory": "Clear Acrylic Bins",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "longsleeve",
    "steps": [
      {
        "t": "Button the cuffs and lay the shirt face down, sleeves spread wide.",
        "o": "lay"
      },
      {
        "t": "Fold each sleeve back on itself at the elbow so the cuffs meet the shoulder seam.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the left body third over the centre, carrying the sleeve with it.",
        "o": "vthird-l"
      },
      {
        "t": "Fold the right third over the left and square the shoulders.",
        "o": "vthird-r"
      },
      {
        "t": "Fold the hem up in halves so the collar faces outward.",
        "o": "half-h"
      }
    ],
    "pro_tip": "Buttoned cuffs stop the sleeve mouth from collapsing, which is what produces the crease at the forearm."
  },
  {
    "id": "shirt-dress",
    "garment": "Dress Shirt",
    "category": "Shirts",
    "technique": "Dress Shirt Board Fold",
    "difficulty": "Advanced",
    "time_sec": 25,
    "tags": [
      "Wrinkle-Free",
      "Travel-Ready",
      "Formal"
    ],
    "preserve": "Neutral",
    "accessory": "Luggage Packing Cubes",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "longsleeve",
    "shapeOpts": {
      "cuff": true
    },
    "steps": [
      {
        "t": "Button the shirt fully, lay it face down and smooth the yoke flat.",
        "o": "lay"
      },
      {
        "t": "Fold both sleeves straight back so the cuffs land beside the collar.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the shirt body in thirds using the side seams as your register lines.",
        "o": "vthirds"
      },
      {
        "t": "Fold the hem up to just below the collar, then fold the collar section on top.",
        "o": "half-h"
      },
      {
        "t": "Slide the packed block into a cube so pressure is distributed, not concentrated.",
        "o": "compress"
      }
    ],
    "pro_tip": "A shirt folded around its own collar keeps the collar roll intact; never crease across the points."
  },
  {
    "id": "socks-konmari",
    "garment": "Socks",
    "category": "Socks",
    "technique": "KonMari Sock Fold (Elastic-Safe)",
    "difficulty": "Easy",
    "time_sec": 10,
    "tags": [
      "Elastic-Safe",
      "Vertical-File",
      "Quick"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "24-Cell Fabric Divider or DIY Felt Accordion",
    "source": "How to Fold Socks without Stretching Elastic - Texcyle",
    "shape": "sock",
    "steps": [
      {
        "t": "Lay both socks flat directly on top of each other with heels aligned.",
        "o": "lay"
      },
      {
        "t": "Fold the toe section up one third toward the cuff.",
        "o": "hthird-b"
      },
      {
        "t": "Fold once more, or in half, until the pair forms a small upright rectangle.",
        "o": "half-h"
      },
      {
        "t": "Stand the pair vertically on edge in the drawer grid without stretching the cuff.",
        "o": "file"
      }
    ],
    "pro_tip": "Never roll cuffs over each other; flipping the cuff ruins elastane fibres over time."
  },
  {
    "id": "socks-square-cross",
    "garment": "Socks",
    "category": "Socks",
    "technique": "Square Cross Method",
    "difficulty": "Medium",
    "time_sec": 25,
    "tags": [
      "Ultra-Neat",
      "Stackable",
      "Space-Saving"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Acrylic Shallow Drawer Trays",
    "source": "6 Ways to Fold Socks / Atoms Sock Guide",
    "shape": "sock",
    "steps": [
      {
        "t": "Lay the first sock vertically flat, heel side facing up.",
        "o": "lay"
      },
      {
        "t": "Lay the second sock horizontally across the first, forming a perpendicular cross.",
        "o": "cross"
      },
      {
        "t": "Fold the first toe up over the centre and tuck it over the second sock.",
        "o": "quarter"
      },
      {
        "t": "Fold the first cuff over the centre, then the second toe and cuff into the pocket.",
        "o": "envelope"
      }
    ],
    "pro_tip": "The finished square is perfect for shallow display drawers where flat, uniform blocks read as inventory."
  },
  {
    "id": "socks-trifold",
    "garment": "Socks",
    "category": "Socks",
    "technique": "Tri-Fold Sock Stack",
    "difficulty": "Easy",
    "time_sec": 8,
    "tags": [
      "Elastic-Safe",
      "Quick",
      "Stackable"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "16-Cell Fabric Divider",
    "source": "How to Fold Socks without Stretching Elastic - Texcyle",
    "shape": "sock",
    "steps": [
      {
        "t": "Pair the socks heel to heel and smooth the cuffs flat.",
        "o": "lay"
      },
      {
        "t": "Fold the pair into thirds from the toe end.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the cuff third back over the middle to close the bundle.",
        "o": "hthird-t"
      },
      {
        "t": "Stack the bundles three high inside one divider cell.",
        "o": "file"
      }
    ],
    "pro_tip": "Three folds is the maximum before the elastic takes a set crease; stop at three."
  },
  {
    "id": "socks-flat",
    "garment": "Socks",
    "category": "Socks",
    "technique": "Flat Layered Stack",
    "difficulty": "Easy",
    "time_sec": 5,
    "tags": [
      "Elastic-Safe",
      "Speed (< 10s)",
      "Simple"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Clear Acrylic Bins",
    "source": "6 Ways to Fold Socks / Atoms Sock Guide",
    "shape": "sock",
    "steps": [
      {
        "t": "Match the pair and lay it flat with no overlap at the heel.",
        "o": "lay"
      },
      {
        "t": "Fold the pair in half once, cuff to toe.",
        "o": "half-h"
      },
      {
        "t": "Lay the bundle flat in a shallow bin, cuffs facing outward.",
        "o": "stack"
      }
    ],
    "pro_tip": "Flat stacking is the least elastic-stressful method available and the fastest to execute."
  },
  {
    "id": "socks-pocket",
    "garment": "Socks",
    "category": "Socks",
    "technique": "Toe-Pocket Bundle",
    "difficulty": "Medium",
    "time_sec": 14,
    "tags": [
      "Elastic-Safe",
      "Self-Contained",
      "Travel-Ready"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Luggage Packing Cubes",
    "source": "6 Ways to Fold Socks / Atoms Sock Guide",
    "shape": "sock",
    "steps": [
      {
        "t": "Lay the pair flat and fold the toe section back on itself to create a pocket.",
        "o": "hthird-b"
      },
      {
        "t": "Roll the pair from the cuff toward the toe pocket twice.",
        "o": "roll"
      },
      {
        "t": "Tuck the roll into the toe pocket so the elastic never bears the load.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "The toe carries the tension here, which is the one place a sock is built to take it."
  },
  {
    "id": "socks-military",
    "garment": "Socks",
    "category": "Socks",
    "technique": "Military Sock Roll",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": [
      "Travel-Ready",
      "Compact-Roll",
      "Elastic-Stress"
    ],
    "preserve": "Elastic-Stress",
    "accessory": "Luggage Packing Cubes",
    "source": "6 Ways to Fold Socks / Atoms Sock Guide",
    "shape": "sock",
    "steps": [
      {
        "t": "Lay the pair flat and fold the cuff down over the body once.",
        "o": "hthird-t"
      },
      {
        "t": "Roll tightly from the toe toward the folded cuff.",
        "o": "roll"
      },
      {
        "t": "Pull the cuff band over the finished roll to lock it.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "Fast and compact, but the cuff band is stretched on every wear cycle; keep it for travel only."
  },
  {
    "id": "boxer-briefs-konmari",
    "garment": "Boxer Briefs",
    "category": "Underwear",
    "technique": "KonMari Drawer Method",
    "difficulty": "Easy",
    "time_sec": 15,
    "tags": [
      "Space-Saving",
      "Drawer-Optimized",
      "Vertical-File"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "16-Cell / 24-Cell Fabric Drawer Organizer",
    "source": "HOW TO FOLD MEN'S BOXER BRIEFS: 2 METHODS",
    "shape": "briefs",
    "steps": [
      {
        "t": "Lay the briefs flat with the crotch side facing up.",
        "o": "lay"
      },
      {
        "t": "Fold the left side inward one third toward the centre line.",
        "o": "vthird-l"
      },
      {
        "t": "Fold the right side over the left to form a long rectangle.",
        "o": "vthird-r"
      },
      {
        "t": "Fold the bottom hem up one third, pleating the crotch corners inward as you go.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the top waistband down to create a self-standing rectangular package.",
        "o": "hthird-t"
      }
    ],
    "pro_tip": "When folded correctly the package stands upright on its own; if it flops, the pleats were skipped."
  },
  {
    "id": "boxer-briefs-ranger",
    "garment": "Boxer Briefs",
    "category": "Underwear",
    "technique": "Ranger Roll / Military Fold",
    "difficulty": "Medium",
    "time_sec": 20,
    "tags": [
      "Travel-Ready",
      "Compact-Roll",
      "Non-Unraveling"
    ],
    "preserve": "Elastic-Stress",
    "accessory": "Luggage Packing Cubes / Travel Duffel",
    "source": "HOW TO FOLD MEN'S BOXER BRIEFS: 2 METHODS",
    "shape": "briefs",
    "steps": [
      {
        "t": "Lay the briefs flat with the waistband closest to you.",
        "o": "lay"
      },
      {
        "t": "Invert the elastic waistband, flipping the top 2.5 inches inside out.",
        "o": "envelope"
      },
      {
        "t": "Fold the left third inward, then the right third over the centre.",
        "o": "vthirds"
      },
      {
        "t": "Roll tightly from the leg openings up toward the waistband.",
        "o": "roll"
      },
      {
        "t": "Pull the exposed inside-out waistband pouch over the whole roll to lock it.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "The locked pouch keeps the roll from unravelling inside tightly packed luggage."
  },
  {
    "id": "briefs-origami",
    "garment": "Underwear",
    "category": "Underwear",
    "technique": "Origami Square Fold",
    "difficulty": "Medium",
    "time_sec": 16,
    "tags": [
      "Ultra-Neat",
      "Drawer-Optimized",
      "Stackable"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Acrylic Shallow Drawer Trays",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "briefs",
    "steps": [
      {
        "t": "Lay the briefs flat, back up, with the waistband at the top.",
        "o": "lay"
      },
      {
        "t": "Fold both side seams into the vertical centre line.",
        "o": "half-v"
      },
      {
        "t": "Fold the leg openings up so the garment becomes a square.",
        "o": "quad"
      },
      {
        "t": "Tuck the waistband flap into the pocket created by the leg folds.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "The tuck replaces elastic tension entirely, so the waistband keeps its recovery for years."
  },
  {
    "id": "briefs-soft-roll",
    "garment": "Underwear",
    "category": "Underwear",
    "technique": "Soft Compression Roll",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": [
      "Travel-Ready",
      "Elastic-Safe",
      "Compact-Roll"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Luggage Packing Cubes",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "briefs",
    "steps": [
      {
        "t": "Lay the briefs flat and fold both sides into the centre.",
        "o": "vthirds"
      },
      {
        "t": "Roll loosely from the leg openings toward the waistband.",
        "o": "roll"
      },
      {
        "t": "Leave the waistband as a flat band on the outside; do not invert it.",
        "o": "stack"
      }
    ],
    "pro_tip": "A loose roll keeps the travel benefit of the ranger roll without dragging the elastic through itself."
  },
  {
    "id": "bra-nest",
    "garment": "Bra",
    "category": "Underwear",
    "technique": "Cup Nesting Stack",
    "difficulty": "Medium",
    "time_sec": 20,
    "tags": [
      "Shape-Safe",
      "Stackable",
      "Drawer-Optimized"
    ],
    "preserve": "Shape-Safe",
    "accessory": "16-Cell Fabric Divider",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "bra",
    "steps": [
      {
        "t": "Fasten the hooks and lay the bra flat with both cups filled out.",
        "o": "lay"
      },
      {
        "t": "Fold the wings back behind the cups, one over the other.",
        "o": "vthirds"
      },
      {
        "t": "Nest each bra inside the cups of the one below, band to band.",
        "o": "nest"
      },
      {
        "t": "Stand the nested column upright in a divider cell.",
        "o": "file"
      }
    ],
    "pro_tip": "Never fold one cup inside the other; that creases the underwire channel and flattens the cup over time."
  },
  {
    "id": "panties-envelope",
    "garment": "Panties",
    "category": "Underwear",
    "technique": "Envelope Tuck",
    "difficulty": "Easy",
    "time_sec": 10,
    "tags": [
      "Elastic-Safe",
      "Ultra-Neat",
      "Drawer-Optimized"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "24-Cell Fabric Divider",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "briefs",
    "steps": [
      {
        "t": "Lay the pair flat and fold the sides into the centre line.",
        "o": "vthirds"
      },
      {
        "t": "Fold the bottom third up over the middle.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the waistband down over the bundle to close the envelope.",
        "o": "hthird-t"
      },
      {
        "t": "File the envelopes upright, one per cell.",
        "o": "file"
      }
    ],
    "pro_tip": "The waistband acts as the envelope flap, so no elastic is stretched to hold the shape."
  },
  {
    "id": "jeans-retail",
    "garment": "Jeans / Pants",
    "category": "Pants",
    "technique": "Retail Jean Stack Fold",
    "difficulty": "Easy",
    "time_sec": 15,
    "tags": [
      "Stackable",
      "Wrinkle-Free",
      "Retail-Standard"
    ],
    "preserve": "Neutral",
    "accessory": "Short-Hang Modular Shelves (Organized Living)",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "pants",
    "steps": [
      {
        "t": "Button and zip the fly, align the legs flat and smooth the crotch point.",
        "o": "lay"
      },
      {
        "t": "Tuck the protruding crotch triangle inward to form a straight vertical edge.",
        "o": "vthird-l"
      },
      {
        "t": "Fold the leg hem up approximately 4 to 6 inches.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the leg column in half upward, stopping just below the waistband.",
        "o": "half-h"
      },
      {
        "t": "Fold the top waistband section back over to form a clean display edge.",
        "o": "hthird-t"
      }
    ],
    "pro_tip": "Tucking the crotch point is what creates perfectly rectangular stacks that do not lean or slide."
  },
  {
    "id": "pants-waistband-stuff",
    "garment": "Pants",
    "category": "Pants",
    "technique": "Waistband Stuff Fold",
    "difficulty": "Medium",
    "time_sec": 18,
    "tags": [
      "Compact-Roll",
      "Travel-Ready",
      "Pocket-Lock"
    ],
    "preserve": "Neutral",
    "accessory": "Deep Drawers / Luggage",
    "source": "Almost NOBODY knows these 4 Pant Folding Tricks",
    "shape": "pants",
    "steps": [
      {
        "t": "Lay the pants lengthwise and fold the legs over each other.",
        "o": "half-v"
      },
      {
        "t": "Fold the lower ankles up one third.",
        "o": "hthird-b"
      },
      {
        "t": "Fold the upper waistband section down over the fold.",
        "o": "hthird-t"
      },
      {
        "t": "Stuff the lower leg extension securely into the top waistband opening.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "Locks the pants into a self-contained unit that will not unfold when handled or packed."
  },
  {
    "id": "pants-hanger",
    "garment": "Trousers",
    "category": "Pants",
    "technique": "Folded Trouser Hanger",
    "difficulty": "Easy",
    "time_sec": 20,
    "tags": [
      "Wrinkle-Free",
      "Hanging",
      "Formal"
    ],
    "preserve": "Neutral",
    "accessory": "Velvet Hangers / Double Rod",
    "source": "Closet Design Guide - Organized Living",
    "shape": "pants",
    "steps": [
      {
        "t": "Press the trousers and align the side seams exactly.",
        "o": "lay"
      },
      {
        "t": "Fold the legs in half lengthwise so the crease is centred.",
        "o": "half-v"
      },
      {
        "t": "Drape over the hanger bar with the waistband at the hook end.",
        "o": "hang"
      },
      {
        "t": "Fold the hem end back over the bar and clip it level.",
        "o": "hthird-b"
      }
    ],
    "pro_tip": "Hang trousers from the hem, not the waistband: the weight then pulls the crease straight instead of setting it."
  },
  {
    "id": "jogger-cuff",
    "garment": "Joggers",
    "category": "Pants",
    "technique": "Jogger Cuff Tuck",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": [
      "Compact",
      "Drawer-Optimized",
      "Quick"
    ],
    "preserve": "Elastic-Safe",
    "accessory": "Deep Drawers / Acrylic Bins",
    "source": "Almost NOBODY knows these 4 Pant Folding Tricks",
    "shape": "pants",
    "steps": [
      {
        "t": "Lay the joggers flat and fold the legs together.",
        "o": "half-v"
      },
      {
        "t": "Fold the waistband down one third.",
        "o": "hthird-t"
      },
      {
        "t": "Fold the cuffed ankles up over the waistband.",
        "o": "hthird-b"
      },
      {
        "t": "Tuck the waistband edge into the cuff band to lock the bundle.",
        "o": "pocket-tuck"
      }
    ],
    "pro_tip": "Cuff bands are the only elastic on joggers, so use the cuff as the lock instead of stretching the waist."
  },
  {
    "id": "shorts-quarter",
    "garment": "Shorts",
    "category": "Pants",
    "technique": "Quarter Fold",
    "difficulty": "Easy",
    "time_sec": 8,
    "tags": [
      "Speed (< 10s)",
      "Stackable",
      "Drawer-Optimized"
    ],
    "preserve": "Neutral",
    "accessory": "Deep Drawers with Acrylic Dividers",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "pants",
    "shapeOpts": {
      "short": true
    },
    "steps": [
      {
        "t": "Lay the shorts flat and smooth the waistband.",
        "o": "lay"
      },
      {
        "t": "Fold in half lengthwise.",
        "o": "half-v"
      },
      {
        "t": "Fold in half again across the leg.",
        "o": "half-h"
      },
      {
        "t": "Fold the hem up to the waistband to create a rigid square.",
        "o": "quarter"
      }
    ],
    "pro_tip": "Shorts take four folds maximum; past that the waistband edge starts to bow."
  },
  {
    "id": "sweater-retail",
    "garment": "Sweater",
    "category": "Knitwear",
    "technique": "Retail Sweater Fold",
    "difficulty": "Easy",
    "time_sec": 20,
    "tags": [
      "Stackable",
      "Knit-Safe",
      "Retail-Standard"
    ],
    "preserve": "Knit-Safe",
    "accessory": "Closet Shelves / Acrylic Dividers",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "sweater",
    "steps": [
      {
        "t": "Lay the sweater face down with the neck facing away from you.",
        "o": "lay"
      },
      {
        "t": "Fold one sleeve and side inward one third across the back.",
        "o": "vthird-l"
      },
      {
        "t": "Fold the opposite sleeve and side inward one third.",
        "o": "vthird-r"
      },
      {
        "t": "Fold the bottom hem up in half or thirds to create a clean rectangular package.",
        "o": "half-h"
      }
    ],
    "pro_tip": "Never hang heavy knit sweaters; hanging causes shoulder bumps and stretches the neckline out of shape."
  },
  {
    "id": "knit-file",
    "garment": "Knit Sweater",
    "category": "Knitwear",
    "technique": "KonMari Knit File Fold",
    "difficulty": "Medium",
    "time_sec": 25,
    "tags": [
      "Knit-Safe",
      "Vertical-File",
      "Space-Saving"
    ],
    "preserve": "Knit-Safe",
    "accessory": "Short-Hang Modular Shelving",
    "source": "The Right Way to Fold Your Clothes",
    "shape": "sweater",
    "steps": [
      {
        "t": "Lay the knit face down and gently reshape the body to its true width.",
        "o": "lay"
      },
      {
        "t": "Fold sleeves back along the body, never across the chest.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the sides in thirds to build a column narrower than the shelf height.",
        "o": "vthirds"
      },
      {
        "t": "Fold the hem up in thirds and stand the knit on edge.",
        "o": "file"
      }
    ],
    "pro_tip": "Standing knits on edge spreads their weight over the whole fold instead of one compressed line."
  },
  {
    "id": "knit-shelf",
    "garment": "Wool Sweater",
    "category": "Knitwear",
    "technique": "Acid-Free Shelf Stack",
    "difficulty": "Easy",
    "time_sec": 30,
    "tags": [
      "Knit-Safe",
      "Archival",
      "Stackable"
    ],
    "preserve": "Knit-Safe",
    "accessory": "Acid-Free Tissue / 5-Shelf Modular Unit",
    "source": "Closet Design Guide - Organized Living",
    "shape": "sweater",
    "steps": [
      {
        "t": "Fold the sweater with the retail method, then insert acid-free tissue in the shoulder line.",
        "o": "vthirds"
      },
      {
        "t": "Place the folded knit onto a shelf with no more than three in a stack.",
        "o": "stack"
      },
      {
        "t": "Restack each season and rotate the bottom item to the top.",
        "o": "half-h"
      }
    ],
    "pro_tip": "Three high is the limit: the bottom knit in a taller stack carries the weight of everything above it."
  },
  {
    "id": "cardigan",
    "garment": "Cardigan",
    "category": "Knitwear",
    "technique": "Button-Safe Cardigan Fold",
    "difficulty": "Medium",
    "time_sec": 22,
    "tags": [
      "Knit-Safe",
      "Shape-Safe",
      "Stackable"
    ],
    "preserve": "Knit-Safe",
    "accessory": "Closet Shelves / Acrylic Divider",
    "source": "Folding 101 // How to Fold like a Retail Store",
    "shape": "cardigan",
    "steps": [
      {
        "t": "Button the cardigan, lay it face down and flatten the placket.",
        "o": "lay"
      },
      {
        "t": "Fold each sleeve back along the body so no sleeve crosses the buttons.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the sides in toward the closed placket.",
        "o": "vthirds"
      },
      {
        "t": "Fold the hem up in half so the button band faces outward.",
        "o": "half-h"
      }
    ],
    "pro_tip": "Buttoning before folding keeps the placket from twisting, which is what pulls the buttonholes out of alignment."
  },
  {
    "id": "hoodies-hood-tuck",
    "garment": "Hoodie",
    "category": "Outerwear",
    "technique": "Hood Tuck Method",
    "difficulty": "Easy",
    "time_sec": 22,
    "tags": [
      "Self-Contained",
      "Stackable",
      "Bulky-Items"
    ],
    "preserve": "Neutral",
    "accessory": "Deep Closet Bins / Heavy Storage Shelves",
    "source": "The Right Way to Fold Your Clothes",
    "shape": "hoodie",
    "steps": [
      {
        "t": "Lay the hoodie flat, face up, hood spread behind the neck.",
        "o": "lay"
      },
      {
        "t": "Fold the sleeves across the centre in an X shape.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the left and right body sides inward about 2 inches.",
        "o": "vthirds"
      },
      {
        "t": "Fold or roll the body upward from the bottom hem toward the neck.",
        "o": "roll"
      },
      {
        "t": "Tuck the folded body bundle neatly into its own hood.",
        "o": "hood-tuck"
      }
    ],
    "pro_tip": "Tucking into the hood turns a bulky hoodie into a uniform, stackable block with no loose sleeve flaps."
  },
  {
    "id": "hoodie-compress",
    "garment": "Hoodie",
    "category": "Outerwear",
    "technique": "Shelf Compression Bundle",
    "difficulty": "Medium",
    "time_sec": 28,
    "tags": [
      "Bulky-Items",
      "Space-Saving",
      "Stackable"
    ],
    "preserve": "Neutral",
    "accessory": "Deep Closet Bins",
    "source": "The Ultimate Guide to Seasonal Wardrobe Rotation",
    "shape": "hoodie",
    "steps": [
      {
        "t": "Zip the hoodie fully and lay it face down with the hood folded flat.",
        "o": "lay"
      },
      {
        "t": "Fold both sleeves across the back.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the sides in to the width of the storage bin.",
        "o": "vthirds"
      },
      {
        "t": "Compress the body into thirds and press the air out from the hem upward.",
        "o": "compress"
      }
    ],
    "pro_tip": "Pressing air out before the final fold removes roughly a third of the bulk without stressing the fabric."
  },
  {
    "id": "jacket-trifold",
    "garment": "Jacket",
    "category": "Outerwear",
    "technique": "Zipper-Safe Tri-Fold",
    "difficulty": "Medium",
    "time_sec": 25,
    "tags": [
      "Shape-Safe",
      "Travel-Ready",
      "Formal"
    ],
    "preserve": "Neutral",
    "accessory": "Luggage Packing Cubes / Wide Hangers",
    "source": "The Right Way to Fold Your Clothes",
    "shape": "jacket",
    "steps": [
      {
        "t": "Close the zipper and lay the jacket face down, lining smoothed flat.",
        "o": "lay"
      },
      {
        "t": "Fold the sleeves back so the cuffs sit on the shoulder blades.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the left third across the centre, then the right third over it.",
        "o": "vthirds"
      },
      {
        "t": "Fold the hem up in half so the collar sits on top without a crease.",
        "o": "half-h"
      }
    ],
    "pro_tip": "A closed zipper holds the front panel rigid, so the fold line lands on the back panel where creases are invisible."
  },
  {
    "id": "coat-vacuum",
    "garment": "Winter Coat",
    "category": "Outerwear",
    "technique": "Vacuum Bag Prep Fold",
    "difficulty": "Medium",
    "time_sec": 40,
    "tags": [
      "Off-Season",
      "Compression",
      "Moth-Safe"
    ],
    "preserve": "Neutral",
    "accessory": "Vacuum Bags & Under-Bed Bins",
    "source": "The Ultimate Guide to Seasonal Wardrobe Rotation",
    "shape": "coat",
    "steps": [
      {
        "t": "Empty every pocket, brush the coat down and check the seams for wear.",
        "o": "lay"
      },
      {
        "t": "Fold the sleeves back along the body and button the front closed.",
        "o": "sleeve-x"
      },
      {
        "t": "Fold the coat in thirds so the collar is protected in the centre.",
        "o": "vthirds"
      },
      {
        "t": "Slide into the vacuum bag and compress only to the point of firmness.",
        "o": "compress"
      }
    ],
    "pro_tip": "Compress to firm, never rock-hard: permanently crushed down clusters cannot be lofted back."
  },
  {
    "id": "fitted-sheet-pocket",
    "garment": "Fitted Sheet",
    "category": "Bedding",
    "technique": "1-Minute Simplified Pocket Fold",
    "difficulty": "Medium",
    "time_sec": 45,
    "tags": [
      "Compact-Storage",
      "Pocket-Lock",
      "Linen-Closet"
    ],
    "preserve": "Neutral",
    "accessory": "Pillowcase Storage Sleeves / High Closet Shelves",
    "source": "Easy Fitted Sheet Hack in Under 1 Minute",
    "shape": "sheet",
    "steps": [
      {
        "t": "Lay the sheet flat, flip the bottom corners inside-out and tuck them into the top matching corners.",
        "o": "lay"
      },
      {
        "t": "Fold the sheet lengthwise into fourths to create a long rectangular strip.",
        "o": "vthirds"
      },
      {
        "t": "Fold the top third down to form the top envelope pocket.",
        "o": "hthird-t"
      },
      {
        "t": "Fold the bottom third up and tuck it securely inside the top envelope pocket.",
        "o": "envelope"
      }
    ],
    "pro_tip": "Nesting the elastic corners inside each other is what conquers the bulkiest part of the sheet."
  },
  {
    "id": "sheet-set-pillowcase",
    "garment": "Bedding Set",
    "category": "Bedding",
    "technique": "Pillowcase Envelope Set",
    "difficulty": "Easy",
    "time_sec": 60,
    "tags": [
      "Linen-Closet",
      "Compact-Storage",
      "Set-Pack"
    ],
    "preserve": "Neutral",
    "accessory": "Pillowcase Storage Sleeves",
    "source": "Closet Organization Ideas That Work in Real South African Bedrooms",
    "shape": "duvet",
    "steps": [
      {
        "t": "Fold the flat and fitted sheets into matching flat rectangles.",
        "o": "vthirds"
      },
      {
        "t": "Stack the folded sheets together with the folded edges aligned.",
        "o": "stack"
      },
      {
        "t": "Fold the set once more to the exact width of the pillowcase.",
        "o": "half-h"
      },
      {
        "t": "Slide the bundle into the matching pillowcase and fold the open end under.",
        "o": "pillowcase"
      }
    ],
    "pro_tip": "One pillowcase holds one complete set, so you can pull a whole bed change without opening a cupboard."
  },
  {
    "id": "duvet-burrito",
    "garment": "Duvet Cover",
    "category": "Bedding",
    "technique": "Burrito Roll",
    "difficulty": "Advanced",
    "time_sec": 90,
    "tags": [
      "Compact-Storage",
      "Set-Pack",
      "Linen-Closet"
    ],
    "preserve": "Neutral",
    "accessory": "High Closet Shelves / Under-Bed Bins",
    "source": "Closet Organization Ideas That Work in Real South African Bedrooms",
    "shape": "duvet",
    "steps": [
      {
        "t": "Lay the duvet cover flat, inside out, and lay the duvet evenly on top.",
        "o": "lay"
      },
      {
        "t": "Roll both layers from the foot end toward the opening, like a burrito.",
        "o": "roll"
      },
      {
        "t": "Reach into the opening and pull the cover corners through, turning it right side out.",
        "o": "envelope"
      },
      {
        "t": "Button the closure and fold the finished duvet into a shelf-width stack.",
        "o": "compress"
      }
    ],
    "pro_tip": "Rolling from the foot end keeps the duvet corners captured, so the cover turns out already filled."
  },
  {
    "id": "towel-thirds",
    "garment": "Towel",
    "category": "Bedding",
    "technique": "Hotel Thirds Fold",
    "difficulty": "Easy",
    "time_sec": 12,
    "tags": [
      "Stackable",
      "Quick",
      "Linen-Closet"
    ],
    "preserve": "Neutral",
    "accessory": "High Closet Shelves",
    "source": "Closet Organization Ideas That Work in Real South African Bedrooms",
    "shape": "towel",
    "steps": [
      {
        "t": "Fold the towel in half lengthwise, selvedge edges together.",
        "o": "half-v"
      },
      {
        "t": "Fold in thirds from one end so the bundle is shelf-depth.",
        "o": "vthirds"
      },
      {
        "t": "Fold the banded end over the bundle so the stripe faces out.",
        "o": "hthird-t"
      },
      {
        "t": "Stack no more than four high with the folded edge forward.",
        "o": "stack"
      }
    ],
    "pro_tip": "Folding the banded end last puts the decorative stripe on the shelf face without any extra handling."
  },
  {
    "id": "tie-roll",
    "garment": "Tie",
    "category": "Accessories",
    "technique": "Loose Coil Roll",
    "difficulty": "Medium",
    "time_sec": 18,
    "tags": [
      "Shape-Safe",
      "Travel-Ready",
      "Drawer-Optimized"
    ],
    "preserve": "Shape-Safe",
    "accessory": "Acrylic Shallow Drawer Trays",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "tie",
    "steps": [
      {
        "t": "Lay the tie flat and roll it loosely from the narrow end.",
        "o": "lay"
      },
      {
        "t": "Keep the roll wide enough that the silk never creases at a sharp angle.",
        "o": "coil"
      },
      {
        "t": "Sit the roll in a shallow tray so the wide end stays on the outside.",
        "o": "file"
      }
    ],
    "pro_tip": "Silk takes a permanent set from a sharp fold in about a season; a loose coil keeps the drape."
  },
  {
    "id": "scarf-file",
    "garment": "Scarf",
    "category": "Accessories",
    "technique": "Hanger File Fold",
    "difficulty": "Easy",
    "time_sec": 15,
    "tags": [
      "Space-Saving",
      "Visible",
      "Quick"
    ],
    "preserve": "Neutral",
    "accessory": "Velvet Hangers / S-Hooks",
    "source": "5 Brilliant Storage Ideas We're Borrowing from the Neat Method",
    "shape": "scarf",
    "steps": [
      {
        "t": "Fold the scarf in half lengthwise so the ends align.",
        "o": "half-v"
      },
      {
        "t": "Fold in half again, trapping the fringe inside the fold.",
        "o": "half-h"
      },
      {
        "t": "Loop the fold over a hanger arm so the scarf hangs free.",
        "o": "hang"
      }
    ],
    "pro_tip": "Hanging scarves by their fold keeps the fringe from tangling, which is what usually shortens a scarf rewear."
  },
  {
    "id": "belt-coil",
    "garment": "Belt",
    "category": "Accessories",
    "technique": "Spiral Coil",
    "difficulty": "Easy",
    "time_sec": 10,
    "tags": [
      "Shape-Safe",
      "Drawer-Optimized",
      "Quick"
    ],
    "preserve": "Shape-Safe",
    "accessory": "Acrylic Shallow Drawer Trays",
    "source": "Best Ideas and Inspiration for Organizing Your Small Closet",
    "shape": "belt",
    "steps": [
      {
        "t": "Buckle the belt and lay it flat so the curve is relaxed.",
        "o": "lay"
      },
      {
        "t": "Coil the belt from the buckle end, following its natural curve.",
        "o": "coil"
      },
      {
        "t": "Tuck the tail end under the coils so the buckle sits on top.",
        "o": "nest"
      }
    ],
    "pro_tip": "Coil with the natural curve, never against it: leather takes a memory from a forced reverse bend."
  },
  {
    "id": "gym-bundle",
    "garment": "Gym Kit",
    "category": "Activewear",
    "technique": "Kit Cube Bundle",
    "difficulty": "Medium",
    "time_sec": 30,
    "tags": [
      "Travel-Ready",
      "Self-Contained",
      "Quick"
    ],
    "preserve": "Neutral",
    "accessory": "Luggage Packing Cubes",
    "source": "The Ultimate Guide to Seasonal Wardrobe Rotation",
    "shape": "gymkit",
    "steps": [
      {
        "t": "Lay the tee flat and fold it into a stable rectangle.",
        "o": "vthirds"
      },
      {
        "t": "Fold the shorts into a matching rectangle.",
        "o": "half-h"
      },
      {
        "t": "Stack the shorts on the tee with the waistband at the open edge.",
        "o": "stack"
      },
      {
        "t": "Roll the stack into a bundle and tuck the ends under.",
        "o": "roll"
      }
    ],
    "pro_tip": "One cube per session stops the gym bag from becoming a pile you have to unpack every time."
  },
  {
    "id": "pajama-cube",
    "garment": "Pajama Set",
    "category": "Loungewear",
    "technique": "Set Cube Fold",
    "difficulty": "Easy",
    "time_sec": 25,
    "tags": [
      "Set-Pack",
      "Drawer-Optimized",
      "Stackable"
    ],
    "preserve": "Neutral",
    "accessory": "16-Cell Fabric Divider / Drawer Cubes",
    "source": "The Right Way to Fold Your Clothes",
    "shape": "pajama",
    "steps": [
      {
        "t": "Fold the top into thirds so the pattern faces inward.",
        "o": "vthirds"
      },
      {
        "t": "Fold the bottoms into a rectangle the same width as the top.",
        "o": "half-h"
      },
      {
        "t": "Stack the bottoms on the top and fold the set in half.",
        "o": "stack"
      },
      {
        "t": "Stand the set on edge in a cube so both pieces stay together.",
        "o": "file"
      }
    ],
    "pro_tip": "Keeping the set as one bundle is the difference between a matched pair and a drawer full of orphans."
  }
]
```


---

## Appendix B - Computed inventory

### B.1 Dataset totals

| Metric | Value |
| :--- | ---: |
| Techniques | 41 |
| Categories | 10 |
| Steps | 164 |
| Records with 3 steps | 8 |
| Records with 4 steps | 25 |
| Records with 5 steps | 8 |
| Unique tags | 35 |
| Garment shapes | 19 |
| Fold overlays used | 26 (plus idle) |
| Preservation classes | 6 |
| Accessories | 9 |
| DIY blueprints | 2 |
| Rotation phases | 5 |

### B.2 Category distribution

| Category | Count |
| :--- | ---: |
| Shirts | 7 |
| Socks | 6 |
| Underwear | 6 |
| Pants | 5 |
| Knitwear | 4 |
| Outerwear | 4 |
| Bedding | 4 |
| Accessories | 3 |
| Activewear | 1 |
| Loungewear | 1 |

### B.3 Difficulty and preservation

| Difficulty | Count | | Preservation | Count |
| :--- | ---: | :--- | :--- | ---: |
| Easy | 22 | | Neutral | 21 |
| Medium | 16 | | Elastic-Safe | 10 |
| Advanced | 3 | | Knit-Safe | 4 |
| | | | Shape-Safe | 3 |
| | | | Elastic-Stress | 2 |
| | | | Print-Safe | 1 |

### B.4 Tag inventory with usage counts

| Tag | Count | Tag | Count |
| :--- | ---: | :--- | ---: |
| Stackable | 16 | Quick | 7 |
| Travel-Ready | 10 | Space-Saving | 6 |
| Drawer-Optimized | 9 | Elastic-Safe | 6 |
| Compact-Roll | 5 | Wrinkle-Free | 5 |
| Shape-Safe | 5 | Speed (< 10s) | 4 |
| Retail-Standard | 4 | Vertical-File | 4 |
| Knit-Safe | 4 | Linen-Closet | 4 |
| Formal | 3 | Ultra-Neat | 3 |
| Self-Contained | 3 | Compact-Storage | 3 |
| Set-Pack | 3 | Non-Unraveling | 2 |
| Pocket-Lock | 2 | Bulky-Items | 2 |
| Print-Preservation | 1 | Uniform | 1 |
| DIY-Friendly | 1 | Sleeve-Safe | 1 |
| Simple | 1 | Elastic-Stress | 1 |
| Hanging | 1 | Compact | 1 |
| Archival | 1 | Off-Season | 1 |
| Compression | 1 | Moth-Safe | 1 |
| Visible | 1 | | |

### B.5 Shape usage

| Shape | Count | Shape | Count |
| :--- | ---: | :--- | ---: |
| sock | 6 | tee | 5 |
| briefs | 5 | pants | 5 |
| sweater | 3 | longsleeve | 2 |
| hoodie | 2 | duvet | 2 |
| bra | 1 | cardigan | 1 |
| jacket | 1 | coat | 1 |
| sheet | 1 | towel | 1 |
| tie | 1 | scarf | 1 |
| belt | 1 | gymkit | 1 |
| pajama | 1 | | |

### B.6 Overlay usage

| Overlay | Count | Overlay | Count |
| :--- | ---: | :--- | ---: |
| lay | 28 | vthirds | 19 |
| half-h | 15 | hthird-t | 11 |
| hthird-b | 11 | roll | 8 |
| sleeve-x | 8 | vthird-r | 7 |
| pocket-tuck | 7 | file | 7 |
| stack | 7 | half-v | 7 |
| vthird-l | 6 | compress | 4 |
| envelope | 4 | quarter | 2 |
| nest | 2 | hang | 2 |
| coil | 2 | pinch | 1 |
| diagonal | 1 | board | 1 |
| cross | 1 | quad | 1 |
| hood-tuck | 1 | pillowcase | 1 |

---

## Appendix C - String catalogue

Use these verbatim. They are part of the product voice: uppercase mono for labels, sentence case with one accented word for titles, no exclamation marks.

### C.1 Shell

| Key | Value |
| :--- | :--- |
| app_name | clothZ&foldZ |
| brand_meta | Wardrobe Systems / v1.0 |
| tally_methods | 41 Methods |
| tally_types | 10 Garment Types |
| tally_tools | 9 Accessories |
| tab_directory | Directory |
| tab_visualizer | Visualizer |
| tab_geometry | Geometry |
| tab_accessories | Accessories |
| tab_rotation | Rotation |

### C.2 Directory

| Key | Value |
| :--- | :--- |
| dir_eyebrow | Module 01 / Garment & Fold Directory |
| dir_title | Every fold, indexed. |
| dir_lede | Forty-one source-grounded techniques across ten garment classes. Filter by category, difficulty or preservation tag, then open a method to inspect its fold sequence step by step. |
| search_placeholder | Search technique, garment, accessory... |
| filter_category_all | All categories |
| filter_difficulty_all | All difficulties |
| filter_tag_all | All tags |
| count | N / 41 methods |
| dir_empty | No methods match that query. Try clearing a filter. |
| card_cue | View method |

### C.3 Visualizer

| Key | Value |
| :--- | :--- |
| viz_eyebrow | Module 02 / Step-by-step visualizer |
| viz_title | Watch the fold form. |
| viz_lede | Each plate is drawn to the same 200-unit scale: crease lines in cyan, travel direction in magenta, callouts in lime. Step through the sequence or let it play. |
| prev | Prev |
| next | Next step |
| auto | Auto-play |
| pause | Pause |
| sequence | Sequence |
| step_prefix | Step |
| pro_tip | Pro tip |
| accessory | Accessory |
| full_sheet | Full method sheet |

### C.4 Geometry

| Key | Value |
| :--- | :--- |
| geo_eyebrow | Module 03 / Drawer geometry |
| geo_title | Measure the drawer, not the mess. |
| geo_lede | Enter the interior dimensions and a garment load. The engine returns usable volume at an 85% fill allowance, per-type capacity, a top-down packing plan and the divider configuration that load implies. |
| drawer_volume | Drawer volume |
| usable_85 | Usable @ 85% |
| load_volume | Load volume |
| utilisation | Utilisation |
| over_allowance | Over allowance |
| within_allowance | Within allowance |
| recommended_layout | Recommended layout |
| divider_config | Divider configuration |
| capacity_warning | Capacity warning |
| cap_warning_body | These items exceed the projected cell count for this footprint. |
| plan_title | Plan |
| plan_note | Top-down, single layer |
| spill | N item(s) spill to a second layer |
| no_divider | No cell-based divider required for this load. |

### C.5 Accessories and rotation

| Key | Value |
| :--- | :--- |
| acc_eyebrow | Module 04 / Accessory matching |
| rot_eyebrow | Module 05 / Seasonal rotation |
| rot_title | Store the season, not the pile. |
| rot_lede | A five-phase rotation closes the loop: audit, wash, fold, pack, label. Log the containers you actually fill so the next rotation is a lookup instead of a search. |
| phase_workflow | Phase workflow |
| container_log | Container log |
| log_container | Log container |
| remove | Remove |
| current_season | Current season |
| rotation_empty | No containers logged for this rotation. |
| storage_rule | Never compress a down coat past firmness, and never store a woolen unwashed: both failure modes are permanent. |
| remove_toast | Container removed. |
| add_toast | Container logged. |
| name_required | Give the container a name. |

### C.6 Accessibility strings

| Key | Value |
| :--- | :--- |
| cd_card | {technique}. {garment}, {category}, {difficulty}, {time} seconds. {preservation}. |
| cd_plate | {garment}, step {n} of {total}: {instruction} |
| cd_close | Close dialog |
| cd_progress | Step {n} of {total} |
| cd_meter | {percent} percent of the drawer allowance |
| cd_remove | Remove {name} |

---

## Appendix D - Geometry golden vectors

All values computed with the formulas in section 8.3. Percentages to one decimal. Caps list T-shirts, socks, underwear, jeans, sweaters.

### D.1 Default quantity set

Quantities: 6 / 12 / 10 / 2 / 1.

| W x D x H | Volume | Usable | Load | Util % | Area % | Caps | Method | Divider | Spill |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- | :--- | :--- | ---: |
| 60 x 40 x 15 | 36,000 | 30,600 | 32,948 | 91.5 | 100.0 | 12 / 35 / 24 / 4 / 2 | File | 2x 16-cell | 0 |
| 80 x 40 x 15 | 48,000 | 40,800 | 32,948 | 68.6 | 100.0 | 15 / 50 / 32 / 4 / 2 | File | 2x 16-cell | 0 |
| 60 x 40 x 10 | 24,000 | 20,400 | 32,948 | 100.0 | 100.0 | 12 / 35 / 24 / 4 / 2 | Flat | 2x 16-cell | 0 |

### D.2 Stress loads

| Case | W x D x H | Quantities | Volume | Load | Util % | Caps | Divider | Spill |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- | ---: |
| Overflow | 60 x 40 x 15 | 40 / 60 / 40 / 10 / 5 | 36,000 | 174,140 | 100.0 | 12 / 35 / 24 / 4 / 2 | 4x 24-cell + 1x 16-cell | 5 |
| Small drawer | 30 x 25 x 8 | 2 / 4 / 2 / 0 / 0 | 6,000 | 5,416 | 90.3 | 4 / 9 / 6 / 1 / 0 | 1x 16-cell | 0 |

For the small drawer, jeans and sweaters are zero, so the zero sweater capacity does not raise a warning.

### D.3 Divider vectors

| Cells | Output |
| ---: | :--- |
| 0 | No cell-based divider required for this load. |
| 16 | 1x 16-cell divider + one open lane for the remaining categories |
| 22 | 2x 16-cell divider + one open lane for the remaining categories |
| 24 | 1x 24-cell divider + one open lane for the remaining categories |
| 30 | 1x 24-cell divider + 1x 16-cell divider + one open lane for the remaining categories |
| 48 | 2x 24-cell divider + one open lane for the remaining categories |
| 60 | 2x 24-cell divider + 1x 16-cell divider + one open lane for the remaining categories |

### D.4 Formatting vectors

| Input | Output |
| :--- | :--- |
| 36000 | 36,000 |
| 32948 | 32,948 |
| 0 | 0 |
| 91.456 | 91.5 |
| 100 (utilisation) | 100.0 |

---

## Appendix E - Web-to-Android port map

| Web artefact | Location in the single HTML | Android replacement |
| :--- | :--- | :--- |
| CSS custom properties | Root block at the top of the stylesheet | ui/theme Color.kt, Type.kt, Shape.kt |
| Top bar and brand | Header markup near the start of the body | TopAppBar plus BrandRow composable |
| Tab router | Hash router and data-action delegation at the end of the script | NavHost with five routes and typed events |
| TECHNIQUES_A/B/C | Three arrays merged into TECHNIQUES | assets/techniques.json (Appendix A) |
| CATEGORIES, DIFFICULTIES, ALL_TAGS | Constants after the merge | Enums and a derived tag list in domain |
| PRESERVE | Map of class to colour and copy | PreservationClass enum with accent and note |
| SHAPES (19) | Path-string functions in a 200-unit box | Kotlin Path builders, pure functions |
| PATTERNS (26) | Overlay functions returning SVG fragments | Data-driven overlay model drawn on Canvas |
| diagram() | Composes grid, shape, overlay, frame, labels | PlateView composable |
| cardArt() | Final-step art for cards | PlateView at card size, last step, no labels |
| computeLayout() | Geometry engine | computeGeometry() in domain |
| planSVG() | Shelf packer and plan drawing | layoutPlan() plus PlanView Canvas |
| UNITS | Five unit records | Unit list in domain |
| ACCESSORIES | Nine records | Asset JSON or a Kotlin constant list |
| Accordion and board SVGs | Inline SVG | Two Compose Canvas drawings |
| PHASES | Five phase records | Phase list, fixed copy |
| AppState | Mutable global object | Per-screen UI state plus SavedStateHandle |
| localStorage key czf.rotation.v1 | Container log persistence | DataStore rotation_containers_json |
| toast() | DOM toast | Snackbar |
| Focus trap and Esc handling | Keydown handler | Compose dialog focus management and predictive back |
| aria attributes | Markup | Compose semantics and content descriptions |

### E.1 Known web behaviours to preserve exactly

1. Default calculator inputs: 60 x 40 x 15 cm and 6 / 12 / 10 / 2 / 1.
2. Utilisation against gross volume, allowance badge at 85%.
3. Divider maths using 24-cell first, then 16-cell.
4. Plan sort order: depth descending, then width descending; first-fit shelf reuse.
5. Card art shows the final step; sheet and visualizer start at step one.
6. Autoplay interval of 2,300 ms and stop-at-end behaviour.
7. Rotation defaults to Summer and an empty log.
8. Midnight theme with no toggle.
9. Platform sans for prose, mono for labels.
10. Copy strings in Appendix C, including capitalisation.

### E.2 Known web quirks not to port

- The HTML uses history.replaceState on tab change; Android should use real navigation state.
- The web relies on CSS clip-path for notches; use the Compose shape.
- The web draws glows with box-shadow; use layered strokes and keep them subtle.
- Inline SVG string concatenation is replaced by typed models; do not build views from strings.

---

*End of guide. The dataset in Appendix A is the single source of content; the formulas in section 8 are the single source of numbers; the copy in Appendix C is the single source of voice.*
