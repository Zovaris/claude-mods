# usage-bar

Your plan's usage windows above the prompt, with where an even pace would be and how much you can still use per day.

## Install

```bash
claude plugin marketplace add Zovaris/claude-mods
```

```bash
claude plugin install usage-bar@claude-mods
```

Or from `/mods`, if you have [mod-manager](../../mods/mod-manager). It loads in your next session.

## The row above the prompt

Each window your plan reports: `5h`, `Week`, and a model's own week when your plan has one, kept light: a short bar with a mark where an even pace would be now, the percentage in the color of its state, the time to its reset and the state in a dim word. Press a label to open the pane. Rows wrap on a narrow window; a narrow terminal drops the bars. The states, which color the percentage and are named in the pane:

| State | When |
| --- | --- |
| under pace | more than 3 points below an even pace |
| on pace | within 3 points |
| over pace | 3 to 15 points above |
| well over pace | more than 15 points above |
| nearly full | 90% or more |
| limit reached | 100% |

## The pane

`/limits`, or **Details** on the row. For each window:

- when it started and when it resets;
- where an even pace would be now, and how far over or under you are;
- how much you can use **per day** (weekly windows) or **per hour** (the 5-hour window) to last until the reset;
- what you've used today, and when you'd run out at the current pace.

## Where it works

Terminal and desktop app. Needs a Claude subscription: an API key reports no windows.

## Notes

Windows show the freshest reading any open session has seen. Each session stores what its latest reply reported, and every refresh (on each reply, the moment a window moves a point, and every 30 seconds) shows the highest use across those readings for the current window, so another session's newer reply shows up here within 30 seconds. A window whose reset has passed is hidden until a reply reports it again. With every session idle nothing new arrives (there is no usage endpoint to ask), so between replies it can still read a little lower than the app's own usage menu. Percentages round to the nearest point (53.6% reads 54%). "Today" starts at the first reading on your local day.
