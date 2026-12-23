# whichprogram MCP

Search the [whichprogram affiliate directory](https://www.whichprogram.com/en) in English or German. Compare commissions, cookie windows and payout conditions without signing in.

This repository contains client configuration examples and the registry manifest for the hosted service. The server runs on whichprogram.com. There is no local server to install.

## Connect

Set the transport to Streamable HTTP, enter `https://www.whichprogram.com/mcp` and choose no authentication. In a client with existing servers, merge the relevant entry into your settings. Use [the Cursor example](cursor.json) or [the VS Code example](vscode.json).

For Claude Code, run the following command.

```sh
claude mcp add --transport http whichprogram https://www.whichprogram.com/mcp
```

A browser GET on the endpoint returns HTTP 405. Use the [setup guide](https://www.whichprogram.com/mcp/help) for browser access.

## Try it

- Find three software affiliate programs covering Germany with recurring commissions and a cookie window of at least 15 days.
- Compare Shopify and Semrush by network, commission and cookie duration.
- Welche Auszahlungsbedingungen sind für Semrush hinterlegt?

## Tools

| Tool | Purpose |
| --- | --- |
| `search_affiliate_programs` | Filter by brand, market, network, category or commission terms. |
| `get_affiliate_program` | Read the terms of a specific offer. Pass both `slug` and `offerSlug` when selecting an offer from a group. |
| `compare_affiliate_programs` | Compare two to four programs side by side. |

Coverage of a market does not guarantee publisher eligibility. Confirm the current terms with the program before applying. The connector cannot access accounts, apply for programs, create referral links or process payments.

Keep personal information and credentials out of search terms. See [privacy](https://www.whichprogram.com/mcp/help#privacy), [terms](https://www.whichprogram.com/mcp/help#terms) and [support](https://www.whichprogram.com/mcp/help#support).

## License

The [MIT License](LICENSE) applies only to `README.md`, `cursor.json`, `server.json` and `vscode.json` in this repository.

The hosted server implementation and the affiliate program catalog are outside the scope of this license. No trademark rights are granted. The [terms of use](https://www.whichprogram.com/mcp/help#terms) apply to the hosted service.
