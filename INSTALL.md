# Installing the SENTRY Protocol

You can install and use the SENTRY guidelines across different AI coding environments by cloning this repository.

## Prerequisites
First, clone this repository to your local machine:
```bash
git clone https://github.com/Meguminya/sentry-skill.git
```

## 1. For Trae / Cursor (Project Level)
To make SENTRY apply automatically in your current project:
1. Create a directory in your project root: `.cursor/rules/` (for Cursor) or `.trae/rules/` (for Trae).
2. Create a file named `sentry-protocol.mdc`.
3. Copy the contents of `SENTRY.md` from the cloned repo into this file.

## 2. As a Global Skill (Trae / Cursor)
If you want SENTRY to be available globally across all projects:
1. Open your IDE's Skill/Rules management settings.
2. Create a new custom skill.
3. Copy the contents of `skills/sentry/SKILL.md` into the skill's instruction prompt.
4. Alternatively, copy the `skills/sentry` folder directly into your global skills directory.

## 3. For Claude Code / Other CLI Agents
You can use SENTRY as a project-level instruction:
1. Copy `SENTRY.md` from the cloned repo to your target project root.
2. Initialize your chat with: 
   > "Activate SENTRY mode. Follow the Sentinel-4 Protocol in SENTRY.md for all requests."

## Verification
You know SENTRY is installed correctly if the AI starts its response by searching your codebase (Anchoring) and proactively asking about "Blind Spots" or providing "Sentry Hints" at the end of its output.