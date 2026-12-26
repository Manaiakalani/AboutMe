<div align="center">
  <img src="docs/assets/logo.svg" alt="About Me Portfolio logo" width="96" />
  <h1>About Me Portfolio - Minimal Version</h1>
  <p><strong>A clean, minimal version of the modern About Me portfolio with just 3 essential files.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20vanilla%20JS-667eea" alt="HTML, CSS, and vanilla JavaScript" />
    <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License: MIT" />
    <img src="https://img.shields.io/badge/template-no_build_step-764ba2" alt="No build step" />
  </p>
  <p>
    <a href="#features">Features</a> &middot;
    <a href="#quick-start">Quick Start</a> &middot;
    <a href="#tech-stack">Tech Stack</a> &middot;
    <a href="#contributing">Contributing</a> &middot;
    <a href="#license">License</a>
  </p>
  <img src="docs/assets/hero.png" alt="About Me Portfolio screenshot" width="800" />
</div>

**About Me Portfolio is a free, MIT-licensed one-page personal portfolio template with glassmorphism, dark and light themes, and scroll animations, built in zero-dependency HTML, CSS, and JavaScript.** It is a customizable template, not a hosted demo: replace the placeholders with your own details and deploy the static files anywhere. See [DEPLOY.md](DEPLOY.md) for hosting steps.

## Files

- **`index.html`** - Complete HTML structure, SEO/social metadata, and JSON-LD
- **`styles.css`** - All CSS styles combined
- **`script.js`** - All JavaScript functionality combined
- **`assets/`** - Profile image, favicons, PWA manifest and icons, and `og-image.png` share image
- **`robots.txt`**, **`sitemap.xml`** - Crawler rules and template sitemap (replace `https://example.com/` with your domain)

## Features

🎨 **Modern Design**
- Glassmorphism effects with backdrop blur
- Dark/light theme toggle with persistence
- Gradient backgrounds covering full viewport
- Smooth hover animations and transitions

🎯 **Interactive Elements**
- Click-to-copy email functionality
- Animated statistics counter
- Scroll-triggered animations
- Enhanced card hover effects

📱 **Fully Responsive**
- Mobile-first design approach
- Works perfectly on all screen sizes
- Touch-friendly interface

## Quick Start

1. **Download `index.html`, `styles.css`, `script.js`, and the `assets/` folder** into the same folder
2. **Open `index.html`** in your web browser
3. **Customize the content** to make it yours!
4. **Deploy** the folder to GitHub Pages, Netlify, Vercel, or any static host (see [DEPLOY.md](DEPLOY.md))

No install, build step, or framework is required.

## Customization

### Update Your Information
The template ships with neutral placeholders (`Your Name`, `Your Role & Title`,
`Your City, Country`, `@yourhandle`, `you@example.com`, and `https://example.com`
in the meta tags). Edit `index.html` and replace:
- Your name and title
- Bio, description text, and stats
- Social media links and handles
- Quick links to your projects
- Contact information and canonical/Open Graph URLs

Replace the placeholder domain `https://example.com/` in `index.html`
(canonical, Open Graph, Twitter, and JSON-LD), `robots.txt`, and `sitemap.xml`
with your real domain. Swap `assets/og-image.png` for your own 1280×640 share
image if you like, and update `assets/favicon/site.webmanifest` (including
`start_url` and `scope`) if you deploy under a subpath.

### Modify Colors & Styling
Edit the CSS variables in `styles.css`:
```css
:root {
    --accent-primary: #667eea;     /* Main accent color */
    --accent-secondary: #764ba2;   /* Secondary accent */
    --bg-primary: #ffffff;         /* Background color */
    /* Customize any color variable */
}
```

### Add New Features
Extend the JavaScript in `script.js` to add:
- New animations and interactions
- Additional social platforms
- Custom functionality
- Analytics tracking

## Tech Stack

- **HTML5** - Semantic one-page markup with clear placeholder copy
- **CSS3** - Glassmorphism, CSS custom properties, gradients, scroll and hover animations
- **Vanilla JavaScript** - Theme persistence, click-to-copy email, animated stats, scroll reveals
- **Lucide Icons** - Icon set loaded from a pinned CDN build (`lucide@1.94.0`)
- **Google Fonts** - Inter and JetBrains Mono
- **Web app manifest** - Generated PNG icons and an SVG/ICO favicon
- **No build step** - Deploy the folder as static files

## Browser Support

✅ Chrome 60+  
✅ Firefox 55+  
✅ Safari 12+  
✅ Edge 79+

## Performance

- **Fast Loading**: No heavy frameworks or dependencies
- **Optimized**: Efficient CSS animations using transforms
- **Accessible**: Keyboard navigation and screen reader support
- **SEO Ready**: Semantic HTML, canonical URL, Open Graph, Twitter Cards, JSON-LD, favicon, web manifest, `robots.txt`, and `sitemap.xml` included (with a placeholder domain to replace)

## Contributing

Issues and pull requests are welcome in [Manaiakalani/AboutMe](https://github.com/Manaiakalani/AboutMe/issues). Keep the template framework-free, test light/dark themes and mobile layout locally, and document new placeholders in this README.

## License

MIT License - Feel free to use, modify, and distribute! See [LICENSE](LICENSE).

---

*Ready to deploy anywhere - upload `index.html`, `styles.css`, `script.js`, and the `assets/` folder!*
