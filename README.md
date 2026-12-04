# Grip agent recipes

Grip (`gripui`) lets a coding agent drive your own local Chrome or Firefox while you can take over the browser yourself. Browser actions require a paid licence: Solo Dev is $79/year and Pro Runner is $499/year. [See pricing and licence terms](https://gripui.com/go/gh-grip-agent-recipes-readme?to=pricing).

These five recipes connect Claude Code, Codex, or Cursor and show how to read a page, act on numbered refs, and hand a login back to the person who owns it. Grip runs locally; use it only on sites and accounts you are authorized to access.

## Before you start

Install Grip on macOS or Linux, with Chrome or Firefox installed:

```sh
curl -fsSL https://gripui.com/install.sh | bash
gripui version
```

For Windows and release downloads, see the [Grip install instructions](https://github.com/DO-SAY-GO/gripui#install). Activate your licence with `gripui license activate <key>`; keep the key private. For CLI use, `gripui teach` installs the agent skill for supported agents. The commands below also work through a terminal. MCP calls use the `gripui` tool with arguments such as `{"args":["hud"]}`.

## 1. Claude Code: connect MCP

```sh
claude mcp add gripui -- gripui mcp
```

Start Claude Code in your project and ask it to use the Grip MCP tool. Alternatively, run `gripui teach` and ask it to use the CLI skill.

## 2. Codex: connect MCP

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.gripui]
command = "gripui"
args = ["mcp"]
```

Restart Codex to pick up the configuration. Or run `gripui teach` for the CLI skill and ask Codex to use it.

## 3. Cursor: connect MCP

Add this server to `.cursor/mcp.json` in your project (merge it into `mcpServers` if that file already exists):

```json
{
  "mcpServers": {
    "gripui": {
      "type": "stdio",
      "command": "gripui",
      "args": ["mcp"]
    }
  }
}
```

Enable the server in Cursor and ask the agent to use its `gripui` tool. See [Cursor's MCP documentation](https://cursor.com/docs/mcp) for configuration locations and approvals. The CLI commands in the remaining recipes are also available to an agent with terminal access.

## 4. Sign in yourself, then let the agent continue

In the project directory, attach a named profile and visit your site. Replace the URL with the site you own or are allowed to use:

```sh
gripui attach work
gripui go https://example.com
gripui hud
gripui human-drives
```

Take control of the browser and sign in yourself, including any 2FA or passkey step. Do not give credentials or codes to the agent. When finished, return control:

```sh
gripui agent-drives
gripui hud
```

Ask the agent to continue from the fresh HUD. A headless handoff restarts the browser visibly; a visible browser retains its page state. When done, `gripui quit` stops the browser; the named profile retains its browsing data.

## 5. Read text and act on a ref

With the same attached profile, open a page and inspect it:

```sh
gripui go https://example.com
gripui read
gripui hud
```

Find the number beside the action you intend in the HUD. Replace `3` below with that current number, and only act when the target is unambiguous:

```sh
gripui do 3
gripui hud
```

The number is an example, not a fixed selector. Refs reset as the page changes, so inspect a fresh HUD after every action and choose the next ref from that output. Review consequential actions before the agent runs them.

## When not to use Grip

If a documented API or a local file provides the data directly, use it instead of driving a browser. Grip is useful when the task needs the actual browser session or a human handoff.

## When not to use Grip

If you only need data from a documented API or a static file, use that direct source instead of driving a browser. Grip is useful when the task needs the actual browser and a person may need to take over.

For a remote, isolated browser for your agent on your own server, evaluate BrowserBox: [https://browserbox.io/go/grip-recipes-20261204?to=evaluate](https://browserbox.io/go/grip-recipes-20261204?to=evaluate). Connect using `gripui connect browserbox '<login-link>' --engine`.
