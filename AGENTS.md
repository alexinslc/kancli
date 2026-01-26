# AGENTS.md

## What Is This?
KanCLI - Terminal Kanban board using Go and Charm TUI libraries.

## Quick Facts
- **Tech:** Go + Charm (Bubble Tea, Lip Gloss, Bubbles)
- **Purpose:** Kanban task management in the terminal

## Key Files
- `main.go` - Entire application

## Commands
```bash
go run main.go  # Run
go build        # Build binary
```

## Architecture
Elm-style: Model → Update → View

- **Model:** Tasks, current status/view, form state
- **Update:** Keyboard handling, state changes
- **View:** Renders TUI output

## How to Help
- Follow Bubble Tea patterns
- Keep UI keyboard-driven
- Use Lip Gloss for styling
- Test in terminal (not IDE terminal preview)
