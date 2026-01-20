# Sakthivel S - Portfolio Website

A modern, responsive portfolio website for Sakthivel S, Engineering Student pursuing BE CSE at K.Ramakrishnan College of Engineering.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean and professional design with smooth animations
- **Interactive Elements**: 
  - Smooth scrolling navigation
  - Animated skill bars
  - Hover effects on projects
  - Contact form with validation
  - Scroll-to-top button
  - Mobile hamburger menu

## Sections

1. **Home/Hero**: Introduction with name, title, and social links
2. **About**: Detailed information about education and background
3. **Skills**: Technical skills with progress bars organized by category
4. **Projects**: Portfolio of projects with descriptions and tech stack
5. **Contact**: Contact information and working contact form
6. **Footer**: Additional links and social media

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Font Awesome Icons

## Setup Instructions

1. Open the project folder
2. Add your images:
   - `images/profile.jpg` - Your profile picture for the hero section
   - `images/about.jpg` - Image for the about section
   - `images/project1.jpg` to `project4.jpg` - Project screenshots
3. Add your resume PDF to `documents/resume.pdf`
4. Open `index.html` in a web browser

## Customization

### Update Personal Information

Edit `index.html` to update:
- Social media links (LinkedIn, GitHub, Twitter, Instagram)
- Email address and phone number
- Project details and links
- Any other personal information

### Update Colors

Edit `styles.css` CSS variables in the `:root` section:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #3b82f6;
    /* ... other colors ... */
}
```

### Update Skills

Edit the skills section in `index.html` to add/remove skills and adjust percentages.

## Image Placeholders

If you don't have images yet, the website will automatically use placeholder images. Replace them with your own images for the best experience.

Required images:
- Profile picture (400x400px recommended)
- About section image (600x800px recommended)
- Project screenshots (800x600px recommended)

## Contact Form

The contact form is currently set up with client-side validation. To make it fully functional:
1. Set up a backend API endpoint
2. Update the form submission in `script.js`
3. Or use a service like Formspree, EmailJS, or Netlify Forms

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## File Structure

```
sakthi app/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
├── images/             # Image assets
│   ├── profile.jpg
│   ├── about.jpg
│   └── project1-4.jpg
├── documents/          # Documents (resume, etc.)
│   └── resume.pdf
└── README.md          # This file
```

## License

© 2026 Sakthivel S. All rights reserved.

## Author

**Sakthivel S**  
Engineering Student - BE CSE  
K.Ramakrishnan College of Engineering  
Tamil Nadu, India

---

For any questions or issues, feel free to reach out through the contact form on the website.
