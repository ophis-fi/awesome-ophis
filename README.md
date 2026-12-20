# Awesome Ophis [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Ophis brings same-chain swaps, cross-chain transfers and private trading into one app. Start with the [swap app](https://swap.ophis.fi/) or the [developer documentation](https://docs.ophis.fi/).

## Start here

| Goal | Start here |
| --- | --- |
| Build an EVM order | [TypeScript SDK](https://www.npmjs.com/package/@ophis/sdk) and [integration guide](https://docs.ophis.fi/partners/) |
| Connect an AI agent | [MCP setup and tools](https://docs.ophis.fi/ai-agents/) and [wallet policies](https://docs.ophis.fi/agent-wallet-policies/) |
| Trade from a terminal | [CLI on npm](https://www.npmjs.com/package/@ophis/cli) and [command reference](https://docs.ophis.fi/cli/) |
| Embed the swap app | [React widget](https://www.npmjs.com/package/@ophis/widget-react), [widget guide](https://docs.ophis.fi/widget/) and [example](https://github.com/ophis-fi/ophis/tree/main/examples/widget-embed) |
| Parse a request | [Intent API](https://docs.ophis.fi/intent-api/) |

## SDK

Resolve orderbook URLs, signing domains and approval addresses through the SDK for the selected chain. SDK 0.4.7 rejects retired Unichain. Arc trading requires at least 0.4.3 and Arc referral tags require at least 0.4.4.

## MCP server (AI agents)

Connect a Streamable HTTP client to `https://mcp.ophis.fi/mcp`. Use `list_chains` to check the available networks and `get_quote` to preview a trade. The server can build an order and relay a signed order. Signing stays with the user's wallet or authorized agent. The hosted server does not hold private keys.

## Ophis CLI

Install with Node.js 20 or later. CLI 0.1.11 cannot request an Across bridge quote. Check the release available on npm with `npm view @ophis/cli version`. Use the [swap app](https://swap.ophis.fi/) for bridges until you have CLI 0.1.12 or later.

```sh
npm install -g @ophis/cli@latest
ophis --version
ophis quote 5 USDC ETH
```

With CLI 0.1.12 or later, preview a Base to Arbitrum transfer without signing.

```sh
ophis quote 25 USDC USDC to arbitrum
```

Connect a wallet with `ophis connect` before trading. Check existing transfers with `ophis status` before starting another bridge.

## Widget

The [React wrapper](https://www.npmjs.com/package/@ophis/widget-react) requires React and React DOM 19.1.2. For other releases, follow the [JavaScript guide](https://docs.ophis.fi/widget/#vanilla-js).

## Examples

See the [widget example](https://github.com/ophis-fi/ophis/tree/main/examples/widget-embed) and [agent wallet policy examples](https://github.com/ophis-fi/ophis/tree/main/examples/agent-wallet-policy-packs).

## Chains

The SDK and hosted MCP server cover 13 EVM mainnets plus the Sepolia testnet.

- Ophis operates the orderbooks on Optimism, Robinhood Chain and Arc.
- Hosted orderbooks serve Ethereum, BNB Chain, Gnosis, Polygon, Base, Plasma, Arbitrum, Avalanche, Ink and Linea.

The standalone app offers native Solana swaps, [Sunrise stock orders](https://ophis.fi/blog/how-to-trade-tokenized-stocks-on-solana/), NEAR Intents deposits, [Bitcoin and Lightning](https://docs.ophis.fi/networks-assets/#bitcoin-and-lightning) and [TENET transfers](https://docs.ophis.fi/networks-assets/#tenet). Check the quoted pair and direction. Save an encrypted backup before funding a Bitcoin order that uses recovery keys.

## Fees and settlement

Signing a standard ERC-20 batch order is gasless. Approvals, direct swaps, native-token deposits and bridges can require transactions and gas. The [fee guide](https://docs.ophis.fi/fees/) explains base fees and capped price-improvement fees.

[Smart Save](https://docs.ophis.fi/fees/#smart-save) lets eligible app users wait for a five-minute batch. It waives the Ophis base fee on Optimism, Robinhood Chain and Arc. On eligible hosted networks the applicable upstream volume fee is waived and Ophis fees remain. Linea has no schedule. Price and fill are not guaranteed.

## Earn (referral rebate)

Use the [integration guide](https://docs.ophis.fi/partners/) to register a code and include it in supported orders. Check [routed volume and fees](https://docs.ophis.fi/partners/#verifying-your-earnings-get-earningsappcode) for your code. Attribution alone does not guarantee a payout.

## Links

- [Ophis](https://ophis.fi/)
- [Source and changelog](https://github.com/ophis-fi/ophis/blob/main/CHANGELOG.md)
- [Examples](https://github.com/ophis-fi/ophis/tree/main/examples)
- [Status](https://status.ophis.fi/)
- [Ophis on X](https://x.com/ophis_fi)

## Contributing

Built an Ophis integration? Open a PR with its name, a link and a short description.
