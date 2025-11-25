# Blog Layout Project

A responsive blog layout built using Bootstrap 5 framework as part of my web development internship task for Elevate Labs.

## Project Description

This project is a modern blog page featuring a navigation bar, hero section, blog post cards, and footer. The layout is fully responsive and adapts seamlessly across different screen sizes.

## Features Implemented

### Navigation Bar

- Fixed navigation with brand logo and menu links
- Responsive hamburger menu for mobile devices
- Sticky positioning for improved user navigation

### Hero Section

- Gradient background design
- Centered welcome message and tagline
- Responsive padding

### Blog Post Cards

- Six blog cards with images, titles, and descriptions
- Category badges for content classification
- Metadata showing post date and reading time
- Interactive hover effects
- Call-to-action buttons

### Footer

- Two-column layout with company information and social links
- Social media icons with hover effects
- Responsive design that adapts to mobile screens

## Technologies Used

- HTML5
- CSS3
- Bootstrap 5.3.2
- Font Awesome 6.4.0

## Bootstrap Components

The following Bootstrap components were utilized:

- Grid System (container, row, col-lg-4, col-md-6)
- Navbar with collapse functionality
- Card components
- Button components
- Utility classes for spacing and alignment

## Responsive Design

The layout follows a mobile-first approach with the following breakpoints:

- Large screens (≥992px): 3-column card layout
- Medium screens (768px-991px): 2-column card layout
- Small screens (<768px): Single-column layout

## Installation & Setup

1. Clone or download the project files
2. Open `index.html` in any modern web browser
3. No additional dependencies or build process required (uses CDN)

## Challenges & Solutions

**Challenge 1**: Cards had inconsistent heights when content varied
**Solution**: Applied `height: 100%` to card elements to maintain uniformity

**Challenge 2**: Navbar wasn't remaining at the top during scroll
**Solution**: Added Bootstrap's `sticky-top` class to navbar component

**Challenge 3**: Images were distorting on different screen sizes
**Solution**: Used `object-fit: cover` CSS property with fixed height

**Challenge 4**: Footer appeared cramped on mobile devices
**Solution**: Implemented responsive padding and centered alignment for mobile view

## Key Learnings

- Gained practical experience with Bootstrap's grid system
- Understood the importance of responsive design principles
- Learned to implement custom CSS alongside Bootstrap classes
- Practiced using CDN for efficient resource loading
- Improved understanding of mobile-first development approach

## File Structure

```
project/
├── index.html
└── README.md
```
