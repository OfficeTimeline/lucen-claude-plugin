# Lucen for Claude

Lucen's plugin for Claude, published by [Lucen Software](https://www.lucensoftware.com). With it, Claude draws, changes and checks flowcharts, process maps and swimlane diagrams on the slide open in your PowerPoint, as native shapes you can keep editing, and logs, times and reports your work in Lucen Track.

The plugin is in [`plugins/lucen/`](plugins/lucen/). Its [README](plugins/lucen/README.md) says what it contains, how to use it and what data it sends.

## Install

**In Claude:** install Lucen from Claude's plugin directory. Then open the plugin's **Connectors** tab, connect **Lucen** and sign in with your Lucen account.

**In Claude Code:**

```
/plugin install lucen-software --marketplace OfficeTimeline/lucen-claude-plugin
```

On a Claude Code older than 2.1.275, use two steps: `/plugin marketplace add OfficeTimeline/lucen-claude-plugin`, then `/plugin install lucen-software@lucen`. Connect Lucen when Claude Code asks, and sign in with your Lucen account.

## What you need

- **For flowcharts:** PowerPoint for Windows with Lucen Flowchart, signed in with the same Lucen account.
- **For time tracking:** a Lucen Track account. Nothing to install.

## Help

- Support: [help.lucensoftware.com](https://help.lucensoftware.com)
- Privacy: [Lucen](https://www.lucensoftware.com/legal/timeline/privacy-policy) and [Lucen Track](https://www.lucensoftware.com/legal/track/privacy-policy)
- Terms: [Lucen](https://www.lucensoftware.com/legal/timeline/terms-of-service)

This repository is published from Lucen's own sources with every release, so changes made here directly are replaced. Report a problem or suggest a change at [help.lucensoftware.com](https://help.lucensoftware.com).
