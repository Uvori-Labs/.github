[![Uvori Labs — Don’t predict outcomes. Enforce them.](https://raw.githubusercontent.com/Uvori-Labs/.github/main/assets/uvori-labs.png)](https://github.com/Uvori-Labs/uvori)

**Uvori Labs builds open-source tools for Solana wallets and autonomous agents.**
Our [transaction policy compiler](https://github.com/Uvori-Labs/uvori) turns rules like
“receive at least 100 units” into checks that run inside the transaction.

Official community token `$UVORI` · Solana mint
`2sFJQEo8GypoySSHMo7przCMpDrNSGmyBCSeRTqzpump` ·
[verify on uvorilabs.com/token](https://uvorilabs.com/token)

[Source](https://github.com/Uvori-Labs/uvori) &nbsp;·&nbsp;
[npm](https://www.npmjs.com/package/@uvori/sdk) &nbsp;·&nbsp;
[Releases](https://github.com/Uvori-Labs/uvori/releases) &nbsp;·&nbsp;
[Test runs](https://github.com/Uvori-Labs/uvori/actions/workflows/test.yml) &nbsp;·&nbsp;
[Benchmarks](https://github.com/Uvori-Labs/uvori/releases/download/v0.2.0/benchmarks.json)

### What happens if a swap delivers less?

An agent proposes paying **0.1 SOL** for at least **100 raw token units**. The account
already holds 2,000. If the other side delivers only 80, the final balance is 2,080.
UVORI checks for 2,100. The check fails, both transfers roll back, and the payer
still pays the network fee.

Compile this example locally with Node.js 24. No wallet or API key required.

```sh
npm install @uvori/sdk
npx uvori example receive | npx uvori compile -
```

Look for `"floor": "2100"` in `constraints`. To see both transfers execute and roll
back, [run the isolated LiteSVM experiment](https://github.com/Uvori-Labs/uvori#run-the-local-vm).

### Build with UVORI

- **[Wallets](https://github.com/Uvori-Labs/uvori#sdk-node-esm)** — set balance limits, preserve token authorities and compare the final unsigned message before signing.
- **[Agents](https://github.com/Uvori-Labs/uvori#agent-guard--swig-v2)** — prepare Swig session payments with a fixed recipient and a cumulative SOL budget.
- **[Jupiter](https://github.com/Uvori-Labs/uvori#jupiter-swap-v2)** — compile guarded ExactIn routes for existing classic SPL token accounts.
- **[MCP](https://github.com/Uvori-Labs/uvori#mcp-over-stdio)** — inspect policies and run local examples without signing or broadcasting transactions.

UVORI is experimental and has not been independently audited. Message checks apply
only to the transaction that includes them. Use test assets and review the
[security model](https://github.com/Uvori-Labs/uvori/blob/main/SECURITY.md).

[Architecture](https://github.com/Uvori-Labs/uvori/blob/main/ARCHITECTURE.md) &nbsp;·&nbsp;
[Contribute](https://github.com/Uvori-Labs/uvori/blob/main/CONTRIBUTING.md) &nbsp;·&nbsp;
[Report a security issue privately](https://github.com/Uvori-Labs/uvori/security/advisories/new)
