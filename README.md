# ClearType Blog - Static HTML & CSS Project

This repository contains the source code for the ClearType Blog, a static website built with pure HTML and CSS. It's designed to be a clean, fast, and responsive platform for sharing articles about supermarket specials and saving tips.

The project was generated to be fully compatible with free static hosting providers.

## Theme & Style

*   **Name**: ClearType Blog
*   **Language**: English
*   **Theme**: Clean, minimalist, and readable.
*   **Font**: Inter (Sans-Serif)
*   **Tone of Voice**: Informative & Straightforward

## Features

*   **Pure HTML & CSS**: No JavaScript, frameworks, or libraries for maximum performance and simplicity.
*   **Responsive Design**: Mobile-first approach using CSS Flexbox and Grid ensures the site looks great on all devices.
*   **SEO Optimized**: Semantic HTML, proper heading structure, and unique meta tags for each page.
*   **Multi-Page Structure**: Includes a homepage, sub-pages (Offers, About, Contact), and individual article pages.
*   **Easy to Deploy**: Ready to be deployed on any static hosting service.

## File Structure

```
/
|-- index.html              # Homepage
|-- offers.html             # Offers overview page
|-- about.html              # About Us page
|-- contact.html            # Contact page
|-- checkers-deals.html     # Article page 1
|-- shoprite-savings.html   # Article page 2
|-- pick-n-pay-specials.html# Article page 3
|-- woolworths-offers.html  # Article page 4
|-- styles.css              # Single CSS file for all styling
|-- README.md               # This file
```

## How to Deploy for Free

You can host this website for free on several platforms. The easiest method is usually drag-and-drop.

1.  **Download the Files**: Download all the HTML files and the `styles.css` file.
2.  **Choose a Host**:
    *   **Netlify**: Sign up for a free account. Go to the "Sites" tab and drag the entire project folder into the deployment area.
    *   **Vercel**: Sign up and create a "New Project". You can connect a Git repository or use the Vercel CLI. For a simple upload, it's often easiest to push the code to GitHub first and then connect the repository.
    *   **GitHub Pages**: Create a new repository on GitHub. Upload all the files. Go to the repository's "Settings" > "Pages" and select the `main` branch as the source.
    *   **Surge.sh**: After installing the Surge CLI (`npm install --global surge`), navigate to the project folder in your terminal and run the command `surge`. Follow the prompts to deploy.
    *   **Cloudflare Pages**: Log in to your Cloudflare dashboard, go to "Workers & Pages", and create a new application. You can connect a Git repository or upload the project folder directly.

This project is designed to be lightweight and maintainable, making it a perfect starting point for a personal or professional blog.
