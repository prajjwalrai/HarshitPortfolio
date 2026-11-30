# Harshit Tiwari — MBA Portfolio

A responsive personal portfolio built with React and Vite. It presents professional skills, projects, education, certificates, achievements, and contact information.

## Features

- Portfolio sections for an introduction, skills, projects, education, certificates, achievements, and contact.
- Editable portfolio content managed in one data module.
- Resume and certificate links, with project and certificate assets served from `public/`.
- Contact form that can send through EmailJS or open the visitor's default email app.

## Tech stack

- React 18
- Vite
- Framer Motion
- React Icons
- EmailJS Browser SDK

## Getting started

Install [Node.js](https://nodejs.org/) and npm, then run these commands from the project root:

```powershell
npm install
npm run dev
```

Open the local URL shown in the terminal (usually `http://localhost:5173/`). Stop the development server with `Ctrl+C`.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. Run `npm run build` first. |

## Project structure

```text
src/
  components/       Shared layout and reusable components
  data/
    portfolioData.js  Portfolio text, links, skills, and other content
  pages/            Individual portfolio sections
  App.jsx           Assembles the page sections
  App.css           Application styles
  index.css         Global styles
public/
  projects/         Project images
  certificates/     Certificate images and PDFs
  project-fallback.svg
index.html          HTML entry point and page metadata
vite.config.js      Vite configuration
```

## Updating portfolio content

- Edit `src/data/portfolioData.js` to update profile details, contact information, skills, projects, education, certificates, and achievements.
- Add project images under `public/projects/` and use their site-root paths (for example, `/projects/example.jpg`) in the project data.
- Put certificate images and PDFs under `public/certificates/images/` and `public/certificates/pdfs/`, then update the corresponding entries in `portfolioData.js`.
- Update the resume link in the portfolio data when a resume is available.

## Contact form configuration

Without EmailJS credentials, submitting the contact form opens the visitor's default email app, addressed using the email in `src/data/portfolioData.js`. To send messages directly from the site, create a `.env.local` file in the project root with:

```text
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

Keep `.env.local` private; it is ignored by Git. Restart the development server after changing environment variables.

## Production build

```powershell
npm run build
npm run preview
```

Deploy the generated `dist/` directory using a static hosting provider.
