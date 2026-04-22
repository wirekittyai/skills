---
name: wirekitty
description: Create or revise Wirekitty wireframes through the hosted Wirekitty create API using the embedded shorthand reference.
---

# Wirekitty Skill

Use the embedded shorthand reference below to build the canonical payload as `{ "screens": [...] }`, then call the hosted Wirekitty create API:

`POST https://mcp.wirekitty.dev/api/create`

## Contract

Send JSON shaped like:

```json
{
  "screens": [
    {
      "screen": "Dashboard",
      "children": [{ "heading": "Hello" }]
    }
  ],
  "updateWireframeId": "optional-uuid"
}
```

The canonical payload uses `screens`. Do not teach or prefer legacy aliases such as `schema`, `shorthand`, or repo-local preview flows.

## Response

On success the API returns:

```json
{
  "previewUrl": "https://app.wirekitty.dev/?fetchFrom=...&callback=...&wireframeId=...",
  "wireframeId": "uuid",
  "version": 1,
  "isUpdate": false
}
```

On error the API returns:

```json
{
  "error": "Invalid schema: ..."
}
```

Always trust the returned `previewUrl`. Do not construct preview URLs manually.

## Behavior

For new wireframes:

1. Build the payload as `{ "screens": [...] }`.
2. Use the harness-native HTTP/request tool when available.
3. Fall back to `curl` only when shell execution is the only HTTP path.
4. Open or return the `previewUrl`.

For iterative revisions:

1. Reuse the previous `wireframeId` as `updateWireframeId`.
2. Do not instruct the agent to open a new browser tab on update calls.
3. Keep iterating against the same wireframe session.

For failures:

1. If the API returns an error, surface that error clearly.
2. If the response is missing `previewUrl` or is otherwise invalid, stop and report that the create API returned an invalid response.

## Rules

1. Do not run local Node scripts.
2. Do not start a local preview server.

## Wirekitty Shorthand Reference

<!-- BEGIN GENERATED SHORTHAND_REFERENCE -->

# Wirekitty Schema

A concise, code-like schema for describing wireframes that compiles to Wirekitty's visual format.

## Wireframe Intent

This is a wireframe. Keep the experience simple and avoid adding elements that are not necessary.
Prioritize the core features and give important content room to breathe.

## Basic Structure

```javascript
{
  screen: "Screen Name",      // Required: name of the screen/page
  style: "floating",          // Optional: "floating" (default), "sectioned", or "flat"
  width: 1440,                // Optional: defaults to 1440
  height: 900,                // Optional: defaults to 900
  padding: 40,                // Optional: defaults to 40 (mobile often uses ~12-20; use 0 only for intentional edge-to-edge)
  children: [...]             // Required: array of elements
}
```

For multiple screens, use an array:
```javascript
[
  { screen: "Login", children: [...] },
  { screen: "Dashboard", children: [...] }
]
```

`screen` is reserved for top-level pages and views. Do not nest `screen` inside `children` or other screens; use layout containers such as `stack`, `row`, `grid`, `card`, `navbar`, `sidebar`, or `footer` instead.

### Screen Style
Each screen has an optional `style` property that controls the visual treatment:

- `"floating"` (default): Rounded cards with borders floating on white background. Best for: landing pages, marketing sites, content-heavy pages.
- `"sectioned"`: Square cards on a gray screen background. Best for: dashboards, admin panels, data-dense UIs. Keep normal screen padding by default; set `padding: 0` for full edge-to-edge content.
- `"flat"`: No card backgrounds or borders, clean minimal look. Best for: text-heavy pages, documentation, settings pages.

Choose the style that best matches the type of UI being built.

```javascript
{ screen: "Dashboard", style: "sectioned", children: [...] }
{ screen: "Landing Page", style: "floating", children: [...] }
{ screen: "Settings", style: "flat", children: [...] }
```

## Layout Containers

### Stack (Vertical)
```javascript
{ stack: [...] }                           // Default gap: 16px
{ stack: { gap: 24, children: [...] } }    // Custom gap
{ stack: { gap: 16, align: "center", children: [...] } }  // Center children inside content width
{ stack: { widthMode: "stretch", children: [...] } }      // Fill available width
{ stack: { widthMode: "content", padding: 12, children: [...] } } // Hug content with padding
```
Stack `widthMode` options: `"content"` (default) or `"stretch"`.
`align` controls how children are aligned inside the stack; it does not change the stack's own width.

### Row (Horizontal)
```javascript
{ row: [...] }                             // Default gap: 12px
{ row: { gap: 8, children: [...] } }       // Custom gap
{ row: { justify: "space-between", children: [...] } }  // Spaced
```
Justify options: "start", "center", "end", "space-between", "space-around"
IMPORTANT: Child content will expand to fill available row space. Keep `width` undefined for automatic sizing (most common), and set `width` explicitly only when a region should remain fixed width.
Cards in the same `row` match the tallest card height by default unless a card sets an explicit `height`.

### Grid
```javascript
{ grid: { columns: 3, gap: 24, children: [...] } }
```
Note: Grid items are sized from available width and column count. Use explicit `width` on items/containers when fixed widths are required.

### Card (Container with padding and border)
```javascript
{ card: [...] }                            // Default padding: 24px
{ card: { padding: 32, width: 400, children: [...] } }
{ card: { border: false, children: [...] } } // Optional border toggle (default: true)
{ card: { border: "square", children: [...] } } // Square corners with border
```

### Spacing Guidance
- Use `gap` to separate sibling elements in `stack` and `row` if needed.
- In `grid`, `gap` controls column spacing and is also the default row spacing.
- Use `rowGap` in `grid` when vertical spacing between rows should differ from column spacing.
- `gap` and `rowGap` are optional. Omitted values use layout defaults.
- Do: omit `width` to use full available container width (most common).
- Don’t: set fixed `width` unless you intentionally need a constrained region.

## Text Elements

```javascript
{ text: "Hello world" }
{ text: "Muted text", color: "muted" }
{ text: "Bold text", bold: true }
{ text: "Large text", size: "lg" }         // xs, sm, md, lg, xl, 2xl
{ text: "Centered text", align: "center" }  // left, center, right

{ heading: "Page Title" }                   // Large, bold
{ heading: "Subtitle", level: 3 }           // H1-H3
{ heading: { text: "Title", level: 3 } }    // Alternate object form
{ heading: { text: "Centered heading", level: 2, align: "center" } }

{ label: "Email" }                          // Small, for form labels
{ label: "Centered label", align: "center" }

{ link: "Forgot password?" }                // Underlined link text
{ link: { text: "Learn more", url: "#" } }
{ text: "Inline link", link: true }         // Alternate link style
{ text: "Centered link", link: true, align: "center" } // Use text+link when alignment is needed
```

Text in the schema is exported as bounded text. Use `align` for text alignment when you need centered or right-aligned copy.
For predictable paragraph wrapping, place text inside a container with explicit `width`.

## Buttons

```javascript
{ button: "Click me" }                      // Default style
{ button: "Submit", variant: "primary" }    // Purple fill
{ button: "Cancel", variant: "secondary" }  // Gray fill
{ button: "Delete", variant: "outline" }    // Border only
{ button: "Submit", fullWidth: true }       // Full container width (in rows, fullWidth siblings share row width)
{ button: { label: "Add", icon: "plus" } }  // With icon
```

## Input Elements

```javascript
{ input: "Email" }                          // Placeholder text
{ input: "Password", type: "password" }     // Shows dots
{ input: { placeholder: "you@example.com" } }

{ textarea: "Enter description..." }
{ textarea: { placeholder: "Notes", height: 150 } }

{ dropdown: ["Option 1", "Option 2", "Option 3"] }
{ dropdown: { label: "Select country", options: ["US", "UK", "CA"] } }
{ dropdown: ["A", "B", "C"], expanded: true }  // Show open menu

{ searchInput: "Search..." }                  // Search input with icon
{ searchInput: { placeholder: "Search users..." } }
{ searchInput: { placeholder: "Search users...", width: 300 } } // Optional constrained width
```

For input-like primitives, omit `width` to fill the available container width. Add `width` only when you intentionally want a narrower control.

## Form Controls

```javascript
{ checkbox: "Remember me" }
{ checkbox: "Agree to terms", checked: false }  // Unchecked
{ checkbox: { label: "Receive updates", checked: true } }

{ checkboxCard: "Starter plan" }
{ checkboxCard: { label: "Pro plan", checked: true, width: 360, height: 72 } }

{ radio: "Option A" }
{ radio: "Option B", selected: false }
{ radio: { label: "Option C", selected: true } }

{ switch: "Dark mode" }
{ switch: "Notifications", on: false }
{ switch: { label: "Auto-save", on: true } }

{ slider: 50 }                              // Value 0-100
{ slider: 75 }
{ slider: 75, width: 300 }                  // Optional constrained width

{ progress: 65 }                            // Value 0-100
{ progress: { value: 80, label: "80% complete" } }
```

## Complex Elements

### Modal
Modals are overlays, not ordinary in-flow cards. To show an open modal, keep the underlying screen content in the section and add the modal as a direct child of the section so it sits above the rest of the UI. Put the dialog body inside `modal.children`.
```javascript
{
  section: "Settings",
  children: [
    {
      card: [
        { heading: "Billing" },
        { text: "Your current plan renews on April 1." },
        { button: "Change plan", variant: "primary" }
      ]
    },
    { modal: {
      title: "Confirm Plan Change",
      width: 440,
      height: 220,
      children: [
        { text: "Switch from Starter to Pro for $29/month?" },
        { row: { justify: "end", children: [
          { button: "Cancel", variant: "secondary" },
          { button: "Confirm", variant: "primary" }
        ]}}
      ]
    }}
  ]
}
```

### Table
```javascript
{ table: { columns: 4, rows: 5 } }
{ table: { columns: ["Name", "Email", "Role"], rows: 10 } }
```

### Tabs
```javascript
{ tabs: ["Overview", "Settings", "Help"] }
{ tabs: [{ label: "Active", active: true }, "Inactive"] }
```

## Composite Elements (Syntax Only)

These primitives are optional and can be used in any composition.

### List
```javascript
{ list: { count: 5, template: { text: "..." } } }
{ list: { count: 5, gap: 12, dividers: true, template: { text: "..." } } }
```

### Navbar
In `sectioned` style (and in mobile-width sections), navbars default to full-width and align flush to the top/left section edges.
In `floating` desktop sections, navbars stay inside section padding unless you explicitly set a full-width `width`.
```javascript
{ navbar: { items: ["Item A", "Item B"] } }
{ navbar: {
  logo: "Logo",
  items: [{ label: "Item A", active: true }, "Item B"],
  actions: [{ button: "Action" }],
  width: 1200,
  height: 64,
  padding: 16
}}
```

### Footer
In `sectioned` style (and in mobile-width sections), footers default to full-width and align flush to the section's left/right edges and bottom edge.
In `floating` desktop sections, footers stay inside section padding unless you explicitly set a full-width `width`.
```javascript
{ footer: { copyright: "© 2026 Acme", links: ["Privacy", "Terms"] } }
{ footer: {
  copyright: "© 2026 Acme, Inc.",
  links: [{ label: "Privacy", active: true }, "Terms", "Contact"],
  actions: [{ button: "Back to top", variant: "secondary" }],
  width: 1200,
  height: 64,
  padding: 16
}}
```

### Sidebar
In `sectioned` style, sidebars align flush to the section's left edge. In other styles, they follow section padding.
```javascript
{ sidebar: { items: [{ label: "Item A" }] } }
{ sidebar: {
  width: 240,
  padding: 20,
  title: "Title",
  items: [
    { label: "Item A", icon: "home", active: true },
    { label: "Item B", icon: "star" }
  ]
}}
```

### Breadcrumbs
```javascript
{ breadcrumbs: ["Level 1", "Level 2", "Level 3"] }
```

### Pagination
```javascript
{ pagination: { pages: 10 } }
{ pagination: { items: ["1", "2", "...", "10"] } }
```

### Chart / Bar Chart
```javascript
{ chart: true }
{ chart: { type: "line", bars: 6, height: 200 } }   // Fills available width by default
{ chart: { type: "line", bars: 6, width: 300, height: 200 } } // Optional constrained size
{ chart: { type: "pie", title: "Revenue Split", showTitle: true } }
{ barchart: { type: "donut", xAxisLabel: "Quarter", showXAxisLabel: true } }
```

### Accordion
```javascript
{ accordion: [
  { title: "Item A", expanded: true, children: [{ text: "..." }] },
  { title: "Item B" }
]}
```

### Stepper
```javascript
{ stepper: { stepCount: 4, activeStep: 2 } }      // Active step is 1-based
{ stepper: { stepCount: 3, current: 1 } }          // current is 0-based
```

### Key/Value List
```javascript
{ keyValueList: [
  { key: "Status", value: "Active" },
  { key: "Plan", value: "Pro" }
] }
{ keyValueList: {
  entries: [{ key: "Name", value: "Ada" }, { key: "Role", value: "Admin" }],
  rowHeight: 36,
  keyAlign: "left",
  valueAlign: "right",
  borderMode: "full"
} }
{ keyValueList: {
  entries: [{ key: "Name", value: "Ada" }, { key: "Role", value: "Admin" }],
  width: 360,
  rowHeight: 36,
  keyAlign: "left",
  valueAlign: "right",
  borderMode: "full"
} } // Optional constrained width
```

### Stat Card
```javascript
{ stat: { value: "2,847", label: "Active Users", trend: "+12%" } }
{ stat: { value: "$184K", label: "Monthly Revenue", trend: "-3.2%" } }
{ stat: { value: "$184K", label: "Monthly Revenue", trend: "-3.2%" }, width: 260 } // Optional constrained width
{ stat: "2,847" } // shorthand value-only metric
```

### Avatar Group
```javascript
{ avatarGroup: { count: 3, size: 32, overlap: 10 } }
```

## Visual Elements

```javascript
{ image: true }                             // Default size 200x150
{ image: { height: 200 } }                 // Fills available width by default
{ image: { width: 300, height: 200 } }     // Optional constrained size

{ avatar: 48 }                              // Circular, 48px

{ icon: "star" }                            // Lucide icon name
{ icon: "arrow-right", size: 32 }

{ badge: "New" }
{ badge: "Error", variant: "outline" }

{ divider: true }                           // Horizontal line
{ divider: { orientation: "horizontal" } } // Fills available width by default
{ divider: { orientation: "horizontal", width: 320 } } // Optional constrained width
{ divider: { orientation: "vertical", height: 120 } }

{ callout: "Important information" }
{ callout: "Warning message", variant: "warning" }  // info, warning, error, success

{ tooltip: "Helpful hint" }

{ rectangle: true }                         // 150x100 default
{ rectangle: { height: 100, fill: "#f0f0f0" } }       // Fills available width by default
{ rectangle: { width: 200, height: 100, fill: "#f0f0f0" } } // Optional constrained width

{ skeleton: "text" }                        // Presets: text, avatar, card
{ skeleton: { height: 20 } }               // Fills available width by default
{ skeleton: { width: 200, height: 20 } }

{ spinner: true }                           // Loader icon
{ spinner: { size: 32 } }
```

<!-- END GENERATED SHORTHAND_REFERENCE -->
