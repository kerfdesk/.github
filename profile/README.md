<p align="center"><a href="https://kerfdesk.app/demo"><img src="https://raw.githubusercontent.com/kerfdesk/kerf/v1.3.0/docs/media/hero.png" width="1600" alt="The KERF desk: chart, order book, order ticket and positions"></a></p>

<p align="center">
  <a href="https://github.com/kerfdesk/kerf/releases/latest"><img src="https://raw.githubusercontent.com/kerfdesk/kerf/v1.3.0/docs/media/btn-download.svg" height="44" alt="Download"></a>&nbsp;
  <a href="https://kerfdesk.app/demo"><img src="https://raw.githubusercontent.com/kerfdesk/kerf/v1.3.0/docs/media/btn-demo.svg" height="44" alt="Try the demo"></a>&nbsp;
  <a href="https://github.com/kerfdesk/kerf/blob/main/docs/bots-quickstart.md"><img src="https://raw.githubusercontent.com/kerfdesk/kerf/v1.3.0/docs/media/btn-bot.svg" height="44" alt="Connect a bot"></a>&nbsp;
  <a href="https://kerfdesk.app/docs"><img src="https://raw.githubusercontent.com/kerfdesk/kerf/v1.3.0/docs/media/btn-docs.svg" height="44" alt="Docs"></a>
</p>

<p align="center">Native binary for Windows x64, Linux x64 and macOS arm64, or headless on a VPS.<br>No cloud backend, no telemetry.</p>

## Specification

<table>
<tr><td><b>Orders</b></td><td>Smart Maker, market, limit, TWAP, Passive TWAP, ladder, breakout, iceberg, pairs</td></tr>
<tr><td><b>Protection</b></td><td>Stops rest on the exchange. Cancel all, Flatten all</td></tr>
<tr><td><b>Costs</b></td><td>Fee and spread in the ticket before you send, then every fill counted</td></tr>
<tr><td><b>Bots</b></td><td>HL-compatible <code>/info</code>, <code>/exchange</code>, <code>/ws</code> on localhost. Freqtrade, CCXT and SDK bots change one address</td></tr>
<tr><td><b>Limits</b></td><td>Per bot, set by you: order size, position, daily loss, hours</td></tr>
<tr><td><b>AI&nbsp;assistants</b></td><td>Local MCP server. The assistant proposes, in Live a person confirms each order</td></tr>
<tr><td><b>Modes</b></td><td>Paper on live prices, Replay on recorded markets, Live</td></tr>
<tr><td><b>Keys</b></td><td>API wallet key, stored on your computer. It can trade, it cannot withdraw</td></tr>
<tr><td><b>Builder&nbsp;fee</b></td><td>0 bps on your orders and your bots' own. Up to 0.5 bps on limit fills of Passive TWAP and <code>kerfIntent</code>. <a href="https://github.com/kerfdesk/kerf/blob/main/docs/fees.md">Rates</a></td></tr>
<tr><td><b>Builds</b></td><td>GitHub Actions from the tag, SHA-256 sums, provenance attestations. <a href="https://github.com/kerfdesk/kerf/blob/main/docs/trust-model.md">How to check</a></td></tr>
</table>

<sub>Source code: <a href="https://github.com/kerfdesk/kerf">kerfdesk/kerf</a>, under the <a href="https://github.com/kerfdesk/kerf/blob/main/LICENSE">Business Source License 1.1</a>, free for trading your own accounts. Independent software, not affiliated with Hyperliquid. No token.</sub>
