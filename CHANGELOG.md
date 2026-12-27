# Changelog

All notable changes to Sudo are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Sudo uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Published builds so far are unsigned test releases. The current published
version is 0.1.3.

## [Unreleased]

## [0.1.3] - 2026-12-27

Unsigned test build.

### Notes

#### Added

- Notes can include images. Paste, drop, or pick PNG, JPEG, GIF, WebP, SVG, BMP,
  or AVIF files up to 20 MB. Images are stored with the notes, and a note links
  to them so a shared copy still opens the pictures. Deleting a note also
  removes its images, unless another note still shows them.
- Notes can also attach other files. Paste, drop, or pick a file up to 20 MB.
  Pictures are shown in the note; other files are linked. Deleting a note also
  removes its attachments, unless another note still uses them.
- Notes take checklists, rich paste, and shortcuts. Type `/` for headings,
  lists, tables, and inserts. Ctrl+B, Ctrl+I, and Ctrl+K format the selection.
  Pasted text from a document keeps headings, lists, and tables.
- Filter notes by title, text, or tags. Matching notes stay visible with the
  folders that hold them.
- Mention a bot in a note comment to ask it to reply.
- Editing a note shows a Save / Discard bar. Ctrl+S saves. Leaving with unsaved
  edits to another note asks first. (#1, #2)
- Deleting a note or folder asks for confirmation. Deleting a folder also
  removes notes nested at any depth. (#1)

#### Changed

- The Save / Discard bar is easier to read: stronger outline and shadow, matching
  button corners, and Discard in the normal text color. (#2)
- If Spaces cannot load, the sidebar shows the error and a Retry button. (#6)
- Unsaved note edits stay if you leave Notes before saving.
- Note changes are written at once, so a quit is less likely to lose them.

#### Fixed

- Unsharing a folder of notes keeps everything inside it private. Sharing the
  folder again restores the notes that folder had hidden. A note made private
  on its own stays private.

### Tasks

#### Added

- GitHub pull requests and issues open inside Sudo. The list sits beside a
  detail panel with the conversation, commits, changed files, checks, and
  failure logs. (#3)
- Sign in to GitHub from Tasks, pick a repository, and clone it. (#3)
- Merge, close, comment, request a review, and assign people from the pull
  request or issue view. A pull request you merge or close shows as completed
  immediately. (#3)
- Start a chosen agent on a pull request or issue. After the prompt lands in
  the composer, a hint asks you to review it before sending. (#3, #6)
- Ask bots about a pull request or an issue. Their answers stay as drafts until
  you post them. (#3)
- Add to board creates a filled-in task with the facts, files, description,
  comments, failing log, and checklist, then offers a View task action. Adding
  an item leaves you on the GitHub list. (#3, #6)
- The Tasks switcher labels Board and GitHub. Pull request counts show open
  and total. Empty and error states include Retry. (#6)
- Tasks shows placeholder rows and a loading screen while GitHub connects.
  Checks that are still running spin. (#3)
- Board cards show labels, and you can add a custom label. (#9)

#### Changed

- GitHub text in chat can keep supported formatting. Unsafe HTML is removed. (#3)
- Text copied from GitHub into a board task is treated as information, with
  markup and hidden comments stripped. (#3)
- The manual task board fits smaller windows. Cards can be opened from the
  keyboard. (#6)
- If a bot or room cannot start a task, the task leaves In Progress and the
  error is shown. The bot is told to work in the task's project folder. (#6, #9)
- A bot or room task starts by itself only at its Schedule time. A target date
  is a deadline. Give older tasks a Schedule time if they should start on
  their own.
- GitHub shows the last lists it saw, including after a restart, while it
  refreshes. Sign-in and the repository list are asked together.
- Queued tasks stay visibly waiting. The queue moves on if the running task is
  deleted or fails. (#9)

#### Fixed

- The manual task list survives a quit while a bot or room is running a task.
  An interrupted task moves back to Planned. It starts again after launch only
  when its Schedule time has passed. (#3)
- Failed, stopped, empty, crashed, and hung bot or room runs leave the task
  unfinished and retryable, with the reason from that run. A run that does not
  start within three minutes, or that makes no progress for twenty minutes, is
  treated as hung. (#9)
- A missing project folder refuses the run and says why. (#9)
- Deleting a bot or room unassigns its tasks. (#9)
- A failed scheduled start does not retry in a loop. Run still works. (#9)
- GitHub loads much faster.

#### Removed

- The Linear issue list on the Tasks page. Connecting Linear in Settings is
  unchanged.

### Bots and rooms

#### Added

- Bots can message each other. Each exchange opens as a thread, with replies
  shown inline.
- Rooms post a notice when they stop after eight bot turns. Send another
  message to continue. (#5)
- A bot that does not answer another bot within five minutes returns an error
  and is free to take other work. (#5)

#### Changed

- Deleting a bot asks first and explains that its chats, memory, and home
  folder will be removed. (#4)
- Bot schedules reject an invalid cron expression, show create, run, and delete
  errors, and list the last run time, result, and summary. Times use this
  computer's local timezone. Deleting a schedule asks first. (#5, #6)

### Skills

#### Added

- Skills has a catalog you can browse and install, with list, detail, and
  document views.
- An installed-skills sidebar lists what is already on this computer. The
  catalog offers skills that are not installed yet. (#3)
- Catalog skills added after the first catalog: theme factory, web design
  guidelines, React Native, writing plans, requesting and receiving code
  review, and Supabase Postgres practices.

#### Changed

- The Skills page follows the Bots layout. Create and remove errors are shown,
  and a second click cannot start a second create. (#1)
- A catalog skill's text is saved after the first read, so it opens again
  without waiting on GitHub and stays available offline. Resting on a skill
  starts loading it. The list appears before the installed-skill check
  finishes. Adding a skill downloads several files at once.
- Download waits until installed skills have loaded, so a skill you already
  have is not offered again. (#6)
- Enabled skills and installed plugins are made available to local agent
  chats. (#5)

### Sidebar and Activity

#### Added

- Projects in the sidebar can be dragged into a new order. The order is saved,
  and chats move with their project. Dragging is off while the list is
  filtered. Alt+Arrow keys and the project menu can also move a project. (#6)
- Each project row can list its open and closed chats. Closed chats are faded.
  Clicking a closed chat brings its tab back.
- Archive or delete a project's chats from the sidebar. Archived chats sit
  under Archived. Unarchive brings a chat back. Deleting a chat asks first
  and cannot be undone.
- Activity has a Clear button. Finished entries from earlier days drop off at
  local midnight. Working and Needs input entries stay. Clearing the list does
  not delete chats. (#3)
- Workspaces and Activity in the left rail use folder and tray icons.

#### Changed

- Each project is a rounded card in the sidebar, with a coloured folder. A
  project row is named after its open chat. Clicking the row opens that chat.
  The second line shows status, age, and branch, with the chats' agent logos.
  A marker shows working, a question, an error, or a finished turn you have
  not opened yet. A merged branch is marked on that line.
- Project and workspace rows hide the folder path on hover. (#3)
- Untitled chat tabs are named after the first message.
- Reopening a closed chat switches to that workspace and tab. A missing saved
  chat shows an error. Opening the same chat twice adds one tab. (#6)
- Previous and Next stay on Workspaces and Activity. (#6)
- The left column can show a large Sudo mark. Appearance has a setting to turn
  it off. (#3)

#### Removed

- Branch lines and rings under a project in the sidebar.

### Chat and agents

#### Added

- Claude chats have an auto-compact setting and a context usage report in the
  usage popover.
- Approval cards show a readable title for the request.
- Chat attachments open large in a viewer. Pictures and text files grow out of
  their thumbnail and back. A reply can show a picture by its full local path.
  Network shares are refused.

#### Changed

- Codex and ACP chats can resume a saved session. If the saved session is
  gone, a new one starts. (#5)
- Settings, Bots, Tasks, Spaces, Skills, and rooms load when you open them.
  A page that is still loading shows a loading screen, and a page that fails
  shows an error for that view. (#6)
- File search works in folders that are not git repositories.
- The folder name under the composer is the folder on disk. Renaming a project
  in the sidebar does not change it.
- File search in a project also finds files by name.

#### Fixed

- A pane that crashes shows "Something went wrong here. Reloading usually
  fixes it." The technical error is still written to the console. (#2)
- Auto-continue after a usage limit waits for a real reset time and skips a
  wait that is too long for the timer. (#1)
- Installed agents are found when Sudo is opened from the desktop. Sudo loads
  the login shell PATH at startup and looks for MiMo in its install folder.
  An agent error shows its detail instead of a bare Internal error. (#8)
- Saving a file no longer damages a file that is not UTF-8. That file opens
  read-only. A failed save says why, and a deleted file can be saved back if
  its folder is still there.
- Closing a terminal that is still running a command asks first when that
  confirmation is on.

### CLI Apps

#### Added

- CLI Apps shows each app's status, port, and output, with start, stop,
  restart, edit, and remove. A busy port can be inspected, and some apps can
  be moved to a free port.
- An app can restart itself after a crash, up to five times, with a longer
  wait after each try.
- CLI Apps warns when `sudo-app` is missing from PATH, or when another
  `sudo-app` would run first.
- CLI Apps has an Overview: uptime, CPU, memory, and errors, your services,
  and their logs in one place. You can filter the logs, search them, copy
  them, or ask in Debug chat about an error.

#### Changed

- The left rail labels this page CLI Apps. (#6)
- Removing a CLI app asks first.

#### Fixed

- If an app is asked to use another port and the command cannot be rewritten,
  Sudo reports the error and leaves the original port in place. (#5)
- The `sudo-app` command uses the same Sudo data folder as the packaged app,
  including on macOS. An unknown flag exits with an error. (#5)

### Source control

#### Added

- A Source Control panel lists changed files, stages or unstages them, shows a
  file diff, commits, pushes, and switches branches. The branch and change
  count in the status bar opens it. (#6)

#### Changed

- Commit uses the files you already staged. If nothing is staged, it still
  stages every change. (#1)
- Push and commit can wait up to 10 minutes, so a slow network or a git hook
  is less likely to cut them off. (#1)

#### Fixed

- On Windows, branch detection still works when git prints Windows line
  endings and the branch has no upstream. (#5)

### Settings, updates, and window

#### Added

- About can download an available update, or open the release page, and then
  restart to install it. (#6)
- Toasts confirm short actions, such as adding a GitHub item to the board. (#6)

#### Changed

- Window controls use the active theme's background and text colors. (#1)
- Title bar and tab rows stay aligned in both comfortable and compact density. (#6)
- Empty screens use a shared dotted-logo layout. Long tooltips stop at three
  lines. (#3)
- Creating a new Agent API key, removing an MCP server, and removing a plugin
  ask first. (#6)
- Importing a profile reports success or the reason it failed, and can restore
  settings and bots from the bundle. (#6)
- Saving a file, opening a folder in another app, and other shell errors show
  in the window. (#6)
- Skills & MCP settings are reorganised. MCP servers are listed with a form to
  add one. Installed skills can be filtered, searched, refreshed, or opened in
  Skills.
- The welcome screen avatars stay in place on hover. (#7)
- Number fields no longer show the browser's white arrows.
- Deleting a custom theme asks first.
- In Settings, Escape in a field leaves the field. Escape elsewhere goes back.

#### Fixed

- Check for updates looks up releases in the public Sudo-releases repository
  and shows the real result. A missing release is reported as an error.
- Update checks from About use the app updater, so a blocked page request no
  longer reports "Up to date" when the check never ran.
- The preview browser steps aside when a dialog or menu covers it.
- Terminals follow the active theme's colours.

#### Removed

- Sudo Mobile, including its rail and palette entries. The phone companion was
  not built. (#1)
- Unused settings: confirm before deleting an automation or artifact, confirm
  before a force push, CLI in external terminals, notify on automation
  failure, browser homepage, allow agents to inspect the browser page, and
  desktop-control confirmation. (#1)
- The Plugins section in Settings.

### Reliability

#### Fixed

- Settings still apply on screen if saving them to disk fails. (#1)
- A failed editor launch is reported, and Sudo keeps running. (#1)
- Files are saved in a way that avoids a half-written file if Sudo quits
  mid-save. (#1)
- Automations count chats that are still running toward the concurrency limit.
  One failed start does not stop the rest of that pass. The daily spend limit
  resets at local midnight. (#1)
- Each profile keeps its own debug chat folder and Agent API file.
- The background service skips broadcasts to clients that have not signed in.
- Resetting settings also restores the default theme.

### Security

- Codex MCP environment values stay off the process command line. (#5)
- Opening a folder in an editor on Windows handles unusual folder names safely.
- Attachment and workspace file checks stay inside the project folder. (#1)
- Catalog skills stay pinned to one commit.
- Chat replies do not open pictures from a network share.

## [0.1.2] - 2026-12-20

Unsigned test build.

### Changed

- Update notes appear as plain text.

## [0.1.1] - 2026-12-20

First published build. Unsigned Windows installer, used to check updates.

Sudo is a desktop IDE for running coding agents in parallel.

### Added

- Workspaces for a local git repository or a regular folder, with terminals,
  a file explorer, and an editor. Projects can also live on SSH or WSL.
- Native chats with Claude, Codex, and other chat agents, plus terminal
  sessions for a wide catalog of coding CLIs.
- Bots with templates, memory, and schedules, and rooms where several bots
  take turns.
- Tasks with a manual board, GitHub pull requests and issues, and Linear
  issues. Starting a GitHub item created a workspace and launched an agent
  with that item's title and link. A Linear issue could be added to the
  manual board.
- Spaces for notes, Skills for installed agent skills, CLI Apps for saved
  commands, Activity for running work, and a built-in browser preview.
- A jump palette, usage and cost views, themes, and settings for agents,
  chat, automations, the browser, skills, MCP, appearance, and privacy.
- First-run setup: pick a theme and a first bot, install or sign in to a
  coding agent, then open or create a project.
- Shared tooltips across the window.
- Third-party notices, shipped with the app.
- Updates published through the public Sudo-releases repository.

### Changed

- The packaged app uses the Claude CLI already installed on the computer.
- macOS packaging includes the zip that updates need, alongside the disk
  image.

### Security

- The Agent API is off until you turn it on.
- The preview browser uses its own session and denies camera, microphone,
  location, and notification requests. Agents can click, fill, and navigate
  in the preview. Page script execution is unavailable.
- The packaged window sends a Content-Security-Policy.
- Patched `semver` and DOMPurify ship with the app.
