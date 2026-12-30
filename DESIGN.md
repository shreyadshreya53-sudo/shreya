# Design Brief

## Direction

Canopy — a warm botanical editorial system for a community tree-plantation project; paper-white ground, deep forest green, living leaf accents, now extended with a calm, data-dense management layer.

## Tone

Organic and refined — generous whitespace, serif headlines, soft earthy surfaces; professional enough for a college project showcase, warm enough to feel human.

## Differentiation

A living canopy motif: layered green gradients with a faint leaf-vein radial pattern behind the hero, and a dark forest statistics band that anchors the page like a tree trunk. Management screens carry the same paper texture with hairline-bordered white cards and status-tinted pills.

## Color Palette

| Token      | OKLCH (light)     | Role                              |
| ---------- | ----------------- | --------------------------------- |
| background | 0.98 0.008 105    | warm off-white paper              |
| foreground | 0.24 0.035 150    | deep green-black text             |
| card       | 1 0 0             | pure white surfaces               |
| primary    | 0.38 0.095 155    | forest green (buttons, active nav)|
| secondary  | 0.93 0.035 145    | light leaf green (tinted bands)   |
| accent     | 0.82 0.075 75     | earthy sand/clay (badges, details)|
| muted      | 0.95 0.015 130    | subtle section wash, skeletons    |
| border     | 0.9 0.018 140     | hairline green-grey               |
| ring       | 0.5 0.1 152       | focus ring                        |
| success    | 0.6 0.13 152      | growth / positive                 |
| warning    | 0.78 0.14 75      | attention                         |
| destructive| 0.55 0.19 27      | delete / dead                     |

Health badge tints (token pairs, light): good `0.93 0.05 150` / `0.36 0.1 152` · watch `0.94 0.07 80` / `0.42 0.09 70` · dead `0.92 0.04 25` / `0.44 0.12 27`. Dark mode mirrors all with `background 0.16 0.02 155`, `primary 0.72 0.14 150`, `card 0.2 0.025 155`.

## Typography

- Display: Fraunces — page headings, card titles, detail names
- Body: Figtree — paragraphs, nav, buttons, labels, forms, badges
- Scale: page h1 `text-3xl md:text-4xl font-semibold tracking-tight`, card title `text-lg font-semibold`, label `text-sm font-semibold text-foreground`, meta `text-sm text-muted-foreground`, body `text-base leading-relaxed`

## Elevation & Depth

Flat paper base; white cards lifted by `shadow-subtle` at rest and `shadow-elevated` on hover; sidebar and dark bands use solid tinted surfaces with no shadow.

## Structural Zones

| Zone    | Background                    | Border            | Notes                                   |
| ------- | ----------------------------- | ----------------- | --------------------------------------- |
| Navbar  | `bg-card/90 backdrop-blur`    | `border-b`        | sticky, shadow-subtle when scrolled     |
| Sidebar | `bg-sidebar`                  | `border-r`        | active item = `bg-primary` pill, white  |
| Content | `bg-background`               | —                 | cards on paper; `bg-muted/30` bands     |
| Footer  | `bg-primary` dark green       | `border-t`        | light text, sand hover                  |

## Spacing & Rhythm

Page content `max-w-7xl px-4 sm:px-6 lg:px-8 py-8 md:py-10`; toolbars `gap-3`; card grids `grid gap-6 sm:grid-cols-2 xl:grid-cols-3`; card padding `p-5`; form field groups `space-y-5`; micro-spacing 2/4/6/8 scale.

## Component Patterns

- Buttons: reuse `PrimaryButton` (forest gradient, `rounded-full`, hover lift) for Register/Save; `OutlineButton` for Cancel/Add update; text links for card actions.
- Cards: `rounded-2xl bg-card border border-border shadow-subtle`, hover `-translate-y-1 shadow-elevated`; photo thumb `aspect-[4/3] rounded-t-2xl object-cover`.
- Badges: `rounded-full px-2.5 py-0.5 text-xs font-semibold` using `.badge-health-good|watch|dead`.
- Inputs: `h-11 rounded-lg bg-card border-input focus:ring-2 focus:ring-ring`; error `border-destructive ring-destructive/30` + `text-sm text-destructive mt-1.5`.
- Timeline: left `timeline-rule` 2px vertical line, dot per entry, entries `space-y-6`.

## Motion

- Entrance: `animate-fade-up` on page heading/toolbar, 0.6s ease-out.
- Hover: 300ms transform + shadow on cards/buttons via `transition-smooth`.
- Loading: `.skeleton` shimmer sweep 1.4s; `animate-pulse-soft` on inline spinners.

## Constraints

- Token-only colors; no raw hex or arbitrary color classes in components; health badges via the three tint utilities.
- Reuse `PageHero`/`Section`/`SectionHeading` and the `common` components; never break existing pages or `PublicLayout`.
- All records come from the backend — no static sample data; growth records are append-only.

## Signature Detail

The leaf-vein radial motif plus a three-tone health system (green / sand-amber / clay-red) that lets a viewer read a whole grove's survival state at a glance.

## Management Screens (Trees · Forms · Details · Monitoring)

Layout: all inside `DashboardLayout` (Navbar + `DashboardSidebar` + content + Footer). Content column `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 md:py-10`. Page header = serif h1 + `text-muted-foreground` subtitle on the left, primary action on the right.

**Trees list (`/trees`):** header "Trees" / "Manage and monitor your registered trees." + `PrimaryButton` "Register tree". Toolbar card (`bg-card border rounded-2xl p-4 shadow-subtle`): search input (icon, placeholder "Search by name or species"), species select, plantation date input, health status select (All / Healthy / Needs Attention / Dead). Grid of tree cards: photo thumb (or `bg-secondary` leaf placeholder), name (serif), species, "Planted {date}", location with pin icon, health badge, footer actions "View details" · "Edit" · "Delete". States: loading = 6 `.skeleton` cards; empty = centered `bg-muted/30 rounded-2xl` block, leaf icon, "No trees yet" / "Register your first tree to start monitoring." + "Register tree"; error = `bg-destructive/10 border-destructive/30` banner "Couldn't load trees." + "Try again". Delete = confirm dialog "Delete this tree?" / "This removes the tree and its growth history. This cannot be undone." / "Cancel" · "Delete".

**Register (`/trees/new`) & Edit (`/trees/:id/edit`):** centered `max-w-2xl` card. Heading "Register a tree" / "Edit tree". Fields: Tree name, Tree species, Plantation date (date), Plantation location, Latitude, Longitude, Description (textarea), Tree photograph (optional, drag-drop with preview). Required marked `*`. Inline errors e.g. "Tree name is required", "Enter a valid latitude", "Enter a valid longitude". Submit "Register tree" / "Save changes" + `OutlineButton` "Cancel". Success banner `bg-success/10 border-success/30 text-success`: "Tree registered successfully." / "Tree updated successfully."

**Details (`/trees/:id`):** hero header card — large photo left, right: serif name, species, health badge, "Add monitoring update" primary + "Edit". Registration panel (`rounded-2xl border bg-card p-6`, two-column `dl`): Name, Species, Plantation date, Location, Latitude, Longitude, Description, Registered by, Registered on. Growth history below: `SectionHeading` "Growth history"; timeline entries each show date, "Height: {n} cm", health badge, observations, optional photo thumb. Empty: "No monitoring updates yet" / "Add the first update to start tracking growth." + "Add monitoring update".

**Monitoring form (`/trees/:id/monitor`):** centered `max-w-2xl` card, heading "Add monitoring update". Fields: Tree (select, prefilled), Monitoring date, Tree height (cm, numeric), Health status segmented control (Healthy / Needs Attention / Dead), Observations (textarea), Updated photograph (optional). Errors e.g. "Select a tree", "Height must be a positive number". Submit "Save update"; success "Monitoring update saved."

### Exact strings (use verbatim)
- Headings: "Trees" · "Register a tree" · "Edit tree" · tree name · "Growth history" · "Add monitoring update"
- Labels: "Tree name", "Tree species", "Plantation date", "Plantation location", "Latitude", "Longitude", "Description", "Tree photograph", "Monitoring date", "Tree height (cm)", "Health status", "Observations", "Updated photograph"
- Buttons: "Register tree", "Save changes", "Cancel", "View details", "Edit", "Delete", "Add monitoring update", "Save update", "Try again"
- Badges: "Healthy", "Needs Attention", "Dead"
- Empty: "No trees yet" · "No monitoring updates yet"
- Success: "Tree registered successfully." · "Tree updated successfully." · "Monitoring update saved."
- Errors: "Couldn't load trees." · "Tree name is required" · "Select a tree" · "Height must be a positive number"
