# Changelog

All notable changes to Wapliss WhatsApp for GitHub Copilot. Created and
maintained by netdigitaltech.

## 1.1.0 (2026-12-30)

- Skill and README now match the server: 22 tools, adding `reply_message`,
  `send_reaction`, `edit_message`, `delete_message`, `mark_read` and
  `set_typing`. Deleting and editing need a clear yes from the user.
- The skill reads the `status` of each send (`sent`, `queued`, `failed`) and
  explains plan limits (`plan_limit`, `new_contact_limit`) instead of retrying.
- README: current Free plan (3 chats you choose, 30 days, 200 assistant reads
  per day, 10 full files per week), the new-contact limit, 120 calls per minute
  and direct links to the guides.
- Same MCP server URL and sign-in.

## 1.0.0 (2026-11-10)

- First release: Agent Plugins 1.0 package for VS Code, Copilot CLI and the
  GitHub Copilot app. Remote MCP server `https://wapliss.com/mcp/v1` (16 tools,
  OAuth 2.1 with dynamic client registration) and the `wapliss-whatsapp` Agent
  Skill.
- This repository is also a one-plugin marketplace (`wapliss`).
- Tested: Agent Skills lint (`@microsoft/vally` 0.21.0) and install with
  Copilot CLI 1.0.109 (1 skill and the `wapliss` HTTP MCP server registered).
