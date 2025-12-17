# Sharp Cuts Barber Landing Page

A modern, responsive landing page for Sharp Cuts barbershop - a premium barbering service in Australia. Built with pure HTML, CSS, and JavaScript, featuring a dark theme design with smooth animations and a professional aesthetic.

## 🎨 Features

- **Fully Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Dark Theme UI** - Modern dark color scheme with red accent colors
- **Smooth Animations** - CSS animations and transitions for enhanced user experience
- **SEO Friendly** - Semantic HTML structure
- **Fast Loading** - Single HTML file with embedded CSS, no external dependencies except Font Awesome
- **Interactive Elements** - Hover effects, smooth scrolling navigation
- **Video Integration** - Embedded YouTube video showcase

## 📋 Sections

The landing page includes the following sections:

1. **Navigation Bar** - Fixed header with smooth scroll navigation
2. **Hero Section** - Eye-catching banner with CTA button and floating badge
3. **Services Section** - Grid layout showcasing 6 main services:
   - Haircuts
   - Beard Grooming
   - Hot Shave
   - Hair Treatment
   - Styling
   - Kids Cuts
4. **About Section** - "Why Choose Us" with feature list
5. **Testimonials** - Customer reviews and ratings
6. **Call-to-Action Section** - Prominent booking section
7. **Trust & Urgency Section** - Social proof (client count, experience, etc.)
8. **Video Section** - Embedded YouTube video
9. **Pricing Section** - Three pricing tiers with featured package
10. **Contact Section** - Location, phone, and email information
11. **Footer** - Social media links and copyright

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for Font Awesome CDN and external images)

### Installation

1. Clone or download this repository
2. Open `Sharp Cuts Barber Landing Page.html` in your web browser
3. That's it! The page is ready to use.

### Local Development

Simply open the HTML file in any text editor to make changes, then refresh your browser to see updates.

## 🎨 Customization

### Colors

The color scheme can be customized by modifying the CSS variables in the `:root` selector:

```css
:root {
    --dark-bg: #1a1a1a;
    --dark-surface: #2d2d2d;
    --light-text: #f5f5f5;
    --accent: #c41e3a;           /* Main brand color */
    --accent-light: #e63946;     /* Lighter accent */
    --gray: #808080;
    --transition: 0.3s ease;
}
```

### Content Updates

- **Business Information**: Update contact details in the Contact Section
- **Services**: Modify service cards in the Services Section
- **Pricing**: Adjust pricing and packages in the Pricing Section
- **Images**: Replace image URLs with your own hosted images
- **Video**: Update the YouTube video ID in the Video Section iframe `src`

### Video Integration

To change the embedded video:

1. Go to your YouTube video
2. Click "Share" → "Embed"
3. Copy the video ID from the embed URL (the part after `/embed/`)
4. Replace the video ID in the iframe `src` attribute:
   ```html
   <iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID" ...>
   ```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, flexbox, grid, animations
- **Font Awesome 6.4.0** - Icons (via CDN)
- **Vanilla JavaScript** - No frameworks required

## 📝 File Structure

```
SHARP-CUTS-REPO/
│
├── Sharp Cuts Barber Landing Page.html  # Main HTML file
└── README.md                            # This file
```

## 🎯 Key Features Explained

### Responsive Design
- Uses CSS Grid and Flexbox for flexible layouts
- Media queries for mobile optimization
- Responsive video container (16:9 aspect ratio)

### Animations
- Slide-in animations for various sections
- Hover effects on interactive elements
- Floating badge animation
- Smooth scroll behavior

### Performance
- Single HTML file - no external CSS files
- Embedded styles for faster loading
- Lazy loading on video iframe
- Optimized images via external CDN

## 📞 Contact Information (Template)

The contact section includes placeholder information that should be updated:

- **Location**: 123 Barber Street, Melbourne, VIC 3000, Australia
- **Phone**: (03) 1234 5678
- **Email**: hello@sharpcuts.com.au
- **Hours**: Mon-Sat: 9AM - 6PM, Sun: 10AM - 4PM

## 🔧 Future Enhancements

Potential improvements for future versions:

- Booking form integration
- Online payment system
- Calendar/availability widget
- Image gallery/portfolio section
- Blog/news section
- Multi-language support
- Analytics integration
- Performance optimization (image optimization, minification)

## 📄 License

This project is open source and available for personal and commercial use.

## 👤 Author

Created as a professional landing page template for barbershop businesses.

## 🙏 Acknowledgments

- Font Awesome for icons
- Freepik for stock images (update with your own images)
- YouTube for video hosting

---

**Note**: Remember to replace all placeholder content (images, contact information, video) with your actual business details before publishing.
