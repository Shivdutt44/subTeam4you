# Business Automation Section for Shopify

A modern, responsive Shopify section that showcases your business automation capabilities with three beautifully designed cards highlighting different aspects of your services.

## Features

- **Three Card Layout**: Social media marketing, shipping automation, and workflow automation
- **Responsive Design**: Perfect display on all devices (desktop, tablet, mobile)
- **Customizable Content**: All text and icons can be customized through Shopify admin
- **Modern Design**: Gradient backgrounds, smooth animations, and modern typography
- **Accessibility**: Supports reduced motion preferences and high contrast modes
- **SEO Optimized**: Semantic HTML structure for better search engine visibility

## Installation

### Step 1: Upload Files

1. **Upload the section file**:
   - Copy `sections/business-automation.liquid` to your theme's `sections/` directory

2. **Upload the CSS file**:
   - Copy `assets/business-automation.css` to your theme's `assets/` directory

### Step 2: Add Section to Your Theme

1. Go to your Shopify admin panel
2. Navigate to **Online Store > Themes**
3. Click **Customize** on your active theme
4. In the theme editor, click **Add section**
5. Select **Business Automation** from the list
6. Position the section where you want it to appear

### Step 3: Customize Content

In the theme customizer, you can modify:

#### Card 1 - Social Media
- Title (default: "Social media marketing, at your own pace.")
- Description
- Signature (default: "Kit")
- Custom icon (optional)

#### Card 2 - Shipping
- Title (default: "From your shop to your customers' hands, faster.")
- Description
- Custom icon (optional)

#### Card 3 - Automation
- Title (default: "Your next step? Automating your next steps.")
- Description  
- Custom icon (optional)

#### Section Settings
- Top padding (0-100px)
- Bottom padding (0-100px)

## Customization Options

### Colors
The section uses three main color schemes:
- **Blue Card**: Light blue gradient (#9dd3d0 to #7bc4c1)
- **Orange Card**: Coral gradient (#f4a688 to #e6956e)
- **Yellow Card**: Golden gradient (#f7d794 to #f0c674)

To modify colors, edit the CSS variables in `assets/business-automation.css`:

```css
.card-blue {
  background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
}
```

### Typography
The section uses system fonts for optimal performance:
- Font family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif
- Card titles: 2.2rem (responsive down to 1.6rem on mobile)
- Descriptions: 1rem (responsive down to 0.9rem on mobile)

### Icons
Each card supports custom icons through the theme customizer:
1. In the section settings, find the "Card X Icon" option
2. Upload your custom icon image
3. Recommended size: 48x48px for best quality

### Background
The section features a dark teal gradient background:
- Primary: #2c5f5d
- Secondary: #1a4846

## Responsive Behavior

- **Desktop (1024px+)**: Three cards in a row
- **Tablet (768px-1024px)**: Single column layout with centered cards
- **Mobile (below 768px)**: Optimized single column with reduced padding and font sizes

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+ (with graceful degradation)

## Performance

- **CSS**: Optimized for fast loading with minimal file size
- **Animations**: GPU-accelerated transforms for smooth performance
- **Images**: Lazy loading compatible
- **Accessibility**: Respects user motion preferences

## Troubleshooting

### Section Not Appearing
1. Ensure both files are uploaded to correct directories
2. Check that the CSS file name matches in the liquid file
3. Refresh your theme customizer

### Styling Issues
1. Clear browser cache
2. Check for CSS conflicts with your theme
3. Ensure the CSS file is loading properly

### Mobile Display Problems
1. Test on actual devices, not just browser resize
2. Check for conflicting mobile styles in your theme
3. Verify viewport meta tag is present in your theme

## Support

For customization help or bug reports, please check:
1. Shopify's theme documentation
2. Your theme developer's support resources
3. Shopify Community forums

## License

This section is provided as-is for use in Shopify themes. Modify as needed for your specific requirements.

---

**Created for subTeam4you** - Automating your business success, one section at a time.