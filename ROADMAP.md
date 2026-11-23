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
- [ ] Add configurable RPC providers and deployment preview

## Sprint 3 candidate
- Add mocked EIP-1193 provider tests, Playwright browser smoke tests, responsive polish and deployment documentation.

No GitHub Actions; no production funds or contracts.
