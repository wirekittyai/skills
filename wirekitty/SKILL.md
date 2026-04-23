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

## Calling create_wireframe (Important)

Use exactly this input shape:
```json
{
  "screens": [
    {
      "screen": "Screen Name",
      "children": []
    }
  ]
}
```

IMPORTANT: Pass `screens` as an array of screen objects only.

`screen` is top-level only. Do not place a `screen` object inside any `children` array.

For multiple screens, add more entries to `screens`:
```json
{
  "screens": [
    { "screen": "Step 1", "children": [{ "heading": "Welcome" }] },
    { "screen": "Step 2", "children": [{ "heading": "Preferences" }] }
  ]
}
```

Optional agent-session controls:
```json
{
  "screens": [{ "screen": "Screen Name", "children": [] }],
  "updateWireframeId": "uuid-for-in-place-update"
}
```

When `updateWireframeId` is provided, update in place:
- Do not share a new preview link.
- Do not reopen the preview (no `open`/`xdg-open`/`start`/openSimpleBrowser on updates).
- Do not call `get_screenshot` immediately after `create_wireframe` unless the user asks for it or it is required to fulfill their request.

Do not put `updateWireframeId` inside `screens` or inside any `children` array.

## Critical Shape Rules

- `screens` must be an array of top-level screen objects.
- Every item in every `children` array must be a single element object.
- Each element object must contain one primary element key.
- Container arrays belong on the container key, not directly in `children`.
- `screen` is reserved for top-level pages and views and must not appear inside `children`.

Valid:
```javascript
children: [
  { heading: "Welcome" },
  { card: [{ text: "Start here" }, { button: "Continue" }] },
  { stack: { gap: 16, children: [{ label: "Email" }, { input: "you@example.com" }] } }
]
```

Invalid:
```javascript
children: [
  [{ heading: "Welcome" }],
  { text: "A", button: "B" },
  { screen: "Filters", children: [{ input: "Search..." }] },
  "Welcome",
  null
]
```

If you want a container, wrap it as an element object such as `{ stack: [...] }`, `{ row: [...] }`, `{ actions: [...] }`, `{ grid: { columns: 2, children: [...] } }`, or `{ card: [...] }`.
Common corrections:
```javascript
// Invalid multiple element shortcuts in one object:
{ text: "A", button: "B" }

// Valid:
{ stack: [{ text: "A" }, { button: "B" }] }

// Invalid nested screen:
{ screen: "Filters", children: [{ input: "Search..." }] }

// Valid subsection inside a screen:
{ card: [{ heading: "Filters" }, { input: "Search..." }] }
```
Do not put `children`, `gap`, `align`, or `justify` next to a container key such as `stack` or `row`; those settings belong inside the container value.
Do not combine multiple element shortcuts in one object such as `{ text: "A", button: "B" }`; split them into separate elements.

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

Each item inside `screens` uses that shape.

For multiple screens in a `create_wireframe` call, add more screen objects inside `screens`:
```javascript
{
  screens: [
    { screen: "Login", children: [...] },
    { screen: "Dashboard", children: [...] }
  ]
}
```

Do not send a bare screen object or a bare array directly to `create_wireframe`; wrap them in `{ screens: [...] }`.

`screen` is reserved for top-level pages and views. Do not nest `screen` inside `children` or other screens; use layout containers such as `stack`, `row`, `grid`, `card`, `navbar`, `sidebar`, or `footer` instead.

### Screen Style
Each screen has an optional `style` property that controls the visual treatment:

- `"floating"` (default): Rounded cards with borders floating on white background. Best for: landing pages, marketing sites, content-heavy pages.
- `"sectioned"`: Square cards on a gray screen background. Best for: dashboards, admin panels, data-dense UIs. Keep normal screen padding by default; set `padding: 0` for edge-to-edge chrome. In sidebar shells, the main content pane still keeps default horizontal inset unless that pane specifies its own padding.
- `"flat"`: Minimal transparent cards by default, with subtle borders retained for structural chrome like desktop navbars and sidebars. Best for: text-heavy pages, documentation, settings pages.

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
{ stack: { gap: 16, align: "center", children: [...] } }  // Center the stack in its container by default
{ stack: { width: 320, height: 240, children: [...] } }   // Optional explicit container size
{ stack: { widthMode: "stretch", children: [...] } }      // Fill available width
{ stack: { widthMode: "content", padding: 12, children: [...] } } // Hug content with padding
```
Stack `widthMode` options: `"content"` (default) or `"stretch"`.
`align` controls child alignment. With `align: "center"`, content-width stacks center within the available container by default.
Optional `width` reserves a container width; optional `height` reserves a minimum container height.

### Row (Horizontal)
```javascript
{ row: [...] }                             // Default gap: 12px
{ row: { gap: 8, children: [...] } }       // Custom gap
{ row: { justify: "space-between", children: [...] } }  // Spaced
{ row: { width: 480, height: 96, children: [...] } }    // Optional explicit container size
{ row: { wrap: "auto", children: [...] } } // Wrap to a new line only if needed
```
Justify options: "start", "center", "end", "space-between", "space-around"
Wrap options: `true`, `false`, or `"auto"`
Optional `width` constrains and reserves row width; optional `height` reserves a minimum row height.
IMPORTANT: Child content will expand to fill available row space. Keep child `width` undefined for automatic sizing (most common), and set child `width` explicitly only when a region should remain fixed width.
Cards in the same `row` match the tallest card height by default unless a card sets an explicit `height`.
Rows made entirely of buttons automatically wrap on overflow as a safety fallback.

### Actions (Responsive button/action row)
```javascript
{ actions: [{ button: "Cancel", variant: "secondary" }, { button: "Save", variant: "primary" }] }
{ actions: { justify: "end", children: [{ button: "Back" }, { button: "Continue", variant: "primary" }] } }
```
Use `actions` instead of raw `row` for button bars, modal footers, and toolbar clusters.
It defaults to tighter spacing, prefers smaller buttons, wraps automatically, and stacks full-width on narrow/mobile layouts.

### Grid
```javascript
{ grid: { columns: 3, gap: 24, children: [...] } }
```
Note: Grid items are sized from available width and column count. Use explicit `width` on grid items, or wrap the grid in a surrounding container such as `card`, `stack`, or `row` when you need a fixed-width region.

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
```

Text in the schema is exported as bounded text. Use `align` for text alignment when you need centered or right-aligned copy.
For predictable paragraph wrapping, place text inside a container with explicit `width`.

## Buttons

```javascript
{ button: "Click me" }                      // Default style
{ button: "Submit", variant: "primary" }    // Purple fill
{ button: "Cancel", variant: "secondary" }  // Gray fill
{ button: "Delete", variant: "outline" }    // Border only
{ button: "Filter", size: "sm" }            // Compact button
{ button: "Submit", fullWidth: true }       // Full container width (in rows, fullWidth siblings share row width)
{ button: { label: "Add", icon: "plus", size: "sm" } }  // Label + icon
{ button: { icon: "plus" } }                // Icon-only button
{ button: "OK", minWidth: 96 }              // Optional width floor
```
Button size options: `"md"` (default) or `"sm"`.
Buttons size to content by default.
Prefer `size: "sm"` for dense action rows, secondary toolbar actions, and narrow side panels.
When the UI needs an icon, use the element's `icon` field with a Lucide icon name instead of prefixing labels with emoji or unicode glyphs.
```javascript
{ button: { label: "Add", icon: "plus" } }     // Preferred
{ button: "➕ Add" }                            // Avoid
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
Keep `type` next to `input`, not inside the `input` object.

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
Modals are overlays, not ordinary in-flow cards. To show an open modal, keep the underlying screen content in the screen and add the modal as a direct child of the screen so it sits above the rest of the UI. Put the dialog body inside `modal.children`. `children` is required; `title` is optional.
If `width` and/or `height` are omitted, the modal auto-sizes to content with a minimum size of 400x250.
```javascript
{
  screen: "Settings",
  children: [
    {
      card: [
        { heading: "Billing" },
        { text: "Your current plan renews on April 1." },
        { button: "Change plan", variant: "primary" }
      ]
    },
    { modal: {
      title: "Invite Team Member",
      children: [
        { callout: { text: "Invitees will receive an email with workspace access instructions.", variant: "info" } },
        { input: "alex@company.com" },
        { dropdown: { label: "Workspace", options: ["Marketing", "Product", "Sales"] } },
        { dropdown: { label: "Role", options: ["Editor", "Admin", "Viewer"] } },
        { divider: true },
        { actions: { justify: "end", children: [
          { button: "Cancel", variant: "secondary" },
          { button: "Send Invite", variant: "primary" }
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
{ tabs: { items: ["Overview", "Settings", "Help"] } } // Content-width tabs (default)
{ tabs: { items: ["Overview", "Settings", "Help"], widthMode: "stretch" } } // Fill available width
{ tabs: { items: ["Overview", "Settings", "Help"], align: "start" } } // start | center | end (content mode)
```
By default, tabs size to their labels (`widthMode: "content"`). Use `widthMode: "stretch"` only when equal-width tabs should fill the available container width.

### Calendar
```javascript
{ calendar: true }
{ calendar: { height: 220 } }              // Fills available width by default
{ calendar: { width: 320, height: 220 } }  // Optional constrained size
```

### Map
```javascript
{ map: true }
{ map: { height: 220 } }                   // Fills available width by default
{ map: { width: 320, height: 220 } }       // Optional constrained size
```

## Composite Elements (Syntax Only)

These primitives are optional and can be used in any composition.

### List
```javascript
{ list: { count: 5, template: { text: "..." } } }
{ list: { count: 5, gap: 12, dividers: true, template: { text: "..." } } }
```

### Navbar
In `sectioned` style (and in mobile-width screens), navbars default to full-width and align flush to the top/left screen edges.
In `floating` desktop screens, navbars stay inside screen padding unless you explicitly set a full-width `width`.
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
In `sectioned` style (and in mobile-width screens), footers default to full-width and align flush to the screen's left/right edges and bottom edge.
In `floating` desktop screens, footers stay inside screen padding unless you explicitly set a full-width `width`.
Use `logo` for optional brand text on the left, and `copyright` for muted legal text.
`links` is the canonical footer navigation key. Do not use `items` here.
```javascript
{ footer: { logo: "Acme", copyright: "© 2026 Acme", links: ["Privacy", "Terms"] } }
{ footer: {
  logo: "Acme",
  copyright: "© 2026 Acme, Inc.",
  links: [{ label: "Privacy", active: true }, "Terms", "Contact"],
  actions: [{ button: "Back to top", variant: "secondary" }],
  width: 1200,
  height: 64,
  padding: 16
}}
```

### Sidebar
In `sectioned` style, sidebars align flush to the screen's left edge. In other styles, they follow screen padding.
```javascript
{ sidebar: { items: [{ label: "Item A" }] } }
{ sidebar: { title: "Settings", items: ["Profile", "Security", "Billing"] } }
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
{ icon: "brain", size: 40, color: "primary" }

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

Use Lucide icon names for `icon` values and for icon-bearing primitives such as buttons, search inputs, and sidebar items.
Do not use emoji or unicode symbols as substitutes for product icons in labels, headings, nav items, buttons, badges, or callouts.
```javascript
{ sidebar: { items: [{ label: "Analytics", icon: "bar-chart-3" }] } }  // Preferred
{ sidebar: { items: ["📊 Analytics"] } }                                // Avoid
```

<!-- END GENERATED SHORTHAND_REFERENCE -->
