<img src="icon.png" width="96" alt="Plancia icon">

# Plancia

A native macOS workspace that keeps Codex, Claude and your other apps in one window, next to your tasks and your GitHub work.

Plancia docks the **real** app windows, not web versions. The interface is in Italian.

## What it does

- **Tabs for real apps.** Codex, Claude, Warp or any other app, docked in one window. Several Codex or Claude accounts can stay open at once, each with its own profile. Hold ⌃ and press Tab to switch between them.
- **Usage at a glance.** Remaining Codex and Claude limits on each tab. Claude's come from Claude Code's own `/usage` command, after you sign in to Claude Code once.
- **A dashboard.** Projects, a kanban board, a list view, named groups of tasks (by hand or by parent issue), and export to Markdown or JSON.
- **GitHub.** Open issues and pull requests that concern you, with a preview of description, files and comments. Drag one onto the board to add it.
- **Hand off work.** Describe a job, and Plancia proposes Codex or Claude based on your rules and remaining limits. It starts only after you confirm.
- **Local servers and memory.** Shows the servers your apps left running and how much memory each profile uses.
- **Desktops.** Moves Plancia and its docked apps to another desktop or display.

## Requirements

- macOS 13 or later
- Xcode, to build it
- The Codex and Claude desktop apps, if you want those tabs

## Build

1. Open `Hub.xcodeproj` in Xcode.
2. In **Signing & Capabilities**, choose your own team. A stable signature matters: without it macOS asks for the Accessibility permission again after every build.
3. Press Run.
4. Allow Plancia in **System Settings > Privacy & Security > Accessibility**. It needs this to place the other apps' windows.

GitHub is optional. Paste a personal access token in the GitHub column; it is stored in the macOS Keychain.

### Model API key (optional)

Bring your own key, from the provider you prefer: Claude, OpenAI, Gemini, OpenRouter, or any endpoint compatible with the OpenAI format, including a model on your Mac (Ollama, LM Studio). Keys are not in this repository and never need to be in a file.

1. Open **Impostazioni** with the gear icon or ⌘, and choose the provider.
2. Paste the key. Plancia checks it with the provider, then stores it in the macOS Keychain.
3. Choose a main model and a cheaper one for small jobs. **Invia una prova** sends a short test message.

A monthly cap covers all providers together. Plancia estimates the cost of each request before sending it and stops at the cap. Spend is calculated from token counts, so the provider's own billing page is the reference.

## Automatic board

Plancia keeps the board up to date by itself. You can turn this off in the settings.

- **Da fare:** pull requests waiting for your review and recent issues assigned to you.
- **In corso:** your open pull requests, plus local Codex and Claude Code chats, linked to their pull request or issue when it can be recognised.
- **Fatto:** merged pull requests, closed issues, and chats that have been quiet for six hours.

Each card shows whether Codex, Claude or both worked on it. A card you move by hand stays there until something new happens. Cloud chats leave no files on the Mac, so they appear only through their pull request.

This runs locally and uses no credit. Optionally, a model can title chats and judge when they are finished. That sends an excerpt of the chat to the provider you chose, and it is off by default.

## Handing off work

Write a job in the top field and press **Affida**, or use the same button on a card.

- **Who does it.** For each kind of work (design, development, review, other) you set how much goes to Claude and how much to Codex. You can add rules in your own words. If you change the proposal, Plancia takes that into account next time.
- **Where it runs.** In a separate git worktree under `~/Library/Application Support/Hub/worktrees`, on a new `plancia/...` branch. Your files and current branch are not touched. Reviews can't edit files.
- **What you get.** A summary and the diff. You can ask the other agent to review it, or push the branch and open the pull request page. Nothing is pushed or merged on its own.

Plancia launches the official `codex` and `claude` command-line tools with your own sign-in, so jobs count toward your plan limits. Check that this use fits your provider's current terms; they can change. Codex runs in its own sandbox. Claude Code can edit files in the worktree and run your project's test and package scripts, without a sandbox.

## Good to know

- **Private macOS functions.** Listing desktops and moving apps between them uses undocumented SkyLight functions and a synthetic trackpad gesture. A macOS update can break this part.
- **Your data stays on your Mac.** Tasks and profiles live in `~/Library/Application Support/Hub`. Plancia talks to GitHub and, if you add a key, to your chosen model provider directly, and to Codex and Claude Code through their own command-line tools.
- **Closing a tab closes the app** docked in it.
- Plancia is an independent project, not affiliated with OpenAI, Anthropic or GitHub.

## Project icons

To give a project its own logo, right-click it and choose *Cambia icona…*. An image set named `project-<name>` in the asset catalog is also picked up automatically and is ignored by git.

## License

[MIT](LICENSE)
