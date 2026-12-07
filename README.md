# Muhammad Rizwan Portfolio

Premium Vue 3 + Vite single-page portfolio with a custom canvas galaxy background, GSAP scroll animations, project case studies, skills, experience timeline, and static GitHub Pages deployment.

Muhammad Rizwan — Full-Stack Laravel Developer, ERP & B2B SaaS, Rawalpindi, Pakistan.

## Local Setup

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Contact Form

The contact form (`api/contact.js`) sends mail via SMTP using environment variables only:

- `SMTP_HOST` (default `smtp.gmail.com`)
- `SMTP_PORT` (default `465`)
- `SMTP_USER`
- `SMTP_PASS`
- `SMTP_TO`

Set `SMTP_USER`, `SMTP_PASS` and `SMTP_TO` in Vercel (or your hosting environment). The form will not send mail until they are set.

## GitHub Pages Deploy

The Vite base path is set to `/` in `vite.config.js`, so the app runs from the domain root.

Manual deploy:

```bash
npm run deploy
```

Automatic deploy:

1. Push this repository to GitHub.
2. Go to repository `Settings > Pages`.
3. Set source to `GitHub Actions`.
4. Push to `main`; `.github/workflows/deploy.yml` builds and publishes the `dist` output.
