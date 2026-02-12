# Hover Cards Specification

## Project Overview
- **Project Name**: Fortune Cookie Cards
- **Type**: Interactive web component
- **Core Functionality**: A collection of decorative fortune cookie cards that reveal dynamic fortunes/lucky numbers when hovered, with elegant animations
- **Target Users**: Anyone seeking a fun, interactive CNY experience

## UI/UX Specification

### Layout Structure
- **Container**: Centered flexbox with wrapping, responsive grid
- **Cards**: 5 fortune cookie cards arranged horizontally on desktop, 2-3 per row on tablet, stacked on mobile
- **Card Size**: 280px width × 360px height on desktop, scales down on mobile
- **Responsive Breakpoints**:
  - Mobile: < 640px (1 card per row)
  - Tablet: 640px - 1024px (2 cards per row)
  - Desktop: > 1024px (5 cards per row)

### Visual Design

#### Color Palette
- **Background**: Deep burgundy `#1a0a0f` with subtle radial gradient to `#2d1219`
- **Card Front**: Rich gold gradient `#f4d03f` to `#c9a227` with red accent `#c41e3a`
- **Card Reveal**: Cream parchment `#fdf5e6` with burnt orange border `#d2691e`
- **Text Primary**: `#1a0a0f` (dark on gold), `#fdf5e6` (light on reveal)
- **Text Secondary**: `#8b4513` (brown accents)
- **Accent Sparkle**: `#ffd700` (gold shimmer)

#### Typography
- **Font Family**: "Playfair Display" for headings, "Crimson Text" for body
- **Heading Size**: 24px card title
- **Body Size**: 16px fortune text
- **Lucky Numbers**: 18px monospace "JetBrains Mono"
- **Line Height**: 1.6 for readability

#### Spacing System
- **Card Gap**: 24px
- **Card Padding**: 24px internal
- **Card Border Radius**: 16px (front), 12px (reveal panel)

#### Visual Effects
- **Card Front**: Subtle embossed texture, gold border 3px, drop shadow
- **Hover State**: 3D flip effect rotating on Y-axis 180°, shadow intensifies
- **Reveal Panel**: Paper texture background, ink splatter decorative element
- **Transitions**: 0.6s cubic-bezier for smooth flip
- **Particle Effect**: Gold sparkles on hover trigger

### Components

#### Fortune Cookie Card (Front)
- Decorative fortune cookie SVG illustration
- Card title "Your Fortune" in Chinese characters + English
- Subtle shimmer animation on idle
- Gold border with red corner accents (traditional CNY style)

#### Fortune Cookie Card (Back/Reveal)
- Fortune message in elegant typography
- Lucky numbers (6 digits) in decorative box
- "Year of the Dragon" reference with zodiac icon
- Lucky colors and directions

#### Interactive Behaviors
- **Hover**: Card flips to reveal content with 3D perspective
- **Mouse leave**: Card flips back to front
- **Entrance**: Cards fade in with staggered delay on page load

### Sample Fortune Content
Each card contains unique content:
1. "Great fortune awaits you this CNY" - Numbers: 8, 24, 36, 41, 49, 88
2. "Prosperity blossoms in your future" - Numbers: 3, 15, 27, 38, 45, 66
3. "Happiness fills your home this year" - Numbers: 1, 12, 19, 33, 47, 77
4. "Health and longevity grace you" - Numbers: 6, 21, 28, 35, 44, 55
5. "New opportunities bring success" - Numbers: 4, 17, 25, 39, 46, 99

## Functionality Specification

### Core Features
1. 3D flip animation on hover using CSS transforms
2. Dynamic content reveal with smooth transitions
3. Responsive layout adapting to screen sizes
4. Entrance animations on page load
5. Particle sparkle effect on card hover

### User Interactions
- Hover over card → card flips to reveal fortune
- Mouse leaves card → card flips back to front
- All interactions are smooth and performant

### Edge Cases
- Touch devices: Cards work on tap (toggle state)
- Reduced motion preference: Disable flip animation

## Acceptance Criteria
1. ✅ 5 unique fortune cards display on page load
2. ✅ Cards flip with 3D animation on hover
3. ✅ Lucky numbers and fortunes are clearly readable
4. ✅ Responsive layout works on mobile/tablet/desktop
5. ✅ Entrance animations play on load
6. ✅ Sparkle effects trigger on hover
7. ✅ Touch devices can interact with cards
8. ✅ Page has no console errors
