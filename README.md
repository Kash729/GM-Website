# GM TOOLS — International B2B Website

A division of Glocal Merchants. Two pages only: `/` (Home) and `/contact`.
Stack: Next.js (App Router), React, TypeScript, Tailwind CSS, Lucide icons.

## Run
```bash
npm install
npm run dev      # development
npm run build && npm start   # production
```

## Environment variables (server-side only — never exposed to the browser)
Copy `.env.example` to `.env.local`.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Public site URL (e.g. `https://www.glocalmerchants.com`) — used for Open Graph / WhatsApp preview, sitemap |
| `INQUIRY_WEBHOOK_URL` | Contact-form delivery to a webhook (Google Apps Script, Zapier, Make…) |
| `RESEND_API_KEY`, `INQUIRY_TO_EMAIL`, `RESEND_FROM` | Contact-form delivery by email via Resend |
| `ANTHROPIC_API_KEY`, `ASSISTANT_MODEL` | Optional AI mode for the floating assistant (default model `claude-haiku-5-5`) |

Behaviour when not configured (nothing is faked):
- **Inquiry form** — returns "not connected" and shows pre-filled WhatsApp / Email buttons. It never shows a false success message.
- **Assistant** — works from a built-in, approved-content knowledge base. With `ANTHROPIC_API_KEY` set it answers free-text questions via `/api/assistant`, restricted by a strict system prompt to approved content.

## Content rules followed
Content comes from the three official PDFs (served unmodified from `public/catalogues/`) and the project brief. No prices, stock, delivery commitments, extra certifications or brand-authorisation claims are made. Out-of-scope questions get: "Thank you for your interest. Our sales team will be happy to assist you with this specific requirement."

## Brand logos
12 of 15 logos are cut from the official brochure. Black & Decker, Facom and Deerfos have no artwork in the PDFs and show as name tiles. To add one, put `name.webp` in `public/img/logos/` and set `logo: "/img/logos/name.webp"` for that brand in `src/lib/data.ts`.

## Key files
`src/lib/site.ts` (contact constants) · `src/lib/data.ts` (all product/brand/section content) · `src/lib/kb.ts` (assistant knowledge + rules) · `src/app/api/*` (server routes).
