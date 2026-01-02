# Design Guidelines: Granite Monuments E-commerce Site

## Design Approach
**Reference-Based Approach**: Drawing inspiration from traditional Russian e-commerce sites with emphasis on product catalog functionality. The design should match the original dvor-granita.ru aesthetic - clean, professional, and focused on showcasing granite monuments and construction materials.

## Core Design Elements

### A. Color Palette
**Light Mode:**
- Primary: 210 15% 25% (Dark blue-gray for headers and navigation)
- Background: 0 0% 98% (Off-white background)
- Card backgrounds: 0 0% 100% (Pure white)
- Text: 0 0% 15% (Dark gray for body text)
- Success/Available: 120 45% 35% (Green for "В наличии" status)
- Price text: 0 75% 45% (Red accent for pricing)

**Dark Mode:**
- Primary: 210 15% 75% (Light blue-gray)
- Background: 210 15% 12% (Dark blue-gray)
- Card backgrounds: 210 15% 18% (Slightly lighter dark)
- Text: 0 0% 85% (Light gray)

### B. Typography
- **Primary Font**: System fonts (Arial, sans-serif) for authentic Russian site feel
- **Headers**: Bold, 24px-32px for category titles
- **Product Names**: Semi-bold, 16px-18px
- **Prices**: Bold, 18px-20px in accent color
- **Body Text**: Regular, 14px-16px

### C. Layout System
**Tailwind Spacing**: Use units of 2, 4, 6, and 8 (p-2, m-4, gap-6, h-8)
- Consistent 6-unit spacing between sections
- 4-unit padding for cards
- 2-unit spacing for small elements

### D. Component Library

**Product Cards:**
- White background with subtle shadow
- Product image at top (square aspect ratio)
- Status indicator with green dot and "В наличии" text
- Product name in semi-bold
- Price in red, right-aligned
- "В каталог" button in primary color

**Navigation:**
- Horizontal category navigation
- Simple text links with hover effects
- Breadcrumb navigation for product pages

**Category Sections:**
- Clear section headers (Вертикальные, Горизонтальные, etc.)
- Grid layout: 4 products per row on desktop, responsive
- Consistent spacing and alignment

**Admin Panel:**
- Clean sidebar navigation
- Form components with proper validation styling
- Data tables for product management
- Upload areas for product images

### E. Visual Hierarchy
- Category headings use larger font sizes and bold weight
- Product prices emphasized with color and bold weight
- Status indicators prominently displayed
- Clear separation between sections

## Images
The site features extensive product photography:
- **Product Images**: Square format (300x300px minimum) showing granite monuments and paving stones
- **Status Icons**: Small green indicator icons for availability
- **No Hero Image**: The homepage focuses on product categories immediately
- All images should maintain consistent lighting and background (preferably white/neutral)

## SEO Considerations
- Semantic HTML structure with proper heading hierarchy
- Meta descriptions for each product and category
- Alt text for all product images
- Russian language optimization with proper charset and language declarations
- Structured data for products and prices

## Responsive Behavior
- Desktop: 4-column product grid
- Tablet: 2-column grid
- Mobile: Single column with full-width cards
- Navigation collapses to hamburger menu on mobile

## Admin Panel Specific Design
- Clean, functional interface prioritizing efficiency
- Form layouts with proper spacing and validation feedback
- Image upload with drag-and-drop functionality
- Data tables with sorting and filtering capabilities
- Consistent with main site color scheme but optimized for productivity

The overall aesthetic should feel trustworthy and professional, appropriate for a business dealing with memorial products while maintaining the authentic Russian e-commerce site appearance.