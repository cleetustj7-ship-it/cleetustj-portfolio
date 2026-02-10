# CLEETUS TJ - Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Hero Section**: Eye-catching landing section with CTA buttons
- **About Me**: Personal introduction and background information
- **Skills**: Showcase your technical skills and expertise
- **Certificates**: Display your qualifications and certifications
- **Services**: Highlight services you offer
- **Contact Form**: Allow visitors to get in touch
- **Smooth Navigation**: Sticky navbar with smooth scrolling
- **Modern UI**: Gradient colors, animations, and hover effects
- **SEO Friendly**: Proper semantic HTML structure
- **Mobile Menu**: Hamburger menu for mobile devices

## File Structure

```
WEb/
├── index.html       # Main HTML file
├── style.css        # Styling and animations
├── script.js        # JavaScript functionality
└── README.md        # This file
```

## How to Use

1. **Open in Browser**: Simply open `index.html` in your web browser
2. **No Installation Required**: This is a static website - no server or build process needed
3. **Customize Content**: Edit `index.html` to add your personal information

## Customization Guide

### 1. Update Personal Information

Open `index.html` and update these sections:

**Hero Section**:
- Update name, subtitle, and description
- Replace social media links with your actual profiles
- Update email and phone in contact section

**About Section**:
- Replace the about text with your actual background
- Update interests and activities

**Skills Section**:
- Modify skill names and descriptions
- Update proficiency percentages (change the `width` value in style attribute)

**Certificates Section**:
- Add your actual certifications
- Update certificate names and dates
- Change "In Progress" to "Completed" as relevant

**Services Section**:
- List the services you actually provide
- Update descriptions for each service

**Contact Section**:
- Replace with your actual contact information
- Update email address
- Add phone number

### 2. Change Colors

In `style.css`, update the `:root` CSS variables:

```css
:root {
    --primary-color: #0f3460;        /* Dark blue */
    --secondary-color: #e94560;      /* Red */
    --accent-color: #16213e;         /* Dark accent */
    --light-bg: #f8f9fa;             /* Light background */
    --text-dark: #2c3e50;            /* Dark text */
    --text-light: #7f8c8d;           /* Light text */
}
```

### 3. Add Profile Picture

Replace the placeholder circles with actual images:

In `index.html`, find the `.profile-placeholder` and `.about-placeholder` divs and replace with:

```html
<img src="path/to/your/image.jpg" alt="Profile Picture" class="profile-image">
```

Then in `style.css`, add:

```css
.profile-image {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
}
```

### 4. Update Social Media Links

In `index.html`, find the social icons section and update URLs:

```html
<a href="https://instagram.com/your-handle" target="_blank"><i class="fab fa-instagram"></i></a>
<a href="https://linkedin.com/in/your-profile" target="_blank"><i class="fab fa-linkedin"></i></a>
<a href="https://github.com/your-username" target="_blank"><i class="fab fa-github"></i></a>
<a href="https://twitter.com/your-handle" target="_blank"><i class="fab fa-twitter"></i></a>
```

## Features Explained

### JavaScript Functionality

- **Smooth Scrolling**: Click on nav links for smooth scrolling
- **Responsive Menu**: Hamburger menu for mobile devices
- **Form Validation**: Contact form with email validation
- **Scroll-to-Top Button**: Floating button to quickly return to top
- **Intersection Observer**: Animations trigger as you scroll
- **Active Nav Indicator**: Current section highlighted in navigation

### CSS Features

- **Gradient Backgrounds**: Modern gradient effects
- **Hover Animations**: Elements animate on hover
- **Responsive Grid**: Auto-adapts to screen size
- **Flex Layouts**: Flexible and responsive layouts
- **CSS Variables**: Easy color customization

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment Options

### Option 1: GitHub Pages (FREE)
1. Create a GitHub repository
2. Push these files to the repo
3. Enable GitHub Pages in settings
4. Your site will be live at `username.github.io/repo-name`

### Option 2: Netlify (FREE)
1. Sign up at netlify.com
2. Connect your GitHub repo or drag-and-drop files
3. Your site will be live immediately

### Option 3: Vercel (FREE)
1. Sign up at vercel.com
2. Import your GitHub repo
3. Automatic deployments on every update

### Option 4: Traditional Hosting
1. Upload files via FTP to your hosting provider
2. Access through your domain

## Tips for Personalization

1. **Add Real Images**: Replace placeholder icons with actual photos
2. **Write Your Story**: Make the about section personal and engaging
3. **List Your Achievements**: Add specific projects and accomplishments
4. **Be Specific**: Use concrete examples and numbers
5. **Update Regularly**: Keep certificates and skills current
6. **Test Responsiveness**: Check on different devices
7. **SEO Optimization**: Add meta descriptions and keywords

## Customization Checklist

- [ ] Update name and title
- [ ] Write personal "About Me" content
- [ ] List actual skills and expertise
- [ ] Add real certificates/qualifications
- [ ] List your services
- [ ] Update contact information
- [ ] Add social media links
- [ ] Upload profile picture
- [ ] Change color scheme if desired
- [ ] Test on mobile devices
- [ ] Deploy to hosting platform

## Performance Tips

- **Minimize Image Size**: Compress images before uploading
- **Lazy Loading**: Images load only when needed
- **Fast Loading**: Static site means instant load times
- **Mobile Optimized**: Responsive design works on all devices

## SEO Optimization

The website includes:
- Semantic HTML structure
- Proper heading hierarchy
- Meta viewport for mobile
- Descriptive title tag
- Internal linking with anchors

To improve further:
1. Add meta description tag
2. Use descriptive alt text for images
3. Add structured data (schema.org)
4. Submit sitemap to Google Search Console

## Need Help?

- Check Font Awesome icons: https://fontawesome.com/icons
- Learn CSS: https://www.w3schools.com/css/
- JavaScript resources: https://developer.mozilla.org/en-US/docs/Web/JavaScript/

## License

Free to use and modify for personal use.

---

**Created for**: CLEETUS TJ - Cybersecurity Student at Jyothi Engineering College, Thrissur

**Last Updated**: February 2025

Happy coding! 🚀
