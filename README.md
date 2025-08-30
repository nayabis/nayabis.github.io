# Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Features a clean design, smooth animations, and mobile-first approach.

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic content
- **Contact Form**: Functional contact form with validation
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Loading Animation**: Beautiful loading screen
- **SEO Optimized**: Semantic HTML structure
- **Fast Loading**: Optimized for performance

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🛠️ Setup Instructions

1. **Clone or Download**: Get the files to your local machine
2. **Open in Browser**: Simply open `index.html` in your web browser
3. **Local Server** (Optional): For better development experience, use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

## 🎨 Customization Guide

### Personal Information

Update the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">
    Hi, I'm <span class="highlight">Your Name</span>
</h1>
<p class="hero-subtitle">Full Stack Developer & Designer</p>
```

#### About Section
- Update the description text
- Modify the statistics (years, projects, clients)

#### Skills Section
- Add/remove skill categories
- Update skill items with your technologies
- Change icons using Font Awesome classes

#### Projects Section
- Replace project placeholders with your actual projects
- Update project descriptions, technologies, and links
- Add project images (replace placeholder divs)

#### Experience Section
- Update job titles, companies, and dates
- Modify responsibilities and achievements

#### Contact Section
- Update email, phone, and location
- Add your social media links
- Customize the contact form

### Styling Customization

#### Colors
The main color scheme is defined in `styles.css`:
- Primary Blue: `#2563eb`
- Secondary Purple: `#764ba2`
- Accent Yellow: `#fbbf24`

#### Fonts
The website uses Inter font from Google Fonts. You can change it by:
1. Updating the Google Fonts link in `index.html`
2. Changing the font-family in `styles.css`

### Adding Your Photo

Replace the profile placeholder in the hero section:
```html
<div class="hero-image">
    <img src="path/to/your/photo.jpg" alt="Your Name" class="profile-image">
</div>
```

And add corresponding CSS:
```css
.profile-image {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid rgba(255, 255, 255, 0.2);
}
```

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 JavaScript Features

- **Mobile Navigation**: Hamburger menu toggle
- **Smooth Scrolling**: Navigation links scroll smoothly to sections
- **Active Navigation**: Highlights current section in navigation
- **Form Validation**: Contact form with email validation
- **Animations**: Intersection Observer for scroll animations
- **Notifications**: Success/error messages for form submission
- **Loading Screen**: Beautiful loading animation

## 🎯 SEO Optimization

The website includes:
- Semantic HTML structure
- Meta tags for social sharing
- Proper heading hierarchy
- Alt text for images
- Fast loading times

## 🌐 Deployment

### GitHub Pages
1. Create a new repository on GitHub
2. Upload your files
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your folder to [Netlify](https://netlify.com)
2. Your site will be deployed instantly
3. Get a custom domain (optional)

### Vercel
1. Connect your GitHub repository to [Vercel](https://vercel.com)
2. Automatic deployments on every push
3. Custom domain support

## 📧 Contact Form Setup

The contact form currently simulates submission. To make it functional:

1. **EmailJS** (Recommended for beginners):
   ```javascript
   // Add EmailJS script to index.html
   <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
   
   // Initialize EmailJS
   emailjs.init("YOUR_USER_ID");
   
   // Update form submission in script.js
   emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
       name: name,
       email: email,
       subject: subject,
       message: message
   });
   ```

2. **Formspree**:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

3. **Netlify Forms**:
   ```html
   <form name="contact" netlify>
   ```

## 🎨 Additional Customization Ideas

- Add a blog section
- Include a resume download button
- Add a dark mode toggle
- Include testimonials section
- Add a portfolio filter
- Include a skills progress bar
- Add a newsletter signup

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you have suggestions for improvements, please open an issue or submit a pull request.

## 📞 Support

If you need help customizing your portfolio or have questions, feel free to reach out!

---

**Happy coding! 🚀**
