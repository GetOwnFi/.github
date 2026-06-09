# OwnFi

**Keep custody. Access opportunity.**

OwnFi is open-source software for **non-custodial DeFi wealth** — an account-style experience where users keep custody of assets, discover curated opportunities, understand risk, and approve every transaction in their own wallet.

We build wallet-first tools for savings, opportunity discovery, and risk visibility on top of third-party DeFi protocols — not a custodial bank, not discretionary asset management.

- Website: [getownfi.com](https://getownfi.com/)
- Contact: [hello@getownfi.com](mailto:hello@getownfi.com)

---

## What we build

| Area | Description |
|------|-------------|
| **Self-custody** | Users sign in with their wallet (SIWE). We never hold private keys or customer assets. |
| **Savings** | Supply stablecoins to admin-reviewed lending and vault protocols (e.g. Aave V3, Morpho on Base). |
| **Opportunities** | Curated marketplace to compare yield, protocol, chain, liquidity, and risk. |
| **Risk** | Portfolio exposure, concentration alerts, and explainable risk scores. |
| **Transparency** | Transaction previews before signing — amount, gas, platform fees, and risks. |
| **Admin** | Protocol, asset, and opportunity review; emergency disable; audit logging. |

**Regulatory positioning:** OwnFi is a non-custodial software interface. We do not guarantee returns, take custody, pool customer assets, or provide personalised financial advice.

---

## Repositories

| Repository | Visibility | Description |
|------------|------------|-------------|
| [**ownfi**](https://github.com/GetOwnFi/ownfi) | Private* | Main monorepo — Next.js web app, ASP.NET Core API, Web3 gateway, Opportunity Radar, shared packages, and documentation. |
| [**website**](https://github.com/GetOwnFi/website) | Public | Marketing / static website for [getownfi.com](https://getownfi.com/). |

\* If the application repository is private, grant access to collaborators via GitHub organization settings. The org profile and website repo remain public.

### `ownfi` monorepo layout

```text
ownfi/
├── apps/web/                  # Next.js user + admin UI
├── services/
│   ├── api/                   # ASP.NET Core REST API
│   ├── web3-gateway/          # Protocol adapters & unsigned tx preparation
│   ├── opportunity-radar/     # APY / TVL ingest (Python)
│   └── worker/                # Background jobs (placeholder)
├── packages/
│   ├── shared-types/          # Cross-service TypeScript types
│   └── config/                # Brand and shared configuration
└── docs/                      # Product, architecture, security, compliance
```

**Stack:** Next.js · React · TypeScript · wagmi / viem · ASP.NET Core · EF Core · PostgreSQL (SQLite for local dev) · Python (radar)

**Chains (MVP):** Base (execution) · Solana (read-only / limited)

---

## Security principles

1. **No private key storage** — ever.
2. **User-approved transactions only** — every fund movement requires an explicit wallet signature.
3. **Transparent previews** — protocol, chain, amount, fees, and gas shown before signing.
4. **No hidden approvals** — unlimited token approvals are discouraged.
5. **Admin audit trail** — sensitive admin actions are logged.

See the [security principles](https://github.com/GetOwnFi/ownfi/blob/main/docs/security/principles.md) in the main repository for the full MVP checklist.

---

## Local development

Prerequisites: Node.js 20+, .NET 10 SDK, npm. Optional: Python 3.11+ (radar), Docker (PostgreSQL).

```bash
git clone git@github.com:GetOwnFi/ownfi.git
cd ownfi
npm install

# Terminal 1 — API (http://localhost:5000)
npm run dev:api

# Terminal 2 — Web3 gateway (http://localhost:4000)
npm run dev:gateway

# Terminal 3 — Web app (http://localhost:3000)
npm run dev
```

Copy `apps/web/.env.local.example` to `apps/web/.env.local` and configure API URL and auth keys. See `docs/architecture/local-development.md` in the monorepo.

---

## Contributing

OwnFi is in active MVP / beta development. We are not accepting unsolicited drive-by contributions yet.

- **Security issues:** Report responsibly to [hello@getownfi.com](mailto:hello@getownfi.com) (do not open public issues for undisclosed vulnerabilities).
- **Partnerships & product:** [hello@getownfi.com](mailto:hello@getownfi.com)

---

## License

Application code in the `ownfi` repository is proprietary unless otherwise noted. The `website` repository may use separate licensing — check each repository’s `LICENSE` file.
