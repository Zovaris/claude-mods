# tool-toggle

Turn claude.ai connectors, MCP servers, single tools and skills on and off, from a pane or from the prompt.

## Install

```bash
claude plugin marketplace add Zovaris/claude-mods
```

```bash
claude plugin install tool-toggle@claude-mods
```

Or from `/mods`, if you have [mod-manager](../../mods/mod-manager). It loads in your next session.

## The pane

`/tools` opens a pane with everything the session can use, in sections you can fold: **Connectors**, **MCP servers**, **App servers**, **Built-in tools** and **Skills**, with a search box. Skills are grouped by where they come from, and a whole group can be switched at once.

## This computer or everywhere

Everything you turn off is kept **on this computer only**. Your other computers keep using it.

A claude.ai connector can also go **Off everywhere**: the same switch as **+** › **Connectors**, kept in your account, so it goes off on every computer. In the pane a connector shows **Off here** and **Off everywhere**, and a connector that's off says which: *Off on this computer* or *Off everywhere*. **Enable** clears both.

| Kind | Off here | Off everywhere |
| --- | --- | --- |
| Connectors (claude.ai) | Blocked: the model still sees the tools, but a call is denied. | Switched off in your account, so its tools leave the model's list. Applies when the turn ends. |
| MCP servers and single tools | Blocked: a call is denied with a reason it can act on. | — |
| Skills | Denied at the Skill tool, with a notice when run by name, and left out of the skill listing. | — (the app has no account switch for skills) |

## From the prompt

```
/tools                 open the pane
/tools off gmail       a connector or server, on this computer
/tools off gmail --everywhere   a connector, in your claude.ai account
/tools off Bash        a single tool
/tools off commit      a skill (skill:commit when a tool shares the name)
/tools on gmail        turn it back on
/tools list            what's off
```

Blocks are kept across sessions on this computer.

## Where it works

Terminal and desktop app. In the terminal, connectors are blocked rather than switched off: their tools stay listed but can't run.

## Known limits

- Where an organization's security plugin handles the skill listing first, a skill that's off stays listed, but still can't run.
