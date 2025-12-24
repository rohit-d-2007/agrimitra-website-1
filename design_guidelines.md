# AgriMitra Landing Page - Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from modern agri-tech and fintech products like PhonePe, Paytm (for trust-building with rural audiences), and global leaders like Stripe (for clarity) and Airbnb (for warmth). The design must balance modern sophistication with accessibility for diverse literacy levels.

## Core Design Principles
1. **Farmer-First Visual Language**: Authentic imagery of Indian farmers, fields, and agriculture
2. **Trust Through Simplicity**: Clear hierarchy, generous whitespace, no overwhelming elements
3. **Conversion-Optimized Flow**: Strategic CTA placement throughout the journey
4. **Cultural Resonance**: Warm, welcoming aesthetic that respects Indian agricultural context

## Typography System
- **Primary Font**: Inter (Google Fonts) - clean, readable at small sizes, modern
- **Hierarchy**:
  - Hero Headline: text-5xl md:text-6xl lg:text-7xl, font-bold
  - Section Headlines: text-3xl md:text-4xl, font-bold
  - Subheadings: text-xl md:text-2xl, font-semibold
  - Body Text: text-base md:text-lg, leading-relaxed
  - CTA Text: text-base md:text-lg, font-semibold
  - Small Text/Labels: text-sm, font-medium

## Layout System
**Spacing Primitives**: Use Tailwind units of 4, 6, 8, 12, 16, 20, 24 consistently
- Section Padding: py-16 md:py-24 lg:py-32
- Container: max-w-7xl mx-auto px-6 md:px-8
- Component Gaps: gap-8 md:gap-12 for grids, gap-4 md:gap-6 for smaller groupings
- Card Padding: p-6 md:p-8

## Page Structure & Sections

### 1. Hero Section (80vh min-height)
- **Layout**: Split-screen on desktop (60/40), stacked on mobile
- **Left Content**: Headline, subheadline, dual-CTA (Early Access + Watch Demo)
- **Right Visual**: Large smartphone mockup showing app interface overlaid on farmer/field background image
- **CTA Buttons**: Primary (deep green) + Secondary (outlined warm yellow)
- **Background**: Subtle gradient overlay on field imagery
- **Trust Badge**: Small text below CTAs: "Trusted by 50,000+ farmers across 12 states"

### 2. Features Section
- **Grid**: 3 columns on desktop (grid-cols-1 md:grid-cols-3), single column mobile
- **Card Design**: Rounded corners (rounded-2xl), subtle shadow, white background
- **Icon**: Top-aligned, large simple icons (Heroicons) in soft green circle backgrounds
- **Content**: Feature title, 2-3 line description
- **Features**: AI Crop Diagnosis, Hyperlocal Weather, Expert Advisory, Market Prices, Community Connect, Digital Records

### 3. Benefits/Impact Section
- **Layout**: Alternating image-text blocks (zigzag pattern)
- **3 Benefits**: Increase Yield, Save Money, Make Informed Decisions
- **Images**: Real farmer photos, crop close-ups, smartphone usage in field
- **Stats Integration**: Bold numbers (text-4xl) with context

### 4. How It Works (3-Step Process)
- **Layout**: Horizontal timeline on desktop, vertical on mobile
- **Visual**: Large numbered circles connected by lines
- **Steps**: Download → Scan/Input → Get Instant Solutions
- **Icons**: Simple, clear action-based icons

### 5. Social Proof Section
- **Testimonial Cards**: 2-column grid, farmer photos, quotes, location tags
- **Partner Logos**: Carousel/grid of government schemes, NGO partners (placeholder areas)
- **Impact Metrics**: 4-column stat blocks (Downloads, Farmers Helped, Queries Solved, States Covered)

### 6. Multi-CTA Section
- **3 Conversion Paths Side-by-Side**:
  - Farmers: Early Access Signup (email + phone, primary CTA)
  - Partners: B2B Lead Form (name, organization, email, message)
  - Curious: Request Demo (lightweight form)
- **Background**: Soft green gradient with subtle pattern overlay

### 7. Footer
- **Content**: Logo, brief mission statement, quick links (About, Features, Privacy, Terms), contact info, social media links
- **Language Selector**: Hindi/English toggle
- **Newsletter Signup**: Inline form for updates

## Component Library

### Buttons
- **Primary**: Deep green background, white text, rounded-lg, px-8 py-4, font-semibold
- **Secondary**: Warm yellow border (2px), deep green text, same dimensions
- **Ghost**: Transparent with soft green text for tertiary actions

### Form Inputs
- **Style**: rounded-lg, border-2 soft green, p-4, focus ring in deep green
- **Labels**: Above input, text-sm font-medium deep green
- **Validation**: Inline green checkmarks for success, red text for errors

### Cards
- **Standard**: rounded-2xl, shadow-md, p-6 md:p-8, white background
- **Hover**: Subtle lift (translate-y-1), shadow increase
- **Border**: Optional 1px soft green border for emphasis

### Icons
- **Library**: Heroicons (CDN)
- **Size**: w-8 h-8 for feature icons, w-12 h-12 for section headers
- **Color**: Soft green for primary, deep green for accents

## Images Specification

**Required Images**:
1. **Hero Background**: Wide shot of Indian farmer in green field with smartphone, natural lighting, warm tones (full-bleed, subtle overlay)
2. **Smartphone Mockup**: Modern Android phone showing AgriMitra app interface (floating/tilted perspective)
3. **Feature Imagery**: 3 supporting images - crop diagnosis in action, weather monitoring, farmer consulting expert
4. **Farmer Portraits**: 2-3 authentic photos of diverse Indian farmers for testimonials
5. **Agriculture Close-ups**: Healthy crops, hands holding soil/seedlings for benefit sections

**Treatment**: Warm color grading, natural lighting, authentic (not stock-looking), optimized webp format

## Animations (Minimal & Purposeful)
- **On Scroll**: Fade-in with slight upward motion (20px) for section content
- **Hover States**: Subtle scale (1.02) on cards, color transitions on buttons
- **CTA Pulse**: Very subtle glow animation on primary CTA in hero (optional)
- **Duration**: 200-300ms transitions, smooth easing

## Accessibility Compliance
- Minimum contrast ratio 4.5:1 for all text
- Focus indicators: 2px solid deep green outline with offset
- Semantic HTML: proper heading hierarchy, landmark regions
- Alt text for all images with descriptive context
- Form labels properly associated with inputs
- Keyboard navigation fully supported