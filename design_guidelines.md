# Design Guidelines: Smart Movie Recommendation System

## Design Approach
**Reference-Based Approach** inspired by Netflix, IMDb, and Letterboxd aesthetics
- Cinematic, content-forward design that celebrates film
- Card-based layouts showcasing movie posters prominently
- Dark, immersive interface (though no colors specified per guidelines)
- Focus on visual hierarchy and smooth browsing experience

## Layout System
**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24
- Consistent padding: p-4/p-6 for cards, p-8/p-12 for sections
- Grid gaps: gap-4 for tight grids, gap-6/gap-8 for feature displays

## Typography Hierarchy
**Font Families:** (via Google Fonts CDN)
- Primary: Inter (UI, body text, labels)
- Display: Bebas Neue or Oswald (movie titles, hero headlines)

**Type Scale:**
- Hero Headlines: text-6xl/text-7xl, font-bold, display font
- Movie Titles: text-xl/text-2xl, font-semibold
- Section Headers: text-3xl/text-4xl, font-bold
- Body/Descriptions: text-base/text-lg, font-normal
- Metadata (year, rating, genre): text-sm, font-medium
- Labels: text-xs, uppercase, tracking-wide

## Page Structure

### Hero Section (80vh)
**Large hero image:** Rotating featured movie backdrop with gradient overlay
- Full-width cinematic banner showcasing trending/featured film
- Search bar prominently positioned center, max-w-2xl with rounded-full styling
- Search input: h-16, text-lg with icon (Heroicons magnifying glass)
- Blur backdrop for overlay content using backdrop-blur-lg
- Supporting text: "Discover your next favorite film" (text-xl)

### Search Results Section
**Dynamic grid layout:**
- Desktop: grid-cols-5 (5 columns for movie posters)
- Tablet: grid-cols-3
- Mobile: grid-cols-2
- Movie cards with poster images in 2:3 aspect ratio
- Hover state: scale-105 transform with smooth transition
- Each card shows: poster, title overlay on hover, rating badge (top-right)

### Movie Detail View (Modal/Dedicated Page)
**Two-column layout on desktop:**
- Left: Large poster image (sticky positioning)
- Right: Comprehensive details
  - Title (display font, text-4xl)
  - Metadata row: Year | Runtime | Rating badge
  - Genre pills (rounded-full badges)
  - Plot synopsis (max-w-prose)
  - Cast grid (4 columns, circular avatars with names)
  - Director/Crew info

### Recommendations Section
**"You Might Also Like" carousel:**
- Horizontal scrollable grid (overflow-x-auto, snap-x)
- 4-6 movie cards visible at once (desktop)
- Arrow navigation buttons on hover
- Cards slightly smaller than search results

### Watchlist Section
**Personal collection display:**
- Grid similar to search results but with removal option
- Empty state: Centered message with CTA to browse
- "Add to Watchlist" button: Prominent on detail view, subtle icon on cards

## Component Library

### Navigation Bar
- Sticky header (sticky top-0, z-50)
- Logo/brand left, search icon, watchlist icon (with count badge), user menu right
- Height: h-16 to h-20
- Transparent initially, solid on scroll (with backdrop-blur)

### Search Component
- Autocomplete dropdown with movie suggestions
- Shows mini-poster thumbnail + title + year in dropdown
- Max 8 suggestions visible
- Keyboard navigation support (visual focus states)

### Movie Card
- Container: rounded-lg overflow-hidden
- Poster: Full-width image, object-cover
- Rating badge: Absolute positioned top-right with backdrop-blur
- Watchlist heart icon: Absolute top-left
- Hover overlay: Gradient bottom with title, brief info

### Rating Badge
- Circular or pill-shaped indicator
- Icon from Heroicons (star-solid)
- Format: "8.5/10" or just "8.5"

### Genre Pills
- Rounded-full, px-4 py-1
- text-xs, tracking-wide
- Inline-flex with gap-2 wrapping

### CTA Buttons
- Primary (Add to Watchlist): px-8 py-3, rounded-lg, font-semibold
- Secondary (View Details): px-6 py-2, border variant
- On hero image: backdrop-blur-md background

### Footer
- Multi-column layout (4 columns desktop, stack mobile)
- Sections: About, Browse (Genres), Support, Social Links
- TMDb API attribution (if using their data)
- Newsletter signup (single-line input + button)

## Images

### Hero Image
**Large cinematic backdrop** of a featured/trending movie (1920x800px minimum)
- Positioned: Top of homepage, full-width
- Gradient overlay: Bottom-to-top fade for text readability
- Rotates between 3-5 featured films

### Movie Posters
**Primary visual content throughout:**
- Standard aspect ratio: 2:3 (portrait)
- High-quality images from movie database API
- Lazy loading for performance
- Placeholder: Subtle skeleton loader with film reel icon

### Cast Photos
- Circular avatars (w-20 h-20)
- Displayed in detail view cast section
- Fallback: Initials on solid background

## Icons
**Heroicons (CDN):** Use outline style primarily, solid for filled states
- Magnifying glass (search)
- Heart (watchlist)
- Star (ratings)
- Play (trailers if implemented)
- Plus/Check (add/added to watchlist)
- Arrow-right/left (carousel navigation)

## Interaction Patterns
- Minimal animations: focus on smooth transitions (transition-all duration-300)
- Card hover: Subtle scale and shadow increase
- Search: Auto-focus on page load, clear button appears when typing
- Infinite scroll or "Load More" for search results
- Skeleton loaders during API fetches

## Accessibility
- Semantic HTML throughout
- Alt text for all movie posters
- ARIA labels for icon-only buttons
- Keyboard navigation for search and carousels
- Focus indicators on all interactive elements
- Screen reader announcements for dynamic content