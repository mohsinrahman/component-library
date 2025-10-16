# Component Library Process
The Component Library Process defines a structured approach for building, maintaining, and reusing UI components across the project. 
# Purpose:
Its goal is to ensure consistency, scalability, and efficiency in development by transforming feature-specific components into agnostic, reusable building blocks. Each component is designed following clear principles & separation of concerns, configurability, and visual consistency &  making it easy to adapt in different contexts without duplication. This process involves identifying shared patterns (e.g, buttons, inputs, layout wrappers), abstracting their logic, and documenting them in a unified component library.
# Impact:
Over time, this approach evolves into a modular design ecosystem that accelerates feature development, reduces maintenance overhead, and ensures a cohesive user experience across all modules.
# Implementation Steps
## Identify Common Patterns
Review existing UI components and detect repeated patterns (e.g., inputs, buttons, tables, uploaders). These become prime candidates for abstraction into reusable components.
## Abstract Logic & Styling
Extract business logic from feature-specific components, keeping only the generic behavior and styles. Move configurations (labels, events, colors) to props for flexibility.
## Create Reusable Components
Develop standardized, self-contained components (e.g., Button, Input, DataTable) under a dedicated /components/ui or /library folder to serve as the foundation layer of the design system.
## Integrate & Replace
Gradually replace local, one-off implementations in feature modules (like AddRoomForm, Sidebar, etc.) with their new reusable counterparts from the component library.
## Document & Maintain
Keep a central reference (e.g., Storybook or Markdown guide) with usage examples, prop definitions, and visual previews to ensure consistent implementation and easier onboarding for new developers.

# Identification of Common Patterns:
## Step 1:
| Category   | Component             | Reuse As        | Notes                          |
|------------|-----------------------|------------------|--------------------------------|
| UI         | `FormInput`           | Input            | Generic input field            |
| UI         | `AddButton`           | Button           | Configurable button            |
| UI         | `OptionSelector`      | Select           | Generic dropdown               |
| UI         | `ImageUploader`       | FileUploader     | Configurable with preview      |
| Layout     | `FurnitureWrapper`    | SplitPane        | Generic two-column layout      |
| Data       | `RoomTable`           | DataTable        | Generic tabular data view      |
| Feedback   | `Spinner` *(dynamic)* | LoadingSpinner   | Generic loader                 |
| Export     | `PdfDownloadButton`   | DownloadButton   | With configurable export handler |

## Step 2:
create a @/components/ui/ folder or even a separate ui-lib/ package with:

## Library Structure:

ui-lib/
├─ Input.jsx
├─ Button.jsx
├─ Select.jsx
├─ FileUploader.jsx
├─ DataTable.jsx
├─ LoadingSpinner.jsx
├─ SplitPane.jsx
└─ index.js

## How to Import:
import { Input, Button, DataTable, SplitPane } from 'ui-lib';


# For Sidebar:

| Category    | Component              | Reusable As           | Notes                                                                 |
|-------------|------------------------|------------------------|-----------------------------------------------------------------------|
| Layout      | `Sidebar`              | Sidebar                | Main reusable shell for side navigation; accepts menu items and branding props |
| Navigation  | `menuItems` map        | `SidebarItem` / `NavItem` | Reusable item component for navigation links with icon, label, and active state |
| Layout      | `Logo`                 | Logo                   | Brand identity component shared across layouts (header, footer, sidebar) |
| UI          | `<Image>` (icons)      | Icon                   | Abstraction for consistent icon rendering (SVG, PNG, Lucide, etc.)    |
| Typography  | Sidebar heading (`<h2>`) | Heading / Text         | Reusable typography component for headings and text styles            |
| Navigation  | `<nav>` wrapper        | `NavList`              | Container managing layout, spacing, or active state of multiple nav items |
| Feedback    | Active state styling   | `ActiveIndicator`      | Optional decorative component (e.g., border highlight, background color) |





