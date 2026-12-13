# Rakuxon Care

The marketing website for Rakuxon Care, a UK care brand with two arms:

- **Find Care**: home care for families.
- **Care Agency**: help for people starting or growing a care business.

## Pages

- Home, About, Contact and FAQ.
- Find Care, Care Businesses, Staffing and Launch Kit.
- Services, with a page for each service.
- Legal pages: privacy, cookies, terms, accessibility and complaints.
- A style guide page for the design system.

## Features

- Content comes from one typed content layer (`lib/cms`), so it can move to a headless CMS later without changing the pages.
- Cookie consent banner.
- Accessible menus, dialogs and accordions built on Radix UI.

## Built with

- Next.js (App Router), React and TypeScript
- Tailwind CSS
- Radix UI and Lucide icons
- Prettier and ESLint

## Scripts

```bash
pnpm dev           # start the dev server
pnpm build         # production build
pnpm start         # run the production build
pnpm lint          # lint
pnpm typecheck     # type check
pnpm format        # format with Prettier
```

No environment variables are needed to run it locally.

---

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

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

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
