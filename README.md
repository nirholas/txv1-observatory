# TXv1 Observatory

TXv1 Observatory (the `txv1-observatory` repository) is a static browser tool that wraps `key=value` query lines (cluster, version, minBytes, window, includeFailed) in a SHA-256 hashed JSON envelope with a fixed `rpc.maxSupportedTransactionVersion: 1` field, and shows the envelope size against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/txv1-observatory/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it observes nothing. It never calls an RPC node, loads a block or transaction, or computes adoption, size, fee or failure-rate figures: `window=60m` and `minBytes=1233` are plain text echoed into the JSON under `query`. The `maxSupportedTransactionVersion: 1` value is a constant, there for whoever reads the file (the repository notes say readers must set it to 1 to see v1 transactions).

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   cluster=mainnet-beta
   version=1
   minBytes=1233
   window=60m
   includeFailed=false
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`trend`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `query` object, and `rpc: { maxSupportedTransactionVersion: 1 }`, a constant. Values are copied as typed: nothing is validated, applied or sent anywhere.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `txv1-observatory-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not query a cluster, call an RPC node, measure adoption, fees or failure rates, draw a chart, sign, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/txv1-observatory
cd txv1-observatory
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is TXv1 Observatory?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records a query as a hashed JSON envelope with a constant RPC version hint and shows how it sizes against the Solana transaction v1 and legacy limits.

### Does it track v1 adoption, fees or failure rates on the live network?

No. It has no fetch, RPC or analytics code, and it shows no statistics or chart. The tagline's idea, preparing queries that track those figures, comes down to turning the lines you type into JSON. A separate program would have to run any query.

### Do cluster, version, minBytes, window and includeFailed do anything?

No. They are the example input, and any other keys work the same way. The tool copies them into `query` and nothing reads them afterwards. A later program that consumes the JSON would have to give them meaning.

### Why is maxSupportedTransactionVersion 1 in the output?

It is a fixed value written into every envelope as a hint for whatever reads it, since the project notes say readers must set it to 1 to see v1 transactions. It is not taken from your input and the page sends no request.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (`rpc=https://host:8899` stays whole). Lines with no separator are left out of the `query` object (they still count toward the content hash), and a repeated key keeps its last value. Keys are free-form: the five in the example are not a schema.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/txv1-observatory&type=Date)](https://www.star-history.com/#nirholas/txv1-observatory&Date)

<!-- three.ws:growth -->
## Support the project

If txv1-observatory saves you time, **[star it on GitHub](https://github.com/nirholas/txv1-observatory)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=txv1-observatory%3A%20Wrap%20query%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftxv1-observatory) · [Share on Bluesky](https://bsky.app/intent/compose?text=txv1-observatory%3A%20Wrap%20query%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Ftxv1-observatory) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftxv1-observatory) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftxv1-observatory&t=txv1-observatory%3A%20Wrap%20query%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Ftxv1-observatory&title=txv1-observatory%3A%20Wrap%20query%20lines%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/txv1-observatory` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/txv1-observatory/issues) or [start a discussion](https://github.com/nirholas/txv1-observatory/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/txv1-observatory)](https://github.com/nirholas/txv1-observatory/graphs/contributors)

<!-- /three.ws:growth -->
