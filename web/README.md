# GSMHTEAM Tool - Web Interface

This is the web interface for the GSMHTEAM Tool, built with Next.js 16 and configured with Vercel Web Analytics.

## Features

- ✅ Next.js 16 with App Router
- ✅ TypeScript for type safety
- ✅ Tailwind CSS for styling
- ✅ Vercel Web Analytics pre-configured
- ✅ ESLint for code quality
- ✅ Turbopack for fast builds

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun

### Installation

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### Development

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Building

Build the application for production:

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

### Linting

Check code quality:

```bash
npm run lint
# or
yarn lint
# or
pnpm lint
# or
bun lint
```

## Vercel Web Analytics

This project has been configured with Vercel Web Analytics according to the [official quickstart guide](https://vercel.com/docs/analytics/quickstart).

### What was installed:

1. **Package**: `@vercel/analytics` (v2.0.1)
2. **Integration**: Analytics component added to `app/layout.tsx`
3. **Framework**: Next.js App Router specific implementation

### How it works:

The Analytics component is imported from `@vercel/analytics/next` and placed in the root layout file (`app/layout.tsx`). This ensures that analytics tracking is active across all pages of the application.

```tsx
import { Analytics } from "@vercel/analytics/next";

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

### Viewing Analytics Data:

1. Deploy this application to Vercel
2. Enable Web Analytics in your Vercel dashboard (Analytics section)
3. After deployment, analytics data will start appearing in your dashboard
4. It may take a few days of traffic before meaningful data is shown

### Privacy & Compliance:

Vercel Web Analytics is privacy-focused and GDPR-compliant:
- No cookies used
- No personal data collected
- Completely anonymous tracking
- No tracking across websites

## Deployment

### Deploy to Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new).

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/nasirsas/https-github.com-GSMHTEAM-GSMHTEAM-Tool)

### Manual Deployment

1. Push your code to GitHub
2. Import the repository in Vercel
3. Vercel will automatically detect Next.js and configure the build
4. Your app will be deployed with analytics automatically enabled

## Project Structure

```
web/
├── app/                  # Next.js App Router
│   ├── layout.tsx       # Root layout with Analytics
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── public/              # Static assets
├── package.json         # Dependencies
├── tsconfig.json        # TypeScript config
├── tailwind.config.ts   # Tailwind config
├── next.config.ts       # Next.js config
└── vercel.json          # Vercel deployment config
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [Deploy on Vercel](https://vercel.com/docs)

## Support

For issues or questions about the GSMHTEAM Tool, contact:
- **Email**: gsmhteam276@gmail.com
- **WhatsApp**: +2339033996556
