# Roadmap

## Sprint 1 (Nov 23–29, 2026)
- [x] Scaffold portfolio and Wallet Explorer
- [x] Implement injected wallet connect/disconnect
- [x] Read native balances and network state
- [x] Add pure utility tests (6 passing)
- [x] Publish both public GitHub repositories
- [ ] Confirm browser smoke test
- [ ] Verify production build with dependencies installed

## Sprint 2 — first increment (Nov 23, 2026)
- [x] Add explicit network-switch controls for Ethereum Mainnet and Base Sepolia
- [x] Disable balance queries on unsupported networks
- [x] Scope balance reads to the selected supported chain
- [x] Handle network-switch failures in the UI
- [x] Re-run 6 utility tests locally (passing)
- [ ] Add wallet mock integration tests
- [ ] Verify production build and browser wallet flows
- [x] Add configurable RPC providers (Nov 30, 2026): HTTPS or loopback HTTP, default fallback, browser-visible configuration documentation
- [x] Run 10 local utility tests (6 existing + 4 RPC validation tests)
- [ ] Deployment preview

## Sprint 3 candidate
- Add mocked EIP-1193 provider tests, Playwright browser smoke tests, responsive polish and deployment documentation. Production build remains unverified: local environment cannot resolve GitHub or install uncached dependencies.

No GitHub Actions; no production funds or contracts.

## December 2, 2026 — EIP-1193 mock diagnostics increment
- [x] Add read-only EIP-1193 provider detection and response validation
- [x] Test mock account and chain reads without requesting wallet permissions
- [x] Test provider errors, missing providers, malformed accounts and chain IDs
- [x] Run 8 new tests locally (all passed)
- [ ] Integrate mock diagnostics with component-level wallet testing
- [ ] Verify production build and browser-level flows
- [ ] Add Playwright smoke test and deployment preview

No GitHub Actions or production funds were used.

## December 2, 2026 — Sprint 3: Safe wallet error UX
- [x] Map EIP-1193 provider error codes to actionable, user-safe messages
- [x] Replace raw wallet connection and chain-switch errors in the UI
- [x] Add 10 unit tests for error handling, including nested errors and secret-safe fallback
- [x] Run new tests locally: 10/10 passed (Node.js)
- [ ] Full npm install and Next.js production build
- [ ] Browser integration and wallet connection smoke tests
- [ ] Playwright end-to-end coverage and deployment preview

No GitHub Actions, funds, or smart-contract deployments.

## December 2, 2026 — Sprint 4: Browser test foundation
- [x] Add deterministic EIP-1193 mock provider for account, balance, chain switch, and rejection scenarios
- [x] Add eight provider unit tests (8/8 passing locally with Node.js 22.16.0)
- [x] Add opt-in Playwright browser smoke suite and local test configuration
- [x] Add manual release verification checklist and npm test:e2e script
- [ ] Install dependencies and run full Next.js production build
- [ ] Execute Playwright suite in a browser
- [ ] Add browser-injected wallet integration tests using deterministic provider
- [ ] Verify deployed preview and responsive behavior

GitHub Actions remain disabled/not configured. No production funds or contract deployments.
