# Copilot Instructions

## Project Overview
KanCLI is a terminal-based Kanban board built with Go and the Charm libraries (Bubble Tea, Lip Gloss).

## Tech Stack
- Go 1.21+
- Charm Bubble Tea (TUI framework)
- Charm Lip Gloss (styling)
- Charm Bubbles (components)

## Structure
- `main.go` - All application code (single file)
- `go.mod` / `go.sum` - Dependencies

## Commands
```bash
go run main.go    # Run the app
go build          # Build binary
```

## Guidelines
- Follow Charm/Bubble Tea patterns (Model-Update-View)
- Keep the UI responsive and keyboard-driven
- Use Lip Gloss for consistent styling
- Tasks have statuses: To Do, In Progress, Done
