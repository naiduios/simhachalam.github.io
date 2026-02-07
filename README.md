# iOS Portfolio Website - Deployment Guide

## 🚀 Quick Start

This is your personal portfolio website. It's a single HTML file with all styles and scripts included - no build process needed!

## 📝 Customization

Before deploying, customize the following in `index.html`:

### 1. Personal Information
- Line 152: Replace `YourName` with your actual name
- Line 165: Update the hero title if desired
- Lines 191-194: Update the "About Me" section with your story
- Lines 252-270: Update experience/timeline with your actual work history

### 2. Contact Information
- Lines 291-304: Update email, LinkedIn, GitHub, Twitter links
- Line 315: Update footer with your name

### 3. Stats (Optional)
- Lines 197-212: Update the numbers to reflect your achievements

## 🌐 Deployment Options

### Option 1: GitHub Pages (Recommended - Easiest)

1. **Create a GitHub account** (if you don't have one)
   - Go to https://github.com
   - Sign up for free

2. **Create a new repository**
   - Click the "+" icon → "New repository"
   - Name it: `yourusername.github.io` (replace with your actual username)
   - Make it public
   - Don't initialize with README

3. **Upload your file**
   - Click "uploading an existing file"
   - Drag and drop `index.html`
   - Commit the changes

4. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: main / (root)
   - Click Save

5. **Access your site**
   - Your site will be live at: `https://yourusername.github.io`
   - It may take 1-2 minutes to deploy

### Option 2: Netlify (Drag & Drop - Super Easy)

1. **Go to Netlify**
   - Visit https://www.netlify.com
   - Sign up for free (can use GitHub account)

2. **Deploy**
   - Click "Add new site" → "Deploy manually"
   - Drag and drop your `index.html` file
   - Wait ~30 seconds

3. **Access your site**
   - Netlify gives you a random URL like `random-name-123.netlify.app`
   - You can customize it in Site Settings → Domain Management

4. **Update your site** (anytime)
   - Just drag and drop the updated file again
   - Netlify will automatically redeploy

### Option 3: Vercel (Similar to Netlify)

1. **Go to Vercel**
   - Visit https://vercel.com
   - Sign up for free

2. **Deploy**
   - Click "Add New" → "Project"
   - Import from Git or drag & drop files
   - Deploy

## 🎨 Customization Tips

### Change Colors
Find the `:root` section (lines 9-17) and modify:
```css
--accent-blue: #4a9eff;     /* Main accent color */
--accent-cyan: #00d9ff;     /* Secondary accent */
--accent-purple: #b794f6;   /* Unused, can swap in */
```

### Change Fonts
The site uses:
- **Playfair Display** - For headings (elegant serif)
- **JetBrains Mono** - For body text (modern monospace)

To change fonts:
1. Visit https://fonts.google.com
2. Select your fonts
3. Replace the Google Fonts link (line 8)
4. Update font-family references in CSS

### Add More Sections
Copy any existing section and modify the content. Each section follows this structure:
```html
<section id="your-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content here -->
    </div>
</section>
```

## 📱 Mobile Responsive

The site is fully responsive and works on all devices. No additional work needed!

## 🔧 Local Testing

To test locally before deploying:
1. Simply double-click `index.html`
2. It will open in your default browser
3. Make changes and refresh to see updates

## 🌟 Next Steps

After deployment, you can:
1. **Add a custom domain** (both GitHub Pages and Netlify support this)
2. **Add Google Analytics** - Track visitors
3. **Add a blog** - Create additional HTML pages
4. **Add a contact form** - Use services like Formspree or Netlify Forms
5. **Add projects showcase** - Create a portfolio section with your iOS apps

## 💡 Pro Tips

- **SEO**: Add a `<meta name="description">` tag in the head
- **Favicon**: Add a small icon with `<link rel="icon" href="favicon.ico">`
- **Open Graph**: Add OG tags for better social media sharing
- **Resume PDF**: Add a download link to your resume

## 🆘 Troubleshooting

**Site not loading after deployment?**
- Wait 2-5 minutes (initial deployment takes time)
- Check if the file is named `index.html` (lowercase)
- Clear your browser cache

**Links not working?**
- Make sure all href values are updated with your actual URLs
- Use `mailto:` for email links
- Use full URLs for external links (include https://)

**Need help?**
- GitHub Pages docs: https://pages.github.com
- Netlify docs: https://docs.netlify.com
- Vercel docs: https://vercel.com/docs

---

## 📂 File Structure

```
portfolio/
├── index.html          (Your complete website - this is all you need!)
├── README.md          (This file - deployment instructions)
└── DEPLOYMENT.md      (Detailed deployment steps)
```

Everything is in one file for simplicity. No dependencies, no build tools, no complexity!

Enjoy your new portfolio website! 🎉
