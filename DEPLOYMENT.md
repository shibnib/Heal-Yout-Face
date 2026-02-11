# Deployment Guide

**HEALYOURFACE.ORG** — Deployment Instructions

This guide covers local testing, deployment to Vercel, and post-launch verification for the Heal Your Face static website.

---

## Pre-Deployment Checklist

Before deploying to production, verify:

- [ ] All donation links point to the correct Stripe URL (`STRIPE_DONATE_URL` in `index.html`)
- [ ] Carousel images are loading correctly (check `IMAGES` array in `index.html`)
- [ ] Contact email is correct (`hadenshibley@gmail.com` or updated)
- [ ] Formspree endpoint is configured (optional, falls back to `mailto:` if empty)
- [ ] Copyright year auto-updates via JavaScript
- [ ] All external links use `rel="noopener"` for security
- [ ] HTML validates (use [W3C Validator](https://validator.w3.org/))
- [ ] CSS custom properties are set correctly in `:root`
- [ ] Analytics snippet is present (if using Vercel Analytics)

---

## Local Verification

### Option 1: Using npx serve (Recommended)

```bash
npx serve .
```

- Opens server on http://localhost:3000 by default
- Press `Ctrl+C` to stop
- **Verify**: Site loads, carousel auto-advances, navigation works

### Option 2: Using Python HTTP Server

```bash
python -m http.server 8000
```

- Opens server on http://localhost:8000
- Press `Ctrl+C` to stop
- **Verify**: Site loads, carousel auto-advances, navigation works

### Local Testing Steps

1. **Homepage load**: Confirm page renders without errors (check browser console)
2. **Carousel**: 
   - All 6 images load
   - Auto-advance works (6-second interval)
   - Prev/next buttons work
   - Dots navigation works
   - Pause on hover works
   - Touch swipe works on mobile (if testing on device)
3. **CTAs**: 
   - "Get Notified" form works (falls back to `mailto:` if Formspree not configured)
   - All 3 donate buttons link to Stripe
   - "Email Us" button opens mail client
   - "Copy Email" copies email to clipboard and shows toast
4. **Footer**: Copyright year is current
5. **Responsive**: Test at mobile (375px), tablet (768px), and desktop (1200px+) widths
6. **Accessibility**: Tab through all interactive elements, confirm focus visible

---

## Deploying to Vercel

### Method 1: Web UI (Recommended for first deploy)

1. **Go to Vercel**: https://vercel.com/import
2. **Connect GitHub**: 
   - Sign in with GitHub
   - Authorize Vercel to access `shibnib/Heal-Yout-Face` repository
3. **Import Project**:
   - Select `shibnib/Heal-Yout-Face`
   - Click "Import"
4. **Configure Project**:
   - **Framework Preset**: Other (or leave as detected)
   - **Root Directory**: `/` (repo root)
   - **Build Command**: Leave empty (static site, no build needed)
   - **Output Directory**: Leave empty or set to `.` (serves from root)
5. **Deploy**: Click "Deploy"
6. **Wait**: First deploy takes 30-60 seconds
7. **Success**: You'll get a URL like `heal-yout-face.vercel.app`

### Method 2: Vercel CLI (for subsequent deploys)

```bash
# Install Vercel CLI globally (one-time)
npm install -g vercel

# Deploy from repo root
cd /path/to/Heal-Yout-Face
vercel

# Follow prompts:
# - Link to existing project (if exists) or create new
# - Set root directory to `.`
# - Override build settings? No
```

**Production deploy**:
```bash
vercel --prod
```

### Important: Framework Detection

**This is a static site** (no build system). If Vercel detects a framework:
- Ensure **Build Command** is empty or remove `package.json` if added by mistake
- Ensure **Output Directory** is `.` or empty
- If you later add a build system (e.g., Vite, Parcel):
  - Set **Build Command** to `npm run build`
  - Set **Output Directory** to `dist` or `build` (as appropriate)
  - Update this guide accordingly

---

## Single-Page Application (SPA) Redirects

**Current setup**: This is a static single-page site (`index.html` only).

**If you add client-side routing** in the future (e.g., React Router, Vue Router):
- Create a `vercel.json` in repo root:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

This ensures all routes fallback to `index.html` for SPA navigation.

---

## Platform Differences

### Vercel (Recommended)
- **Pros**: Auto-deploys on push, edge network, analytics built-in, free SSL
- **Cons**: None for static sites
- **Analytics**: Built-in (see below)

### Netlify
- **Pros**: Similar to Vercel, drag-and-drop deploy, form handling
- **Build settings**: 
  - Build command: (leave empty)
  - Publish directory: `.` or `/`
- **SPA redirects**: Create `_redirects` file with `/* /index.html 200`
- **Analytics**: Requires paid plan

### Cloudflare Pages
- **Pros**: Fastest edge network, unlimited bandwidth on free tier
- **Build settings**:
  - Build command: (leave empty)
  - Build output directory: `/`
- **SPA redirects**: Create `_redirects` file (same as Netlify)
- **Analytics**: Requires Cloudflare Web Analytics script (separate from Vercel)

---

## Post-Deploy Verification

### 1. Functionality Check

Visit the live URL and test:
- [ ] Homepage loads without errors
- [ ] Carousel displays all 6 images
- [ ] Carousel auto-advances (wait 6+ seconds)
- [ ] Prev/next buttons work
- [ ] Dots navigation works
- [ ] All 3 donate buttons link to Stripe (`https://buy.stripe.com/...`)
- [ ] "Get Notified" form works (submits to Formspree or opens `mailto:`)
- [ ] "Email Us" opens mail client
- [ ] "Copy Email" copies email and shows toast
- [ ] Footer displays current year
- [ ] No console errors in browser DevTools

### 2. Performance & Lighthouse Audit

Run Lighthouse in Chrome DevTools:
1. Open live site in Chrome
2. Press `F12` (DevTools)
3. Go to "Lighthouse" tab
4. Select:
   - **Categories**: Performance, Accessibility, Best Practices, SEO
   - **Device**: Mobile
5. Click "Analyze page load"

**Target scores**:
- Performance: 90+ (aim for 95+)
- Accessibility: 95+ (aim for 100)
- Best Practices: 95+
- SEO: 90+

**Common issues**:
- Images not optimized → compress images or use WebP
- Missing alt text → add to all `<img>` tags
- Missing meta description → present in `<head>`

### 3. Accessibility Verification

- [ ] **Keyboard navigation**: Tab through all buttons, links, form fields
- [ ] **Focus visible**: Blue outline or visible indicator on focused elements
- [ ] **Screen reader**: Test with NVDA (Windows) or VoiceOver (Mac)
- [ ] **Color contrast**: Use [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
  - Text on background: should be 4.5:1 minimum (AA)
  - Buttons: should be 3:1 minimum
- [ ] **Touch targets**: All buttons at least 44×44px (met by design)

### 4. Mobile Verification

Test on actual devices (or Chrome DevTools device emulation):
- [ ] iPhone (Safari): Carousel, forms, buttons
- [ ] Android (Chrome): Carousel swipe, touch targets
- [ ] Tablet (iPad): Layout scales correctly
- [ ] Test in both portrait and landscape orientations
- [ ] Safe area insets work (no content cut off on notched devices)

### 5. Analytics Verification (Vercel)

**If using Vercel Analytics** (script in `index.html`):

1. **Check script loaded**:
   - Open live site in Chrome
   - Press `F12` → Network tab
   - Filter: `vercel`
   - Look for: `/_vercel/insights/script.js` (status 200)

2. **Check events firing**:
   - In Console tab, type: `window.vaq`
   - Should return an array or function (not `undefined`)

3. **View analytics dashboard**:
   - Go to https://vercel.com/dashboard
   - Select your project
   - Go to "Analytics" tab
   - Wait 5-10 minutes for data to appear
   - Verify page views and Web Vitals data

**Alternative verification**:
- Use browser extension: [Vercel Analytics Debugger](https://vercel.com/docs/analytics/debugging)
- Check Network tab for `/_vercel/insights/view` POST requests

---

## Edge Cases & Troubleshooting

### Issue: Site doesn't load (404 error)
- **Cause**: Incorrect output directory
- **Fix**: In Vercel dashboard, go to Settings → General → Build & Development Settings
  - Set Output Directory to `.` or leave empty
  - Redeploy

### Issue: Images don't load
- **Cause**: Imgur links broken or CORS issue
- **Fix**: 
  - Test each image URL directly in browser
  - Replace broken links in `IMAGES` array (line 138 of `index.html`)
  - Consider self-hosting images in `/public/images/`

### Issue: Carousel doesn't auto-advance
- **Cause**: JavaScript error blocking execution
- **Fix**: Check browser console for errors, verify script runs after DOM loads

### Issue: Donate buttons don't work
- **Cause**: Stripe URL not set or incorrect
- **Fix**: Update `STRIPE_DONATE_URL` on line 135 of `index.html`

### Issue: Email form doesn't submit
- **Cause**: Formspree endpoint not configured
- **Fix**: This is expected behavior — falls back to `mailto:` link
  - To fix: Get Formspree endpoint and update line 190

### Issue: Analytics not tracking
- **Cause**: Script not loaded or blocked by ad blocker
- **Fix**: 
  - Verify script tag is present before `</body>`
  - Test in incognito mode (no ad blockers)
  - Check Vercel dashboard → Settings → Analytics is enabled

### Issue: Mobile layout broken
- **Cause**: Viewport meta tag missing or incorrect
- **Fix**: Verify line 5 of `index.html` has:
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  ```

### Issue: SSL/HTTPS warnings
- **Cause**: Vercel auto-provisions SSL, but can take 1-2 minutes
- **Fix**: Wait 5 minutes after deploy, then clear browser cache and reload

---

## Environment Variables

**Current setup**: No environment variables needed (all config is in `index.html`).

**If you need to add secrets** (e.g., API keys):
1. Go to Vercel dashboard → Settings → Environment Variables
2. Add key-value pairs
3. In code, access via `import.meta.env.VITE_*` (if using Vite) or backend API
4. **Never commit secrets to the repository**

---

## Custom Domain Setup (Optional)

To use a custom domain (e.g., `healyourface.org`):

1. **In Vercel**:
   - Go to project Settings → Domains
   - Add domain: `healyourface.org`
   - Vercel provides DNS records to add

2. **In your DNS provider** (e.g., Namecheap, Cloudflare):
   - Add A record: `76.76.21.21` (Vercel IP)
   - Add CNAME record: `www` → `cname.vercel-dns.com`
   - Or use Vercel nameservers (recommended)

3. **Wait for propagation**: 10 minutes to 48 hours (usually < 1 hour)

4. **Verify**: Visit `https://healyourface.org` (should auto-redirect to HTTPS)

---

## Rollback Procedure

If a deploy breaks the site:

1. **Via Vercel dashboard**:
   - Go to Deployments
   - Find last working deployment
   - Click "..." → Promote to Production

2. **Via Git**:
   - Revert commit: `git revert <commit-hash>`
   - Push: `git push origin main`
   - Vercel auto-deploys the revert

---

## Monitoring & Maintenance

### Regular Checks (Monthly)
- [ ] Run Lighthouse audit
- [ ] Verify all external links work (Stripe, Imgur images)
- [ ] Check Vercel analytics for traffic patterns
- [ ] Test on latest browsers (Chrome, Safari, Firefox, Edge)
- [ ] Review and respond to form submissions (if using Formspree)

### Update Schedule
- **Dependencies**: None (no npm packages)
- **Content updates**: Edit `index.html` directly, commit, and push
- **Design changes**: Follow STYLEGUIDE.md rules

---

## Support

**Questions or issues?**
- Email: hadenshibley@gmail.com
- Repository: https://github.com/shibnib/Heal-Yout-Face

---

**Version**: 1.0  
**Last updated**: February 2026  
**Platform**: Vercel (primary), compatible with Netlify & Cloudflare Pages
