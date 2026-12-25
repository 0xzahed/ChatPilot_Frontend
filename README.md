# ChatPilot dashboard

The web dashboard of ChatPilot, a customer support and sales tool for Facebook, Instagram, WhatsApp and website chat. It works with [ChatPilot_backend](https://github.com/0xzahed/ChatPilot_backend).

## Features

- Shared inbox
- Customers, labels and complaints
- Automation and integrations
- Analytics and notifications
- Platform admin pages

## Getting started

You need Node.js 20.19 or newer and [pnpm](https://pnpm.io).

```bash
git clone https://github.com/0xzahed/ChatPilot_Frontend.git
cd ChatPilot_Frontend
pnpm install
pnpm run dev
```

Open http://localhost:3000.

## Settings

Create a `.env.local` file in the project root:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Address of the ChatPilot API |
| `NEXT_PUBLIC_WS_URL` | WebSocket address |

## Scripts

| Command | What it does |
|---|---|
| `pnpm run dev` | Start the development server |
| `pnpm run build` | Build for production |
| `pnpm run start` | Run the production build |
| `pnpm run lint` | Check the code with ESLint |
| `pnpm run test` | Run the tests |

## Built with

Next.js 16, React, TypeScript, Tailwind CSS, Redux Toolkit and TanStack Query.
