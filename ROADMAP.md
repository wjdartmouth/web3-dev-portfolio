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
