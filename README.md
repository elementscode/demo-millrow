![An online store with card checkout, built by Claude Code on Elements: the owner's sales dashboard with revenue for today, this week and this month, orders ready to ship, a 14-day revenue chart, top products and the latest orders.](https://elements.dev/demos/01a0f39d-0703-7846-ac3c-a5b583a5727c/poster?v=1cb43026fde4)

# An online store with card checkout, built by Claude Code on Elements

> Millrow is a full-stack app built with Claude Code on Elements.

Coffee by collection with size and grind variants, guest checkout by card, order and shipping emails with tracking, and live stock and sales for the owner.

Use this demo as inspiration, or as the starting point for your own app. Your agent creates a new app with this one as the scaffold, and you prompt it to add whatever features you want. The [demo page](https://elements.dev/demos/01a0f39d-0703-7846-ac3c-a5b583a5727c) has the prompt that built this app.

## Run it on your machine

Use a terminal or VS Code. Both end with your own copy of this app running.

### Terminal

Paste this into a terminal. It installs Elements, creates your copy of this app and starts it.

macOS and Linux:

```bash
curl -fsSL "https://elements.dev/install?create=millrow&scaffold=demo-millrow" | sh
```

Windows, in PowerShell:

```powershell
irm "https://elements.dev/install.ps1?create=millrow&scaffold=demo-millrow" | iex
```

If Elements is already installed:

```bash
elements create millrow -scaffold=elementscode/demo-millrow
cd millrow
elements start
```

### VS Code

**1. Install Elements.** In VS Code, choose Terminal › New Terminal from the menu, paste the command for your system and press Enter.

macOS and Linux:

```bash
curl -fsSL https://elements.dev/install | sh
```

Windows:

```powershell
irm https://elements.dev/install.ps1 | iex
```

**2. Create your copy of this app.** Still in VS Code, open the command palette (Shift+Command+P on a Mac, Ctrl+Shift+P on Windows and Linux), type `new app`, select **Elements: New App** and press Enter. Paste this into the name box and press Enter:

```text
millrow -scaffold=elementscode/demo-millrow
```

Your copy of this app opens in VS Code with a terminal and Claude Code on the left.

**3. Start your app.** Paste this into that VS Code terminal and press Enter:

```bash
elements start
```

Your app opens in VS Code's browser.

The [getting started guide](https://elements.dev/start) shows each step with screenshots. Need help? Write to hello@elements.dev.

## Payments

Without a Stripe key, checkout runs through the built-in test checkout: the
Pay button opens an order summary inside the app, and paying there records the
order, holds the stock and sends the receipt exactly as a card payment would.
No card is taken.

For real Stripe Checkout, add a Stripe secret key as `STRIPE_SECRET_KEY` in
`config/env/development.env`. Sandbox keys are free: sign up at
dashboard.stripe.com/register and copy the secret key from Developers, API
keys. Pay with card 4242 4242 4242 4242, any future expiry and any CVC.

```text
STRIPE_SECRET_KEY=
```

Production requires the key: the build fails without it and the app will not
start with it empty. On the first checkout in production the app registers its
own Stripe webhook and keeps the signing secret, so there is nothing to set up
in the Stripe dashboard.

## How it's built

Millrow needed a catalog with size and grind variants, a cart, card checkout, order emails, and stock that updates while people shop. Each of those is a part of Elements, so the agent spent its 29 minutes on the store itself.

- **Live stock and orders.** Product variants and orders are LiveTables. An open product page shows "Only 4 left" the moment stock changes, the owner's orders list fills in as orders arrive, and a channel pushes each new sale to the sales dashboard.

- **Card checkout.** Checkout prices the cart on the server, holds the stock and sends the shopper to Stripe with the store's own prices. The order is recorded when the shopper returns and again when Stripe's webhook arrives, once either way. Without a Stripe key, the same button opens a test checkout inside the app that pays through the same code, and in production the app registers its own webhook on the first checkout.

- **Server calls as function calls.** The cart, order lookup and product editor call server functions straight from the page with `@rpc`, with types checked from the template to the database.

- **Background work.** A job sends order confirmations and tracking emails, and a one-line cron schedule returns stock held by unfinished checkouts every five minutes.

- **Data from SQL files.** Migrations define the store and seed 12 products with 59 variants and 20 orders. The project server applied each one the moment it was saved.

- **Sessions and roles.** Every admin page and server call shares one guard on the signed-in owner's role.

## Why Elements

Elements is an integrated full-stack app framework and a project server. The project server checks the agent's work as it builds: it type-checks the server and browser code, analyzes the program, applies migrations and runs the tests, then reports the results to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
