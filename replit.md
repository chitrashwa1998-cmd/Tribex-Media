# Tribex Portfolios - Landing Page

## Overview

Tribex Portfolios is a marketing landing page for a personal branding website development service targeting fitness influencers, models, makeup artists, yoga instructors, and wellness creators. The site is a single-page application built with vanilla HTML, CSS, and JavaScript, designed to showcase the service offering and convert visitors into customers. The page emphasizes a premium aesthetic with smooth animations and mobile-responsive design.

**Status**: ✅ Complete (November 23, 2025) - All 11 sections implemented with full interactivity

**Recent Changes** (November 23, 2025):
- Created complete landing page with Hero, About, Who We Serve, Features, Pricing, Portfolio, Why Choose Us, Testimonials, FAQ, Contact, and Footer sections
- Implemented premium white/black/gold color scheme with smooth animations
- Added fully functional FAQ accordion with 10 questions
- Built testimonial carousel with 4 client reviews and auto-rotation
- Configured static web server workflow on port 5000

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: Pure vanilla JavaScript, HTML5, and CSS3 with no frameworks or libraries.

**Design Pattern**: Single-page application (SPA) with anchor-based navigation using hash links (#home, #about, #services, etc.).

**Rationale**: The choice of vanilla technologies provides maximum performance, zero dependencies, and eliminates bundle size concerns. This approach is ideal for a marketing landing page where fast load times and simplicity are critical for conversion optimization.

**Styling Approach**: CSS custom properties (CSS variables) for theming with a consistent design system.
- Color palette: Gold (#D4AF37), black (#0A0A0A), and white (#FFFFFF) for premium branding
- Smooth transitions using cubic-bezier easing functions
- Mobile-first responsive design principles

**Key Components**:
1. **Sticky Navigation Bar** - Fixed header with scroll-based styling changes and mobile hamburger menu
2. **Hero Section** - Full-screen landing area with call-to-action buttons
3. **Modular Sections** - About, Services, Pricing, Portfolio, and Contact sections
4. **Interactive Elements** - FAQ accordion functionality and testimonial carousel/slider
5. **Scroll Animations** - Smooth scrolling behavior and scroll-triggered navbar styling

### Client-Side Interactivity

**Navigation System**: 
- Mobile-responsive toggle menu with JavaScript event listeners
- Auto-close menu on link click for better UX
- Scroll-based navbar styling (adds 'scrolled' class when scrollY > 50px)

**Interactive Components**:
- **FAQ Accordion**: Single-item expansion with click handlers that collapse other items (10 FAQ items covering delivery time, revisions, client requirements, mobile responsiveness, content updates, hosting, features, SEO, payments, and refunds)
- **Testimonial Carousel**: Fully implemented dot-based navigation system with prev/next controls and auto-rotate (4 testimonials from fitness coach, model, makeup artist, and yoga instructor)

**Event Handling**: DOMContentLoaded wrapper ensures all DOM elements are available before JavaScript execution.

### Performance Optimizations

**No Backend Requirement**: Static site design means instant page loads and simple hosting on any CDN or static host.

**Asset Strategy**: Minimal external dependencies reduce network requests and improve Time to Interactive (TTI).

**CSS Transitions**: Hardware-accelerated CSS transitions instead of JavaScript animations for smoother performance.

## External Dependencies

**None** - This is a completely self-contained static website with no external dependencies, APIs, or third-party services.

**Hosting Requirements**: Can be deployed to any static hosting service (Netlify, Vercel, GitHub Pages, AWS S3, etc.).

**Browser Requirements**: Modern browsers with CSS Grid, Flexbox, and ES6 JavaScript support.

**Future Considerations**: The architecture intentionally avoids contact forms and booking systems to maintain simplicity. If client communication becomes necessary, integration with third-party form services (Formspree, Netlify Forms) or email services could be added without requiring a backend.