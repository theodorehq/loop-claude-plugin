# Loop for Claude

Let Claude share files as tracked links and check who opened them, through the [Loop](https://theodorehq.com/loop/) app on your Mac.

Once it's connected, just ask:

- "Who opened the Northwind proposal this week?"
- "Share the Q3 deck with Ana and make it expire on Friday."
- "Which of my links haven't been opened yet?"
- "Ask Harbor Clinic for their brand files by next Friday."
- "Swap the Northwind proposal for this new version."

## Requirements

- A Mac with [Loop](https://theodorehq.com/loop/) installed, from our website or Setapp.
- Allow AI Apps turned on in Loop > Settings > AI Apps. It's off until you turn it on.
- Claude Code, or Cowork running on your Mac. Claude's chat apps don't start tools on your computer, so they get the guidance only.

## Install

In Claude Code:

```
/plugin install theodorehq-loop --marketplace theodorehq/loop-claude-plugin
```

Then run `/mcp` to check that Loop shows as connected.

## Actions

The same actions as Loop itself, on your own links:

- **Find and Read.** See links, requests and activity. See who opened a link, and how far. Read notes, questions and signatures. Browse versions and the Trash.
- **Share and Change.** Share files and folders. Change any link setting. Replace a file, keep the link. Duplicate, pin or copy a link. Move links to the Trash and back.
- **Requests and People.** Make a request for files. Save the files people send. Name readers and their companies. Save a signed copy.
- **Set Up Loop.** Sign in to Cloudflare. Make or join a project. Connect your own domain. Change your brand and settings.

Only you can empty the Trash, manage your licence, or pick an area of the screen to capture.

## What This Plugin Runs and Sends

- **Runs:** `scripts/start-loop`, a short shell script that finds Loop on your Mac (in Applications, your own Applications folder, Setapp, or by Loop's app id through Spotlight) and starts `loop-mcp`, the AI connection that ships inside Loop.
- **Sends:** nothing of its own. `loop-mcp` only talks to the Loop app on your Mac, and only while Allow AI Apps is on. Loop keeps your links and files in your own Cloudflare account; nothing runs on our servers.
- **Shares with Claude:** what Claude asks Loop for in your conversation, such as link names and who opened them, becomes part of that conversation.
- **Includes:** a skill (`skills/loop/SKILL.md`) that tells Claude how to use Loop's tools carefully.

## Help

- Guide: https://theodorehq.com/loop/mcp/
- Support: https://support.theodorehq.com/loop/
- Privacy: https://theodorehq.com/loop/privacy/
- Terms: https://theodorehq.com/loop/terms/
