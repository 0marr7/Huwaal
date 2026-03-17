# Huwaal Next.js Website

A modern portfolio SaaS site built with Next.js and Tailwind.

## Features
- Responsive hero + product sections
- Dark/light mode toggle
- Custom logo component with variants and responsive size
- Products page with UNISOM and Hooy
- Contact form

## Logo System
Use `Logo` component from `components/logo.tsx`:
```tsx
import { Logo } from '@/components/logo'

<Logo variant="default" size="md" />
<Logo variant="light" size="sm" />
<Logo variant="icon" size="lg" />
```

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run start
```

## Deploy
1. Push to GitHub (initialize git and commit).
2. Deploy with Vercel or Netlify.

## Notes
- Favicon is in `public/icon.svg`
- UNISOM logo is in `public/unisom-logo.svg`
