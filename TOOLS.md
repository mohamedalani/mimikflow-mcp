# MimikFlow MCP server: tool reference and access

Server: `https://mimikflow.com/api/mcp` (Streamable HTTP, OAuth 2.1). This page lists the 83 tools the server
can expose, grouped by what they can do, with the access each one needs and how the actions that send messages,
change campaigns or spend credits are authorized. It is generated from the server's tool registry (15 December 2026).
The live `tools/list` of a given account is a subset of it (see « What one account sees »).

Annotations are the MCP tool annotations the server sends with every tool (`readOnlyHint`, `destructiveHint`,
`openWorldHint`): « read » = `readOnlyHint: true`. Access = what a delegated member needs (the account owner can use
every tool of their plan); « Pro plan » and « Posts option » apply to everyone.

## How access is granted

- **One OAuth grant per user account.** The client registers itself (dynamic client registration), the user signs in
  to their MimikFlow account on the consent page at mimikflow.com and approves, and the client gets a token
  (authorization code + PKCE S256). Every call runs as that user, on that account's data only.
- **One scope.** The authorization server advertises a single scope, `mcp`. There is no read-only scope and no
  per-tool scope: a token can call every tool the account is allowed to use (below). The controls that do exist are
  listed in « Limits and controls ».
- **Alternative to OAuth:** a personal secret connection link generated in the app, with the same tool access as an OAuth grant.

## What one account sees

The server filters `tools/list` and refuses a direct call to a tool outside it:

- **Account owner:** every tool their plan allows.
- **Delegated member** (agency setting): only the tools matching the rights the owner gave them in the app
  (Settings > Members; « Use MCP » must be granted). Tools marked « owner only » below (email channel, credits and
  billing, WhatsApp, campaign creation/restart, connected agents, setup) are never listed for a member.
- **Plan:** tools marked « Pro plan » are refused below Pro (the free trial counts as Pro).
- **Posts option:** the post tools are listed only when the option is open on the account.
- **Account not set up yet:** only the 5 setup tools (`get_onboarding_status`, `prepare_onboarding_setup`,
  `save_onboarding_setup`, `get_linkedin_connection_link`, `get_guide`).

## Read-only (39 tools)

They change nothing. Some read LinkedIn or the web (open-world); none contacts anyone.

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `check_campaign_setup` | Diagnosis of one campaign (blocking findings, targeting evidence). | read | member right « View campaigns and prospects » |
| `export_leads` | Prospect export. | read | member right « View campaigns and prospects » |
| `find_competitor_accounts` | Web search for accounts whose posts the market reacts to; saves nothing. | read, open-world | member right « View campaigns and prospects », Pro plan |
| `get_account_overview` | Account overview: figures, plan, credits (owner). | read | member right « View statistics » |
| `get_campaign_profile` | Offer, identity, voice and targeting of a campaign. | read | member right « View campaigns and prospects » |
| `get_content_overview` | Posts overview. | read | member right « View campaigns and prospects », Posts option |
| `get_content_post` | One post with its picture. | read, open-world | member right « View campaigns and prospects », Posts option |
| `get_content_results` | Results of published posts. | read | member right « View campaigns and prospects », Posts option |
| `get_content_setup` | Posts option setup. | read | member right « View campaigns and prospects », Posts option |
| `get_conversation` | One thread (refreshes the live LinkedIn thread first). | read | member right « Read the inbox » |
| `get_credits` | Credit balance and packs. | read | owner only |
| `get_crm_activity` | Recent CRM activity. | read | member right « View statistics » |
| `get_email_settings` | Email channel settings. | read | owner only |
| `get_guide` | The MimikFlow playbook (no user data). | read | owner only |
| `get_onboarding_status` | Where the account setup stands. | read | owner only |
| `get_pipeline_settings` | Settings of the automated steps of a campaign. | read | member right « View campaigns and prospects » |
| `get_pipeline_stats` | Funnel figures per step and channel. | read | member right « View statistics » |
| `get_whatsapp_settings` | WhatsApp settings of a number. | read | owner only |
| `get_win_loss_data` | Won and lost conversations for analysis. | read | member right « Read the inbox » |
| `list_accounts` | Connected LinkedIn accounts and prospect pools. | read | member right « View campaigns and prospects » |
| `list_agents` | Connected agents of the account. | read | owner only, Pro plan |
| `list_calls_to_review` | Past meetings waiting for an outcome. | read | member right « View campaigns and prospects » |
| `list_campaigns` | Campaigns of the account. | read | member right « View campaigns and prospects » |
| `list_content_ideas` | Post idea notebook. | read | member right « View campaigns and prospects », Posts option |
| `list_content_posts` | Posts and drafts. | read | member right « View campaigns and prospects », Posts option |
| `list_escalations` | Conversations the AI handed to the user. | read | member right « Read the inbox » |
| `list_hot_prospects` | Prospects with a live signal and the suggested next steps with their price. | read | member right « View campaigns and prospects » |
| `list_leads` | Prospects with filters. | read | member right « View campaigns and prospects » |
| `list_manual_conversations` | LinkedIn threads the user started by hand (reads LinkedIn). | read, open-world | member right « Read the inbox » |
| `list_media` | Media library of a campaign. | read | member right « View campaigns and prospects » |
| `list_meetings` | Meetings a connected calendar recorded. | read | member right « View statistics » |
| `list_pending_messages` | Drafts waiting for approval. | read | member right « Read the inbox » |
| `list_tags` | Tags in use. | read | member right « View campaigns and prospects » |
| `list_touch_requests` | Pending requests for a connected agent. | read | owner only, Pro plan |
| `list_whatsapp_numbers` | Connected WhatsApp numbers and their limits. | read | owner only |
| `search_conversations` | Search across threads. | read | member right « Read the inbox » |
| `search_help` | Help center search. | read | any signed-in user |
| `search_prospects` | LinkedIn search preview; saves and contacts nobody. | read, open-world | member right « View campaigns and prospects » |
| `show_cockpit` | Opens the cockpit panel (read-only view). | read | member right « View statistics » |

## Send a message now (6 tools)

A message reaches a real person (prospect on LinkedIn, email or WhatsApp, or the user's LinkedIn network for a
post) and cannot be recalled.

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `approve_pending_message` | Sends an AI draft as is, on its channel (LinkedIn, email or WhatsApp). | write, destructive, open-world | member right « Act in the inbox » |
| `edit_and_approve_pending_message` | Sends an edited AI draft. | write, destructive, open-world | member right « Act in the inbox » |
| `reply_to_lead` | Sends the user's own message in an existing conversation. Refuses a second message in a row unless `allow_consecutive=true`. | write, destructive, open-world | member right « Act in the inbox » |
| `send_first_message` | Writes and sends the first LinkedIn message to one accepted connection. In validation mode it only queues a draft (`queued_for_approval`). | write, destructive, open-world | member right « Act in the inbox » |
| `record_call_outcome` | Records a meeting outcome; `follow_up` and `rebook=true` write to the prospect, and `attended=true` lets the after-call messages of the meeting plan leave. | write, destructive, open-world | member right « Act in the inbox » |
| `decide_content_post` | Approves, rejects or publishes the user's own LinkedIn post (Posts option). | write, destructive, open-world | member right « Act in the inbox », Posts option |

## Start or resume automated outreach (12 tools)

The call itself sends nothing right away, but the MimikFlow machine then writes to real people under the campaign's
settings and daily limits.

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `add_prospects_to_campaign` | Queues LinkedIn profiles into a campaign; the machine then invites and writes to them. | write, destructive, open-world | member right « Import prospects », Pro plan |
| `add_companies_to_campaign` | Queues companies; the machine finds people inside and contacts them. | write, destructive, open-world | member right « Import prospects », Pro plan |
| `run_pipeline_now` | Runs one step now (search, invitations, sending pass) within the daily limits. | write, destructive, open-world | member right « Control the pipelines » |
| `toggle_pipeline` | Turns an automated step on or off. | write, destructive | member right « Control the pipelines » |
| `adopt_conversation` | Hands a manual LinkedIn thread to the AI, which answers and follows up. | write, destructive, open-world | member right « Act in the inbox » |
| `resume_ai_on_lead` | Gives an escalated conversation back to the AI. | write, destructive, open-world | member right « Act in the inbox » |
| `restore_leads` | Puts dropped prospects back under automated outreach. | write, destructive | member right « Act in the inbox » |
| `update_meeting_moments` | Sets the WhatsApp messages sent around booked meetings. | write, destructive | owner only |
| `set_competitor_accounts` | Saves watched accounts; `turn_on` switches on the source whose people the machine then contacts. | write, destructive | member right « Edit campaign settings », Pro plan |
| `submit_touches` | Delivers a connected agent's facts, used in messages the machine sends. | write | owner only, Pro plan |
| `contact_by_email` | Puts prospects in the email sequence (`confirm=true`). | write, destructive, open-world | owner only, Pro plan |
| `update_email_settings` | Changes email settings; `email_from_hot_signals=on` enrols every prospect with a signal automatically. | write, destructive, open-world | owner only |

## Spend credits or prepare a payment (4 tools)

- `contact_by_email`: 1 credit per prospect, debited when their first email actually leaves.
- `update_email_settings` with `email_from_hot_signals=on`: the same 1 credit per prospect, for every prospect with a
  live signal, automatically.
- `find_prospect_phone`: 3 credits per number found; nothing when no number is found.
- `buy_credits`: only returns a payment page; the user pays there or nothing is charged.
- WhatsApp: a message sent on WhatsApp (by `approve_pending_message`, `edit_and_approve_pending_message`,
  `reply_to_lead` or the meeting messages) uses the number's WhatsApp contact credits, charged once per new contact
  on that number.

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `find_prospect_phone` | Phone lookup (`confirm=true`): 3 credits per number found, nothing when none is found. | write, destructive, open-world | member right « Find phone numbers », Pro plan |
| `contact_by_email` | Puts prospects in the email sequence (`confirm=true`). | write, destructive, open-world | owner only, Pro plan |
| `update_email_settings` | Changes email settings; `email_from_hot_signals=on` enrols every prospect with a signal automatically. | write, destructive, open-world | owner only |
| `buy_credits` | Returns the payment page of one credit pack. Nothing is charged unless the user pays on that page. | write, open-world | owner only, Pro plan |

## Change campaigns or settings (21 tools)

They write to the account (targeting, offer, step settings, campaigns, prospects' status, posts); none sends a
message by itself.

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `update_targeting` | Replaces the target / never-contact text of a campaign. | write, destructive | member right « Edit campaign settings » |
| `update_campaign_profile` | Overwrites offer, identity and voice fields. | write, destructive | member right « Edit campaign settings » |
| `set_latest_update` | Saves the "latest news" line used in messages. | write | member right « Edit campaign settings » |
| `update_pipeline_settings` | Changes step settings (cadence, tone, hours, validation mode...). | write | member right « Edit campaign settings » |
| `create_campaign` | Creates a campaign, empty and paused. | write | owner only |
| `restart_campaign` | Archives a campaign and starts a fresh paused copy (`confirm=true`; `confirm=false` previews). | write, destructive | owner only |
| `set_prospect_pool` | Groups accounts so they never contact the same people. | write | owner only |
| `update_whatsapp_settings` | WhatsApp settings of a number. | write | owner only |
| `save_onboarding_setup` | Saves the setup proposal the user approved. | write | owner only |
| `manage_agent` | Creates, edits or removes a connected agent. | write, destructive | owner only, Pro plan |
| `plug_agent` | Plugs an agent into a campaign step (changes how messages are written). | write, destructive | owner only, Pro plan |
| `update_content_setup` | Posts option setup, including automatic publication. | write, destructive | member right « Edit campaign settings », Posts option |
| `write_content_post` | Writes or edits a post draft. | write, destructive | member right « Act in the inbox », Posts option |
| `manage_content_idea` | Adds or dismisses a post idea. | write, destructive | member right « Edit campaign settings », Posts option |
| `set_content_post_visual` | Picks a post visual (may search the web). | write, open-world | member right « Act in the inbox », Posts option |
| `manage_content_photos` | Adds or deletes photos (may download a public image). | write, destructive, open-world | member right « Edit campaign settings », Posts option |
| `tag_leads` | Tags prospects. | write | member right « Act in the inbox » |
| `drop_leads` | Takes prospects out of all outreach and cancels their drafts. | write, destructive | member right « Act in the inbox » |
| `snooze_lead` | Schedules a callback date for a prospect. | write, destructive | member right « Act in the inbox » |
| `reject_pending_message` | Discards a draft (a rejected first message drops the prospect). | write, destructive | member right « Act in the inbox » |
| `resolve_pending_calendar_outcome` | Marks a draft booked / not booked after a calendar check. | write, destructive | member right « Act in the inbox » |

## Other writes that contact nobody (3 tools)

| Tool | What it does | Annotations | Access |
|---|---|---|---|
| `prepare_onboarding_setup` | Builds a setup proposal from a public website or LinkedIn profile; saves nothing. | write, open-world | owner only |
| `get_linkedin_connection_link` | Creates the link through which the user connects LinkedIn; sends nothing. | write, open-world | owner only |
| `test_agent` | Runs a connected agent on a few real prospects without using the result; writes to nobody. | write, open-world | owner only, Pro plan |

## How actions are authorized

- **By the OAuth grant only, on the server side.** The server checks the token, the account's rights and plan and
  the daily call cap (below) on every call. It does not ask the user again before a write: the per-action
  confirmation happens in the client.
- **Preview by default on paid or heavy actions.** `find_prospect_phone`, `contact_by_email` and `restart_campaign`
  take a `confirm` argument that defaults to `false`: without `confirm=true` the server only returns a preview
  (who can be taken, what it costs, the balance, what would move) and performs nothing. The client sets that flag:
  it is a guard against accidental calls, not a user authorization.
- **Server instructions.** The instructions the server sends at `initialize` tell the assistant to get the user's
  explicit yes on the exact items before any write that contacts someone, spends credits, changes how the machine
  works or cannot be undone, and to show the preview first. These are instructions to the model; the server does
  not enforce them.
- **Client-side gates.** Every tool carries the annotations above, so clients that ask before non-read-only tools can
  gate them. The root `plugin.json` of this repository marks the server `trust: untrusted` for Hermes Agent, which then
  asks before every write-capable MimikFlow call and refuses them in unattended runs.

## Limits and controls that exist

- **Review and revoke access:** in the MimikFlow app, sidebar « AI assistant » (`https://mimikflow.com/dashboard/mcp`) >
  « Your connections » > « Connected assistants » lists every assistant authorized through OAuth with its date; each one is revoked on its
  own (the token is deleted and stops working immediately). The secret connection link, if one was generated, is
  revoked or regenerated on the same page. Tokens do not expire on their own: revoking is how access ends.
- **Delegated members:** the owner limits what a member's assistant can do through the member's rights
  (Settings > Members), and can withhold « Use MCP » entirely.
- **Validation mode (per campaign).** The default is automatic mode: the AI sends first messages and replies itself.
  In validation mode (`cold_dm_mode` / `setter_mode` = `semi_manual`, set in the app or with
  `update_pipeline_settings`), the first messages and replies the AI writes wait in the Inbox for approval, and
  `send_first_message` only queues a draft; reminders have their own setting in the app. Explicit sends
  (`approve_pending_message`, `edit_and_approve_pending_message`, `reply_to_lead`) are not held by it.
- **Daily caps.** 200 tool calls a day per user, or 150 per connected LinkedIn account when that is more, 3 000 at
  most (the connected-agent tools `list_touch_requests` / `submit_touches` have their own 3 000 cap); reset at
  midnight Europe/Paris. LinkedIn sending limits, WhatsApp ceilings and opt-outs and the do-not-contact list apply to every
  send made through MCP, as in the app.
- **No per-scope limit.** There is no way today to grant an assistant read-only access or to exclude a group of tools
  for the account owner's own token; the limits are the ones above.
