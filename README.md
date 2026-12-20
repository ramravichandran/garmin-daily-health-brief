# Daily health brief: starter kit

**To download everything, click the green Code button above and choose Download ZIP.**

A daily update built from your Garmin data. It tells you how to train today and when to sleep tonight, and shows whether you are on track for the targets you set. You do not enter any data: it works from what your watch already tracks.

This is a personal project, shared as is. It is not affiliated with or endorsed by Garmin or Anthropic, and it is not medical advice.

## What you get

One page with four tabs:

- **My health**: today's training and sleep actions, your targets and events, and five cards (sleep score, sleep time, steps, exercise sessions, calories), each with a 7-day view.
- **Recovery**: how ready you are to train, a night-by-night plan to catch up on lost sleep, your sleep window, and body strain (resting heart rate and HRV).
- **Run**: weekly mileage, effort mix, this week's runs, and whether you are getting faster at the same heart rate.
- **Race plans**: stage-by-stage pacing for 5K, 10K and half marathon.

To see it before setting anything up, open `template.html` in a browser. It is filled with made-up numbers.

## What is in this folder

| File | What it is |
|---|---|
| `README.md` | This guide. |
| `prompt.md` | The instructions Claude follows each time it refreshes the brief. Your settings go in section 1. |
| `template.html` | The page itself, with made-up example data inside. |
| `example_data.json` | The same example data on its own. Claude uses it as the pattern to fill in. |
| `run_history.csv` | A log of your scored runs. It starts empty and grows over time. |

## What you need

- A Garmin watch that tracks sleep, heart rate and runs, synced to Garmin Connect.
- The Claude desktop app on a paid plan.
- The community Garmin connector for Claude: <https://github.com/Taxuspt/garmin_mcp>. Credit for it goes to its author.

About the connector: it is an unofficial, community-made project, not a Garmin product. It signs in with your Garmin account, and your health data is sent to Claude so that it can build the brief. Read the connector's own page and decide whether you are comfortable with that before you install it.

## Set-up

### 1. Install the Garmin connector

The easy way: paste this link into Claude and ask it to guide you through installing the connector and signing in to Garmin, step by step.

<https://github.com/Taxuspt/garmin_mcp>

You can also follow the instructions on the connector's page yourself. For reference, this is the entry that worked in the Claude desktop configuration file on Windows (it needs the `uv` tool installed):

```json
{
  "mcpServers": {
    "garmin": {
      "command": "uvx",
      "args": ["--python", "3.12", "--from", "git+https://github.com/Taxuspt/garmin_mcp", "garmin-mcp"]
    }
  }
}
```

Restart Claude, then ask it: "What was my sleep score last night?" If you get a number, the connector works.

### 2. Fill in your settings

Open `prompt.md` and edit the table in section 1, "My settings". Replace each example value with your own:

- your time zone and heart rate numbers (maximum, threshold, easy and hard limits);
- your targets for sleep, steps, runs, strength sessions and weekly distance;
- your target sleep window;
- the events you are training for, with dates for any races;
- your target times for 5K, 10K and half marathon;
- a start date for the "Run engine" chart, about six months back.

Leave the rest of the prompt as it is.

### 3. Create a project in Claude

1. Create a new project in Claude, for example "Daily health brief".
2. Add `template.html`, `example_data.json` and `run_history.csv` to the project's files.
3. Paste the full text of your edited `prompt.md` into the project's instructions.

### 4. Run it once

In the project, send: "Refresh my daily health brief."

The first run is slow, because Claude scores every run since your start date. Later runs only look at new ones. At the end of its reply Claude lists new rows for `run_history.csv`. Add them to the file in the project so the next run does not repeat the work.

Check the first brief against Garmin Connect: last night's sleep, yesterday's steps and your latest run should match.

### 5. Schedule it

In the Claude desktop app, create a scheduled task that runs every morning in this project with the message "Refresh my daily health brief." Pick a time after your watch has usually synced. If the task runs before last night's sleep has synced, the prompt tells Claude to stop and say so, not to guess.
