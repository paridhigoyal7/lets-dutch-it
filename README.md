# Let's Dutch It (Split-Slip)

An itemized bill-splitting application engineered to handle proportional GST calculations, multi-payer tracking, and automated settle-up ledgers.

## Full-Stack Architecture and Tech Stack

Originally architected via AI-assisted workflows in Replit as a modular monorepo with separate backend, mobile, and shared API packages:

- Languages: TypeScript, JavaScript, HTML5, CSS3, and Shell scripting
- Frontend and Mobile: React, React Native with Expo Router, and Tailwind CSS / UI component primitives
- Backend and API Layer: Node.js API server, OpenAPI specifications, Orval code generation, and Zod schema validation
- Database and Tooling: Drizzle ORM, pnpm workspaces, and Vite

## Static Web Deployment

To make the application immediately accessible on GitHub Pages without requiring a live backend server or package installation, the core client logic was compiled into a standalone web bundle (`index.html`, `style.css`, and `app.js`) using browser `localStorage` for offline state persistence.

## Core Functionality

1. Itemized Expense Allocation: Assigns individual receipt items across specific participants rather than forcing flat equal splits.
2. Proportional GST Calculation: Computes and distributes Goods and Services Tax accurately based on each participant's itemized subtotal.
3. Settle-Up Ledger: Tracks upfront payers and calculates the minimum transfers required to balance group expenses.

## Repository Files

- `index.html`: Semantic application structure and layout
- `style.css`: Responsive interface styling
- `app.js`: Client-side calculation engine, state management, and `localStorage` persistence
