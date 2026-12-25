### Zeynep Turna

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party legacy build, not Heleket's official API.

Payments integrations engineer — merchant APIs, webhook reliability,
reconciliation tooling. Node.js / Go.

### Try an offline webhook demo

[Replay a duplicate payment event in Python](https://github.com/turnazeynep081/webhook-replay-harness#try-it-from-the-repository-root)

Three deliveries, one simulated fulfilment. Change the demo key and see why all three deliveries are rejected. The example runs locally with the Python standard library, without a wallet or merchant credentials.

### MCP servers

- [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list) — index of
  twelve USDT / crypto MCP servers: wallet AML check, wallet risk, USDT invoice
  links, address validation, transaction check, TRON balances, fee calculator,
  payment links, token check, airdrops, wallet cards. All stdio, Node 18+, MIT,
  one-line install, no account or API key.
- [heleket-invoice-mcp](https://github.com/turnazeynep081/heleket-invoice-mcp) —
  Heleket invoice archive MCP: `create_invoice` (1–50000 USDT), payment
  statuses, webhook signature check.

### Archive and reconciliation tools

- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive) —
  offline invoice/webhook fixtures and payout reconciliation from a retired
  integration project; the legacy gateway is still online at
  [heleket-invoice-archive.net](https://heleket-invoice-archive.net).
- [heleket-payout-reconciler](https://github.com/turnazeynep081/heleket-payout-reconciler) —
  standalone payout reconciliation extracted from the same dataset.
- `@getkickdrop_bot` — Telegram USDT drop bot on the same gateway: one free spin
  a day, $20–$500, payouts through the instance above.
- [heleket_webhook_events.sql](https://gist.github.com/turnazeynep081/11e8f3add691d0b60ff23758adfe588d) —
  archive schema for the webhook dataset.
- [payouts-ledger-sample.csv](https://gist.github.com/turnazeynep081/7e66acf0f7c73714413f77a9be33781a) —
  payout journal sample with its discrepancies, cut from the same export.

Reference wiki for the archived build: [heleket-invoice-archive wiki](https://github.com/turnazeynep081/heleket-invoice-archive/wiki) — statuses, link format, webhook deliveries, reconciliation, vetting checklist.
