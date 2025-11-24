# Design Guidelines: Appointment Booking Website

## Design Approach
**Reference-Based: Calendly-Inspired Professional Booking Interface**

This appointment booking platform draws from Calendly's proven UX patterns while maintaining a polished, trustworthy aesthetic. Focus on conversion-optimized booking flows, clear visual hierarchy, and effortless scheduling interactions.

## Typography System

**Primary Font:** Inter or DM Sans (Google Fonts)
**Secondary Font:** System UI stack for forms

**Hierarchy:**
- Hero Headline: text-5xl md:text-6xl font-bold
- Section Headers: text-3xl md:text-4xl font-bold
- Calendar Headers: text-xl font-semibold
- Time Slots: text-base font-medium
- Form Labels: text-sm font-medium uppercase tracking-wide
- Body Text: text-base leading-relaxed
- Helper Text: text-sm text-gray-600

## Layout & Spacing System

**Spacing Primitives:** Use Tailwind units of 3, 4, 6, 8, 12, 16, 20, 24

**Container Strategy:**
- Hero section: Full-width with max-w-7xl inner container
- Booking interface: max-w-6xl centered
- Form sections: max-w-4xl
- Calendar view: max-w-5xl

**Section Padding:**
- Desktop: py-20 to py-24
- Mobile: py-12 to py-16
- Component spacing: space-y-6 to space-y-8

## Core Components Library

### Navigation Header
- Sticky top navigation (sticky top-0 z-50)
- Logo left, navigation center, CTA button right
- Height: h-16 to h-20
- Includes: "How It Works", "Services", "Pricing", "Sign In", "Book Now" CTA

### Hero Section (80vh minimum)
- Two-column split layout (lg:grid-cols-2)
- Left: Headline, subheadline, trust indicators ("Join 10,000+ customers"), primary CTA
- Right: Large hero image showing professional service environment or calendar preview
- Background: Subtle gradient overlay

### Calendar Interface (Core Component)
**Month View:**
- Grid layout with day cells (grid-cols-7)
- Clear date selection states: available (border), selected (filled), unavailable (muted)
- Month navigation arrows with current month display
- Visual density: Comfortable cell padding (p-3 to p-4)

**Time Slot Grid:**
- Available times displayed as interactive cards in grid format (grid-cols-2 md:grid-cols-3)
- Each slot: Border, hover state, selected state with checkmark
- 15-30 minute increment display
- Timezone indicator clearly visible

### Booking Form
**Layout:** Single column, max-w-2xl
**Fields with consistent styling:**
- Full Name (required)
- Email Address (required, with validation icon)
- Phone Number (with country code dropdown)
- Service Selection (dropdown with descriptions)
- Additional Notes (textarea, optional)
- Checkbox for SMS reminders

**Form Styling:**
- Input fields: Rounded borders (rounded-lg), generous padding (px-4 py-3)
- Labels above inputs with required asterisk
- Inline validation with icons and messages
- Submit button: Large, prominent, full-width on mobile

### Features Section
Three-column grid (grid-cols-1 md:grid-cols-3)
Each feature card includes:
- Icon (from Heroicons - calendar, clock, bell icons)
- Feature title
- 2-3 line description
Cards with subtle hover elevation

### How It Works Section
Horizontal step indicators (1-2-3) on desktop, vertical on mobile
Each step:
- Large number indicator
- Step title
- Description text
- Supporting icon

### Testimonials
Two-column grid (lg:grid-cols-2)
Each testimonial card:
- Quote text
- Customer name and role
- Star rating (if applicable)
- Customer photo (circular, 48px-64px)

### Footer
Multi-column layout (grid-cols-2 md:grid-cols-4)
- Quick links column
- Services column  
- Contact information with icons
- Newsletter signup form
- Social media icons
- Copyright and legal links

## Images

**Hero Image:** Yes - large, high-quality image required
- Professional appointment setting (modern office, medical facility, salon, etc.)
- Shows warmth and professionalism
- Dimensions: Minimum 1200x800px
- Placement: Right side of hero split layout

**Supporting Images:**
- Feature section icons (use Heroicons CDN)
- Testimonial customer photos (circular avatars)
- Optional: "How it works" illustration or screenshots

**Buttons on Images:**
- Hero CTA button must have backdrop-blur-md bg-white/90 treatment
- No hover/active states needed - Button component handles this

## Interactive Elements

**Calendar Interactions:**
- Date selection highlights entire cell
- Time slot selection shows checkmark indicator
- Smooth transitions between month views
- "Today" indicator clearly marked

**Form Validation:**
- Real-time validation on blur
- Success/error icons inline with fields
- Error messages below fields in red
- Success state with green checkmark

**Booking Confirmation:**
- Modal or dedicated page with:
  - Success checkmark animation
  - Appointment details card
  - Add to Calendar button
  - Confirmation email notice
  - Rescheduling/cancellation links

## Animations

Use sparingly:
- Fade-in on scroll for sections (subtle)
- Calendar month transitions (slide effect)
- Form field focus states (border color transition)
- Success confirmation (gentle scale + fade)
- NO elaborate scroll animations or parallax effects

## Accessibility

- All interactive elements keyboard navigable
- ARIA labels on calendar dates and time slots
- Form inputs with proper labels and error associations
- Sufficient color contrast for all text
- Focus indicators visible on all interactive elements