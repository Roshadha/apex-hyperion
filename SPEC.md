# Supercar Website Specification

## Project Overview
- **Project Name**: APEX Motors - Supercar Showcase
- **Type**: Single-page marketing website
- **Core Functionality**: Showcase luxury supercar with immersive visuals and elegant animations
- **Target Users**: Luxury car enthusiasts, potential buyers

## UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo and menu links
- **Hero Section**: Full-viewport with dramatic car showcase
- **Features Section**: Grid of key car features
- **Specifications Section**: Technical specs in styled cards
- **Gallery Section**: Image showcase with hover effects
- **Contact Section**: Call-to-action with inquiry form
- **Footer**: Minimal footer with social links

### Visual Design

#### Color Palette
- **Primary Background**: #0a0a0a (near black)
- **Secondary Background**: #141414 (dark gray)
- **Accent Primary**: #ff3c00 (fierce orange-red)
- **Accent Secondary**: #ff6b35 (lighter orange)
- **Text Primary**: #ffffff (white)
- **Text Secondary**: #888888 (muted gray)
- **Card Background**: #1a1a1a

#### Typography
- **Headings**: "Bebas Neue" (bold, dramatic)
- **Body**: "Rajdhani" (modern, technical)
- **Hero Title Size**: 120px desktop, 60px mobile
- **Section Titles**: 64px desktop, 36px mobile
- **Body Text**: 18px

#### Spacing System
- **Section Padding**: 120px vertical desktop, 60px mobile
- **Container Max Width**: 1400px
- **Grid Gap**: 40px
- **Card Padding**: 40px

#### Visual Effects
- **Hero**: Gradient overlay, subtle parallax
- **Cards**: Glassmorphism with blur, border glow on hover
- **Buttons**: Scale and glow on hover
- **Text**: Gradient text for accent elements
- **Scroll**: Fade-in animations on scroll

### Components

#### Navigation
- Logo (text-based "APEX")
- Links: Features | Specs | Gallery | Contact
- Transparent initially, solid on scroll
- Hamburger menu on mobile

#### Hero Section
- Large background image of supercar
- Gradient overlays (black to transparent)
- Main title: "APEX HYPERION"
- Subtitle: "Defy Gravity. Embrace Speed."
- CTA Button: "Discover More"
- Animated scroll indicator

#### Feature Cards (3 cards)
1. **Power**: "1,200 HP Twin-Turbo V12"
2. **Speed**: "0-60 in 2.1 Seconds"
3. **Design**: "Aerodynamic Perfection"

Each card: icon, title, description, hover glow effect

#### Specifications Grid
- Top Speed: 280+ MPH
- Engine: 6.5L V12 Hybrid
- Torque: 900 Nm
- Weight: 1,350 kg
- Horsepower: 1,200 HP
- Transmission: 8-Speed Dual-Clutch

#### Gallery
- 4 placeholder car images in grid
- Hover: scale up, overlay with "View" text
- Masonry-style layout

#### Contact/CTA Section
- Headline: "Own the Impossible"
- Subtext: "Only 50 units will ever be created"
- Button: "Reserve Yours"
- Background: gradient with car silhouette

#### Footer
- Copyright text
- Social icons (placeholder links)

## Functionality Specification

### Core Features
- Smooth scroll navigation
- Scroll-triggered fade animations
- Interactive hover states on all clickable elements
- Responsive hamburger menu
- Form validation on contact (HTML5 basic)

### User Interactions
- Click nav links → smooth scroll to section
- Hover cards → glow effect + slight lift
- Hover buttons → scale + glow
- Scroll → elements fade in
- Mobile menu toggle

### Animations
- Hero text: fade up on load (staggered)
- Scroll indicator: bouncing animation
- Cards: fade-in on scroll
- Gallery images: zoom on hover

## Acceptance Criteria
- [ ] Page loads with smooth hero animation
- [ ] Navigation scrolls to correct sections
- [ ] All hover effects work smoothly
- [ ] Mobile menu opens/closes
- [ ] Responsive on mobile (375px), tablet (768px), desktop (1440px)
- [ ] All text is readable against backgrounds
- [ ] No horizontal scroll on any viewport
