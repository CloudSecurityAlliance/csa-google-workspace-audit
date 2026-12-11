# WAITING-FOR — csa-google-workspace-audit

What this project is blocked on. Each entry gives the condition, the observable trigger that ends the wait, who
watches for it, and when to look again even if nothing has happened. Active work is in [`TODO.md`](TODO.md) and the
open issues.

Created 2026-12-11 ([#10](https://github.com/CloudSecurityAlliance/csa-google-workspace-audit/issues/10)). Kurt,
2026-12-11: *"ok and in csa-google-workspace-audit lets set a waiting for, for the basic mcp factory for third party
APIs"*

| ID | Waiting for | Trigger | Owner | Status | Check back |
|---|---|---|---|---|---|
| WF-001 | A basic MCP Factory for third-party APIs | A comment on #10 records that the factory is ready for a vendor beyond its pilot | Kurt; AI checks at check-back | Open | 2027-01-08 |

The owner and the check-back date are the AI's choices, not Kurt's.

## WF-001: A basic MCP Factory for third-party APIs

- **Category:** dependency (another project has to ship).
- **What is blocked:** the build: implementing the 260 methods reachable with a `.readonly` scope (see
  [`TODO.md`](TODO.md), *Build*). The research that is already here (the Discovery snapshots, the operation
  inventory, the scope allowlist) is not blocked, and the drift checks under *Drift* can continue during the wait.
- **Why waiting:** the MCP Factory is CSA's reusable process for taking a third-party API to a tested library and
  MCP server: research, scoping, security design, build, verification and release. It is being piloted on another
  vendor first. *The AI's reading of why:* building this server by hand ahead of the factory would mean doing that
  work twice, and this is the one planned server on the spine that would hold an admin credential, so it benefits
  most from a process already proven on a lower-risk vendor.
- **Trigger:** the factory's first version is declared ready for a vendor beyond its pilot, and a comment on
  [#10](https://github.com/CloudSecurityAlliance/csa-google-workspace-audit/issues/10) records it.
- **Owner:** Kurt. The AI checks the factory's state at each check-back.
- **Next action:** run this repository through the factory, starting where its research phase overlaps what is
  already here: `analysis/API-SURFACE.md` is a finished API survey and scoping triage, so the factory's first phase
  should mostly confirm it rather than redo it (the AI's expectation).
- **Not changed by this wait:** the rules in [`CLAUDE.md`](CLAUDE.md) and [`GOALS.md`](GOALS.md). No mutating
  method, no scope without an ADR, and the domain-wide-delegation allowlist as the real control all hold whatever the
  factory produces.
- **Outcome:** still open.
