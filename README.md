# Firebase Autonomous Setup Skill

A master orchestrator skill that directs AI coding agents (Claude Code, Zcode, OpenCode, MiniMax, MimoCode, etc.) on how to autonomously provision, configure, and deploy a full-stack Firebase web application with **zero human-in-the-loop**.

## What it does

Instead of stopping to ask you to select projects from a dropdown or open the Firebase Console, this skill enforces a strict set of CLI rules:
1. `--non-interactive` on all Firebase commands.
2. `--project <PROJECT_ID>` passed explicitly.
3. Automatically provisions Enterprise Firestore, Authentication stubs, and Hosting.
4. Uses `apps:sdkconfig` to pull credentials straight into the codebase without manual copy-pasting.

## Installation

### For Claude Code / OpenCode / ZCode / Gemini CLI
To install this skill, run the following command in your terminal using the OpenCode skills CLI:

```bash
npx skills add <YOUR-GITHUB-USERNAME>/firebase-autonomous-setup-skill
```

Or just ask your agent:
> "Install the firebase-autonomous-setup skill from `<YOUR-GITHUB-USERNAME>/firebase-autonomous-setup-skill`."

## Usage

Once installed, just tell your agent:

> "Run an autonomous Firebase full-stack setup for a new web project called my-new-app."

It will automatically trigger this skill and follow the sequence without stopping for manual input!
