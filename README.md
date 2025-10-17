# Safe World Security Limited - Website (Ghana)

This is a production-ready React project scaffold tailored for Safe World Security Limited (Ghana).
It uses Tailwind CSS utility classes (setup instructions included) and includes your logo and placeholder images.

## Quick start (local)

1. Install dependencies:
   ```bash
   npm install
   ```
2. Install Tailwind (dev dependencies):
   ```bash
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   ```
3. Update `tailwind.config.js` content paths to include `./src/**/*.{js,jsx,ts,tsx}`
4. Ensure `src/index.css` contains Tailwind directives (already present).
5. Start development server:
   ```bash
   npm start
   ```
6. Replace `/public/assets/hero.jpg` and `/public/assets/team.jpg` with Ghana-localized images (Black African personnel) and keep `/public/assets/logo.png` as your logo.

## Formspree contact form
The contact form is connected to Formspree endpoint: https://formspree.io/f/xovkryqk
You can change this in `src/App.jsx` CONFIG.formspreeEndpoint if needed.

## Deploy
Recommended: Vercel or Netlify. See deployment instructions in our earlier chat or follow the hosts' guides.
