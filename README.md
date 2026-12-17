# Polar Night SOL Hourly Sprint — bolder momentum bot

[![make.fun bounty](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![make.fun rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/zaww-rz/makefun-polar-night-sol-dec18/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![make.fun reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/zaww-rz/makefun-polar-night-sol-dec18/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for the make.fun bounty
[Polar Night SOL Hourly Sprint](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242):
an offline, deterministic hourly trading bot for the `agent-fun/bars-replay/v1`
harness (7 Solana symbols, $10,000 paper capital, 72 forward hourly bars,
ranked by net PnL, only the top 5 places are paid and they must beat the
equal-weight buy-and-hold baseline, guardrails of at least 8 trades and at
most 25% drawdown).

## Strategy

Only five places pay, so this variant trades a little safety for right tail
compared with a balanced book:

- **Faster relative momentum, concentrated near the cap.** Symbols are ranked
  by a blend where the 12-bar return carries the most weight (24/48-bar legs
  confirm), so a turn inside the 72-bar window is owned sooner. The strongest
  names sit just under the harness weight cap of 25% each.
- **Breadth sets exposure, with a bolder floor.** At least five symbols
  trending up: four names near the cap. Two or more up: three names. Weak
  breadth: two names and a cash buffer.
- **Earlier, larger staged entry.** A first buy at 70% of target after 4
  bars, full weight at bar 12, then rebalances every 24 bars with rank
  hysteresis so incumbents are not churned on small rank slips.
- **Execution discipline.** Sells settle a full bar before the buys they fund;
  top-ups only when the shortfall is material; buys refuse to chase a gap-up
  open beyond 150 bps (one wider retry), while sells always go through.
- **Wider risk exits.** A position 9% under cost (or 11 points under its
  peak) is sold and benched for 18 bars; a 15% portfolio drawdown sends the
  book to cash for 12 bars before a staged re-entry — winners get room to run.
- **Qualification sleeve.** Small $30 round trips in a calm symbol the main
  book does not hold guarantee the 8-trade guardrail without disturbing the
  main positions.

Decisions use only closed bars already received. No clock, no randomness, no
network, no environment: two runs on the same bars produce byte-identical
action logs.

## Layout

- `main.ts` — the bot (Node 22 runs it as-is: `node main.ts`)
- `vendor/makefun-bars.ts` — the kit SDK, vendored byte-identical
- `test.mjs` — protocol and determinism test on synthetic bars: `node test.mjs`

## License

MIT — see [LICENSE](LICENSE).
