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

- [ ] **advanced todo list**
  - assign tasks to specific dates and deadlines
  - today, upcoming and backlog views
  - task priorities, categories and subtasks
  - recurring tasks

- [ ] **notes manager**
  - browse, search and organize markdown notes
  - create, rename and delete notes
  - open selected notes in neovim
  - configurable default editor

- [ ] **daily journal**
  - create and browse daily journal entries
  - reflect on accomplishments, learnings and goals

- [ ] **work timer improvements**
  - associate work sessions with tasks
  - keep the timer running across different views
  - persist active sessions

- [ ] **habit tracker**
  - define and track daily habits
  - github-style contribution heatmap

- [ ] **home dashboard**
  - today's tasks and upcoming deadlines
  - active work session
  - daily habits overview

### Future improvements

- [ ] sqlite persistence
- [ ] productivity statistics and work session history
- [ ] cli commands
- [ ] configurable themes and keybindings
- [ ] desktop notifications
- [ ] data export and import
- [ ] automated testing and release pipelines
- [ ] cross-platform support (linux and macos)
- [ ] remove hardcoded paths and environment-specific dependencies
- [ ] document installation steps, prerequisites and configuration
- [ ] simplify installation and distribution
