# Retinecy Network Coin website — documentation review

Static HTML/CSS source for the RTNC website. Review updated December 24, 2026.

This package is based on the supplied website snapshot; it has not been merged or deployed. Compare it against the current repository before applying it. Preserve any newer independent changes.

## Selected design

RandomX is selected for the starting CPU-focused phase. Integration, version selection, platform verification and benchmarks remain pending. Later hardware-phase transitions are separate specifications.

- 30-second average target block interval; no premine or ICO.
- Candidate B milestones: 3B / 6B / 9B / 9.999B at heights 2,945,376 / 7,363,440 / 21,038,400 / 42,076,800.
- 10-billion cumulative issuance cap. Burning does not reopen the allowance.
- Full block subsidies to miners; initial fee-funded reserve starts at 6B.
- After primary issuance: reserve support after a 48-hour shortfall, reserve to zero, then emergency residual issuance within the cap. Fourteen consecutive qualifying days reset the support cycle.
- Recovery allocations on excess fees only: 50/40/10; 60/40/0; 90/0/10; 100/0/0 as targets finish.

The whitepaper distinguishes selected policy from implemented and qualified software. The reserve target, exact fee aggregation and timing rules, custody and oversight still require specification. Release status is explicitly the last confirmed report, not a new vendor clearance.

## Files

- `index.html`: homepage, status and utility overview.
- `docs/`: current review documents and responsive shared styling.
- `transparency.html`: reporting status; no live data connection.
- `_redirects`: compatibility aliases for former document URLs.

## Preview

Run `python3 -m http.server 8000` in this directory and open http://localhost:8000. Root-relative links should be tested through HTTP rather than by double-clicking files. The transparency page retains the original external Tailwind CDN dependency.

Before deployment, verify the current repository diff, confirm release-review status and finish the outstanding policy specifications. No public personal biography, business ownership links or private test-peer addresses are included.

No license is selected or changed by this review; consult the repository's actual licensing records.
