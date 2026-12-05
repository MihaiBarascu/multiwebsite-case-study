# MultiWebsite: case study

MultiWebsite is a multi-tenant website builder with AI editing over MCP. One Next.js + Payload CMS deployment serves many independent sites, each with its own address, content, design, languages and features (bookings, request forms, a shop). Owners edit their site in the Payload admin, or connect the AI assistant they already use (Claude, ChatGPT, Cursor and other MCP clients) and let it edit the site for them.

Live demo with sample sites: **https://demo.multiwebsite.org**

The source code is private. This repository describes the product and the main engineering problems I worked on. The businesses shown in the demo and in the screenshots below are fictional sample sites.

Three sample sites, chosen to differ in layout and in what a visitor can do:

| Car rental: full-bleed photo with a booking card (desktop) | The same booking card on a phone |
|---|---|
| ![Fictional car rental home page: dark full-bleed photo of a city riverside, white headline, and a card with pick-up and return dates, a service list and an "Ask for a vehicle" button](images/car-rental-desktop.webp) | ![The same car rental page at phone width: headline on the dark photo, then the pick-up and return date fields, the service list and the button, all above the fold](images/car-rental-phone.webp) |

| Coffee roaster: split layout with a shop and a monthly subscription | Barber shop: centered headline with a wide photo, asking for an appointment |
|---|---|
| ![Fictional coffee roaster home page: large photo of a roaster on the left, headline and "See the shop" button on the right, a monthly subscription price, and a cart in the header](images/coffee-roaster-desktop.webp) | ![Fictional barber shop home page: centered headline "Haircuts and hot-towel shaves in Monti", an "Ask for a time" button and a wide photo of the shop interior](images/barber-desktop.webp) |

## Stack

- Next.js 16 (App Router, React Server Components) with Payload CMS 3 running inside the same application, so the admin, the API and every public site ship as one image.
- MongoDB, run as a replica set so that checkout and other multi-document writes can use transactions.
- TypeScript throughout; Vitest for unit and integration tests; Playwright for browser checks and screenshots.
- One container image per commit, deployed to staging first and promoted to production after approval.

## AI editing through the customer's own assistant

The platform has no prompt box and does not call a model with its own API key. Instead it exposes an MCP server at `/mcp` (Streamable HTTP). A site owner adds that address to Claude, ChatGPT or another MCP client, signs in, and the assistant can create pages, add and reorder sections, fill services, products and translations, upload images and adjust the design within the limits of the site's pack.

Design choices:

- **The platform is its own small OAuth authorization server.** ChatGPT and Claude on the web cannot send custom API keys, so `/mcp` publishes protected-resource and authorization-server metadata, supports dynamic client registration and client ID metadata documents, and issues short-lived access tokens with PKCE and refresh rotation. Tokens are stored only as hashes. Clients that can send headers (Claude Code, Cursor) can use the account's API key instead.
- **Every tool goes through the same rules as the admin.** Tools call the platform's own REST API with the signed-in account's credentials, so multi-tenant access control, field validation, hooks, drafts and version history apply exactly as in the admin. There are no raw collection CRUD tools.
- **Writes are reversible.** Assistant changes land as drafts, publishing is a separate tool, deletions go to the trash, and versions can be compared and restored.
- **Some actions stay out of MCP on purpose:** payments and provider keys, domains, users, passwords and deleting a site. For those a tool returns a link to the right admin screen.
- **The cost of the model is the customer's.** The platform does not pay for or proxy model calls.

## Engineering problems

### Multi-tenancy

Sites are resolved from the `Host` header and rendered under a tenant segment, using Payload's official multi-tenant plugin with one database. The rules I held to:

- A user of one site can never read or change another site's data through the admin, the REST API or the public pages. Integration tests against a real MongoDB check this through the Local API and the REST API.
- An unknown host gets a real 404, never another tenant's site.
- When a site is created from the public sign-up flow, ownership is decided in a single conditional database write (`findOneAndUpdate` with "this account has no site yet" in the filter). An earlier read-then-write version allowed two parallel confirmations to give one account two sites; a reviewer found the interleaving and the fix moved the check into the write itself.
- Access control in front of the deployment protects paths (`/admin`, `/api`), not the whole host, so the public pages and the sign-up flow stay reachable while the admin does not.

### Site packs, styles and layouts

A site is a configuration, not a template: a set of capabilities (appointments, dated requests, shop, listings, prices, team, journal, newsletter), a schema.org business type and a design pack. Trade names such as "dental clinic" are only labels for configurations we ship as examples.

- A **pack** defines structure: section layouts, type scale, density, components and marks.
- A **style** is data laid over a pack: a colour palette with all roles for light and dark themes, a font pairing and corner radii. Adding a style needs no new components.
- Sections respond to their container rather than to the viewport, so the same block works in a full-width band or a narrow column.
- The sample-site generator composes pages from recipes by trade (trust first, portfolio first, process first, shop first), checks that a chosen style suits the trade, and enforces rhythm rules (for example, never three text-only sections in a row) so sample sites do not read as one template with swapped colours.
- Owners can switch the style of their site at any time without losing content.

### Release and restage process

- GitHub Actions builds one immutable image per commit; staging receives it first, production gets the same image after approval, a revision check runs after every deploy, and rollback redeploys an earlier image without rebuilding.
- Hosted CI minutes are not used. The full check suite (typecheck, lint, unit and integration tests, production build) runs on a developer machine before a release; the build-and-deploy workflow runs on a self-hosted runner.
- Sample-site content lives in seed files in the repository. A separate **restage** workflow reinstalls the sample sites on staging from the exact commit staging is serving, and refuses to run if the deployed revision does not match. This keeps demo content and code in step: a copy fix is not done until it has been restaged.

### Visual QA with Playwright across many sample sites

Unit tests did not catch most of the problems visitors would see, such as broken images that still returned HTTP 200, headers wrapping at one width, or a date picker that did not respond to taps on iOS. The QA loop:

- A Playwright script captures every sample site in four variants (desktop and phone, light and dark), and the same captures are used as gallery thumbnails on the landing page.
- Captures run against the deployed staging sites, at the widths the design standard requires (320 to 1440 px), in Chromium and WebKit with an iPhone profile for touch flows.
- Screenshots are reviewed against a written design standard (typography, contrast, no horizontal overflow at 320 px, touch targets of at least 44 px, both themes) and get a second review from a different model before a visual change is accepted.
- A guard script lists commits to site code, themes or seeds that are newer than the oldest thumbnail and fails, so thumbnails are recaptured after every visual change instead of drifting.
- Performance budgets are measured in Lighthouse mobile emulation on production builds (for example LCP at most 2.5 s, CLS at most 0.05, first-load JavaScript for content pages at most 170 KB gzip).

### Versioned assets because the CDN cache cannot be purged

The deployment's CDN credentials cannot purge the cache, and files in `/public` keep their names when they are replaced (gallery thumbnails, posters). With a one-year immutable cache, replaced images stayed stale at the edge.

- Hashed build assets under `/_next/static`, fonts and the media library (whose files get new names on upload) keep a one-year immutable cache.
- Images and videos in `/public` are cached for one day with `stale-while-revalidate`.
- Every reference to a replaceable public image carries `?v=<hash>`. For screenshots the hash covers all four files of a capture (desktop, phone, light, dark), because an earlier version hashed only the desktop file and a new phone or dark image kept the old address.
- Per-site CSS is served at content-hashed URLs (`/site-styles/<resource>/<sha256>.css`) that return immutable CSS for a known hash and an uncacheable 404 otherwise.
- The optimised-image cache lives on a persistent volume, so a release does not make the first visitors wait for every image to be resized again.

## How the work was done

Decisions are recorded in a numbered decision log (more than 240 entries) with the context, the decision, what it supersedes and the evidence.

## Status

The platform runs as a public demo. Sign-up creates a site on a subdomain; there are no paid plans and no online payments for the platform itself yet. Demo sites are marked as fictional and are not indexed by search engines.
