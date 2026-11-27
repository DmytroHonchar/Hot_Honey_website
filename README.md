# Juniper Table: demo restaurant website

A multi-page website for **Juniper Table**, a fictional neighbourhood bistro in Shoreditch, London. I made it as a demo to show restaurant owners what a modern site for them can look like. The restaurant, address, opening hours, events and menu are not real.

## Pages

| Page | File | Content |
| --- | --- | --- |
| Home | `index.html` | Hero, introduction, dishes, what the restaurant offers |
| Menu | `menu.html` | Food menu (small plates, mains, sides, dessert) and drinks menu (cocktails, wine, beer, spirits, alcohol-free), with tabs that follow your scroll |
| What's on | `events.html` | Brunch, chef's counter evenings, cocktail workshop, tasting Fridays, late supper club |
| Gallery | `gallery.html` | Photo grid with a full-screen lightbox |
| Private hire | `private-hire.html` | Spaces for hire and an enquiry form |
| Contact | `contact.html` | Contact form, opening hours, directions and a Google Map |

## Features

- **Responsive design** with a full-screen navigation menu on mobile.
- **Gallery lightbox:** open a photo full screen, then use the arrow buttons, the arrow keys or a swipe to move between photos. Escape closes it.
- **Menu tabs** for food and drinks. The active tab changes while you scroll.
- **Scroll animations:** sections fade in when they come into view (IntersectionObserver).
- **Page loader** and a fade-in when a page opens.
- **Form validation** in the browser for the contact and private hire forms.
- **Design tokens:** colours and other shared values are CSS variables in `css/variables.css`. Each page has its own stylesheet.

The forms are front end only. They check the fields and show a thank-you message, but they do not send data anywhere. A real site needs a backend, for example the Node.js and Nodemailer setup that I use on my client sites.

## Tech stack

HTML, CSS and vanilla JavaScript. No frameworks, no build step. Fonts: Inter and Playfair Display (Google Fonts).

## Project structure

```
Picante_website/
├── index.html, menu.html, events.html, gallery.html, private-hire.html, contact.html
├── css/        # variables.css, base.css, components.css, one file per page
├── js/         # main.js, animations.js, menu.js, gallery.js, forms.js
└── assets/     # images
```

## Run locally

This is a static site. Open `index.html` in a browser, or use a local server:

```bash
npx serve .
```
