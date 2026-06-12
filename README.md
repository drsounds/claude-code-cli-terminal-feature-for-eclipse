# Claude CLI Terminal wrapper for Eclipse

An Eclipse feature that wraps the [Claude Code](https://claude.com/claude-code) CLI inside a dedicated Terminal tab in your Eclipse IDE.

It opens a plain terminal tab that runs the `claude` command from the folder of the current project, so you can use Claude Code without leaving the IDE.

- **No API key required.** It works on the standard Claude plan — it is just a terminal that launches the `claude` command.
- Requires a Claude account / subscription and the Claude CLI installed globally.

## Requirements

- Eclipse with the Terminal (TM Terminal) components installed.
- [Claude Code CLI](https://docs.claude.com/en/docs/claude-code) installed and available on your `PATH`.
- A Claude account or subscription.

This feature depends on the following Eclipse terminal plugins:

- `org.eclipse.terminal.connector.local`
- `org.eclipse.terminal.connector.process`
- `org.eclipse.terminal.connector.ssh`
- `org.eclipse.terminal.connector.telnet`
- `org.eclipse.terminal.control`
- `org.eclipse.terminal.view.core`
- `org.eclipse.terminal.view.ui`

## Structure

This repository contains the Eclipse **feature** project:

- `feature.xml` — feature definition (id `se.spacify.eclipse.feature.terminal.claude`).
- `build.properties` — PDE build configuration.

It bundles the plugin `se.spacify.eclipse.claude.terminal`.

## Building

Import the project into Eclipse as an existing project (it uses the PDE Feature nature), or build it with the Plug-in Development Environment (PDE) / Tycho.

## License

MIT License. Copyright (C) 2026 Alexander Forselius. See the license text in `feature.xml`.
