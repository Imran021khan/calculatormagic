# Design Guidelines for Next-Generation Calculator Web App

## Design Approach

**Selected System: Material Design 3 Principles with Modern Enhancements**

This utility-focused application requires a robust design system to handle 100+ calculator tools while maintaining consistency and usability. Material Design 3 provides the structural foundation for data-dense interfaces, enhanced with contemporary glassmorphism effects and gradient accents for visual appeal.

**Core Design Principles:**
- Clarity and efficiency over decorative elements
- Consistent interaction patterns across all calculators
- Progressive disclosure of complexity
- Immediate visual feedback for all actions
- Accessibility-first form design

---

## Typography System

**Font Stack:** 
- Primary: Inter (Google Fonts) - exceptional clarity for data and numbers
- Monospace: JetBrains Mono - for calculator displays and results

**Hierarchy:**
- H1: 2.5rem (40px), font-weight 700 - Main page titles
- H2: 2rem (32px), font-weight 600 - Category headers, calculator names
- H3: 1.5rem (24px), font-weight 600 - Section titles, subsections
- H4: 1.25rem (20px), font-weight 500 - Form labels, card headers
- Body Large: 1.125rem (18px), font-weight 400 - Results, important text
- Body: 1rem (16px), font-weight 400 - Standard text, descriptions
- Body Small: 0.875rem (14px), font-weight 400 - Helper text, captions
- Monospace Display: 2rem (32px), font-weight 500 - Calculator results
- Monospace Input: 1.25rem (20px), font-weight 400 - Input fields

---

## Layout & Spacing System

**Spacing Scale (Tailwind Units):**
Use a consistent 4px base unit system: 1, 2, 3, 4, 6, 8, 12, 16, 20, 24

**Common Patterns:**
- Component padding: p-4 (16px) for compact, p-6 (24px) for standard, p-8 (32px) for spacious
- Section spacing: space-y-8 for related elements, space-y-12 for sections, space-y-16 for major divisions
- Grid gaps: gap-4 for tight grids, gap-6 for standard, gap-8 for loose
- Container max-width: max-w-7xl (1280px) for main content, max-w-4xl for focused calculator layouts

**Grid System:**
- Homepage categories: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4
- Calculator cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Form layouts: grid-cols-1 md:grid-cols-2 for input pairs
- Featured calculators: grid-cols-2 md:grid-cols-4 lg:grid-cols-8

---

## Component Library

### Navigation Header
- Fixed top navigation with backdrop blur (glassmorphism)
- Logo (left), Search bar (center), Auth/Language/Theme (right)
- Mobile: Hamburger menu with slide-out drawer
- Height: h-16 (64px) desktop, h-14 (56px) mobile
- Sticky with elevation shadow on scroll

### Category Navigation
- Horizontal scrollable tabs below header
- Categories: Math, Finance, Health, Conversion, Everyday Life, Sports, Biology*, Chemistry*, Physics*, Construction*, Statistics*, Food*
- Active state with bottom border indicator (h-1)
- Spacing: px-4 py-3 per tab, gap-2 between tabs
- *Premium categories show lock icon for non-authenticated users

### Calculator Cards
- Rounded corners: rounded-xl (12px)
- Padding: p-6
- Glassmorphism effect with backdrop blur
- Hover: slight scale (scale-105) and elevation increase
- Structure: Icon (top), Title (H4), Description (Body Small), Action button
- Dimensions: min-h-48 for consistency
- Premium badge: Absolute positioned top-right for auth-required calculators

### Input Fields
- Height: h-12 (48px) for touch optimization
- Border radius: rounded-lg (8px)
- Padding: px-4
- Label: Always visible above input, Body Small weight-500
- Helper text: Below input, text-xs
- Error state: Red border (2px), error message below
- Focus state: 2px border, slight glow effect
- Number inputs: Right-aligned text, monospace font
- Unit selectors: Integrated dropdown on right side of input

### Buttons
**Primary Actions:**
- Height: h-12 (48px)
- Padding: px-8
- Border radius: rounded-lg
- Font: font-semibold
- Hover: Slight brightness increase, scale-105
- Active: scale-95

**Secondary Actions:**
- Same dimensions as primary
- Outlined style with 2px border

**Icon Buttons:**
- Size: w-10 h-10 (40px)
- Rounded: rounded-full
- Icon size: 20px (w-5 h-5)

### Result Display
- Large monospace font (2rem)
- Background: Subtle gradient or glassmorphism panel
- Padding: p-6
- Border radius: rounded-xl
- Action buttons: Copy, Share (WhatsApp icon), positioned top-right
- Animation: Fade-in and slight scale on result calculation

### Calculator Interface Layouts

**Basic/Scientific Calculator:**
- Grid layout: 4 columns for buttons
- Button size: 64px × 64px on desktop, 56px × 56px on mobile
- Display: Full-width, h-20, right-aligned monospace text
- Memory buttons: Top row, smaller (h-10)
- Spacing: gap-2 between buttons

**Form-Based Calculators (Loan, BMI, etc.):**
- Two-column layout on desktop (md:grid-cols-2)
- Input groups: Label, Input, Helper text stacked (space-y-2)
- Submit button: Full width on mobile, w-auto on desktop, positioned bottom-right
- Results panel: Full-width, appears below form with slide-down animation

**Converter Calculators:**
- Split layout: Input (left) ↔ Output (right)
- Visual swap button in center (rounded-full icon button)
- Dropdown selectors for units integrated into input fields
- Real-time conversion as user types

### Search Component
- Prominent search bar: h-12, rounded-full
- Magnifying glass icon (left), clear button (right)
- Autocomplete dropdown: max-h-96, scrollable
- Results grouped by category
- Keyboard navigation support (arrow keys, Enter)

### Modal Dialogs
- Authentication modal: max-w-md, centered
- Report bug modal: max-w-lg
- Border radius: rounded-2xl
- Backdrop: blur-sm with opacity-80
- Close button: top-right, rounded-full

### History & Favorites Panel
- Slide-out from right side
- Width: w-96 on desktop, full-width on mobile
- Each history item: Compact card with calculator name, inputs, result, timestamp
- Actions: Reuse, Delete icons
- Clear all button: Bottom, secondary style
- Empty state: Illustration + helpful text

---

## Homepage Layout

**Hero Section:**
- Height: min-h-[400px], not full viewport
- Centered content: max-w-4xl
- H1: "100+ Free Online Calculators"
- Subtitle: Body Large
- Prominent search bar: max-w-2xl, centered
- Background: Subtle gradient with geometric pattern overlay

**Featured Calculators:**
- 8 highlighted tools in grid-cols-2 md:grid-cols-4 lg:grid-cols-8
- Compact cards: Icon + Name only
- Click navigates directly to calculator

**Category Sections:**
- Each category: H2 title, grid of calculator cards (4-6 visible, "View All" link)
- Public categories first, premium categories below with visual distinction
- Spacing: space-y-16 between category sections

**Footer:**
- Three columns on desktop: About, Links, Legal
- Social icons, language selector, theme toggle
- Copyright, "Report a Bug" link
- Padding: py-12

---

## Authentication UI

**Login/Signup Modal:**
- Clean, centered form
- Social auth buttons: Full width, h-12, icon + text
- Divider: "OR" with horizontal lines
- Email/Password fields: Stacked, space-y-4
- Toggle between Login/Signup: Text link below form
- Success: Slide out modal, show welcome toast

**Premium Badge/Lock UI:**
- Lock icon on premium calculator cards
- Tooltip on hover: "Sign in to access premium calculators"
- Click triggers login modal
- Post-auth: Remove locks, show unlocked animation

---

## Multi-Language Support

**Language Switcher:**
- Dropdown in header (globe icon)
- Flags + language names
- Instant switch without reload
- Persist selection in localStorage

**RTL Support:**
- Arabic/Urdu: Full RTL layout flip
- Maintain number alignment (LTR) in calculator displays

---

## Animations & Interactions

**Micro-interactions:**
- Button hover: 100ms ease-out transform
- Input focus: 200ms border/shadow transition
- Card hover: 200ms transform + shadow
- Modal entrance: 300ms fade + scale
- Result display: 400ms fade-in + slide-up

**Loading States:**
- Skeleton screens for calculator grids
- Spinner for currency API calls
- Progress indicator for complex calculations

**Prohibited:**
- Auto-playing animations
- Excessive parallax effects
- Distracting background animations

---

## Accessibility

**Form Inputs:**
- Always use explicit `<label>` elements
- Required field indicators (* or "Required" text)
- Error messages: aria-describedby linking
- Touch targets: Minimum 44×44px

**Keyboard Navigation:**
- Tab order: Logical flow through calculator inputs
- Enter key: Submit calculation
- Escape: Clear calculator or close modal
- Arrow keys: Navigate search results

**Screen Reader Support:**
- Descriptive button labels ("Calculate BMI" not just "Calculate")
- ARIA landmarks for main sections
- Live regions for dynamic result updates

---

## Responsive Breakpoints

- Mobile: < 768px (sm)
- Tablet: 768px - 1024px (md)
- Desktop: > 1024px (lg)

**Mobile-First Principles:**
- Single-column layouts by default
- Stacked navigation (hamburger menu)
- Full-width inputs and buttons
- Simplified calculator grids (2 columns max)
- Bottom sheet for history/favorites instead of side panel