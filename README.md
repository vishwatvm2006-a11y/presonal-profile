# Personal Portfolio Website

A modern, responsive personal portfolio website built with vanilla HTML, CSS, and JavaScript. This portfolio showcases your projects, skills, blog posts, and provides a contact form for potential clients and employers.

## 🌟 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Dark Mode**: Toggle between light and dark themes with persistent user preference
- **Hero Section**: Eye-catching introduction with call-to-action buttons
- **About Section**: Tell your story with statistics and personal information
- **Skills Section**: Showcase your technical skills organized by category
- **Projects Showcase**: Display your best work with descriptions, technologies, and links
- **Blog Section**: Share your knowledge and insights through blog posts
- **Contact Form**: Get messages from potential clients and collaborators
- **Smooth Animations**: Subtle fade-in animations for better user experience
- **Mobile-Friendly Navigation**: Hamburger menu for mobile devices
- **SEO Optimized**: Proper semantic HTML and meta tags
- **Performance**: Fast loading and optimized assets

## 📁 Project Structure

```
personal-portfolio/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # Main stylesheet
├── js/
│   ├── script.js          # Main JavaScript functionality
│   └── dark-mode.js       # Dark mode toggle logic
├── data/
│   └── portfolio.json     # Portfolio content (skills, projects, blog)
├── assets/
│   └── images/            # Image assets directory
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- A text editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML, CSS, and JavaScript

### Installation

1. **Clone or Download** this repository:
   ```bash
   git clone <repository-url>
   cd personal-portfolio
   ```

2. **Open the website locally**:
   - Using VS Code: Install the "Live Server" extension and right-click `index.html` → "Open with Live Server"
   - Or simply double-click `index.html` to open it in your default browser

3. **Start developing**:
   - Edit `index.html` for content structure
   - Modify `css/styles.css` for styling
   - Update `js/script.js` for interactivity
   - Edit `data/portfolio.json` to add your content

## 🎨 Customization

### Update Personal Information

Edit the following sections in `index.html`:

```html
<!-- Hero Section -->
<h1 class="hero-title">Hello, I'm <span class="highlight">[Your Name]</span></h1>
<p class="hero-subtitle">Your Job Title | Your Specialization</p>

<!-- About Section -->
<p>I'm a passionate developer with [X years] of experience...</p>

<!-- Footer -->
<p>City, Country</p>
```

### Customize Portfolio Content

Edit `data/portfolio.json` to add your own:

- **Skills**: Update categories and technologies
- **Projects**: Add your real projects with descriptions and links
- **Blog Posts**: Link to your actual blog posts or articles

Example for adding a project:

```json
{
  "id": 7,
  "title": "Your Project Title",
  "description": "Detailed description of what your project does",
  "icon": "🎯",
  "tags": ["Technology1", "Technology2"],
  "links": [
    {
      "label": "View Demo",
      "url": "https://your-demo-url.com"
    },
    {
      "label": "GitHub",
      "url": "https://github.com/your-repo"
    }
  ]
}
```

### Customize Colors

Edit the CSS variables in `css/styles.css`:

```css
:root {
    --primary-color: #6366f1;      /* Main brand color */
    --secondary-color: #ec4899;    /* Accent color */
    --bg-primary: #ffffff;         /* Light mode background */
    --text-primary: #1e293b;       /* Light mode text */
    /* ... other variables ... */
}
```

### Add Your Social Links

Update the footer social links in `index.html`:

```html
<a href="https://github.com/your-username" target="_blank">GitHub</a>
<a href="https://linkedin.com/in/your-profile" target="_blank">LinkedIn</a>
<a href="https://twitter.com/your-handle" target="_blank">Twitter</a>
```

## 📧 Contact Form Setup

### Option 1: Using Formspree (Recommended for beginners)

1. Go to [Formspree.io](https://formspree.io)
2. Create a new form with your email
3. Replace the `<form>` tag in `index.html`:

```html
<form class="contact-form" id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- ... form fields ... -->
</form>
```

### Option 2: Using EmailJS

1. Sign up at [EmailJS](https://www.emailjs.com)
2. Add the EmailJS library to your HTML
3. Update `js/script.js` to use EmailJS instead of the mock submission

### Option 3: Using a Backend Service

Connect your form to your own backend API for processing submissions.

## 🎯 SEO Optimization

- Update meta tags in `index.html`:
  ```html
  <meta name="description" content="Your portfolio description">
  <meta name="keywords" content="developer, portfolio, projects">
  ```

- Use semantic HTML elements
- Add proper heading hierarchy
- Include alt text for images

## 📱 Responsive Breakpoints

The website is responsive and optimized for:
- Desktop: 1200px and above
- Tablet: 768px to 1199px
- Mobile: Below 768px

## 🌓 Dark Mode Features

- Automatically detects system preference
- Remembers user's choice in localStorage
- Smooth transitions between themes
- All colors have dark mode equivalents

## 📊 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Deployment

### Deploy to GitHub Pages

1. Create a GitHub repository
2. Push your code to the repository
3. Go to Settings → Pages
4. Select "Deploy from a branch"
5. Choose the main branch
6. Your site will be available at `https://your-username.github.io/repo-name`

### Deploy to Other Platforms

- **Netlify**: Drag and drop your folder
- **Vercel**: Import from GitHub
- **Surge**: Use the CLI tool
- **Traditional Hosting**: Upload files via FTP

## 🛠️ Performance Tips

- Compress images before adding them
- Minimize CSS and JavaScript for production
- Use a CDN for faster asset delivery
- Lazy load images for better performance
- Optimize font loading

## 📝 Adding More Sections

To add new sections to your portfolio:

1. Add HTML in `index.html`
2. Style it in `css/styles.css`
3. Add JavaScript logic if needed in `js/script.js`

Example structure:
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2>New Section Title</h2>
        <!-- Your content here -->
    </div>
</section>
```

## 🐛 Troubleshooting

### Dark mode not working?
- Clear browser cache
- Check localStorage in browser DevTools
- Ensure `dark-mode.js` is loaded

### Projects not displaying?
- Check that `portfolio.json` is in the correct path
- Verify JSON syntax is valid
- Check browser console for errors

### Form not submitting?
- Set up a form backend service (Formspree, EmailJS, etc.)
- Check browser console for errors
- Verify email field has valid email format

## 📚 Resources

- [MDN Web Docs](https://developer.mozilla.org)
- [CSS Tricks](https://css-tricks.com)
- [JavaScript.info](https://javascript.info)
- [Web Design Best Practices](https://www.w3.org)

## 📄 License

This project is open source and available under the MIT License.

## 💡 Tips for Success

1. **Keep it updated**: Regularly add new projects and blog posts
2. **Use high-quality images**: Great visuals matter
3. **Write compelling descriptions**: Tell the story of your work
4. **Maintain clean code**: Future you will thank present you
5. **Test on mobile**: Always check responsive design
6. **Get feedback**: Ask friends and colleagues for their thoughts
7. **Track analytics**: Use Google Analytics to understand visitors

## 🤝 Contributing

If you have suggestions for improvements, feel free to fork and create a pull request.

## 📧 Support

For issues or questions, please create an issue on the GitHub repository.

---

**Happy coding! 🚀 Build an amazing portfolio and showcase your work to the world!**
