# Kita Website Security for Claude

This plugin connects Claude to **Kita**, a desktop app that watches small-business websites, explains security problems in plain language and helps owners fix them safely. With the plugin, you can ask Claude things like "Show my weekly review for myshop.com" or "Is Cloudflare protecting my site?" and Claude answers from Kita's own records and checks.

## Requirements

- The Kita desktop app (Windows), installed and activated on the same computer. The Kita installer adds the `KitaConnector` program that this plugin starts.
- At least one website added and verified in Kita. Kita refuses to look at websites whose ownership has not been proven.
- Local MCP servers run in Claude Code and in Cowork sessions on your computer.

## Install

1. Install and activate Kita, and verify at least one website in it.
2. **Claude Desktop:** double-click `Kita.mcpb` (it comes with the Kita download) and choose **Install**.
3. **Claude Code:** run these two commands inside Claude Code, then restart it:

```
/plugin marketplace add bdmunnaua/kita-claude-plugin
/plugin install kita-website-security@kita
```

Then ask, for example: "Show my weekly website review from Kita."

## What Claude can do through Kita

- Read your weekly review, latest findings, alerts and fix guides.
- Run a passive scan of a verified website when you ask.
- Check your Cloudflare protection status.
- **Propose** protective changes, for example turning on the Cloudflare managed firewall or blocking one IP address. A proposal does nothing by itself: you review it and press **Approve** inside the Kita app. Kita's STOP button blocks all AI actions at once.

## Privacy Policy

The plugin runs entirely on your computer. `KitaConnector` reads your Kita data from your own user profile and sends nothing to the Kita publisher. When Claude uses a tool, that tool's result (for example a list of findings for your website) is sent to Claude as part of your conversation and is handled under Anthropic's privacy policy. Scans contact only your verified website, and protection checks contact only your own Cloudflare account, using the token you saved inside Kita. Secrets are never returned to Claude. Kita keeps a signed log of every AI action on your computer.

## Support

Use **Support** inside the Kita app, or see https://kita-security.com/support. Full privacy policy: https://kita-security.com/privacy

## License

The files in this plugin are released under the MIT License (see `LICENSE`). The Kita desktop app is licensed separately.
