# The Prompt Academy — Marketing Landing Page

A premium, single-page marketing website for an EdTech startup that teaches students how to master AI through prompt engineering.

---

## User Review Required

> [!IMPORTANT]
> **Brand Identity**: The plan uses "The Prompt Academy" as the brand name with a dark-mode, AI-futuristic aesthetic (deep navy/charcoal + purple-blue gradients). Please confirm if this direction aligns with your vision, or if you'd prefer a lighter, more academic feel.

> [!IMPORTANT]
> **Scope**: This plan covers a **single-page marketing site** (no backend, no auth). It includes a hero, features, curriculum preview, testimonials, pricing, FAQ, and footer. Let me know if you'd like to add or remove any sections.

> [!WARNING]
> **Assets**: I will generate placeholder images using the image generation tool (hero visuals, icons, etc.). If you have specific brand assets (logo, photos), please share them.

---

## Design Direction

### Visual Identity
- **Theme**: Dark mode with glassmorphism — positions the brand as cutting-edge and AI-native
- **Mood**: Futuristic, premium, approachable-for-students
- **Inspiration**: Modern SaaS landing pages (Linear, Vercel, Raycast) crossed with edtech clarity (Coursera, Codecademy)

### Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Background (base) | Deep Charcoal | `#0A0A0F` |
| Surface (cards) | Dark Navy | `#12121A` |
| Surface Elevated | Slate | `#1A1A2E` |
| Primary Gradient Start | Electric Indigo | `#6366F1` |
| Primary Gradient End | Vivid Violet | `#A855F7` |
| Accent (pop) | Neon Cyan | `#22D3EE` |
| Text Primary | Off-White | `#F1F1F4` |
| Text Secondary | Silver Gray | `#94A3B8` |
| Text Muted | Dim Gray | `#64748B` |
| Success | Emerald | `#10B981` |
| Border / Glass Edge | Frosted White | `rgba(255,255,255,0.08)` |

### Typography
- **Headings**: `"Inter"` (Google Fonts) — tight letter-spacing, bold weight
- **Body**: `"Inter"` — regular weight, generous line-height for readability
- **Accent / Code**: `"JetBrains Mono"` — for prompt examples and code snippets

### Key Design Techniques
1. **Glassmorphism**: Semi-transparent cards with `backdrop-filter: blur()` and subtle borders
2. **Gradient Glow**: Soft radial gradient blobs behind key sections for depth
3. **Micro-animations**: Fade-in-up on scroll, hover lifts on cards, shimmer on CTAs
4. **Grid Patterns**: Subtle dot-grid or line-grid background overlay for tech aesthetic

---

## Page Architecture — 10 Sections

### Section 1: Navigation Bar
- Sticky top nav, glassmorphic background on scroll
- Logo (left), nav links (center): Features, Curriculum, Pricing, FAQ
- CTA button (right): "Start Learning →"
- Mobile: hamburger menu with slide-in drawer

### Section 2: Hero
- **Headline**: "Learn to Speak AI. Build the Future." (large, bold, gradient text)
- **Subheadline**: "The Prompt Academy teaches you to write powerful prompts, automate your work, and build products with AI — no coding required."
- **CTA Buttons**: "Start Free Trial" (primary gradient) + "Watch Demo" (outline ghost)
- **Visual**: Animated terminal/chat-style prompt demo showing a prompt being typed and AI responding — built with CSS animation
- **Trust bar**: "Join 5,000+ students" + partner/tool logos (ChatGPT, Midjourney, etc.)
- **Background**: Subtle grid pattern + floating gradient orbs

### Section 3: Social Proof Bar
- Scrolling ticker / logo cloud of featured-in or partner brands
- "As featured in" or "Tools You'll Master" with recognizable AI tool logos

### Section 4: Features / What You'll Learn
- **Section title**: "What You'll Master"
- **Layout**: 2×3 bento grid of glassmorphic cards, each with:
  - Icon (generated or emoji-based)
  - Title
  - Short description
- **6 Features**:
  1. 🎯 **Prompt Crafting** — Write clear, effective prompts that get results every time
  2. 💰 **AI Money Skills** — Learn to use AI to freelance, build products, and earn
  3. 🤖 **AI Communication** — Master conversations with ChatGPT, Claude, Gemini & more
  4. ⚡ **Workflow Automation** — Build powerful AI-driven workflows that save hours
  5. 🧩 **Problem Solving** — Apply prompt engineering to real-world challenges
  6. 🚀 **Build & Ship** — Go from idea to product using AI as your co-pilot

### Section 5: How It Works
- **Section title**: "Your Learning Journey"
- **Layout**: 3-step horizontal timeline with connecting line
  1. **Enroll** — Pick your track and start with bite-sized lessons
  2. **Practice** — Write prompts in our interactive playground
  3. **Earn** — Get certified and start applying your skills
- Each step has a number badge, icon, title, and description

### Section 6: Curriculum Preview
- **Section title**: "Inside the Curriculum"
- Accordion-style module list (expandable), showing 5-6 modules:
  1. **Module 1**: Foundations of Prompt Engineering
  2. **Module 2**: Advanced Prompt Techniques & Patterns
  3. **Module 3**: AI for Productivity & Automation
  4. **Module 4**: Making Money with AI
  5. **Module 5**: Building Products with AI
  6. **Module 6**: Capstone Project — Your AI Portfolio
- Each module shows lesson count and estimated time

### Section 7: Testimonials
- **Section title**: "What Our Students Say"
- Carousel or grid of 3 testimonial cards
- Each card: quote, student name, role/university, avatar
- Star rating

### Section 8: Pricing
- **Section title**: "Invest in Your Future"
- 2-3 pricing cards (Free, Pro, Premium) with glassmorphic style
- Most popular card highlighted with gradient border
- Feature comparison checklist
- CTA on each card

### Section 9: FAQ
- **Section title**: "Got Questions?"
- 6-8 expandable accordion items covering:
  - Who is this for?
  - Do I need coding experience?
  - How long does it take?
  - What AI tools will I learn?
  - Is there a certificate?
  - What's the refund policy?

### Section 10: Final CTA + Footer
- **CTA Block**: Full-width gradient banner — "Ready to Master AI? Start your journey today."
- **Footer**: Logo, quick links, social media icons, copyright
- Minimal, clean layout

---

## File Structure

```
PROMPT SCHOOL/
├── index.html          # Main HTML — all 10 sections
├── css/
│   ├── variables.css   # Design tokens (colors, spacing, typography)
│   ├── base.css        # Reset, global styles, grid background
│   ├── components.css  # Buttons, cards, badges, accordions
│   ├── sections.css    # Section-specific layouts
│   └── responsive.css  # Media queries for tablet & mobile
├── js/
│   ├── main.js         # Scroll animations, navbar behavior, accordion, mobile menu
│   └── animations.js   # IntersectionObserver fade-ins, typing effect for hero
└── assets/
    └── images/         # Generated images (hero visual, avatars, etc.)
```

---

## Proposed Changes

### Design System Layer

#### [NEW] [variables.css](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/css/variables.css)
- CSS custom properties for the entire color palette, spacing scale (4px base), typography scale, border-radius tokens, transition durations, and glassmorphism values (blur, opacity, border)

#### [NEW] [base.css](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/css/base.css)
- CSS reset (box-sizing, margin/padding reset)
- Global body styles (dark background, default font)
- Scrollbar styling
- Utility classes (`.gradient-text`, `.glass-card`, `.container`, `.grid`)
- Grid/dot background pattern overlay
- Keyframe definitions for micro-animations

#### [NEW] [components.css](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/css/components.css)
- `.btn-primary` — gradient background with glow shadow, hover scale
- `.btn-secondary` — ghost/outline variant
- `.card` — glassmorphic card with border, hover lift
- `.badge` — small label badges (e.g., "Most Popular")
- `.accordion` — expandable FAQ/curriculum items with smooth height transition
- `.nav` — sticky glassmorphic navbar
- `.testimonial-card` — styled testimonial with avatar

#### [NEW] [sections.css](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/css/sections.css)
- Layout rules for each of the 10 sections
- Hero layout (split or centered), feature grid, timeline, pricing grid
- Section spacing and background treatments (gradient blobs)

#### [NEW] [responsive.css](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/css/responsive.css)
- Breakpoints: 768px (tablet), 480px (mobile)
- Stack grids to single column on mobile
- Adjust font sizes, padding, card widths
- Mobile nav drawer behavior

---

### HTML Structure

#### [NEW] [index.html](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/index.html)
- Semantic HTML5 structure (`<header>`, `<main>`, `<section>`, `<footer>`)
- Each section has a unique `id` for anchor navigation
- Google Fonts import (`Inter`, `JetBrains Mono`)
- Meta tags for SEO (title, description, Open Graph)
- All 10 sections with proper heading hierarchy (single `<h1>` in hero)

---

### JavaScript Interactivity

#### [NEW] [main.js](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/js/main.js)
- Sticky navbar opacity/blur transition on scroll
- Mobile hamburger menu toggle
- Smooth scroll for anchor links
- FAQ accordion expand/collapse
- Curriculum module accordion

#### [NEW] [animations.js](file:///c:/Users/HP/OneDrive/Desktop/PROMPT SCHOOL/js/animations.js)
- `IntersectionObserver` for scroll-triggered fade-in-up animations
- Hero typing effect (simulates prompt being typed)
- Counter animation for stats
- Staggered card reveal on scroll

---

### Generated Assets

#### [NEW] Hero visual / prompt terminal mockup
- Generated image showing a stylized AI chat/terminal interface

#### [NEW] Student avatars for testimonials
- 3 avatar images for testimonial cards

---

## Responsive Strategy

| Breakpoint | Target | Key Changes |
|------------|--------|-------------|
| > 1200px | Desktop | Full grid layouts, side-by-side hero |
| 769–1200px | Tablet | 2-column grids, slightly reduced spacing |
| ≤ 768px | Mobile | Single column, stacked sections, hamburger nav, smaller type |

---

## Open Questions

> [!IMPORTANT]
> 1. **Logo**: Do you have a logo for The Prompt Academy, or should I create a text-based logo with styling?

> [!IMPORTANT]
> 2. **Pricing Tiers**: I've proposed Free / Pro / Premium. Do you have specific pricing in mind, or should I use placeholder values?

> [!IMPORTANT]
> 3. **Sections**: Are you happy with all 10 sections listed above? Would you like to add, remove, or reorder any?

> [!IMPORTANT]
> 4. **Color Direction**: Are you happy with the dark mode + purple/blue/cyan palette, or would you prefer a different direction (e.g., lighter theme, different accent colors)?

---

## Verification Plan

### Automated Tests
- Open the page in the browser tool and verify all sections render correctly
- Test responsive behavior by resizing the browser to mobile/tablet widths
- Verify all interactive elements (accordion, mobile menu, smooth scroll, animations)
- Confirm no console errors

### Manual Verification
- Visual walkthrough of the full page with screenshots at each section
- Browser recording of scroll-through and interactions
- Contrast check on key text elements against backgrounds
