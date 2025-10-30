# Aviation-Themed Portfolio Website

## Overview
A modern, responsive personal portfolio website with an aviation theme. Built with vanilla HTML, CSS, and JavaScript for easy customization. The design features sky-inspired colors (blues, whites, silvers) and smooth animations.

*Created:* October 26, 2025

## Project Structure

.
├── index.html      # Main HTML structure
├── style.css       # All styling and animations
├── script.js       # Interactive functionality
└── replit.md       # This documentation file


## How to Customize

### 1. Personal Information (index.html)
Open index.html and update the following sections:

#### Navigation Logo (Line 16-19)
html
<div class="logo">
    <i class="fas fa-plane-departure"></i>
    <span>YourName</span>  <!-- Change this to your name -->
</div>


#### Hero Section (Lines 34-45)
html
<span class="name">Your Name</span>  <!-- Your full name -->


The typing effect text is in script.js (line 49):
javascript
const textArray = ['Web Developer', 'Designer', 'Problem Solver', 'Creative Thinker'];


#### About Section (Lines 67-97)
- Replace the placeholder icon with your photo (line 72-76)
- Update the about text (lines 80-93)
- Change location, email, education info (lines 94-110)

#### Projects Section (Lines 119-192)
- Update project titles, descriptions, and tags
- Add your project links (Live Demo and GitHub)
- You can add more project cards by copying the .project-card div

#### Skills Section (Lines 200-289)
- Change skill names and percentages
- Modify the data-progress attribute to adjust skill bars
- Add or remove skill categories as needed

#### Contact Section (Lines 297-376)
- Update email, phone, location (lines 308-330)
- Add your social media links (lines 333-348)

### 2. Colors and Theme (style.css)
Open style.css and modify the color variables at the top (Lines 2-14):

css
:root {
    --primary-color: #0077be;        /* Main blue - change this */
    --secondary-color: #00a8e8;      /* Light blue */
    --accent-color: #ff6b35;         /* Orange accent */
    --dark-blue: #003459;            /* Deep blue */
    --light-blue: #cce7f5;           /* Very light blue */
    /* ... other colors ... */
}


### 3. Fonts
Current fonts (Google Fonts):
- *Poppins*: Body text
- *Orbitron*: Headings (aviation-style)

To change fonts, update the Google Fonts link in index.html (line 9) and the font variables in style.css (lines 15-16).

### 4. Adding Your Photo
Replace the placeholder in the About section:
1. Add your image file to the project
2. In index.html, replace lines 72-76 with:
html
<div class="about-image">
    <img src="your-photo.jpg" alt="Your Name">
</div>


### 5. Adding Project Images
Replace the icon placeholders with real screenshots:
1. Add project images to the project
2. In index.html, replace the .project-image div with:
html
<div class="project-image">
    <img src="project-screenshot.jpg" alt="Project Name">
</div>

3. Add this CSS to style.css:
css
.project-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}


## JavaScript Features (script.js)

### Features Included:
1. *Mobile Navigation*: Hamburger menu for mobile devices
2. *Smooth Scrolling*: Click navigation links for smooth scroll
3. *Active Link Highlighting*: Navbar updates based on scroll position
4. *Typing Effect*: Animated typing in hero section (customizable)
5. *Scroll Animations*: Sections fade in as you scroll
6. *Skill Bar Animations*: Progress bars animate when scrolled into view
7. *Scroll to Top Button*: Appears when scrolling down
8. *Contact Form Handler*: Basic form submission (customize for backend)

### Customizing the Typing Effect
In script.js (line 49), change the text array:
javascript
const textArray = ['Your Title 1', 'Your Title 2', 'Your Title 3'];


### Contact Form Backend
The form currently shows an alert. To connect to a backend:
1. Uncomment and modify the fetch code in script.js (lines 207-223)
2. Point it to your backend API endpoint

## Color Scheme
- *Primary*: Sky Blue (#0077be)
- *Secondary*: Light Blue (#00a8e8)
- *Accent*: Sunset Orange (#ff6b35)
- *Dark*: Deep Blue (#003459)
- *Light*: Cloud Blue (#cce7f5)

## Responsive Design
The website is fully responsive and works on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (< 768px)

## Icons
Using Font Awesome 6.4.0 (CDN)
- Change icons by updating the <i> tag classes
- Find icons at: https://fontawesome.com/icons

## Tips for Editing
1. *Always save your changes* before refreshing the browser
2. *Test on mobile*: Use browser dev tools to check responsiveness
3. *Keep backups*: Save copies before making major changes
4. *Start small*: Change one thing at a time and test
5. *Use browser inspector*: Right-click → Inspect to debug styling

## Recent Changes
- Initial aviation-themed portfolio created (Oct 26, 2025)
- Includes all major sections: Hero, About, Projects, Skills, Contact
- Fully responsive design with smooth animations
- Well-commented code for easy customization

## Next Steps (Optional Enhancements)
- Add a blog section
- Implement dark mode toggle
- Add project filtering
- Connect contact form to email service
- Add testimonials section
- Integrate Google Analytics

---
*Need Help?* Each file has comments explaining what each section does. Look for <!-- HTML comments --> or // JavaScript comments for guidance.
