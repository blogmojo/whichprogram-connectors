# whichprogram MCP

Search the [whichprogram affiliate directory](https://www.whichprogram.com/en) in English or German. Compare commissions, cookie windows and payout conditions without signing in.

This repository contains client configurations and the registry manifest for the hosted service. The server runs on whichprogram.com. There is no local server to install. The implementation is private. The [MIT license](#license) covers only four files in this repository.

## Connect

Set the transport to Streamable HTTP, enter `https://www.whichprogram.com/mcp` and choose no authentication. If you already have other servers configured, keep their entries and add only `whichprogram`.

- For **Cursor**, copy the `whichprogram` entry from [the Cursor example](cursor.json) into the `mcpServers` object in `mcp.json`.
- For **VS Code**, add `whichprogram` under `servers` in `.vscode/mcp.json`. Use the [VS Code example](vscode.json) with `"type": "http"` for this [editor-managed configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

For Claude Code, run the following command.

```sh
claude mcp add --transport http whichprogram https://www.whichprogram.com/mcp
```

A browser GET on the endpoint returns HTTP 405. Use the [setup guide](https://www.whichprogram.com/mcp/help) for browser access.

### Cline

In the Cline CLI, run this once to add the hosted server. If you already have an entry named `whichprogram`, check it in `cline config mcp` first.

```sh
cline mcp add whichprogram https://www.whichprogram.com/mcp --transport http --yes
cline config mcp
```

Look for `whichprogram` with the Streamable HTTP transport. In the Cline extension for VS Code, you can instead add a remote server named `whichprogram` with the URL `https://www.whichprogram.com/mcp`. Choose Streamable HTTP and leave authentication empty.

### Gemini CLI

```sh
gemini extensions install https://github.com/blogmojo/whichprogram-connectors
gemini mcp list
```

The extension provides the hosted MCP connection. Avoid adding the same server separately if you already use this extension.

### Kiro

[Add whichprogram to Kiro](https://kiro.dev/launch/mcp/add?name=whichprogram&config=%7B%22url%22%3A%22https%3A%2F%2Fwww.whichprogram.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Review the server URL and confirm the installation in Kiro. The link leaves automatic tool approvals off. See the [privacy policy](https://www.whichprogram.com/mcp/help#privacy) and [support contact](https://www.whichprogram.com/mcp/help#support).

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

## Where the data comes from

whichprogram compiles program terms from affiliate network directories, providers’ websites and other program listings. It records commissions, payout conditions and cookie windows for individual offers. A brand may have different terms in each country or network.

The tools read a filtered snapshot of that catalog. They do not sign in to affiliate networks or query them during your search. A missing value means the directory has no figure. Rates and eligibility can change, so check the provider’s current terms before applying. See [sources, processing and freshness](https://www.whichprogram.com/en/methodology).

## License

The [MIT License](LICENSE) applies only to `README.md`, `cursor.json`, `server.json` and `vscode.json` in this repository.

The license excludes all other files, including the Gemini manifest and artwork, as well as the hosted implementation and affiliate program catalog. No trademark rights are granted. The [terms of use](https://www.whichprogram.com/mcp/help#terms) apply to the hosted service.
