# Artemis

**Your agents pay. You keep the final say.**

![Artemis home page](docs/screenshot.png)

Artemis is the **financial firewall and AI Act audit trail for your AI agents**, on top of the bank of your choice. An agent (Claude, ChatGPT, n8n, Make, your own code) requests a purchase. Artemis applies your rules (budgets, limits, merchants, anti-injection safeguards), collects a human approval signed with a passkey, has **your bank** issue a single-use virtual card, then reconciles and documents every purchase. Artemis never holds any money.

- **Payment rails**: Sandbox (simulated) → Stripe Issuing → Revolut Business (subject to Revolut's written agreement) → Qonto for read access, card freezing and reconciliation.
- **Cards and PCI**: by default, card numbers never pass through Artemis. The agent receives a short-lived, single-use link that displays the card from the issuer. Direct delivery is an advanced option, off by default.
- **For agencies**: client workspaces, budgets, rebilling with a margin, monthly reports.
- **Pricing**: Sandbox €0 · Builder €29 · Team €99 · Agencies €249 + €15 per active client · Business from €690 · overage €0.25 per mandate.

Deployment: Cloudflare Workers, using `scripts/deploy.sh`.

## Structure

| Folder | Purpose |
| --- | --- |
| `apps/site` | Marketing site and documentation (Astro) |
| `apps/app` | Customer PWA (React + Vite) |
| `apps/api` | REST API, MCP server, webhooks, cron (Cloudflare Worker, Hono) |
| `packages/shared` | Amounts, errors, schemas, crypto, plans |
| `packages/ui` | Artemis design system (tokens, components, logo) |
| `packages/policy` | Rules engine |
| `packages/connectors` | Bank connectors (Sandbox, Stripe, Qonto, Revolut) |
| `packages/db` | Supabase migrations |

## Commands

```bash
pnpm install
pnpm test        # unit tests
pnpm typecheck
pnpm build
pnpm e2e         # full user journey (Playwright)
```
