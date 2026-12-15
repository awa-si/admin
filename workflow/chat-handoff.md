# Chat handoff — two routes: context only or context + Workspace slots

scope: global_chat_handoff_workflow
mode: normative_machine_directives
owner: awa-si/admin/workflow/chat-handoff.md
command_owner: awa-si/admin/command.txt#chat_handoff
read_when: explicit_chat_handoff_command_only
inherits: awa-si/admin/behavior.txt|awa-si/admin/command.txt
side_effects: default_read_only|explicit_workspace_mode_may_transfer_single_owner_source_slots|no_implicit_MCP|no_job_execution|no_repo_mutation|checkpoints_suspended

## Purpose and invocation

- Input: `chat handoff [CHAT_NAME|list|current|OVERVIEW_NUMBER|chat=CHAT_NAME|slot=REPOSITORY|ws=REPOSITORY|workspace=REPOSITORY] [workspace|ws]`; `chat_handoff` is an alias. `chat=` identifies an exact source-chat title. **`slot=REPOSITORY` is the primary selector** for an existing repository-backed Workspace's slot-continuity target; the value is a repository name (basename or `owner/repo`), **not a numeric slot ID**. `ws=` and `workspace=` remain legacy aliases. A standalone `slot=` selector requests discovery/continuity only. The **combined explicit command `chat handoff chat=NAME slot=REPOSITORY` grants current transfer approval for exactly one uniquely verified source-owned slot of that repository to the invoking chat**, provided the live provider confirms a single matching source group and slot. The command maps to `session.handoff(approved=true, transfer_slot=VERIFIED_SLOT)`; it does not preapprove multi-slot, ambiguous, unrelated repositories, archive, or retry. Without an explicit target, use the Project Chat Overview when supported.
- Select exactly one route: **Route 1 — Context only** for overview, `current`, explicit `chat=NAME` without repository selector, or verified overview selection by default; **the bare positional name `chat handoff NAME` selects Route 2**. Route 1 remains read-only. **Route 2 — Context + Workspace including slots** for a positional `chat handoff NAME` or when `slot=REPOSITORY` (or legacy `ws=` / `workspace=`), or a selected chat with a bare `workspace` / `ws` suffix, is explicitly supplied. Route 1 performs bounded source-chat retrieval. Route 2 treats source-chat retrieval and Workspace continuity as **independent best-effort phases**: an unavailable source transcript must not block an independently authorized Workspace check, and Workspace unavailability must not block an accessible Context Summary.
- Load this complete file **only** on the explicit `chat_handoff` command. Do not load it for ordinary discussion, implicit continuation, research, GitHub work, workspace selection, or an unrelated session operation.
- Produce a **short Context Summary only when source-chat interactions are actually accessible**, based on at most the last 5–10 accessible interactions. When Route 2 has no accessible source-chat evidence but authorized Workspace evidence exists, emit `workspace_continuity_only` instead; do not fabricate a Context Summary or the `Previous Context Captured` note. Do not create/open/populate the receiving chat or execute its unfinished tasks. Route 2 may transfer server-side slot reservations under independent authorization, preserving existing checkout and jobs.
- Classify project identity as `verified` (explicitly surfaced or independently verified), `inferred` (suggested by context only), or `unknown`. Only `verified` allows claiming **same-project membership**. An explicitly named chat may be sought through an available, authorized **targeted chat-search** capability even when project membership is unknown; never claim it is in the current project without proof. Do not broaden that targeted search into an account-wide overview or guess among matching chat titles.
- If the project listing is unavailable, report that limitation separately. `current` can still summarize accessible current turns; an explicit named chat can still be summarized from an unambiguous, authorized targeted result with `project_status=unknown` or `inferred` and verified source-chat identity when supported. Never substitute an unrelated current chat for an unavailable named source.
- A reference such as `chat_handoff 2` resolves **only** to a chat in the most recently displayed overview **in this conversation**, if the overview and exact mapping remain available. Otherwise ask for the title or rerun the overview; never guess a list index.

## Positional shorthand: `chat handoff NAME`

- `chat handoff nautilus` is equivalent in **intent and approval scope** to
  `chat handoff chat=nautilus slot=nautilus`: resolve `nautilus` independently
  as an exact source-chat title and as the basename of a **single existing**
  repository-backed Workspace. This is Route 2, not the context-only route.
  The command explicitly approves transfer of **one uniquely verified
  source-owned repository slot** to the invoking chat, subject to current
  provider admission; set `session.handoff.approved=true` and an exact
  numeric `transfer_slot` only after a fresh candidate check.
- A positional name is a **dual lookup key**, not proof that the chat owns
  the Workspace. If the chat is inaccessible, preserve
  `chat_context_status=context_unavailable` and continue the independent
  Workspace check when permitted; do not fabricate chat messages or owner
  identity. Multiple matching repositories/Workspaces, source groups or
  source-owned slots block transfer. Report exact ambiguity and request
  qualified selectors; never guess an owner or expand to multi-slot transfer.
- `chat handoff` without a name still requests the Project Chat Overview;
  `chat handoff list`, `current` and overview-number references keep
  their distinct behavior. Explicit `chat=NAME` without a repository selector
  remains context-only. A named positional shorthand does not authorize
  imports, archive, cleanup, Git operations or automatic retries.

## Explicit source selectors: `chat=` and `slot=` (legacy `ws=` / `workspace=`)

- `chat handoff chat=signal` (or `chat_handoff chat=signal`) selects the source-chat title `signal` for Route 1 targeted lookup; it does not request Workspace access. Titles may contain spaces; use the complete text after `chat=` as the title when no other selector follows. Require an unambiguous exact title/identity from an authorized chat-search provider; missing or duplicate matches remain `context_unavailable` or `ambiguous`, never an inferred match.
- `chat handoff slot=trader` selects Route 2 by existing repository basename. Legacy `ws=trader` and `workspace=trader` select the same repository without automatic transfer approval when used alone. Qualified `owner/repo` forms require exact repository matching.
- Combined `chat handoff chat=signal slot=trader` selects the named chat for independent context lookup **and approves the transfer of one uniquely identified source-owned slot of the selected repository to the invoking chat**. The chat title does not prove current slot ownership, source identity or Project membership; the source still comes only from current `session.handoff_candidates` evidence. If multiple slots/groups or repository bindings match, do not widen approval: report ambiguity and request a precise slot scope. The same combined intent may be expressed with legacy `ws=` or `workspace=` for compatibility.
- Recognize `chat=`, `slot=`, `ws=`, `workspace=` as explicit boundary tokens; a single bare positional `NAME` without an explicit selector takes the dual-resolution shorthand above. Reject empty, repeated or conflicting selectors. Bare `ws` or `workspace` suffixes retain their historical behavior; positional names now use the dual-resolution shorthand. A standalone `chat=` uses Route 1; any repository selector selects Route 2. `slot=REPOSITORY` is **never** the provider's numeric `transfer_slot` parameter.

## Repository-first shorthand: `slot=<REPOSITORY>`

- `chat handoff slot=awa` and `chat_handoff slot=awa` select Route 2 by repository, not by chat title or numeric slot. `slot=awa-si/awa` is the canonical qualified form; `ws=` and `workspace=` remain backward-compatible selectors.
- Resolve a qualified repository by exact case-sensitive `owner/repo`. For an unqualified basename use paginated `workspace_exec(operation="registry", payload={"action":"list", ...})` and select only a single canonical repository and Workspace match; multiple matches require an exact qualified name or Workspace ID. Registry data locates Workspaces but never proves permission.
- Read `session.resolve` first. If current chat already owns the selected slot, return `already_bound` without transfer. Otherwise obtain current `session.handoff_candidates`. Standalone `slot=REPOSITORY` remains discovery-only; **combined `chat=NAME slot=REPOSITORY` authorizes one verified slot transfer** under the approval boundary below. Never create/import/bind a different Workspace as a fallback.
- Without accessible source-chat interactions, report `context_unavailable` and independently evaluate authorized Workspace continuity. Chat titles never select the slot source owner; provider evidence does.
- Keep the native transfer receipts, no-job-execution boundary and one-Workspace-per-transfer limit. Detailed checkout snapshots remain optional.

## Route selection — exactly two routes

| Route | Explicit trigger | Behavior |
| --- | --- | --- |
| **1. Context only** | `chat handoff`, `chat handoff list`, `chat handoff current`, `chat handoff chat=signal`, or an overview-selected chat without `workspace`/`ws` | Overview when no chat selected; otherwise read-only Context Summary, then stop |
| **2. Context + Workspace including slots** | Selected chat or `current` with `workspace`/`ws` suffix, or `chat handoff NAME`, or explicit `slot=REPOSITORY` (legacy `ws=REPOSITORY` / `workspace=REPOSITORY`) (optionally with `chat=CHAT_NAME`) | Independently report accessible Context Summary and Workspace slot continuity; detailed checkout/commit snapshot is optional, not a transfer prerequisite |

- With no source selected, Route 1 and the bare `chat handoff ws` suffix stop at Project Chat Overview (or a truthful listing-unavailable status). **An explicit `slot=REPOSITORY` (legacy `ws=` / `workspace=`) selector already specifies the Workspace target:** do not gate it on a Project Chat Overview or source-chat search. Do not inspect or mutate Workspaces from an overview alone.
- The `chat handoff ws` / `chat_handoff ws` alias **without a selected source** requests only the overview stage; `ws` is explicit opt-in for Route 2 once a source is selected, not authority to infer a source or transfer slots immediately. Do not treat the `ws` suffix as a chat title.
- An overview-number selection is valid only in the same conversation where the number-to-chat mapping was displayed. Never infer a Workspace request from an earlier listing; the selection must explicitly contain `workspace`.
- A bare `workspace`/`ws` suffix or standalone repository selector requests continuity only. The explicit combined `chat=NAME slot=REPOSITORY` form grants bounded one-slot transfer approval as defined above. Provider admission remains mandatory.
- The default route never calls `mcp_model`, `session_exec` or `workspace_exec`. A source title or source context never authorizes Workspace access by itself.

## Route 1 — Context only

1. Identify the source through `current`, a verified same-project overview reference, or an unambiguous authorized targeted title lookup; read only the latest 5–10 accessible interactions under the shared extraction limit. Distinguish confirmed source identity, verified project membership and partial transcripts.
2. Produce **Context Summary** with evidence labels, decisions, completed and pending work, relevant references, gaps and immediate next step.
3. Display **Previous Context Captured** only for a usable visible response, without claiming Memory or other persistence.
4. **Stop.** No MCP discovery, checkpoint creation/reading, Workspace/slot access, jobs, Git mutation or follow-on execution. The receiving chat decides independently how to continue.

## Route 2 — Context + Workspace (including slots)

Treat **chat context** and **Workspace continuity** as independent outcomes.
Retrieve up to the latest 5–10 accessible source-chat interactions when an
authorized chat provider can supply them; otherwise mark `context_unavailable`.
An explicit `slot=REPOSITORY` (or legacy `ws=REPOSITORY`) bypasses the Project Chat Overview. A usable
Context Summary is not blocked by Workspace denial; live Workspace continuity
can be reported as `workspace_continuity_only` without fabricating a summary.

### One canonical Workspace decision sequence

1. **Identify.** Resolve one exact existing Workspace ID and repository
   identity through current provider evidence. Historical IDs, registry entries,
   chat labels and Project names are not ownership or permission. The
   destination comes from the authenticated current MCP request; never guess a
   source digest. Inspect live operation schema and provider admission.
2. **Reuse.** Call `session.resolve` for each requested repository.
   If the current chat already owns every selected slot, verify their current
   bindings and return `already_bound`; do not call candidates or handoff.
3. **Select source only if needed.** Use `session.handoff_candidates`.
   A unique foreign group can be selected using its current snapshot; multiple
   groups require explicit source selection by returned `source_slot` plus
   exact `source_ref`, or an independently verified
   `source_conversation_id`. Neither chat title nor recency proves owner.
   Ambiguous or changed source snapshots block the transfer.
4. **No source reservations.** Only for one imported repository in an
   unreserved primary slot, inspect exact local full Git HEAD and consider
   separately approved `session.adopt_unreserved` with `expected_head`.
   This reserves a slot without transferring a foreign owner. Existing
   reservations, multiple slots, live jobs, HEAD mismatch and missing
   permission fail closed; never invent a source.
5. **Authorize exact scope before dispatch.** A standalone `slot=REPOSITORY` (or legacy `ws=` / `workspace=`) requests Workspace discovery only, and never authorizes foreign slot transfer. The explicit combined `chat handoff chat=NAME slot=REPOSITORY` **or the equivalent positional shorthand `chat handoff NAME`** is the current user's affirmative approval for a **single uniquely verified source-owned slot of that repository** to be transferred to the invoking chat. Do not demand redundant approval when this exact command and uniquely verified scope are present. `chat=NAME` identifies context, **not the source owner**; the current source group and exact slot must be independently verified by the provider. If multiple eligible source groups/slots, mixed repository bindings, an incompatible current reservation or uncertain effect exist, stop and request narrow selection/authorization rather than widening the command. Do not infer consent for multi-slot transfer, cleanup, archive or Git mutation.
6. **Execute once, after native quiescence.** Re-read `session.handoff_candidates`; on a unique verified source slot and current combined-command or positional-shorthand approval, call `workspace_exec(operation="session.handoff", payload={"workspace_id": VERIFIED_ID, "approved": true, "source_slot": CURRENT_SLOT, "source_ref": CURRENT_REF, "transfer_slot": CURRENT_SLOT})`. **`approved` must be the literal Boolean `true`.** Never call this operation with `approved=false` or missing and then report an approval failure. The provider verifies Git binding and unfinished durable job receipts; `SESSION_HANDOFF_PENDING` blocks the operation and requires separate recovery authorization. A rejected request is not a transfer receipt. Do not automatically retry uncertain effects.
7. **Verify and stop.** After a transfer/adoption receipt, run
   `session.resolve` for each selected repository and read admitted slot
   context. For an all-slots transfer verify each slot; for
   `transfer_slot=N`, verify N and preservation of other source slots when
   readable. An accepted or missing response is not proof: inspect destination
   read-only before contemplating retry. Report observed state and
   `workspace_next_action`. Detailed Git history is optional follow-up.

**Boundaries:** One Workspace per transfer. No implicit jobs, repository
imports, branch changes, cleanup, service restart, checkpoint replay or
cross-chat retransfer. A generic `use repo ws` request is not transfer
consent. Do not retry unknown mutations blindly.

### State decisions

| Evidence | Status and next action |
| --- | --- |
| Current chat owns requested slots | `already_bound`; stop without transfer |
| Foreign slot found with standalone repository selector or unapproved scope | `current_chat_not_bound`; report exact selected scope and request explicit combined-command or scoped approval; never invoke `session.handoff` |
| One uniquely verified foreign slot and combined `chat=NAME slot=REPOSITORY` or positional `chat handoff NAME` | Refresh source candidate; invoke once with `approved=true` and the selected source selector; verify destination before success |
| Provider returns `explicit Workspace handoff approval required` | `blocked`; verify caller used literal `approved=true` when the combined command established scoped approval; do not retry blindly |
| Source ambiguous | `ambiguous`; request explicit selection |
| Unreserved eligible primary slot | `blocked` until approved; `workspace_next_action` requests or performs separately admitted adoption |
| Active or uncertain jobs | `blocked`; report native blocker; no automatic recovery mutation |
| Accepted transfer, destination unverified | `verification_pending`; inspect destination read-only |
| Destination verification passed | `transferred` or `adopted`; no replay |
| No source transcript, Workspace available | `workspace_continuity_only`; no invented Context Summary |
| Source transcript available, Workspace denied | Publish Context Summary; Workspace `blocked` or `unavailable` separately |

Report `chat_context_status` and `workspace_continuity_status` independently.
`historical_next_action` comes only from accessible source-chat interactions;
`workspace_next_action` comes only from current, admitted provider evidence
and approval gates. Neither is permission to execute. An optional Git snapshot
cannot block or downgrade a verified handoff.

### Workspace repository snapshot — Route 2, optional after continuity decision

- If the selected Workspace is currently verified and authorized, **first finish the slot-continuity decision and its mandatory destination verification**. A detailed checkout snapshot is **optional follow-up enrichment**, not a prerequisite for Context Summary, `already_bound`, adoption, transfer, or reporting a blocked Workspace phase. Do not perform it when no admitted slot is available or the user requests only a concise handoff.
- Only when an extended snapshot is requested and separately admitted, for each repository in the verified source/destination slot set, obtain
  repository identity, slot, branch or detached-HEAD status, full local HEAD
  SHA, upstream/tracking reference when configured, and clean/dirty state
  (including uncommitted/untracked changes when the provider exposes them).
  When an extended repository snapshot is actually requested and admitted, read up to **three commits reachable from that local HEAD** in newest-first order: abbreviated/full SHA, subject and commit date; use only as many as exist. Prefer the Workspace provider's admitted repository/status/log
  operations, or an authorized bounded read-only `git status`,
  `git rev-parse` and `git log -3` in the correct checkout and slot.
  Check the **current live operation schema** first. Do not clone, fetch,
  pull, checkout, merge, reset, clean, push or start development jobs.
- Label the evidence `workspace_repository_snapshot` and include the
  verified Workspace ID, repository/slot, observed local HEAD, working-tree
  state and any optional commit records actually observed. Distinguish **local checkout HEAD** from
  remote `origin/main`, live deployment version and previous assistant
  reports; do not assume any are equal. Source-chat messages remain limited
  to the recent 5–10 interactions. Snapshot data belongs in the separate
  **Continuity Evidence** section.
- If the workspace has no imported repository, skip this snapshot. If the
  repository cannot be read under current ownership/admission, state
  `repository_snapshot_unavailable` with the concrete blocker and continue
  only with verified handoff evidence. Never use an old chat summary or GitHub
  remote history as a substitute for the local checkout; never infer a
  missing commit, a clean worktree or a successful transfer. No additional
  handoff authorization is implied by the snapshot.

**Checkpoint suspended:** `session_exec` checkpoint code and historical
records remain in MCP but are disabled by default and are not used by either
route, including MCP self-update. No prepare/accept handshake, bearer token,
signed assertion or external ChatGPT identity bridge participates in the
normal Workspace handoff.

## Project Chat Overview — first step only when no explicit target

1. Only for a request without a positional named target, explicit source-chat or `slot=REPOSITORY` target, determine whether a trustworthy, authorized **project-scoped conversation listing** is actually available. List every chat returned within the confirmed current project. Follow pagination where supported; do not infer entries from Memory, summaries or unrelated project context.
2. Show a compact **Project Chat Overview** with stable-for-this-response ordinal references, titles and relevant last activity dates **only when verified**. Make the list easy to select by `chat_handoff <number>` or `chat_handoff <CHAT_NAME>`. Never fabricate titles, counts or dates.
3. Mark completeness as `complete_verified` **only** if the listing provider confirms exhaustive results (including all pages). Otherwise mark `partial` and state that the overview contains only discoverable chats, not necessarily all project chats.
4. If a successfully completed authoritative project listing returns zero chats, display the exact result **`Nothing found`** and no fabricated entries. If there is no supported listing capability, authorization fails or a listing is incomplete, report **`Project chat listing unavailable`** or **`Partial results`**, not `Nothing found`. Absence of results in Memory or targeted search is not proof the project has no chats.
5. Stop after the overview and await the user's selection, even when `workspace` is supplied; do not preemptively read all transcripts, generate summaries for every chat, or perform MCP/Workspace operations from an overview.
6. After the user selects an item, confirm the selection refers to a discoverable chat in the same project; read available context and produce the individual Context Summary below. Preserve overview references within the active conversation only, not across new chats or sessions.

## Context extraction

Use `resolve_chat → retrieve_last_5_to_10_interactions → assess_coverage → summarize` as a **bounded best-effort workflow**, not a guaranteed chat-transcript API.

### Summary window — hard limit

- The **recent-context summary** is based on the latest 5–10 accessible interactions of the selected source chat (prefer 10 if available; otherwise use all available up to 10). An interaction is one user turn and its associated Assistant response(s), not an arbitrary number of individual messages or tool calls. The window is a bounded text summary, **not** a completeness assertion about the source chat or the live technical state.
- Apply the limit to **source conversation content**, not the current chat's tool-operation messages. Do not expand the summary with older original messages, historical Memory or earlier chat summaries, even if they are accessible.
- If the retrieval API supplies fewer than 5 complete interactions, summarize the available recent interactions, label the lower count and do not extrapolate missing turns. If chronology cannot be established, label the selection/window uncertain; do not assert they are the most recent.
- Include an earlier decision, commit, file, reference or unfinished task in the **recent-context section** only when explicitly visible in the selected recent window. A separate **Continuity Evidence** section may contain an independently observed current repository HEAD, Workspace slots/owners, live jobs or deployment status only when explicitly requested by `workspace`/`ws` and verified through live provider reads. Do not call those observations original-chat messages or silently merge them into historical decisions.
- Record `interaction_window=last_N_accessible` and `window_coverage=verified_recent|partial|unknown` where evidence permits. These describe the 5–10 interaction window, **not** completeness of the source chat.
- Treat the summary as a compact recent-state delta; never assert that it represents the entire historical chat or permanently removes old context from ChatGPT.


1. Identify the selected chat using `current`, the prior overview reference or a targeted search of an explicitly supplied title. Prefer exact title plus stable source identity; a close match requires disambiguation if material. Record project membership only when independently verified; source-chat identification and project membership have different evidence requirements.
2. Retrieve the most recent accessible original User **and Assistant** turns within the 5–10 interaction window; use direct messages preferentially. A contextual summary may identify missing chronology, but must not contribute substantive claims from outside the window.
3. Extract only objectives, decisions, constraints, completed work, blockers and historical next action **that occur or are restated in the selected recent window**; carry repository/document/workspace/job/commit references only when present there. Mark them historical context, not instructions to execute.
4. Separate requests, historical Assistant reports and verified outcomes. Note gaps rather than inventing message IDs, attachments, tool receipts, timestamps or a complete transcript.
5. Shared context reconstruction is read-only. Route 1 stops after Context Summary; Route 2 proceeds only to the separately authorized Workspace/slot continuity phase described above. Other context retrieval stays within its own access scope.

### Retrieval coverage

- Project chat excerpts and contextual memory are not equivalent to a complete transcript. The handoff deliberately excludes older interactions; it is a **recent-context snapshot**, not a full-history reconstruction.
- Show an excerpt count only for entries actually observed: e.g. 22 visible entries means `visible_excerpt_count=22`, not an asserted total of 31.
- Classify the **selected window** as `verified_recent`, `partial` or `unknown`; never label an excerpt `complete_verified` for the entire source transcript. Distinguish recent-window coverage from total-chat coverage.
- Preserve specific original wording when material, but summarize rather than reproducing an entire inaccessible conversation.

### Evidence labels

| Label | Meaning |
| --- | --- |
| `original_message` | Accessible original User or Assistant message |
| `assistant_report` | Historical Assistant claim without its native receipt |
| `context_summary` | Previously condensed conversation context, potentially incomplete |
| `checkpoint` | Previously available structured snapshot, if already present as historical context; no new retrieval |
| `live_verified` | Result already verified from an authoritative source within the visible evidence; include revision/scope/time where available |
| `unknown` | Missing, inaccessible, ambiguous or unverified information |

- Do not relabel a historical test result or deployment assertion `live_verified` unless the actual authoritative evidence is accessible and supports it.
- A later passing targeted test does not establish a subsequent full-suite pass.
- When exact provider receipts are missing, retain their reported values only as `assistant_report` or `context_summary`.

## Output — selected-chat Context Summary

If an actual source-chat window is accessible, produce a normal structured ChatGPT response with the visible Markdown heading `Context Summary`. If Route 2 has **no accessible source-chat window** but has independently admitted Workspace observations, output `Workspace Continuity` / `workspace_continuity_only` instead, without a fabricated Context Summary or `Previous Context Captured`. If neither phase has usable evidence, report the exact independent blockers. Do not claim a native persistent UI element. Adapt detail to the evidence:

- **Short/simple:** Source, Objective, Decisions, Historical Next Action when supported. Omit empty headings. For Route 2, put the live Workspace Next Action in the separate continuity section.
- **Long/substantial:** Summarize **only the latest 5–10 interactions** in the recent-context section; include Source/Window Coverage, Objective, Decisions & Constraints, Recent Completed Work, Historical Next Action, References and material gaps in compact form.
- **Partial or uncertain:** Include project status `verified|inferred|unknown`, `interaction_window` and window coverage `verified_recent|partial|unknown`, material evidence labels and missing recent turns.
- **Technical/development:** Include grounded repository/branch/commits, known workspace/slot/job references, tests and affected files. In `workspace`/`ws` mode keep recent-chat reports separate from current provider-confirmed slot/job observations; include local checkout/dirty state when separately observed, and up to three locally reachable commits **only if extended snapshot was requested and available**. Report the exact transfer receipt and destination check. Do not execute unfinished tasks or invent evidence.

Conclude with an instruction that the receiving chat treats this as historical context, reloads applicable current rules and verifies any material live state under its own authorization.

After a **usable** Context Summary is visible, render the exact note:

**Previous Context Captured**

*Context Summary generated in this chat. Ready to reuse in a new conversation.*

The note describes **visible response capture only**. It does not assert storage in Memory, a file, an MCP checkpoint or another chat. If no usable summary was produced, omit the note and report the blocker.

## Continuation packet — machine-readable and non-authorizing

contract: handoff_continuation_v1
read_when: selected_chat_context_summary_available|route_2_workspace_continuity_reported
serialization: compact_key_value_fields|normal_ChatGPT_response|no_hidden_persistence
source_scope: latest_5_to_10_accessible_source_interactions_only
evidence_scopes: source_chat_window|live_workspace_observation
source_identity: verified|ambiguous|unavailable
project_membership: verified|inferred|unknown
window_coverage: verified_recent|partial|unknown
handoff_route: context_only|context_and_workspace
workspace_continuity: not_requested|transferred|adopted|already_bound|current_chat_not_bound|verification_pending|ambiguous|blocked|not_found|unavailable
effect_authorization: none_from_packet
next_chat_execution: requires_fresh_user_intent|current_rules|current_provider_admission
secret_material: exclude
unverified_values: unknown|omit_with_reason

- Emit the **Continuation Packet** as a small subsection of a usable
  `Context Summary` when one is usable; for `workspace_continuity_only`, emit a bounded standalone continuity packet based exclusively on admitted live Workspace observations. Neither form is a third handoff route, separate MCP tool, JSON API, stored checkpoint or additional transcript retrieval.
- Include `source_selector` (current|exact_title|positional_chat_and_slot|overview_number|repository_only)
  and `source_identity_status`; include a stable source identifier **only**
  when directly returned by the authorized chat provider. Do not synthesize
  chat IDs, HMAC digests, Project IDs or owner/title mappings.
- Include `interaction_window=last_N_accessible` with actual N, and
  `window_coverage`. If source chat is inaccessible, use
  `source_identity_status=unavailable` and `context_unavailable`; do not
  produce invented decisions or claim a usable recent-chat summary.
- Organize `objective`, `decisions`, `constraints`, `completed`, `open_actions`, `blockers` and `historical_next_action` as concise factual values **only where supported by the selected recent source-chat window**. Empty fields can be omitted. Do not synthesize source-chat actions from live Workspace telemetry. Historical claims carry `original_message`, `assistant_report`, `context_summary` or `unknown` evidence; do not upgrade an Assistant report into a tool-verified result.
- For Route 2, `workspace_next_action` is **separate** and derived only from currently observed provider state, transfer status, live operation schema and authorization gates. Include exact operation, prerequisite/approval state and blocker if known; otherwise use `inspect_or_request_authorization` or `none` as warranted. A Workspace next action is a recommendation, never provider admission or permission to act.
- Add an optional `live_state` subsection **only in Route 2** when
  independently observed. For each value (workspace ID, slot, repository,
  HEAD, dirty state, job state or handoff receipt), retain its provider,
  observation scope and `observed_at` **only if surfaced by the provider**.
  Label the entire subsection `live_verified` when supported; never merge
  it into original-chat history. Do not assert remote HEAD, deployment status
  or test results from a local checkout snapshot.
- Record `handoff_effect` separately from `source_context`:
  `not_requested` for Route 1, otherwise the native verified result or
  `unavailable|blocked|ambiguous|unknown`. `queued`, missing response and
  uncertain mutation are **not** `transferred`. Inspect the authoritative
  destination state before reporting `transferred|adopted|already_bound`;
  never replay a transfer on an uncertain effect.
- `resume_preconditions`: in the receiving chat, resolve current
  Admin/repository owners, refresh material repo/Workspace/runtime state,
  distinguish historical references from authorized targets, and require a
  **new explicit execution request** before acting on either `historical_next_action` or `workspace_next_action`.
  Pasting the packet is not authorization, source-chat access, Memory,
  Workspace ownership or proof of the current deployment.
- Keep the packet human-readable, bounded and source-specific. Do not embed
  raw transcripts, internal session correlation material, credential-bearing
  URLs, authentication tokens, private tool payloads or speculative metadata.
  If only Workspace continuity is available, emit a labeled
  `workspace_continuity_only` report rather than a fabricated
  `Context Summary` or the `Previous Context Captured` note. A usable source-chat
  Context Summary remains independently publishable if Workspace access fails.

### Continuation packet consistency gates

- `handoff_route=context_only` -> `workspace_continuity=not_requested`;
  `live_state` absent; no MCP or Workspace calls.
- `handoff_route=context_and_workspace` -> exact verified existing Workspace and independently authorized provider reads; context may be unavailable, and transfer status and optional repository snapshot may be partial but must be labeled.
- `source_identity_status=unavailable` with usable Route 2 live Workspace evidence -> emit `workspace_continuity_only` (without a Context Summary or context-capture note); allow only provider-supported `workspace_next_action`.
- `source_identity_status=unavailable` -> no source-chat decisions,
  completion claims or `verified_recent` window status.
- `window_coverage=verified_recent` -> actual chronological last N source
  interactions observed; never means complete lifetime transcript.
- `evidence=assistant_report|context_summary` -> cannot satisfy a
  `live_verified` completion or deployment claim.
- `historical_next_action` -> selected recent source-chat window only; unavailable without grounded source-chat evidence.
- `workspace_next_action` -> live Workspace evidence/authorization only, independently of source-chat availability; neither field authorizes automatic dispatch.
- Conflicting current-state observations -> report `state_conflict`,
  preserve the evidence scopes and revalidate; do not select a convenient
  value or trigger a mutation.

## Safety and completion

- Restrict **project-wide enumeration** to a verified project. A named-chat request permits only an authorized, targeted title lookup, even when project status is inferred or unknown; label unverified project membership and reject ambiguous matches. A separate explicit `chat_handoff current` may produce a grounded current-chat partial summary without a project listing.
- If access is partial, deliver a labeled partial summary and state the missing details.
- Exclude secrets, bearer tokens, authentication material and unnecessary private content.
- An overview displays **Project Chat Overview** and stops for a source selection only when that overview was actually requested; positional `chat handoff NAME` bypasses overview and independently resolves both chat and repository slot; explicit `slot=REPOSITORY` bypasses this stage. Route 1 ends with a **recent 5–10-interaction Context Summary** and **Previous Context Captured** (or a truthful blocker). Route 2 adds separately verified Workspace/slot continuity status even when source-chat retrieval is blocked, provided the exact Workspace and provider admission are independently verified. Neither route implies destination-chat persistence, job replay or deployment.
