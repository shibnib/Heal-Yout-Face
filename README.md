# HEALYOURFACE.ORG

**Radically compassionate, whole-human recovery.**

> Preservation over provenance.

---

## About

Heal Your Face is building an inclusive, evidence-informed recovery model that treats people like priceless art. We're creating a space for whole-human healing that centers radical compassion, local preservation, and community care.

**Location**: Marathon, TX  
**Status**: Launching soon  
**Mission**: Radically compassionate, whole-human recovery

---

## Features

- 🎨 **Modern, accessible UI** with dark mode aesthetic
- 📸 **Image carousel** showcasing campus and facilities
- 💝 **Donate integration** via Stripe
- 📧 **Email capture** for early access notifications (Formspree or mailto: fallback)
- ♿ **Accessible** with ARIA labels, keyboard navigation, and semantic HTML
- 📱 **Fully responsive** with mobile-first design and safe area insets
- ⚡ **Performance optimized** with inline CSS/JS and zero dependencies

---

## Design & Deploy

### Design System

This project follows the **HYF UI Style Guide** for consistent design, interaction patterns, and engineering practices.

📖 **[Read the full Style Guide →](STYLEGUIDE.md)**

Key highlights:
- **Typography**: Inter font family with defined hierarchy
- **Color palette**: Dark background with cyan/mint accents and high-contrast donate buttons
- **Components**: Buttons, cards, carousel, forms, and toast notifications
- **Accessibility**: ARIA labels, keyboard navigation, and focus management

### Deployment Guide

Complete instructions for local testing, Vercel deployment, and post-launch verification.

🚀 **[Read the Deployment Guide →](DEPLOYMENT.md)**

#### Quick Deploy to Vercel

1. **Import to Vercel**:
   - Go to https://vercel.com/import
   - Connect GitHub and select `shibnib/Heal-Yout-Face`
   - Click "Import"

2. **Configure**:
   - **Framework Preset**: Other (static site)
   - **Root Directory**: `/` (repo root)
   - **Build Command**: Leave empty
   - **Output Directory**: Leave empty or set to `.`

3. **Deploy**: Click "Deploy" and wait 30-60 seconds

4. **Verify**: 
   - Visit the live URL (e.g., `heal-yout-face.vercel.app`)
   - Test donate buttons, carousel, and form submission
   - Check browser console for errors
   - Run Lighthouse audit (aim for 90+ scores)

**Analytics**: If using Vercel Analytics, check Network tab for `/_vercel/insights/script.js` to confirm tracking.

**Troubleshooting**: See [DEPLOYMENT.md](DEPLOYMENT.md) for edge cases, platform differences (Netlify/Cloudflare), and verification steps.

---

## Local Development

### Option 1: Using npx serve

```bash
npx serve .
```

Visit http://localhost:3000

### Option 2: Using Python

```bash
python -m http.server 8000
```

Visit http://localhost:8000

### Testing Checklist

- [ ] Site loads without errors (check browser console)
- [ ] Carousel displays all 6 images and auto-advances every 6 seconds
- [ ] Prev/next buttons and dots navigation work
- [ ] All 3 donate buttons link to Stripe
- [ ] "Get Notified" form submits (Formspree) or opens mailto:
- [ ] "Email Us" and "Copy Email" buttons work
- [ ] Footer displays current year
- [ ] Responsive at 375px, 768px, and 1200px+ widths
- [ ] Keyboard navigation works (tab through all interactive elements)

---

## Configuration

All configuration is in `index.html`:

### Donation Link (Line 135)
```javascript
const STRIPE_DONATE_URL = 'https://buy.stripe.com/8x28wP3Fs1JL4KT4SM0kE00';
```

### Carousel Images (Lines 138-145)
```javascript
const IMAGES = [
  {src:'https://i.imgur.com/dHE4SWp.jpg', alt:'Campus – image 1'},
  {src:'https://i.imgur.com/qQU1PW6.jpg', alt:'Campus – image 2'},
  // ... add more images
];
```

### Email Notifications (Line 190)
```javascript
const FORMSPREE_ENDPOINT = ''; // Add your Formspree endpoint or leave empty for mailto: fallback
```

### Contact Email
Update `hadenshibley@gmail.com` throughout the file if needed (appears in multiple places).

---

## Tech Stack

- **HTML5**: Semantic markup with ARIA accessibility
- **CSS3**: Custom properties, gradients, flexbox, grid
- **Vanilla JavaScript**: No frameworks or libraries
- **Fonts**: Inter via Google Fonts
- **Hosting**: Vercel (recommended), compatible with Netlify and Cloudflare Pages

---

## Repository Structure

```
Heal-Yout-Face/
├── index.html          # Main site (all CSS/JS inline)
├── STYLEGUIDE.md       # HYF UI Style Guide
├── DEPLOYMENT.md       # Deployment instructions
├── README.md           # This file
├── public/             # Static assets
│   └── images/         # (optional) self-hosted images
└── .github/            # GitHub Actions workflows
```

---

## Contributing

This is a personal project for HEALYOURFACE.ORG. For partnerships or inquiries:

📧 **Email**: hadenshibley@gmail.com

---

## License

All rights reserved © HEALYOURFACE.ORG

---

## Acknowledgments

Built with care in **Marathon, TX** 🌵

**Tagline**: Preservation over provenance  
**Mission**: Radically compassionate, whole-human recovery
