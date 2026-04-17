# Shubham Jain - Portfolio Website

A modern, responsive portfolio website for a Lead Data Scientist showcasing 8+ years of experience in AI/ML.

## Features

- Modern dark theme with gradient accents
- Smooth animations and transitions
- Responsive design for all devices
- Interactive elements (cursor glow, typing effects)
- Sections: Hero, About, Experience, Projects, Skills, Contact

## Files Structure

```
portfolio/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # Animations and interactivity
└── README.md       # This file
```

---

## Hosting Options

### Option 1: GitHub Pages (Recommended - Free)

**Step-by-step instructions:**

1. **Create a GitHub account** (if you don't have one)
   - Go to [github.com](https://github.com) and sign up

2. **Create a new repository**
   - Click the "+" icon in the top right corner
   - Select "New repository"
   - Name it: `shubhamjain.github.io` (replace `shubhamjain` with your GitHub username)
   - Make it **Public**
   - Click "Create repository"

3. **Initialize Git and push your code**
   ```bash
   # Navigate to your portfolio folder
   cd /Users/shubhamjain/Documents/portfiolio

   # Initialize git repository
   git init

   # Add all files
   git add .

   # Commit the files
   git commit -m "Initial portfolio commit"

   # Add remote origin (replace YOUR_USERNAME)
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git

   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click "Settings" tab
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"

5. **Access your website**
   - Your site will be live at: `https://YOUR_USERNAME.github.io`
   - It may take 1-2 minutes to deploy

---

### Option 2: Netlify (Free - Easy drag & drop)

1. Go to [netlify.com](https://www.netlify.com) and sign up
2. Click "Add new site" → "Deploy manually"
3. Drag and drop your portfolio folder
4. Your site will be live instantly with a random URL
5. (Optional) Configure a custom domain in site settings

---

### Option 3: Vercel (Free - Git integration)

1. Go to [vercel.com](https://vercel.com) and sign up with GitHub
2. Click "New Project"
3. Import your GitHub repository
4. Click "Deploy"
5. Your site will be live at: `your-repo-name.vercel.app`

---

### Option 4: Cloudflare Pages (Free - Fast CDN)

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Sign up and connect your GitHub account
3. Select your repository
4. Configure build settings:
   - Build command: (leave empty)
   - Build output directory: `/`
5. Click "Save and Deploy"

---

## Quick Commands Reference

### First-time setup (GitHub Pages):

```bash
cd /Users/shubhamjain/Documents/portfiolio
git init
git add .
git commit -m "Initial portfolio commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git branch -M main
git push -u origin main
```

### Updating your portfolio:

```bash
# After making changes
git add .
git commit -m "Update portfolio"
git push
```

---

## Customization Tips

### Update your GitHub link
In `index.html`, find and update:
```html
<a href="https://github.com/shubhamjain" target="_blank" class="contact-link">
```

### Change accent colors
In `styles.css`, modify the CSS variables:
```css
:root {
    --accent-primary: #6366f1;    /* Main accent color */
    --accent-secondary: #8b5cf6;   /* Secondary accent */
}
```

### Add your photo
Replace the terminal window in the About section with an image:
```html
<div class="about-image">
    <img src="your-photo.jpg" alt="Shubham Jain" />
</div>
```

---

## Technologies Used

- HTML5
- CSS3 (Custom properties, Flexbox, Grid)
- Vanilla JavaScript
- Google Fonts (Inter, JetBrains Mono)
- Font Awesome Icons

---

## License

Feel free to use this template for your personal portfolio.

## Contact

- Email: sjwork331@gmail.com
- LinkedIn: [linkedin.com/in/jain-shubham](https://linkedin.com/in/jain-shubham)
