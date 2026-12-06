# Nexora — Modern SaaS Website Concept

A modern, responsive, multi-page SaaS website concept designed with a sleek dark interface, clean layouts, and a vibrant lime-green accent.

Nexora showcases a contemporary startup-inspired design focused on productivity, project management, and team collaboration.

![Nexora Website](https://placehold.co/1200x600/0d0d0d/d4ff3a?text=NEXORA+%7C+Modern+SaaS+Website)

## Overview

**Nexora** is a frontend web development project that demonstrates how a modern SaaS website can be designed using HTML, Tailwind CSS v4, and JavaScript.

The website features multiple pages, responsive navigation, pricing layouts, feature showcases, and client-side contact form validation.

It is built as a frontend concept project to demonstrate responsive web design, UI development, and modern website styling.

## Pages

| Page | Description |
|---|---|
| Home | Landing page introducing the Nexora concept |
| Features | Overview of the platform's proposed features |
| Pricing | Pricing plans and subscription-style layouts |
| About | Project introduction and brand story |
| Contact | Contact information, FAQ, and validated demo form |

## Features

- **Modern Dark UI:** Minimal and professional SaaS-inspired design.
- **Responsive Layout:** Adaptable layouts for desktop, tablet, and mobile screens.
- **Multi-Page Structure:** Five interconnected HTML pages.
- **Mobile Navigation:** Responsive hamburger menu for smaller screens.
- **Feature Sections:** Organized layouts highlighting product capabilities.
- **Pricing Layout:** Structured pricing cards and plan comparisons.
- **Contact Form Validation:** Client-side validation for name, email, subject, and message.
- **Character Counter:** Live character count for the contact message.
- **FAQ Section:** Expandable frequently asked questions.
- **Reusable Styling:** Consistent design system and color palette.
- **Dynamic Copyright Year:** Automatically updates the year using JavaScript.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and semantic markup |
| Tailwind CSS v4 | Styling and responsive layouts |
| JavaScript | Navigation, form validation, and interactions |
| Google Fonts | DM Sans typography |

## Design System

Nexora uses a dark visual identity with a bright lime-green accent.

| Color | Hex Code | Usage |
|---|---|---|
| Background | `#0d0d0d` | Main background |
| Surface | `#1f1f1f` | Cards and sections |
| Accent | `#d4ff3a` | Highlights and buttons |
| Muted | `#8a8a85` | Secondary text |
| Foreground | `#f5f5f0` | Primary text |

**Typography:** DM Sans

## Project Structure

```text
nexora-saas-website/
│
├── index.html          # Home page
├── features.html       # Features page
├── pricing.html        # Pricing page
├── about.html          # About page
├── contact.html        # Contact page
│
├── js/
│   └── main.js         # Shared JavaScript
│
├── assets/             # Images and other assets (if included)
│
└── README.md           # Project documentation
```

## Getting Started

Follow these steps to run Nexora locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/nexora-saas-website.git
```

### 2. Navigate to the Project Folder

```bash
cd nexora-saas-website
```

### 3. Open the Website

Open `index.html` in your browser.

Alternatively, use the **Live Server** extension in Visual Studio Code for a local development server.

### 4. Explore the Pages

Navigate through the website using the navigation menu:

- `index.html`
- `features.html`
- `pricing.html`
- `about.html`
- `contact.html`

**Note:** The project uses the Tailwind CSS v4 browser CDN and Google Fonts. An active internet connection is required for these external resources to load.

## Contact Form Notice

The contact form currently demonstrates frontend functionality only.

- Validates user input in the browser.
- Checks required fields and email format.
- Displays validation errors.
- Updates the message character counter.
- Displays a client-side success message after successful validation.

**Important:** The form is not connected to a backend or email service. Messages are not transmitted or stored.

## Deployment

Nexora can be deployed using static website hosting platforms.

Recommended platforms:

- [Netlify](https://www.netlify.com/)
- [Cloudflare Pages](https://pages.cloudflare.com/)
- [GitHub Pages](https://pages.github.com/)

No backend server or database is required for the current frontend version.

For production deployment, consider replacing the Tailwind CSS browser CDN with a compiled production stylesheet.

## Future Improvements

Potential enhancements for future development:

- Integrate a backend for contact form submissions.
- Add authentication and user dashboards.
- Connect real subscription and payment functionality.
- Introduce reusable components and a build workflow.
- Improve accessibility and performance.
- Add a fully functional product management experience.

## Learning Outcomes

This project demonstrates practical experience with:

- Semantic HTML and website structure.
- Tailwind CSS v4 utility-first styling.
- Responsive web design principles.
- JavaScript DOM manipulation and event handling.
- Client-side form validation.
- Multi-page website architecture.
- Git and GitHub project management.

## License

This project is available under the MIT License.

You are free to use, modify, and distribute it according to the license terms.

---

<p align="center">
  <strong>Designed with purpose. Built for better work.</strong>
  <br />
  <strong>Nexora.</strong>
</p>
