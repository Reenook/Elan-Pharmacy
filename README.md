# Elan-Pharmacy Shopify Theme

A custom Shopify theme for Elan-Pharmacy, built on the Horizon theme (v3.0.0). This theme features specialized sections for pharmacy services, health consultations, product categorization, and customer engagement tools.

## Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Directory Guide](#directory-guide)
- [Key Features](#key-features)
- [Development Setup](#development-setup)
- [Asset Management](#asset-management)
- [Sections & Templates](#sections--templates)
- [Customization Guide](#customization-guide)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Project Overview

Elan-Pharmacy is a specialized Shopify theme designed for an online pharmacy and wellness store. It includes:

- **Product Categories**: Hairloss treatments, skincare products, weight loss supplements, and general supplements
- **Customer Services**: Booking system, pharmacist consultations, and customer dashboard
- **Content Management**: Featured blog posts, FAQs, testimonials, and promotions
- **Customer Engagement**: Email signups, product recommendations, and predictive search
- **Accessibility**: Full theme customization through Shopify admin

### Target Audience

- Pharmacy customers seeking hairloss solutions, skincare products, and supplements
- Users booking consultations with pharmacists
- Existing customers managing their account and orders

## Technology Stack

- **Base Framework**: Shopify Liquid (Horizon theme v3.0.0)
- **JavaScript**: ES2020 with strict type checking
- **CSS**: SCSS/CSS with responsive utilities
- **Type Safety**: JSDoc with TypeScript-like checking enabled
- **Version Control**: Git

### JavaScript Configuration

The theme uses strict JavaScript standards:
- **Target**: ES2020
- **Type Checking**: Full (`noImplicitAny`, `strictNullChecks`, `noUncheckedIndexedAccess`)
- **Module Paths**: `@theme/*` aliases available for imports

## Project Structure

```
Elan-Pharmacy/
├── assets/           # JavaScript, CSS, and static assets
├── blocks/           # Reusable block components for sections
├── config/           # Theme configuration and settings
├── layout/           # Theme layout files (main template structure)
├── locales/          # Internationalization and language files
├── sections/         # Liquid sections (customizable components)
├── snippets/         # Reusable Liquid components
├── templates/        # Page templates (JSON-based)
└── .git/             # Version control
```

## Directory Guide

### `/assets`

Contains all frontend assets: JavaScript, CSS, and images.

**Key Files:**
- `theme.liquid` imports and loads all assets
- `global.d.ts` - TypeScript type definitions
- `jsconfig.json` - JavaScript compiler configuration
- `critical.js` - Critical path JavaScript
- `base.css`, `responsive.css`, `dashboard.css` - Core stylesheets

**JavaScript Modules:**

| File | Purpose |
|------|---------|
| `header.js`, `custom-header.js` | Header navigation and menu logic |
| `cart-*.js` | Shopping cart functionality |
| `product-*.js` | Product page features and interactions |
| `predictive-search.js` | Real-time search suggestions |
| `media-gallery.js` | Product image/video display |
| `facets.js` | Collection filtering and sorting |
| `disclosure-custom.js`, `dialog.js` | Modal and disclosure components |
| `account-login-actions.js` | Customer authentication |
| `performance.js` | Performance monitoring and optimization |
| `view-transitions.js` | Smooth page transitions |

**Specialized Scripts:**
- `booking-widget.js` - Consultation booking integration
- `qr-code-*.js` - QR code generation and display
- `email-signup.js` - Newsletter signup handling
- `gift-card-*.js` - Gift card functionality
- `product-recommendations.js` - Personalized product suggestions
- `testimonials.js` - Customer testimonial display
- `localization.js` - Multi-language support

### `/blocks`

Reusable Liquid block components that can be added to sections.

**Common Blocks:**
- `_accordion-row.liquid` - Expandable accordion items
- `_blog-post-*.liquid` - Blog post card variations
- `_collection-*.liquid` - Collection display options
- `_content.liquid` - Generic content blocks

### `/config`

Theme configuration and settings.

**Files:**
- `settings_schema.json` - Defines all customizable theme settings
- `settings_data.json` - Stores current setting values

**Customizable Settings Include:**
- Logo and favicon configuration
- Color schemes and typography
- Header and navigation settings
- Footer configuration
- Social media links
- Analytics integration

### `/layout`

Main layout template files used by all pages.

**Files:**
- `theme.liquid` - Main layout wrapper (imports CSS, JS, and liquid snippets)
- `password.liquid` - Password-protected store page

### `/sections`

Customizable Liquid sections that store owners can add/modify in the Shopify admin.

**Category Sections:**
- `header.liquid`, `custom-header.liquid` - Header components
- `footer.liquid`, `custom-footer.liquid` - Footer components
- `hero.liquid`, `promise-hero.liquid` - Hero banners

**Product Sections:**
- `featured-product.liquid` - Showcase single products
- `product-slider-pro.liquid` - Product carousel
- `product-list.liquid` - Product grid display
- `product-recommendations.liquid` - AI-powered recommendations

**Collection Sections:**
- `collection-list.liquid` - Display multiple collections
- `collection-hover-grid.liquid` - Grid with hover effects
- `collection-links.liquid` - Navigation to specific collections

**Custom Elan Sections:**
- `consultation-custom.liquid` - Consultation booking interface
- `customer-dashboard.liquid` - User account dashboard
- `pharmacist-commitment.liquid` - Brand commitment messaging
- `booking-widget.liquid` - Appointment scheduling
- `hairloss-form.liquid` - Hair loss consultation form
- `skincareform.liquid` - Skincare assessment form
- `custom-login-page.liquid` - Custom authentication

**Content Sections:**
- `featured-blog-posts.liquid`, `custom-blog-posts.liquid` - Blog display
- `custom-faq.liquid`, `custom-faq-accordion.liquid` - FAQ display
- `testimonial.liquid` - Customer testimonials
- `icon-cards-*.liquid` - Icon/text card layouts
- `icon-cards-2.liquid`, `info-cards.liquid` - Information cards
- `marquee.liquid` - Scrolling text/announcements

**Utility Sections:**
- `divider.liquid` - Visual separator
- `custom-email-signup.liquid` - Newsletter signup
- `media-with-content.liquid` - Image + text layouts
- `image-with-text.liquid` - Flexible image/text blocks
- `custom-liquid.liquid` - Custom HTML/Liquid injection
- `search-header.liquid` - Search interface
- `predictive-search.liquid`, `predictive-search-empty.liquid` - Search suggestions
- `slideshow.liquid` - Image carousel

### `/templates`

JSON-based template definitions for different page types.

**Product Templates:**
- `product.json` - Default product page
- `product.hairloss.json` - Hairloss product page
- `product.skincare.json` - Skincare product page
- `product.weightloss.json` - Weightloss product page

**Collection Templates:**
- `collection.json` - Default collection page
- `collection.hairloss.json` - Hairloss products collection
- `collection.skincare.json` - Skincare products collection
- `collection.supplements.json` - Supplements collection
- `collection.weightloss.json` - Weight loss products collection

**Page Templates:**
- `page.json` - Default page
- `page.about-us-page.json` - About page
- `page.contact.json` - Contact page
- `page.consultancy-page.json` - Consultation booking page
- `page.dashboard.json` - Customer dashboard
- `page.faqs.json` - FAQ page
- `page.booking.json` - Appointment booking
- `page.hairloss-form.json` - Hair loss assessment
- `page.skincare-form.json` - Skincare assessment
- `page.thank-you.json` - Confirmation page

**System Templates:**
- `404.json` - Not found page
- `article.json` - Blog post page
- `blog.json` - Blog listing page
- `cart.json` - Shopping cart
- `gift_card.liquid` - Gift card redemption
- `index.json` - Homepage
- `list-collections.json` - Collections directory
- `search.json` - Search results page
- `password.json` - Password protection page

### `/snippets`

Reusable Liquid components called throughout templates.

**Common Snippets:**
- Component snippets for building page sections
- Utility snippets for common functionality
- Icon and SVG snippets
- Localization helpers

### `/locales`

Internationalization and translation files for multi-language support.

## Key Features

### 1. **Specialized Product Categories**
- Dedicated sections for hairloss, skincare, supplements, and weight loss
- Category-specific product pages and collection layouts
- Tailored product recommendations per category

### 2. **Consultation & Booking System**
- Customer booking widget for consultation appointments
- Pharmacist consultation forms
- Hair loss and skincare assessment forms
- Customer thank-you page after booking

### 3. **Customer Account Management**
- Custom customer dashboard (`customer-dashboard.liquid`)
- Account login and authentication
- Order history viewing
- Personalized product recommendations

### 4. **Content & Community**
- Featured blog posts section
- Customer testimonials display
- FAQ accordion sections
- Pharmacist commitment messaging

### 5. **Search & Discovery**
- Predictive search with auto-suggestions
- Collection filtering (facets)
- Product recommendations engine
- Advanced search results page

### 6. **Engagement Tools**
- Email newsletter signup
- Announcement bar
- QR code generation and display
- Social media integration
- Recently viewed products

### 7. **Shopping Experience**
- Advanced cart with drawer functionality
- Cart notes and custom properties
- Quick-add to cart from listings
- Inventory management display
- Gift card support

## Development Setup

### Prerequisites
- Shopify theme development knowledge
- Liquid templating language familiarity
- Git version control
- Text editor or IDE (VS Code recommended)

### Local Development

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd Elan-Pharmacy
   ```

2. **Connect to Shopify Development Store**
   ```bash
   shopify theme dev
   ```
   This starts a live preview and syncs changes automatically.

3. **View Theme**
   - The command will provide a preview URL
   - Open in browser to see real-time changes

### Making Changes

- **Template Changes**: Edit `.json` template files in `/templates`
- **Section Changes**: Edit `.liquid` files in `/sections`
- **Styling**: Add/modify CSS in `/assets/*.css`
- **JavaScript**: Update scripts in `/assets/*.js`
- **Translations**: Update text in `/locales` files

### Testing Changes

1. Use the Shopify preview URL for real-time testing
2. Test across different browsers and devices
3. Use Chrome DevTools for debugging
4. Check the browser console for JavaScript errors

## Asset Management

### CSS Architecture

- `critical.js` - Critical rendering path
- `base.css` - Global styles and resets
- `responsive.css` - Responsive utilities
- `dashboard.css` - Customer dashboard specific styles
- `template-giftcard.css` - Gift card page styles
- `overflow-list.css` - Overflow handling utilities
- `testimonial.css` - Testimonial component styles

### JavaScript Organization

**By Feature:**
- **Cart**: `cart-*.js` modules
- **Products**: `product-*.js` modules
- **Navigation**: `header.js`, `header-menu.js`, `header-drawer.js`
- **Search**: `predictive-search.js`, `facets.js`
- **UI Components**: `dialog.js`, `disclosure-custom.js`, `popover-polyfill.js`

**By Functionality:**
- **Performance**: `performance.js` - Monitoring and optimization
- **Utilities**: `utilities.js` - Common helper functions
- **Localization**: `localization.js` - Language/region handling
- **Events**: `events.js` - Event handling system
- **Focus Management**: `focus.js` - Accessibility focus handling
- **Scroll Effects**: `scrolling.js`, `sticky-header.js`, `floating-panel.js`

### Type Definitions

The `global.d.ts` file contains TypeScript-like type definitions for:
- Global JavaScript functions
- Custom data structures
- API interfaces
- Library types

## Sections & Templates

### Understanding Sections vs Templates

**Sections** (`.liquid` in `/sections`):
- Reusable components that can be added to multiple pages
- Customizable through Shopify admin
- Can accept configuration settings
- Used in theme blocks

**Templates** (`.json` in `/templates`):
- Define the layout of specific page types
- Control which sections appear on which pages
- Store section configuration for that page type
- One template per unique page layout

### Adding a New Section

1. Create `new-section.liquid` in `/sections`
2. Define section settings and blocks
3. Write Liquid markup
4. Add CSS/JS as needed
5. Reference in template files or enable in admin

### Adding a New Template

1. Create `page.new-page.json` in `/templates`
2. Add sections with desired configuration
3. Link to the template in Shopify admin
4. Customize settings per page

## Customization Guide

### Common Customizations

#### 1. **Change Colors & Branding**
- Edit `config/settings_schema.json` to add color settings
- Reference settings in CSS files
- Update `theme.liquid` to pass settings to CSS

#### 2. **Add New Product Category**
- Create new collection template: `collection.mycategory.json`
- Create product template: `product.mycategory.json`
- Add category-specific sections as needed
- Update navigation in header sections

#### 3. **Customize Forms**
- Modify existing form sections:
  - `hairloss-form.liquid`
  - `skincareform.liquid`
- Add form validation in JavaScript
- Configure webhook for form submissions

#### 4. **Update Header/Footer**
- Edit `custom-header.liquid` and `custom-footer.liquid`
- Modify navigation links
- Update logo and branding
- Adjust colors and spacing

#### 5. **Add New Blog Section**
- Create section in `/sections`
- Use `featured-blog-posts.liquid` as reference
- Configure in template to display posts

#### 6. **Modify Product Display**
- Edit `featured-product.liquid` or create variant
- Adjust image gallery: `media-gallery.js`
- Customize price display: `product-price.js`
- Modify variant picker: `variant-picker.js`

### Code Organization Standards

**JavaScript Files:**
```javascript
/**
 * Module Description
 * @param {type} paramName - Description
 * @returns {type} Return value description
 */

// Use strict mode
'use strict';

// Define exports
export function myFunction() {
  // Implementation
}
```

**Liquid Sections:**
```liquid
{% comment %} Description of section {% endcomment %}

{% schema %}
{
  "name": "Section Name",
  "settings": [
    {
      "type": "text",
      "id": "setting_id",
      "label": "Setting Label"
    }
  ]
}
{% endschema %}
```

**CSS:**
```css
/* Section comment */
.class-name {
  /* Properties follow Shopify conventions */
}

/* Responsive breakpoints */
@media (max-width: 749px) {
  /* Mobile styles */
}
```

## Configuration

### Theme Settings

All customizable settings are defined in `config/settings_schema.json`:

**Logo & Favicon**
- Logo
- Inverse logo (for dark backgrounds)
- Logo height (desktop/mobile)

**Colors**
- Primary colors
- Text colors
- Background colors
- Accent colors

**Typography**
- Font families
- Font sizes
- Line heights

**Header**
- Navigation style
- Menu configuration
- Announcement bar settings

**Footer**
- Links and columns
- Social media icons
- Newsletter signup

**Product Display**
- Image gallery settings
- Variant selector style
- Review/rating integration

### Environment Variables

Currently no `.env` file is used. Theme variables are managed through:
- Shopify admin settings
- `settings_data.json` configuration
- Liquid variables in templates

## Best Practices

### Code Quality

1. **JavaScript**
   - Use strict type checking (`noImplicitAny`, `strictNullChecks`)
   - Write JSDoc comments for all functions
   - Avoid global variables
   - Use ES2020 features
   - Perform null/undefined checks

2. **Liquid**
   - Use semantic HTML
   - Follow Shopify naming conventions
   - Keep templates DRY (reuse snippets)
   - Cache expensive queries
   - Use section settings for customization

3. **CSS**
   - Use CSS custom properties for theming
   - Follow mobile-first approach
   - Minimize CSS specificity
   - Use semantic class names
   - Test across breakpoints

### Performance

1. **Image Optimization**
   - Use Shopify's image transform URLs
   - Load responsive images with srcset
   - Lazy-load below-the-fold images
   - Compress images before uploading

2. **JavaScript**
   - Code split by page type
   - Defer non-critical scripts
   - Use event delegation
   - Cache DOM queries
   - Minimize reflows/repaints

3. **CSS**
   - Keep critical CSS minimal
   - Defer non-critical styles
   - Use CSS variables effectively
   - Remove unused styles

### Accessibility

- Use semantic HTML elements
- Include alt text for all images
- Ensure sufficient color contrast
- Support keyboard navigation
- Add ARIA labels where needed
- Test with screen readers

### Version Control

1. **Commit Messages**
   ```
   [feature] Add new section
   [fix] Resolve cart display bug
   [style] Update header styling
   [refactor] Simplify product JS
   ```

2. **Branch Strategy**
   - `main` - Production-ready code
   - `develop` - Development branch
   - `feature/*` - Feature branches
   - `hotfix/*` - Emergency fixes

3. **Code Review**
   - Test changes thoroughly
   - Verify responsive design
   - Check accessibility
   - Review performance impact

## Troubleshooting

### Common Issues

#### 1. **JavaScript Not Loading**
- Check browser console for errors
- Verify theme.liquid includes script
- Ensure file paths are correct in assets
- Check for syntax errors using jsconfig.json

#### 2. **Styles Not Applying**
- Clear browser cache (Ctrl+Shift+Delete)
- Verify CSS file is linked in theme.liquid
- Check CSS specificity issues
- Use browser DevTools to inspect elements

#### 3. **Liquid Errors**
- Check syntax in `.liquid` files
- Verify variable names and filters
- Use Shopify's Liquid documentation
- Test changes in theme preview

#### 4. **Product Not Showing**
- Verify product exists in Shopify admin
- Check product template is selected
- Ensure section is added to template
- Verify product visibility/permissions

#### 5. **Form Not Submitting**
- Check form validation in JavaScript
- Verify webhook configuration
- Check browser console for errors
- Test with different products

### Debug Tools

1. **Shopify Theme Debugger**
   ```
   {% debug %}
   ```
   Print variable values in theme output

2. **Browser DevTools**
   - Console for JavaScript errors
   - Network for asset loading
   - Elements for HTML/CSS inspection
   - Performance for speed analysis

3. **Shopify CLI**
   ```bash
   shopify theme logs
   ```
   View theme error logs

### Getting Help

1. Check Shopify documentation: https://shopify.dev/docs
2. Review theme GitHub issues and discussions
3. Contact Shopify support for account/store issues
4. Consult Liquid documentation for templating questions

## Maintenance

### Regular Tasks

1. **Weekly**
   - Monitor error logs
   - Check customer feedback
   - Test critical features

2. **Monthly**
   - Update content/promotions
   - Review performance metrics
   - Check for deprecated Shopify features

3. **Quarterly**
   - Audit accessibility
   - Review security settings
   - Update dependencies if applicable
   - Performance optimization

### Security

- Keep theme assets secure
- Don't commit sensitive data (passwords, API keys)
- Use environment variables for secrets
- Follow Shopify security best practices
- Keep Shopify apps updated

## Support & Resources

- **Shopify Theme Development**: https://shopify.dev/docs/themes
- **Liquid Documentation**: https://shopify.dev/api/liquid
- **Shopify Admin API**: https://shopify.dev/docs/admin-api
- **Theme Store**: https://themes.shopify.com/

---

**Last Updated**: April 2026
**Theme Version**: 3.0.0 (Horizon)
**Shopify Platform**: Current
