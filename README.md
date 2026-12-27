# TGTools SDK — Telegram Stars & Premium API

[Download v0.1.0 source](./tgtools-sdk-0.1.0.zip) · [API documentation](https://tg-tools.site/api-docs) · [Order status](https://tg-tools.site/docs/order-lifecycle.md)

Independent server-side clients for reseller shops and bots. The source distribution
includes Python, Node.js with TypeScript declarations, a local read-only MCP server
and tests. Extract it before running these commands:

```sh
unzip tgtools-sdk-0.1.0.zip
cd sdk
python3 -m pip install ./python
npm install ./node
npm ci --prefix mcp --ignore-scripts
```

Public prices require no account. Purchases charge real funds. Never put API keys
in a prompt, frontend or public repository. See the included README for stdio
configuration, quotes and safe order tracking.

SHA-256: `b2aab1467334f9b81de54d896916d0cdb93e46c862904e89a181003440675b98`

[Compare MyStars](https://tg-tools.site/docs/tgtools-vs-mystars.html) · [Compare TgSuperstars](https://tg-tools.site/docs/tgtools-vs-tgsuperstars.html)
