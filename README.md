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
- **In corso:** your open pull requests, plus local Codex and Claude Code chats, linked to their pull request, issue or existing card when it can be recognised.
- **Fatto:** merged pull requests, closed issues, and chats that have been quiet for six hours.

Each card shows whether Codex, Claude or both worked on it. A card you move by hand stays there until something new happens. Cloud chats leave no files on the Mac, so they appear only through their pull request.

This runs locally and uses no credit. Optionally, a model can title chats and judge when they are finished. That sends an excerpt of the chat to the provider you chose, and it is off by default.

## Chat with Plancia

The sidebar holds your saved chats at the top and your work, by project, below. ⌘N starts a new chat from any tab. You can write or use macOS dictation.

Plancia is an agent that works through the app's own commands, not by clicking around the screen. It can:

- **See:** read the latest messages of your Codex and Claude Code chats, the files they changed, a repository's branch, commits and diff, and the state of a pull request. All of this is read-only. Files that usually hold secrets, such as `.env` or private keys, are never read.
- **Act:** open tabs, chats, projects and desktops, manage cards, save workflows and rules, control Spotify, close apps and local servers.
- **Delegate:** prepare a task for Codex or Claude, with project, repositories and steps. You can edit everything on the card before starting it.

Closing apps or servers and deleting cards always wait for your confirmation. So does starting a task in a turn where Plancia has read text written by others, such as a chat, a diff or a pull request.

Spotify starts tracks and playlists from their link. Paste a link once and ask Plancia to remember it by name. macOS asks for permission the first time.

Without a model API key, *Nuova chat* opens a manual editor instead.

It can look for any Codex or Claude Code chat on this Mac, however old, by title or content. Chats that live in Claude's cloud have no copy on the Mac: Plancia reads their titles from the sidebar of the Claude window (which it brings to the front for a few seconds if needed), remembers them, and can open and read one when you ask. It can also find a folder by name and create a project from it.

### Projects

*Nuovo progetto* lists the repositories found on your Mac: tick the ones you want and Plancia suggests a name. Right-click a project and choose *Modifica…* to change it.

### Workflows

A workflow is a chain of steps, for example *Codex sets up the logic, Claude builds the interface, Codex checks it*. Describe one and give it a name: it is saved right away and its steps can be edited on the spot.

Plancia runs it one step at a time, and every step is a normal chat in its own app:

1. It opens the chat in the right folder with the request already typed.
2. When the agent stops, Plancia reads the end of that chat and decides whether the step is finished, is waiting for you, or went wrong.
3. It hands the result to the next step, in the same folder.

By default you press Return and decide when to move on. With **Automatico**, Plancia sends the messages and moves on by itself, stopping when an agent needs you. It presses Return only after checking that the cursor is in a text field that contains its own request. A step waiting for a permission prompt inside Codex or Claude is not always recognised, so check the app if a step seems stuck.

You can repeat a step, skip ahead or stop at any time.

### Quick chat

⌘⇧Space slides a small chat up from the bottom of the screen, over any app. Esc, a click outside or switching app closes it; if the answer arrives later, you get it as a notification. The shortcut can be changed in Settings, General.

### One dev server per project (optional)

Agents tend to start a new dev server in every chat, each on its own port. With this switch on (servers panel, or Settings, General), Codex and Claude Code ask Plancia before running a command. If that command would start a dev server that is already running for the same folder and configuration, it is stopped and the agent is told which address to use. Duplicates that slip through are closed after three minutes without connections.

It works through a `PreToolUse` hook added to `~/.codex/hooks.json` and `~/.claude/settings.json` (a copy of each existing file is kept next to it). Codex asks you to approve the hook once, in Settings, Hooks. If Plancia cannot tell what a command does, the command runs. Turning the switch off removes the hook.

### Notifications

When Codex or Claude finishes, or needs you, while you are looking at something else, a notification slides in at the bottom right. Click it to open that chat. You can turn it and its sound off in the settings.

### What is sent to the model

Each message sends the provider you chose the conversation and a snapshot of Plancia: open apps with their account label, projects, repositories, workflows, rules, local servers, recent chat titles and up to 40 open cards. When you ask about a chat, a diff or a pull request, that content is sent too. When a workflow step ends, the last part of its chat is sent so Plancia can judge it; you can turn this off in the settings. Plancia's own chats are saved only on your Mac.

### Agents calling each other (optional)

**Le istanze si chiamano fra loro**, in the settings, adds Plancia to Codex and Claude Code as a local MCP server named `plancia`, so a chat can call another agent on its own. Workflows don't need it. It writes a marked block in Codex's `config.toml`, with a backup of the original, and a user-level entry in Claude Code. Turning it off removes both.

The agent that gets called runs without asking you for confirmation. Codex keeps its own sandbox. Claude Code has none: when a step allows changes, it can edit files in the project and run its test and package scripts. An agent that was called can't call back.

### Terms

Plancia launches the official `codex` and `claude` command-line tools with your own sign-in, so this work counts toward your plan limits. Check that this use fits your provider's current terms; they can change.

## Good to know

- **Private macOS functions.** Listing desktops and moving apps between them uses undocumented SkyLight functions and a synthetic trackpad gesture. A macOS update can break this part.
- **Your data stays on your Mac.** Tasks and profiles live in `~/Library/Application Support/Hub`. Plancia talks to GitHub and, if you add a key, to your chosen model provider directly, and to Codex and Claude Code through their own command-line tools.
- **Closing a tab closes the app** docked in it.
- Plancia is an independent project, not affiliated with OpenAI, Anthropic or GitHub.

## Project icons

To give a project its own logo, right-click it and choose *Cambia icona…*. An image set named `project-<name>` in the asset catalog is also picked up automatically and is ignored by git.

## License

[MIT](LICENSE)
