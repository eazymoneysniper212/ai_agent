# vAIce Design Guidelines

## Design Approach
**Reference-Based:** AI SaaS products (OpenAI, Anthropic, Linear) with premium tech aesthetic featuring fluid animations, gradient treatments, and sophisticated particle effects. Dark-themed with vibrant accent gradients.

## Typography
- **Primary Font:** Inter or Space Grotesk via Google Fonts
- **Hero Headline:** text-5xl md:text-7xl font-bold with gradient text effect
- **Subheadings:** text-2xl md:text-4xl font-semibold
- **Body:** text-base md:text-lg leading-relaxed
- **Demo Section:** text-xl font-medium for phone number, text-sm for helper text

## Layout System
- **Spacing Units:** Tailwind p-4, p-8, p-12, p-20, p-32 (mobile → desktop)
- **Container:** max-w-7xl mx-auto px-4 for all sections
- **Section Padding:** py-16 md:py-24 lg:py-32
- **Grid Systems:** grid-cols-1 md:grid-cols-2 lg:grid-cols-4 for feature cards

## Core Components

### 1. Navigation & Header
- Sticky header with backdrop-blur-lg bg-black/50
- vAIce logo (left) with AI-pulse animation
- Language switcher (UA/EN) with smooth fade transition - absolute positioned top-right
- Logo features subtle glow effect and micro-bounce on hover

### 2. Hero Section (100vh)
- **Background:** Animated gradient mesh (purple → blue → cyan) with floating particle system
- **Logo:** Large animated vAIce wordmark with AI-style glitch effect on load
- **Headline:** Gradient text animation (purple to cyan sweep)
- **Structure:** Centered content with max-w-4xl
- **CTA Zone:** Demo phone section with glass-morphism card (backdrop-blur-xl)

### 3. Demo Interactive Card
- **Phone Number:** Large, copyable with click-to-call functionality
- **Animation Showcase:** 5 animated icons in horizontal scroll/grid:
  - 🏨 Забронювати номер (pulsing bed icon)
  - 📅 Уточнити дати (calendar flip animation)
  - ✅ Наявність (checkmark bounce)
  - 💆 SPA-послуги (wave animation)
  - 🍽️ Харчування (fork-knife rotate)
- Icons scale on hover with stagger animation on section entry
- Glass card with border gradient and subtle shadow

### 4. Problem Section
- **Layout:** 2x2 grid on desktop, single column mobile
- **Stats Card:** "30-60% дзвінків без відповіді" - large animated counter
- **4 Problem Cards:**
  - Each card: icon (3rem size) + title + description
  - Slide-in-up animation on scroll
  - Cards: 📞 💸 😡 🕒 with matching gradient backgrounds
  - Hover: lift effect with increased shadow

### 5. Solution Section (vAIce Benefits)
- **Layout:** 3-column grid (lg), 2-col (md), 1-col (mobile)
- **5 Feature Cards:**
  - ✅ Цілодобова робота (24/7 clock animation)
  - 🎯 Емоційний інтелект (pulse heart)
  - 🔄 Автоінтеграції (connected nodes animation)
  - 🌍 Всі мови (rotating globe)
  - 📊 Аналітика (animated chart bars)
- Glass-morphism cards with gradient borders
- Stagger fade-in on scroll
- Icon animations loop subtly

### 6. How It Works Section
- **4-Step Process:** Horizontal timeline on desktop, vertical on mobile
- **Steps with Progressive Numbers:**
  1. Тренування моделі (brain loading animation)
  2. Інтеграція (puzzle pieces connecting)
  3. Запуск (rocket launch)
  4. Аналітика (dashboard reveal)
- Animated connecting lines between steps
- Each step card reveals on scroll with slide + fade

### 7. Contact CTA Section
- Glass card with Telegram + Email links
- Gradient button with shimmer effect
- "Отримати демо" CTA with arrow bounce animation

## Images
- **Hero Background:** AI-themed abstract visualization (neural networks, data particles, holographic UI elements) - full viewport with overlay gradient
- **Problem Section:** Icon-based, no images needed
- **Solution Cards:** Each card can have subtle icon illustrations or AI-themed background patterns
- **How It Works:** Simple illustrated icons for each step, not photographic

## Animation Strategy
- **Hero:** Particle system (lightweight, 50-100 particles), gradient rotation, text shimmer
- **Scroll Animations:** Intersection Observer triggers for fade-in-up, stagger delays (100ms increments)
- **Micro-interactions:** Icon pulses, button hovers, card lifts
- **Phone Demo:** Pulsing ring animation around clickable number
- **Language Switch:** Fade content out/in with 300ms duration
- **Performance:** Use CSS transforms, will-change sparingly, reduce motion for prefers-reduced-motion

## Bilingual Implementation
- State management for language toggle (UA ↔ EN)
- All text content duplicated in both languages
- Smooth opacity transition (300ms) when switching
- Preserve scroll position on language change
- Language button: Flag icon + "EN"/"UA" label with slide animation

## Responsive Breakpoints
- **Mobile (< 768px):** Single column, reduced animations, touch-optimized
- **Tablet (768-1024px):** 2-column grids, moderate animations
- **Desktop (> 1024px):** Full animation suite, 3-4 column grids, parallax effects

## Accessibility
- Keyboard navigation for all interactive elements
- ARIA labels for icon buttons
- Focus visible states with custom ring colors
- Reduced motion support (disable complex animations)
- High contrast text on gradient backgrounds (add text shadows where needed)