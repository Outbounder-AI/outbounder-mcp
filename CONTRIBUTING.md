# Contributing

Contributions to the skills, documentation, and connection examples are welcome.

1. Open an issue describing the correction or improvement, or submit a focused pull request.
2. For connection problems, include the assistant/client name and version, the failing step, and a redacted error message.
3. Check that examples parse and that relative Markdown links resolve.
4. Verify tool names and behavior against the current hosted MCP catalog available to your role. Do not promise access that your example cannot verify.

Never include API keys, OAuth tokens, customer records, private transcripts, or unredacted screenshots in a public issue or pull request. Report account-specific or security problems privately through your existing Outbounder support contact.

This repository contains public connection documentation, not the hosted backend implementation. Changes here do not deploy the service or change account permissions.

By contributing, you agree that your contributions are licensed under this repository’s MIT License.

## Skill changes

Keep each skill in `skills/<name>/SKILL.md` with matching `name` and a focused
`description` in YAML frontmatter. Use public tool names and current schemas;
never include private workspace IDs, credentials, or copied customer examples.
Keep hosted workflow procedures on the server and fetch them when needed.

Check the skill against a normal request, an ambiguous workspace, unavailable
tools, and the boundary between a draft or preview and a write. Paid or sending
workflows also need an uncertain-result/retry check. Validation must not send
messages, spend credits, or modify live records. Include the checks performed in
your pull request, and update the README skill table when adding a skill.
