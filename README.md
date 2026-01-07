# Anjali Thontakudi - Personal Website

A whimsical personal website with soft pastel colors and playful fonts, ready for GitHub Pages deployment.

## Structure

```
anjali-website/
├── index.html          # Home page
├── swe-resume.html     # Software Engineering Resume
├── acting-resume.html  # Acting Resume
├── css/
│   └── style.css       # Main stylesheet
├── js/
│   └── main.js         # Navigation & interactions
├── assets/             # Images, PDFs, and other media
└── README.md           # This file
```

## Deploying to GitHub Pages

### Option 1: User/Organization Site (username.github.io)

1. Create a new repository named `username.github.io` (replace `username` with your GitHub username)
2. Clone the repository:
   ```bash
   git clone https://github.com/username/username.github.io.git
   ```
3. Copy all files from this folder into the cloned repository
4. Commit and push:
   ```bash
   git add .
   git commit -m "Initial website deployment"
   git push origin main
   ```
5. Your site will be live at `https://username.github.io`

### Option 2: Project Site

1. Create a new repository with any name (e.g., `personal-website`)
2. Push this code to the repository
3. Go to **Settings** > **Pages**
4. Under "Source", select the branch (usually `main`) and folder (`/ (root)`)
5. Click **Save**
6. Your site will be live at `https://username.github.io/repository-name`

## Adding Your Content

### Adding Resumes

1. Place your resume PDFs in the `assets/` folder:
   - `assets/swe-resume.pdf`
   - `assets/acting-resume.pdf`

2. Update the download links in the HTML files:
   ```html
   <a href="assets/swe-resume.pdf" class="btn btn-primary" download>Download Resume (PDF)</a>
   ```

3. To embed a PDF directly on the page, replace the placeholder div with:
   ```html
   <embed src="assets/swe-resume.pdf" type="application/pdf" width="100%" height="800px" />
   ```

### Adding a Headshot

1. Add your headshot image to the `assets/` folder (e.g., `assets/headshot.jpg`)
2. Update the acting resume page with:
   ```html
   <img src="assets/headshot.jpg" alt="Anjali Thontakudi Headshot" style="max-width: 300px; border-radius: 8px;" />
   ```

### Updating Social Links

In each HTML file, find the footer social links and update the `href` attributes:

```html
<a href="https://linkedin.com/in/your-profile" aria-label="LinkedIn">...</a>
<a href="https://github.com/your-username" aria-label="GitHub">...</a>
<a href="mailto:your@email.com" aria-label="Email">...</a>
```

## Customization

### Colors

Edit the CSS custom properties in `css/style.css`:

```css
:root {
  --lavender: #E6E6FA;
  --mint: #98FB98;
  --peach: #FFDAB9;
  --soft-pink: #FFB6C1;
  --accent: #9B8AC4;
  /* ... */
}
```

### Fonts

The site uses Google Fonts (Quicksand and Nunito). To change fonts:

1. Visit [Google Fonts](https://fonts.google.com/)
2. Select your fonts
3. Update the `<link>` tag in the HTML `<head>`
4. Update the font-family in `css/style.css`

## Browser Support

This website is compatible with all modern browsers:
- Chrome, Firefox, Safari, Edge (latest versions)
- Mobile browsers on iOS and Android

## License

Feel free to use and modify this template for your personal website.
