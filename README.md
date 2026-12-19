# Urdi for Claude

Use the apps, tools, tasks, and skills available to your Urdi account from Claude. This plugin bundles a remote MCP connector and a short skill that guides app discovery and use. The connector sends requests to `https://mcp.urdi.ai/`; its available actions and data depend on your Urdi memberships and app permissions.

## What the connector can do

What each tool reaches depends on your Urdi memberships and app permissions.

- **Read:** search your groups, apps, tools, tasks and skills, and read data through read-only app and connector tools.
- **Change data and send:** `write_tool` runs app and connector tools that create, update or delete records, or send messages and other data through services your group has connected (for example email or chat).
- **Run workflows:** `start_task_run` starts an app's background task, which can do the same kinds of writes.
- **Upload files:** `upload_file` stores a file you choose in an app, in Claude apps that support file uploads; the app then saves it into its records with `write_tool`. Unsaved uploads expire.
- **Change group access:** `prepare_group_changes` proposes creating a group, installing apps, adding people or changing their Guest/Editor roles. Nothing changes until you approve it, in Claude's approval dialog or on Urdi's review page. Invitations and edits to existing groups always use the review page.
- **Send feedback:** `file_feedback` sends Urdi a short report about a fault, only when you ask or agree. It describes the fault, never your conversation.

Claude asks before running tools that change data, according to your permission settings.

After installing the plugin in claude.ai or Cowork, open its Connectors tab, connect Urdi, and sign in. In Claude Code, the remote connector is loaded with the plugin. Ask what Urdi apps you can use, or describe the task you want an app to handle.

To validate this repository locally, run `claude plugin validate --strict .` from the repository root. To test in one Claude Code session, run `claude --plugin-dir .`. For a personal claude.ai test, create a ZIP with `.claude-plugin/plugin.json` at the archive root, then upload it through Customize → Plugins. This plugin is available under the MIT License (see `LICENSE`); the Urdi name and logo are not licensed.
