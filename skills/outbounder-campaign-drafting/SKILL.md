---
name: outbounder-campaign-drafting
description: "Draft, create, clone, or revise Outbounder email and LinkedIn campaign copy using the workspace knowledge base. Use for campaign preparation and copy changes, not reporting or inbox replies."
license: MIT
---

# Prepare campaign copy

## Connection and scope

Use the connected Outbounder MCP and its current tool schemas. Resolve the intended
workspace with `list_workspaces`; preserve a pinned workspace. Ask when the
intended destination cannot be resolved uniquely from accessible workspaces. If a required tool is unavailable, explain
what is missing and stop the dependent action. Do not switch workspaces or use
another account to bypass a permission failure.

## Draft from the workspace

Read `read_kb` and the applicable vertical for positioning, proof, and writing
rules. For an existing campaign, resolve it with `list_campaigns` and read
`get_campaign_copy` before editing. Keep unsupported claims out of the copy.
Preserve requested channels, cadence, and A/B variants.

For a new campaign, use `list_sender_profiles` to resolve eligible senders for
the requested channel. Do not invent sender IDs or silently select an ambiguous
sender. Draft the full sequence in chat. A copy-only request ends with the draft;
use `create_campaign` only when the user requests creation. Follow the tool's
current schema and confirmation contract. New campaigns are created off.

For changes, use `set_campaign_copy` only after approval or an explicit request
to insert the copy. It can replace a complete sequence or a selected track:
read the current schema and preserve other tracks and steps. Inspect the current
campaign status and explain if an edit affects an already-running campaign.
`clone_campaign` creates an off campaign without copying its audience.

## Keep preparation separate from launch

A request to write, create, or clone a campaign does not authorize activation or
enrollment. Use `set_campaign_status` only for an explicit start/pause request.
For a specifically requested enrollment, use `preview_campaign_enrollment` and
then `add_people_to_campaign` under its current confirmation contract. Use exact
person IDs when only part of a list is requested.

Return the campaign link and actual saved/off/running state. If a mutation times
out, inspect the campaign before retrying creation or changes; do not assume the
first attempt failed or create a duplicate.
