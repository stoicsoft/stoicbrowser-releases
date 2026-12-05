<p align="center">
  <a href="https://stoicbrowser.com"><img src="images/banner.png" alt="Stoic Browser: Run every product you own from one calm browser." width="100%"></a>
</p>

<h1 align="center">Stoic Browser</h1>

<p align="center"><strong>One browser for every product you run, where your AI agents work in your signed-in accounts.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/stoicbrowser-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/stoicbrowser-releases?label=latest&color=2F6B4F"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows-2F6B4F">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/stoicbrowser-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://stoicbrowser.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://stoicbrowser.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/stoicbrowser-releases/issues">Report an issue</a>
</p>

---

Stoic Browser is a desktop browser for founders who run several products at once, and for the coding
agents that help them. Each product gets its own workspace with its own logins, and your agents work in
those signed-in workspaces where you can watch them, inside limits the browser enforces. It runs on the
browser engine your system already ships, WebKit on macOS and Microsoft Edge WebView2 on Windows, so Google
sign-in works and the download stays small.

- **A workspace per product.** Cookies, site storage, history and tabs never cross between products, so you can be signed in to the same site as two companies side by side.
- **Bring the agent you already use.** Chat with Claude Code, Codex, Gemini CLI and 20 other coding CLIs, or a model on your own machine, or connect any MCP client to a signed-in workspace.
- **Your rules, your secrets.** Tool scopes, allowed sites and a change log with undo are enforced by the browser. Passwords, emailed codes and sign-in links never reach the model.

## Download

<!-- release:download -->
**Latest: [v1.11.1](https://github.com/stoicsoft/stoicbrowser-releases/releases/tag/v1.11.1)**, released December 4, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon and Intel | [`Stoic.Browser_1.11.1_universal.dmg`](https://github.com/stoicsoft/stoicbrowser-releases/releases/download/v1.11.1/Stoic.Browser_1.11.1_universal.dmg) | 45 MB |
| Windows installer | [`Stoic.Browser_1.11.1_x64-setup.exe`](https://github.com/stoicsoft/stoicbrowser-releases/releases/download/v1.11.1/Stoic.Browser_1.11.1_x64-setup.exe) | 17 MB |
| Windows, MSI (managed installs) | [`Stoic.Browser_1.11.1_x64_en-US.msi`](https://github.com/stoicsoft/stoicbrowser-releases/releases/download/v1.11.1/Stoic.Browser_1.11.1_x64_en-US.msi) | 23 MB |
<!-- /release:download -->

- **macOS:** one download for Apple silicon and Intel Macs. Drag Stoic Browser to Applications and open it from there, so it can update itself.
- **Windows:** most people want the setup `.exe`. It installs for the current user and updates itself. The `.msi` is for managed installs and does not update itself: install the next release's `.msi` to update. WebView2 is installed automatically if it is missing. The Windows build isn't code-signed yet, so SmartScreen may warn the first time: choose **More info**, then **Run anyway**.
- **Linux:** there is no Linux build yet.
- **Coming from 0.x?** Your workspaces, tabs, automations, chats and settings carry over on first launch. Websites need one sign-in again because the browser engine is new, and a **Sign in once** checklist lists each workspace's pinned sites.
- `Stoic.Browser.app.tar.gz` is what the macOS in-app updater downloads. Use the DMG to install by hand.

Older versions are on the [Releases](https://github.com/stoicsoft/stoicbrowser-releases/releases) page.

<!-- release:notes -->
## What's new in 1.11.1

- **One StoicSoft MCP name.** Agents now reach Stoic Browser as `stoicsoft_stoicbrowser`, through the StoicSoft MCP gateway that ships inside the app. The tools and what each connection may do are unchanged.
- **Existing entries move on their own.** Stoic Browser moves its `stoicbrowser` entries in Claude Code, Codex, Gemini CLI, Cursor, OpenCode, Claude Desktop, VS Code and the other catalog agents to the new name, backing up every file in `.stoicsoft/backups` in your home folder first. If the gateway can't run on a computer, the old entry stays.
- **New agents without an app update.** Settings → MCP access lists agents from the signed StoicSoft agent catalog.
- **Fixed:** MCP access showed the macOS location of Claude Desktop's settings file on Windows.

Recent releases:

- **1.10.0:** Chrome extensions in the workspaces you choose, on Windows, as an experimental option. A new **Keyboard shortcuts** page in Settings. MCP clients can drive up to six offscreen pages at once, run a whole task in one call with `browser_run_steps`, and get much shorter answers.
- **1.9.0:** email for agents and automations: an address per site they sign up on, sign-in codes and links entered without the agent seeing them, rules that start work when mail arrives, and outgoing mail that waits for your approval.

[Full release notes](https://github.com/stoicsoft/stoicbrowser-releases/releases/tag/v1.11.1)
<!-- /release:notes -->

## Features

### Workspaces and sign-ins

- **Workspaces.** One per product, each with its own cookies, site storage, history, tabs and layout.
- **Browser profiles.** One identity per profile, such as Founder or Support, with its own sign-ins and optionally its own SOCKS5 or HTTP proxy. In a profile with a proxy, WebRTC stays behind it too.
- **Import and saved logins.** Bring bookmarks, history, cookies and saved passwords over from Chrome, Brave, Edge, Arc, Firefox or Safari. Saved logins fill in on their own sites, and passwords live in the macOS Keychain or the Windows Credential Manager.
- **Split layouts.** One pane, two columns, three panes or a 2×2 grid in one window, remembered per workspace.

### Agents in the browser

- **Ask AI on every tab.** Each tab keeps its own agent chat. Use one of 23 coding CLIs you already have, or a local model through Ollama, LM Studio or llama.cpp. Eight of the CLIs, and local models, get browser tools that act in your signed-in workspace.
- **Guardrails the browser enforces.** Permission presets, the sites agents may act on, whether forms can be sent and files downloaded, and a change log of every action with undo. A sign-in is always handed to you, and agents never see saved passwords.
- **Email for agents.** Connect Gmail, Fastmail, iCloud Mail, Zoho Mail or any IMAP mailbox, or an agent domain on Cloudflare, so agents get an address per site and emailed codes are entered for them. Mail an agent writes waits in the Outbox until you approve it.

### From outside the window

- **MCP access.** Stoic Browser is an MCP server for Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Claude Desktop, VS Code or any MCP client. Each connection has a preset, the workspaces it may use, a credential you can revoke and an activity log. **Show agents at work** gives each connection its own visible tab with a cursor and a caption on every step.
- **Telegram, Agent API and headless mode.** Send tasks from your phone through your own Telegram bot, call your coding agents from an OpenAI-style endpoint on localhost, or run with no window so schedules and MCP access keep working.

### Chores and numbers

- **Automations.** Record a browser chore once, edit the steps, and replay it on a schedule in a hidden tab that uses the workspace's logins.
- **Crawl Mode and the command center.** Read a table, a list or a number from any signed-in page on a schedule, add revenue from Stripe or Lemon Squeezy, and see what needs you across every product on one page. Alerts fire when a number falls, rises or jumps.
- **Investigate.** When a number drops or a run fails, one click starts a read-only agent that reads your sites and code and brings back the likely cause.

### Everyday browsing

- **A calm browser for the rest of the day.** Simple mode keeps to tabs, Reader, split screen and Ask AI. Full mode adds the workspaces rail, agents, the founder tools and a Developer panel. Dark mode for any site, screenshots, a programmable right-click menu, a command palette (⌘K or Ctrl+K) and keyboard shortcuts you can change.

## Updates

Stoic Browser updates itself. A few seconds after it opens, it reads `latest.json` from the latest published release, downloads the update for your system (`Stoic.Browser.app.tar.gz` on macOS, the setup `.exe` on Windows) and verifies its `.sig` signature before installing. **Settings → Updates** shows a badge when a new version is ready and says which step failed if one does.

- **macOS:** run the app from Applications. A copy opened from the disk image or straight from your downloads folder runs read-only and can't install updates, so Stoic Browser offers to move itself.
- **Windows:** the per-user installer updates itself. The `.msi` doesn't: install the new release's `.msi` to update.

Only published releases are served; drafts are not.

## System requirements

- **macOS** 14 Sonoma or later, on Apple silicon or Intel.
- **Windows** 10 or 11, 64-bit. WebView2 is installed automatically if it is missing.
- **AI is optional.** Workspaces, split layouts, Reader, Crawl Mode and recorded automations work without a model. The agent chat needs a coding CLI you have installed or a model server on your machine.

## Pricing

**Free** needs no account and no license key. It includes 2 product workspaces, each with its own logins; 1 monitored source, 1 saved automation and 1 MCP connection; browsing, Reader, split screen and Ask AI; and coding-agent chat with browser tools.

**Pro is a one-time payment, not a subscription:** $29 for one device, $59 for three, $89 for five. It removes the caps on product workspaces, monitored sources, saved automations and MCP connections, and includes 12 months of updates. After that, Pro keeps working on the version you have. The license key arrives by email; paste it into **Settings → License**. StoicSoft bundle keys work too, and data over a free cap is never deleted.

See [stoicbrowser.com/#pricing](https://stoicbrowser.com/#pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/stoicbrowser-releases/issues)
- **Email:** [hello@stoicsoft.com](mailto:hello@stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
