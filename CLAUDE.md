# CLAUDE.md

## Project Overview
KanCLI - A terminal Kanban board built with Go and Charm libraries.

## Tech Stack
- **Language:** Go 1.21+
- **TUI Framework:** Charm Bubble Tea
- **Styling:** Charm Lip Gloss
- **Components:** Charm Bubbles (list, textarea, textinput)

## Project Structure
```
kancli/
├── main.go     # Full application (single file)
├── go.mod      # Module definition
└── go.sum      # Dependency checksums
```

## Running
```bash
go run main.go    # Run directly
go build && ./kancli  # Build and run
```

## Architecture
Uses Bubble Tea's Elm-inspired architecture:
- **Model** - Application state (tasks, current view, form state)
- **Update** - Handle messages and update state
- **View** - Render the UI as a string

## Key Concepts
- `status` type: To Do (0), In Progress (1), Done (2)
- `Task` struct: title, description, status
- `Form` model: for creating new tasks
- Uses `list.Model` from Bubbles for task lists

## Keyboard Navigation
The app is fully keyboard-driven. Check the Update function for keybindings.

## Dependencies
```go
github.com/charmbracelet/bubbles
github.com/charmbracelet/bubbletea
github.com/charmbracelet/lipgloss
```
