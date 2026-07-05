---
name: firebase-autonomous-setup
description: >-
  Master orchestrator skill for autonomous, zero-touch Firebase setup. Use when you need to set up every aspect of infrastructure within Firebase for a full-stack, publicly accessible web app autonomously without human-in-the-loop.
---

This is a **master orchestrator skill**. Its primary purpose is to string together operations from your other modular Firebase skills (like `firebase-basics`, `firebase-firestore`, `firebase-auth-basics`, `firebase-hosting-basics`) while strictly enforcing a **zero-touch** and **autonomous** process. 

When invoked, execute the steps below strictly in order. Do NOT pause to ask the user to verify a project ID, to log in, or to perform a step in a web console unless explicitly instructed by the steps below or if you encounter a fatal failure.

## Execution Rules for Zero-Touch Firebase

1. **Non-Interactive Everywhere**: Every Firebase CLI command must include `--non-interactive` (and often `--force`) to prevent interactive prompts from stalling the execution. 
2. **Explicit Project ID**: You must append `--project <PROJECT_ID>` to every Firebase CLI command to avoid reliance on the active `.firebaserc` alias when provisioning. 
3. **Say Yes to Defaults**: Use `-y` with `npx` so the package manager never prompts for installation confirmation. (e.g., `npx -y firebase-tools@latest`).

## Setup Steps

Follow these sequence of operations:

### Step 1: Environment & Project Selection

You need a target Firebase project ID. If the user provided one, use it. If not, generate a reasonable 6-30 character lowercase string (with hyphens) based on the app name.

Create the project non-interactively if it does not already exist:
```bash
npx -y firebase-tools@latest projects:create <PROJECT_ID> --display-name "<DISPLAY_NAME>" --non-interactive
```

Assign it locally:
```bash
npx -y firebase-tools@latest use <PROJECT_ID> --add
```

*Note: If the CLI returns a login error, you must instruct the user to run `npx -y firebase-tools@latest login` outside of your environment. This is the only acceptable human-in-the-loop pause.*

### Step 2: Provision Cloud Firestore

Instead of following the standard interactive `firebase-firestore` steps, automatically provision an enterprise-tier Firestore database in a default location (e.g., `nam5` or `us-central1` if unspecified).

```bash
npx -y firebase-tools@latest firestore:databases:create (default) --location="nam5" --project <PROJECT_ID> --non-interactive
```

Once created, initialize Firestore locally with default rules and indexes:
```bash
npx -y firebase-tools@latest init firestore --project <PROJECT_ID> --non-interactive
```

### Step 3: Enable Authentication

Firebase Authentication cannot be fully enabled via the CLI alone for some providers, but you can set up the required client-side scaffolding. Wait for the client SDK configuration (Step 5) to connect the app to the auth endpoints.

For any specific authentication rules, leverage the `firebase-auth-basics` skill, but remember your **zero-touch** constraint.

### Step 4: Web App Hosting Deployment

You must configure the app for hosting. Initialize Firebase Hosting for the web directory (often `public`, `dist`, or `build` depending on the framework):

```bash
npx -y firebase-tools@latest init hosting --project <PROJECT_ID> --non-interactive
```
*Note: Depending on the framework in use (Next.js, Angular, React), you might prefer `firebase-app-hosting-basics`. Decide autonomously based on the workspace stack.*

### Step 5: Client SDK Configuration

Do not send the user to the console to get configuration snippets. Use the CLI to retrieve it programmatically. 

First, create a web app in the Firebase project:
```bash
npx -y firebase-tools@latest apps:create WEB "<WEB_APP_NAME>" --project <PROJECT_ID> --non-interactive
```

You will get an `<APP_ID>` from the output of the command above. Use it to generate the client SDK config:
```bash
npx -y firebase-tools@latest apps:sdkconfig WEB <APP_ID> --project <PROJECT_ID> --non-interactive
```

Parse the JSON output and automatically write it into the local project source (e.g., `src/firebase/config.js` or `.env` as appropriate for the web framework).

### Step 6: Deploy Everything

Deploy the initial rules, indexes, and hosting infrastructure to Firebase:

```bash
npx -y firebase-tools@latest deploy --project <PROJECT_ID> --non-interactive
```

### Step 7: Final Completion Check

Verify the deployment output. If successful, print the final hosting URL to the user. You have now completed a zero-touch, autonomous Firebase full-stack setup.
