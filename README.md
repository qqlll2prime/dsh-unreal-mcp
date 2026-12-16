# Unreal Editor MCP (DSH bundle)

A standalone DeepSeek Harness (DSH) profile bundle that connects DSH to the MCP server of a running Unreal Editor at `http://127.0.0.1:8000/mcp` over Streamable HTTP.

This repository is independent of any Unreal project: it only points at the local port, so the same bundle works with whichever Unreal project is currently open.

## Requirements

- Unreal Editor is open on this machine and its MCP server is listening on port 8000.
- The endpoint is `/mcp`; the editor's server currently negotiates MCP protocol `2025-06-18`.

## Install

Add the bundle directory to your DSH profile as a local plugin:

- **Plugins** > **Add plugin** > choose this repository directory, or
- call `plugin_manager` with `action: install_bundle` and this directory as `target`.

The profile links the directory rather than copying it, so edits here take effect on the next recomposition.

## What it adds

The server publishes three meta-tools, which appear in DSH as:

- `mcp__unreal__list_toolsets` — list the editor toolsets available in the project
- `mcp__unreal__describe_toolset` — read a toolset's tools and input schemas
- `mcp__unreal__call_tool` — invoke an editor tool by name

Through them the agent can reach editor actors, assets, blueprints, materials, scenes, Niagara, Sequencer, UMG, automation tests, config settings, and Fab.

## Limitations

- While the Unreal Editor is closed, tool calls fail; the client retries automatically when the connection is lost, up to its configured reconnect budget.
- The plugin uses `failOnStartupError: true`, so if the editor is not listening when DSH starts, the plugin row fails to activate. Start the editor, then disable and re-enable the plugin row in **Plugins** to reconnect.
- Disable or remove this plugin in **Plugins** to remove the connection.
