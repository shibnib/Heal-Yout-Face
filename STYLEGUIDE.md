# HYF UI Style Guide

**HEALYOURFACE.ORG** — Radically compassionate, whole-human recovery

---

## Typography

### Font Family
- **Primary**: Inter (weights: 300, 400, 600, 800)
- **Fallback**: system-ui, Segoe UI, Roboto, Helvetica, Arial, sans-serif
- **Source**: Google Fonts with `preconnect` optimization

### Text Hierarchy
- **Headings (h2)**: font-weight: 600, margin: 0 0 6px 0
- **Body text**: font-weight: 400, color: `#cfe0ff` (muted white)
- **Tag/Label text**: 
  - font-size: 12px
  - letter-spacing: 0.14em
  - text-transform: uppercase
  - color: `var(--muted)` (#aab2c5)
- **Button text**: font-weight: 800

### Color Palette (CSS Custom Properties)
```css
:root {
  --bg: #070a12;           /* Deep background */
  --card: #0b0f17;         /* Card background */
  --ring: #2a3041;         /* Border/ring color */
  --text: #eef3fb;         /* Primary text */
  --muted: #aab2c5;        /* Muted text */
  --accent: #7dd3fc;       /* Primary accent (cyan) */
  --accent2: #a7f3d0;      /* Secondary accent (mint) */
  --donate: #ff4d6d;       /* Donate CTA color */
  --donate-hover: #e63e5c; /* Donate hover state */
}
```

---

## Layout

### Container System
- **Max width**: 1180px
- **Responsive behavior**: `width: min(1180px, 100%)`
- **Margin**: auto-centered
- **Gap**: 20px between grid items

### Spacing & Safe Areas
- **Site-level padding**: Uses CSS `env(safe-area-inset-*)` for mobile notches
- **Minimum padding**: 16px on all sides
- **Vertical layout**: flexbox column with 20px gap

### Grid & Flexbox Patterns
- Use `display: grid` with `gap` for vertical stacking
- Use `display: flex` with `gap` for horizontal arrangements
- Always set `flex-wrap: wrap` for responsive button groups

### Background Gradient
```css
background: radial-gradient(
  1200px 800px at 50% -10%,
  #0e1430 0%,
  #0a0f1f 45%,
  #070a12 100%
);
```

---

## Components

### Buttons

#### Primary Button (`.btn`)
- **Background**: Linear gradient (cyan to mint)
- **Text color**: `#06131a` (dark)
- **Font weight**: 800
- **Padding**: 14px 18px
- **Border radius**: 12px
- **Box shadow**: `0 8px 26px rgba(125, 211, 252, 0.35)`

#### Secondary Button (`.btn.secondary`)
- **Background**: `#0a0f1a`
- **Text color**: `#cfe0ff`
- **Border**: 1px solid `var(--ring)`
- **No shadow**

#### Donate Button (`.btn.donate`)
- **Background**: `var(--donate)` (#ff4d6d)
- **Text color**: white
- **Box shadow**: `0 10px 26px rgba(255, 77, 109, 0.35)`
- **Hover state**: background becomes `var(--donate-hover)` (#e63e5c)
- **High-contrast for accessibility**

#### Wide Button (`.btn.wide`)
- **Width**: 100%
- Use for full-width CTAs

### Cards

#### Standard Card (`.card`)
- **Background**: Linear gradient (top: rgba(255,255,255,0.06), bottom: rgba(255,255,255,0.02))
- **Border**: 1px solid `var(--ring)`
- **Border radius**: 20px
- **Overflow**: hidden

#### Panel (`.panel`)
- **Background**: Linear gradient (#0a0f1a to #060913)
- **Border**: 1px solid `var(--ring)`
- **Border radius**: 16px
- **Padding**: 18px

#### Donate Banner (`.donateBanner`)
- **Display**: grid
- **Gap**: 12px
- **Padding**: 16px
- **Border**: 1px solid `var(--ring)`
- **Border radius**: 16px
- **Background**: rgba(255,255,255,0.04)

### Header Bar (`.bar`)
- **Display**: flex, space-between
- **Padding**: 12px 16px
- **Border**: 1px solid `var(--ring)`
- **Background**: rgba(255,255,255,0.05) with `backdrop-filter: blur(6px)`
- **Border radius**: 16px

### Logo (`.logo`)
- **Size**: 36px × 36px
- **Border radius**: 12px
- **Background**: Linear gradient (cyan to mint)
- **Box shadow**: `0 10px 30px rgba(125, 211, 252, 0.25)`
- **Display**: grid with `place-items: center`

### Form Inputs (`.input`)
- **Background**: `#0a0f1a`
- **Border**: 1px solid `var(--ring)`
- **Color**: `#eef3fb`
- **Padding**: 14px
- **Border radius**: 12px
- **Outline**: 0
- **Flex**: 1 1 260px (responsive)

### Carousel

#### Structure
- **Viewport**: 
  - Aspect ratio: 21:9
  - Overflow: hidden
  - Background: `#0a0f1a`
- **Slides**: 
  - Display: flex
  - Transition: transform 0.6s ease
- **Slide image**: 
  - object-fit: cover
  - Filters: `saturate(1.05) contrast(1.05) brightness(0.95)`

#### Overlay Gradient
```css
background: linear-gradient(180deg, rgba(7,10,18,0.2), rgba(7,10,18,0.5));
```

#### Navigation Buttons
- **Size**: 44px × 44px
- **Position**: Absolute, vertical center
- **Border radius**: 12px
- **Background**: rgba(10,15,26,0.6)
- **Hover**: rgba(10,15,26,0.8)
- **Border**: 1px solid `var(--ring)`

#### Dots Indicator
- **Size**: 9px × 9px
- **Border radius**: 50%
- **Default**: `#5b6a8c` with 1px border
- **Active**: white background

### Toast Notifications (`.toast`)
- **Position**: fixed, bottom-right (14px from edges)
- **Background**: `#0b1320`
- **Border**: 1px solid `var(--ring)`
- **Padding**: 10px 14px
- **Border radius**: 12px
- **Transitions**: opacity & transform (0.2s)
- **Show state**: opacity 1, translateY(0)
- **Hidden state**: opacity 0, translateY(6px)

### Icon Buttons (`.iconBtn`)
- **Size**: 42px × 42px
- **Border radius**: 12px
- **Background**: `#0a0f1a`
- **Border**: 1px solid `var(--ring)`
- **Color**: `#cfe0ff`
- **Display**: inline-flex with centered content

---

## Interaction

### Carousel Behavior
- **Auto-advance**: Every 6 seconds
- **Pause on hover**: Mouse enter stops auto-advance
- **Resume on leave**: Mouse leave restarts timer
- **Touch gestures**: 
  - Swipe threshold: 40px
  - Swipe left → next
  - Swipe right → previous
- **Keyboard**: Navigation via prev/next buttons

### Transitions
- **Slides**: `transform 0.6s ease`
- **Buttons**: Implicit browser hover transitions
- **Toast**: `0.2s` for opacity and transform

### Focus & Accessibility
- All interactive elements have `:focus` states (inherit from browser defaults)
- Use `aria-label` on icon buttons (e.g., carousel nav)
- Use `aria-hidden="true"` on decorative elements
- Use `role="status"` for toast notifications
- Use `role="button"` for clickable dots

### Forms
- **Email validation**: `type="email"` with `required` attribute
- **Fallback**: If Formspree endpoint is empty, opens `mailto:` link
- **Toast feedback**: "Thanks! You're on the list." on success
- **Auto-reset**: Form clears after successful submission

---

## Design System Rules

### Border Radius Hierarchy
- **Small elements** (inputs, buttons): 12px
- **Medium elements** (panels, bars): 16px
- **Large cards**: 20px

### Shadow Hierarchy
- **Primary buttons**: `0 8px 26px rgba(125, 211, 252, 0.35)`
- **Donate buttons**: `0 10px 26px rgba(255, 77, 109, 0.35)`
- **Logo**: `0 10px 30px rgba(125, 211, 252, 0.25)`
- **Text shadows** (carousel captions): `0 2px 10px rgba(0, 0, 0, 0.5)`

### Gradient Patterns
1. **Background**: Radial gradient from top-center
2. **Buttons**: Linear gradient 135deg (accent → accent2)
3. **Cards**: Subtle linear gradient 180deg (light → dark alpha)
4. **Carousel overlay**: Linear gradient 180deg (transparent → semi-opaque)

### Spacing Scale
- **Micro**: 6px (heading margins, small gaps)
- **Small**: 8-12px (button gaps, inline spacing)
- **Medium**: 14-18px (padding, form elements)
- **Large**: 20px (grid gaps, section spacing)

### Responsive Breakpoints
- No explicit breakpoints defined
- Uses `flex-wrap: wrap` and `min(1180px, 100%)` for fluid responsiveness
- Form inputs use `flex: 1 1 260px` for natural wrapping

---

## Engineering Rules

### HTML
- Use semantic HTML5 elements (`<section>`, `<footer>`, `<header>`)
- Include ARIA attributes for accessibility
- Avoid inline styles except for one-off adjustments
- Use `id` for JavaScript hooks, `class` for styling

### CSS
- **Box model**: All elements use `box-sizing: border-box`
- **Min-width reset**: All elements have `min-width: 0` to prevent overflow
- **CSS Custom Properties**: Define all colors and key values in `:root`
- **Mobile-first**: Use modern units (`svh`, `env(safe-area-inset-*)`)
- **No external CSS files**: Inline in `<style>` tag for single-page optimization

### JavaScript
- **No frameworks**: Vanilla JavaScript only
- **Event delegation**: Use `addEventListener` for all events
- **Configuration at top**: Place all user-editable config (URLs, images) at top of `<script>` block
- **Clear function names**: Use descriptive names (e.g., `subscribe`, `showToast`, `copyEmail`)
- **Passive touch events**: Use `{passive: true}` for touch listeners to improve scroll performance

### Performance
- **Preconnect**: Use for Google Fonts
- **Lazy image loading**: Not currently implemented (consider if adding more images)
- **Minimal dependencies**: No external libraries or frameworks
- **Inline critical CSS**: All CSS is inlined to avoid render-blocking

### Accessibility
- Use `aria-label` for icon-only buttons
- Use `role` attributes where semantic HTML isn't sufficient
- Ensure keyboard navigation works for all interactive elements
- Maintain sufficient color contrast (donate button uses high-contrast red)
- Include `alt` text for all images

### Content Security
- Use `rel="noopener"` on external links
- Use `target="_blank"` for external navigation (donation links)
- Validate email inputs on both client and server (if using Formspree)

---

## Copilot Brief Constraints

When making changes to this project:

1. **Preserve the single-file architecture**: Keep all CSS and JS inline in `index.html`
2. **Maintain the color palette**: Use CSS custom properties for all colors
3. **Keep dependencies minimal**: No frameworks, no external CSS/JS (except Google Fonts)
4. **Honor the gradient backgrounds**: Don't flatten to solid colors
5. **Respect the spacing scale**: Use 6px, 12px, 16px, 18px, 20px values
6. **Preserve the carousel auto-advance**: 6-second interval with pause-on-hover
7. **Keep donate buttons prominent**: High-contrast red with strong shadows
8. **Maintain accessibility**: ARIA labels, semantic HTML, keyboard navigation
9. **Use the brand tagline**: "Preservation over provenance" in header
10. **Keep the email fallback**: If Formspree isn't configured, use `mailto:` link

### Configuration Points (Editable by Owner)
- `STRIPE_DONATE_URL`: Line 135
- `IMAGES` array: Lines 138-145
- `FORMSPREE_ENDPOINT`: Line 190
- Contact email: `hadenshibley@gmail.com` (appears multiple times)

### Do Not Change
- The gradient background formula
- The Inter font family and weights
- The core color palette variables
- The 21:9 carousel aspect ratio
- The 6-second carousel interval
- The shadow hierarchy

---

**Version**: 1.0  
**Last updated**: February 2026  
**Owner**: HEALYOURFACE.ORG  
**Location**: Marathon, TX
