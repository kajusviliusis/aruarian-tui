# aruarian-tui

productivity app that handles notes, todo lists, work timer

## Install
```bash
go install github.com/kajusviliusis/aruarian-tui/cmd/aruarian@latest
````

## Build

from the repository root:

```bash
go build -o aruarian ./cmd/app
./aruarian
```

move the binary to path for easier access:

```bash
sudo mv aruarian /usr/local/bin
```



## Layout

- `cmd/app` - application entrypoint
- `internal/app` - root application model and state handling
- `internal/menu` - menu UI
- `internal/notes` - notes launching helpers
- `internal/styles` - shared styling
- `internal/timer` - timer model
- `internal/todo` - todo model and persistence

## Other
- todos are stored in `~/.config/aruarian-tui/`
- notes are automatically launched in `~/notes`, which is created if it doesn't exist

## Roadmap

### Planned features

- [ ] **Advanced TODO list**
  - Assign tasks to specific dates and deadlines
  - Today, Upcoming and Backlog views
  - Task priorities, categories and subtasks
  - Recurring tasks

- [ ] **Notes manager**
  - Browse, search and organize Markdown notes
  - Create, rename and delete notes
  - Open selected notes in Neovim
  - Configurable default editor

- [ ] **Daily journal**
  - Create and browse daily journal entries
  - Reflect on accomplishments, learnings and goals

- [ ] **Work timer improvements**
  - Associate work sessions with tasks
  - Keep the timer running across different views
  - Persist active sessions

- [ ] **Habit tracker**
  - Define and track daily habits
  - GitHub-style contribution heatmap

- [ ] **Home dashboard**
  - Today's tasks and upcoming deadlines
  - Active work session
  - Daily habits overview

### Future improvements

- [ ] SQLite persistence
- [ ] Productivity statistics and work session history
- [ ] CLI commands
- [ ] Configurable themes and keybindings
- [ ] Desktop notifications
- [ ] Data export and import
- [ ] Automated testing and release pipelines
- [ ] Cross-platform support (Linux and macOS)
- [ ] Remove hardcoded paths and environment-specific dependencies
- [ ] Document installation steps, prerequisites and configuration
- [ ] Simplify installation and distribution
