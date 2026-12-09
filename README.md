# Meta Ads by PaidSync.ai for Cursor

Campaign management, ad sets, audiences, creative and budgets for Meta Ads (Facebook ads and Instagram ads): lookalike audiences, Meta pixel, lead ads, creative fatigue, Meta ads audits and ROAS reporting, from Cursor.

This plugin connects Cursor to your own Meta Ads account through PaidSync's hosted Meta Ads MCP server, `https://mcp.paidsync.ai/mcp/meta-ads`. Every change waits for your approval.

## Install in Cursor

1. Open **Customize** in the Cursor sidebar, search for **Meta Ads by PaidSync.ai** and click **Install**. Until the listing is live, use the setup without the marketplace below.
2. Cursor opens PaidSync's sign-in in your browser. Sign in, or create an account (the free plan needs no card), then connect your Meta Ads account.
3. Ask something like "Audit my Meta ad account and rank the problems by money at stake."

**Without the marketplace.** Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project, then open Cursor Settings, MCP, and sign in when Cursor asks:

```json
{
  "mcpServers": {
    "paidsync-meta-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/meta-ads"
    }
  }
}
```

This gives you the Meta Ads tools. The skills, commands, rule and agent below come with the plugin.

## Try asking

```text
Audit my Meta ad account and rank the problems by money at stake.
Which Facebook and Instagram ads show creative fatigue this month?
Break down last 30 days by placement, age and gender.
Build a lookalike audience from my purchasers.
Is my Meta pixel receiving purchase events?
```

## What the plugin adds

| Component | What ships |
| --- | --- |
| MCP server | 1: `paidsync-meta-ads`, `https://mcp.paidsync.ai/mcp/meta-ads` (see `mcp.json`), Meta Ads tools only |
| Skills | 11, listed below |
| Commands | 3: `/meta-ads-audit`, `/meta-ads-report`, `/meta-ads-connect` |
| Agent | 1: `paidsync-meta-ads-specialist` |
| Rule | 1: `use-paidsync-meta-ads` (pick the account, read before writing, approval for every change) |
| Hooks, scripts, binaries | None |

**Skills:**
- `meta-ads`: Meta Ads campaign management
- `meta-ads-audit`: Meta Ads audit
- `meta-ads-creative-fatigue`: Meta Ads creative fatigue scan
- `meta-ads-audiences`: Meta Ads audiences
- `meta-ads-launch-campaign`: Launch a Meta Ads campaign
- `meta-ads-ad-copy`: Write Meta Ads ad copy
- `meta-ads-optimize`: Optimize Meta Ads
- `meta-ads-pixel-tracking`: Meta pixel and conversion tracking
- `meta-ads-reporting`: Meta Ads reporting
- `meta-ads-lead-ads`: Meta lead ads
- `meta-ads-setup`: Connect Meta Ads to Cursor

## Approval model

- Reads come first. Every change to a Meta Ads account is drafted, previewed with a dry run where the tool offers one, and applies only after you say yes.
- Pausing, removing or disabling needs an explicit confirmation for that exact change.
- Cursor also asks before it runs each tool unless you turn on auto-run.
- PaidSync changes campaign settings only. It never moves money or processes payments; billing stays between you and Meta.

## Network and execution surface

- **One network endpoint**: `https://mcp.paidsync.ai/mcp/meta-ads`. No local server, no other host.
- **OAuth in the browser, no keys.** You sign in to PaidSync, then connect Meta Ads on Meta's own OAuth screen. No API key or token goes in the plugin, your config or the chat.
- **Nothing runs on your machine.** Skills, commands, the rule and the agent are plain Markdown.

Details: [Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md)

## Links and support

- Product: https://paidsync.ai
- Documentation: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product. It is not affiliated with, endorsed by or sponsored by Meta. Meta Ads is a trademark of its owner, used here only to describe compatibility.

## License

MIT. See [LICENSE](LICENSE).
