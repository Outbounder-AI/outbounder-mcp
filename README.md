<div align="center">

# Outbounder MCP and skills

**Your outbound workspace. In your AI assistant.**

Research accounts, qualify people, prepare campaigns, review replies, and manage follow-ups with Outbounder’s hosted Model Context Protocol server.

[Outbounder](https://getoutbounder.ai) · [Connect](#connect) · [Skills](#skills) · [Example prompts](#try-it) · [Tool reference](#tool-reference) · [Contribute](CONTRIBUTING.md)

</div>

---

## Start with a question. Leave with work done.

> “Which campaigns generated the most positive replies this month?”
>
> “Research these companies against our ICP and save the fit scores with reasons.”
>
> “Create an email campaign draft for this audience. Leave it off for review.”
>
> “Show me the conversation with this prospect and draft a follow-up.”

Outbounder MCP connects your assistant to the companies, people, campaigns, inbox, knowledge base, and follow-up tasks in your Outbounder workspace. Available tools depend on your account’s permissions and workspace setup.

This repository contains **MIT-licensed skills, connection examples, and documentation** for the hosted service. The Outbounder backend and server-hosted workflows are not distributed here. An Outbounder account with MCP access is required; the license does not grant hosted-service access or usage credits.

## Skills

Seven focused skills turn the MCP tools into repeatable workflows. Each skill is
an inspectable `SKILL.md` file and can be installed independently.

| Skill | Use it for |
| --- | --- |
| [outbounder-company-research](skills/outbounder-company-research/SKILL.md) | Research and score companies. |
| [outbounder-exhibitor-research](skills/outbounder-exhibitor-research/SKILL.md) | Research an exhibitor roster. |
| [outbounder-people-qualification](skills/outbounder-people-qualification/SKILL.md) | Find and qualify people. |
| [outbounder-vortex-follow-up](skills/outbounder-vortex-follow-up/SKILL.md) | Capture and follow up with leads. |
| [outbounder-campaign-drafting](skills/outbounder-campaign-drafting/SKILL.md) | Prepare campaign copy. |
| [outbounder-inbox-replies](skills/outbounder-inbox-replies/SKILL.md) | Review and reply to conversations. |
| [outbounder-performance-review](skills/outbounder-performance-review/SKILL.md) | Review outreach performance. |

### Install

With the [open-source Skills CLI](https://github.com/vercel-labs/skills), choose
the skills and supported assistant you want to install them for:

```sh
npx skills add Outbounder-AI/outbounder-mcp
```

To install just one:

```sh
npx skills add Outbounder-AI/outbounder-mcp --skill outbounder-company-research
```

The CLI requires a compatible Node.js version; see its linked documentation for
current requirements. You can also copy selected folders from `skills/` into your
assistant's documented skill directory. Preserve existing skills with the same
name unless you intend to update them.

**Install the skills and [connect the MCP](#connect) separately.** Installing a
skill does not authenticate to Outbounder or grant workspace access. A skill also
does not supply browsing or image-reading capabilities.

Company research, exhibitor research, people qualification, and Vortex intake
fetch their current procedures through `get_workflow_instructions`. Those
procedures remain hosted by Outbounder. The local skills define routing and
important task boundaries; they stop the dependent workflow if its required
instructions are unavailable. Performance review can work with a read-only
connection. Other skills require the specific read/write tools their task uses;
inbox drafting can stop at a preview when sending is unavailable.

Try: “Use outbounder-company-research to qualify these accounts against our ICP,”
or “Use outbounder-performance-review to summarize last month's results.”
Skill selection and invocation syntax depend on the assistant.

## Connect

**Endpoint:**

```text
https://getoutbounder.ai/api/mcp
```

**Transport:** Streamable HTTP. Use OAuth to sign in with your own Outbounder account.

Before connecting, open **Settings → Integrations → MCP — AI Assistants** in Outbounder. OAuth access must be enabled for your workspace. If it is unavailable, contact your Outbounder team.

### Claude Code

```sh
claude mcp add --transport http outbounder https://getoutbounder.ai/api/mcp
```

Open Claude Code, run `/mcp`, select Outbounder, and complete authentication.

### Codex

```sh
codex mcp add outbounder --url https://getoutbounder.ai/api/mcp
codex mcp login outbounder
```

Complete sign-in, then start a fresh session so the connection’s tools can load.

### Cursor

Merge this entry into your project’s `.cursor/mcp.json`, preserving any existing servers:

```json
{
  "mcpServers": {
    "outbounder": {
      "url": "https://getoutbounder.ai/api/mcp"
    }
  }
}
```

Open your editor’s MCP settings and complete OAuth authentication. A copyable configuration is in [examples/mcp.json](examples/mcp.json).

### ChatGPT and Claude

Add a custom remote MCP connection in your assistant’s connector or plugin settings. Use the endpoint above and select OAuth, then sign in to Outbounder and authorize the connection. Availability and menu names depend on your assistant’s plan and workspace policies.

### API-key connections

Eligible team members can create a workspace-scoped key in **Settings → Integrations → MCP**. The key is shown once and can be revoked there. Clients that support bearer authentication can send it in the `Authorization: Bearer …` header.

For Codex, keep the key in the environment of the process launching the client and use [examples/codex-api-key.toml](examples/codex-api-key.toml). Do not commit keys to configuration files or include them in prompts or issues.

### Verify your connection

Ask your assistant:

> “Use Outbounder to list the workspaces I can access.”

The assistant should call `list_workspaces`. If several are available, identify the intended workspace before starting work. A connection pinned to one workspace already targets it.

Client setup references: [Claude Code MCP](https://code.claude.com/docs/en/mcp), [OpenAI MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli), and [Cursor MCP documentation](https://cursor.com/docs/context/mcp).

## Try it

| Goal | Example prompt |
| --- | --- |
| Review results | “Summarize outreach performance for the last 30 days, including replies and booked meetings.” |
| Understand the audience | “Read our knowledge base and summarize our ICP, disqualifiers, and proof points.” |
| Research accounts | “Research these company websites, explain their ICP fit, and save the results to a company list.” |
| Qualify contacts | “Find people matching this buying committee. Show the shortlist and enrichment cost before enriching.” |
| Prepare outreach | “Create a draft email campaign using our knowledge base and these approved proof points. Keep it off.” |
| Review enrollment | “Preview adding this people list to this campaign and show contactability and duplicates.” |
| Work the inbox | “Find recent replies and draft responses for the prospects asking for more information.” |
| Capture an event lead | “Save this business card and conversation note to Vortex, assigned to me, for follow-up next Tuesday.” |

Research workflows may need the calling assistant’s browsing or image-reading capabilities. The connection does not provide those capabilities itself.

## How it works

```mermaid
flowchart LR
    A[Your AI assistant] -->|OAuth or workspace key| M[Outbounder MCP]
    M -->|Permission checks| W[Your Outbounder workspace]
    W --> C[Companies and people]
    W --> O[Campaigns and inbox]
    W --> K[Knowledge base and meetings]
    W --> T[Vortex follow-up tasks]
```

The assistant discovers tools through MCP `tools/list` and calls them against your permitted workspace. The hosted catalog is authoritative: use its current schemas, descriptions, and confirmation requirements instead of assuming every account has the same tools.

## Tool reference

These are selected capabilities, not a frozen copy of every tool schema.

| Area | Tools | What you can do |
| --- | --- | --- |
| Workspace | `list_workspaces` | Resolve the workspaces your connection can access. |
| Knowledge base | `read_kb`, `list_verticals`, `update_kb_section` | Read positioning and playbooks; update supported sections with write access. |
| Reporting | `get_outreach_performance`, `list_campaign_performance`, `list_booked_meetings`, `list_replies` | Review campaign results, replies, and booked meetings for a date window. |
| Companies | `search_companies`, `get_company`, `update_companies`, `list_company_lists`, `import_company_list` | Find records, inspect research, save changes, and import lists. |
| People | `search_people`, `get_person`, `update_people`, `list_people_lists`, `import_people_list` | Find and maintain contacts and people lists. |
| Discovery | `search_people_directory`, `enrich_contact_data` | Discover candidates and enrich selected contact data, subject to tool requirements and workspace allowances. |
| Campaigns | `list_campaigns`, `get_campaign_copy`, `list_sender_profiles`, `create_campaign`, `set_campaign_copy`, `clone_campaign`, `set_campaign_status` | Inspect campaigns, prepare copy, select senders, and manage campaign status. |
| Enrollment | `preview_campaign_enrollment`, `add_people_to_campaign` | Preview an audience, then enroll the authorized people. |
| Inbox | `list_inbox_conversations`, `get_inbox_conversation`, `preview_inbox_reply`, `send_inbox_reply` | Read conversations, preview replies, and send authorized responses. |
| Follow-ups | `get_vortex_person`, `add_person_to_vortex`, `assign_vortex_person`, `snooze_vortex_person`, `resume_vortex_person`, `add_vortex_note` | Capture leads, assign ownership, record notes, and schedule follow-up. |
| Meetings | `list_meetings`, `get_meeting` | Read meeting records available to your workspace and role. |
| Workflows | `get_workflow_instructions` | Fetch the current workflow catalog and instructions when available to your role. |

### Guided workflows

With access to `get_workflow_instructions`, call it without a workflow ID to discover the catalog, then fetch the matching workflow. Current workflows cover:

- **Company research and scoring:** research public information and save ICP-fit scores with reasons.
- **Exhibitor research:** turn an event directory into a researched company list and link it to a conference when requested.
- **People search and qualification:** qualify directory results, preview enrichment cost, and enrich selected candidates after approval.
- **Vortex follow-up:** capture contact details and conversation notes with an owner, stage, and follow-up timing.

Workflow instructions are served by Outbounder and may evolve independently of this repository. Read-only connections do not expose this workflow tool; use their available reporting and record-reading tools directly.

## Permissions and actions

Permissions are enforced by the server on every request. Installing these files grants no additional access.

- **Client-role OAuth connections** receive a read-only tool catalog when workspace access is enabled.
- **Eligible workspace team connections** can use tools within their authorized memberships.
- **Workspace API keys** are scoped to a workspace and remain subject to checks on their creator’s access.
- **Internal Outbounder access** is separate from a workspace admin role. A workspace admin role does not grant access to other workspaces.

Internal client-call notes are not exposed to clients through the MCP.

Reading results, importing records, enriching contacts, and sending outreach have different effects. Follow the individual tool’s preview and confirmation contract. Creating a campaign leaves it **off**; activating a campaign or adding people to a running campaign can lead to outreach. Sending an inbox reply contacts the recipient. Research alone does not authorize either action.

For tools that require a UUID `request_id`, use a fresh value for a new action and reuse it only for an exact retry. Resolve record IDs through search/read tools rather than guessing them. Check enrichment costs and the selected audience before paid work.

## Troubleshooting

| Symptom | Next step |
| --- | --- |
| Authentication fails | Reconnect and sign in to the correct Outbounder account. For an API key, check that it has not been revoked and that its creator still has access. |
| Access is denied | Ask your Outbounder team to check workspace MCP access and your membership. Repeated sign-in does not grant missing permissions. |
| Only read tools appear | A client-role OAuth connection is read-only by design. |
| A documented tool is missing | Refresh the connection or start a new session. Your role and the deployed catalog determine tool availability. |
| A workflow cannot browse a website | Use an assistant with browsing access, or supply the relevant data yourself. |
| A retry has an uncertain outcome | Inspect the returned result and current record state. Preserve the original request ID where required; do not blindly repeat a send or paid action. |

## Contributing and license

Corrections, clearer setup instructions, and reproducible examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

The files in this repository are licensed under the [MIT License](LICENSE). Outbounder’s hosted service, customer data, and brand assets are outside that license.
