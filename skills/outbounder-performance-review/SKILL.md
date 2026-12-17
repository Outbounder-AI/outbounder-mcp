---
name: outbounder-performance-review
description: "Review Outbounder outreach results, campaign performance, replies, and booked meetings for a defined period. Use for read-only weekly or monthly reporting and campaign comparisons."
license: MIT
---

# Review outreach performance

## Connection and scope

Use the connected Outbounder MCP and its current tool schemas. Resolve the intended
workspace with `list_workspaces`; preserve a pinned workspace. Ask when the
intended destination cannot be resolved uniquely from accessible workspaces. If a required tool is unavailable, explain
what is missing and stop the dependent action. Do not switch workspaces or use
another account to bypass a permission failure.

## Measure a consistent period

Resolve the requested reporting window and timezone. For relative dates, use the
user's current date and timezone; state the dates in the report. Use a named
period or explicit boundaries supported by each current tool schema, and keep
comparison periods equivalent. If no period was requested, state a reasonable
default such as the last 30 days.

Use `get_outreach_performance` for workspace totals and
`list_campaign_performance` for campaign-level results. Use `list_replies` and
`list_booked_meetings` when the question needs specific people or meetings.
Keep the workspace and date window consistent across calls.

Preserve the returned metric definitions, denominators, and channel distinctions.
Do not infer unique people from message counts, sum overlapping campaign subsets,
or treat a limited preview as the full population. Follow available pagination
or report coverage limits. Distinguish period activity from current pipeline
stage, unavailable data from zero, and booked meetings from attended meetings.

## Deliver an evidence-based review

Lead with the answer, include the reporting window and useful campaign or person
links returned by the tools, and disclose missing coverage. Separate observations
from possible explanations; a higher reply rate on a tiny audience is weak
comparison evidence. Recommend next actions when useful, but do not change copy,
senders, campaign status, or contact records as part of the review.
