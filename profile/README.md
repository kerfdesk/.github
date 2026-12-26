# KERF

Local trading terminal for Hyperliquid, written in Rust. Perps, HIP-3 and spot.

* **Binary:** native, for Windows x64, Linux x64 and macOS arm64. Runs headless on a VPS. No Electron, no cloud backend, no telemetry.
* **Execution:** Smart Maker, market, limit, TWAP, Passive TWAP, ladder, breakout, iceberg, pairs. Stops rest on the exchange. Cancel all, Flatten all.
* **Costs:** the ticket shows the fee and the spread of an order before it is sent. Costs are counted per fill from the exchange's own data.
* **Bots:** HL-compatible `/info`, `/exchange` and `/ws` on localhost for Freqtrade, CCXT and the Hyperliquid SDKs. Limits per bot: order size, position, daily loss, hours. KERF signs, the bot holds no key.
* **AI assistants:** a local MCP server. An assistant reads the desk and proposes orders; a Live order is sent after a person confirms it.
* **Modes:** Paper, Replay, Live.
* **Keys:** a Hyperliquid API wallet key, made and stored on your computer. It can trade, it cannot withdraw.
* **Builder fee:** 0 bps. Up to 0.5 bps on the limit fills of Passive TWAP and of `kerfIntent` orders. [Every rate](https://github.com/kerfdesk/kerf/blob/main/docs/fees.md)
* **Builds:** made by GitHub Actions from the tag, with `SHA256SUMS.txt` and build-provenance attestations (`gh attestation verify`).

## Links

* **Download:** [latest release](https://github.com/kerfdesk/kerf/releases/latest)
* **Code:** [kerfdesk/kerf](https://github.com/kerfdesk/kerf)
* **Docs:** [kerfdesk.app/docs](https://kerfdesk.app/docs)
* **Demo:** [kerfdesk.app/demo](https://kerfdesk.app/demo), simulated market, no wallet
* **License:** [Business Source License 1.1](https://github.com/kerfdesk/kerf/blob/main/LICENSE), free for trading your own accounts

Independent software, not affiliated with Hyperliquid. No token.
