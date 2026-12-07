# Chat handoff — two routes: context only or context + Workspace slots

scope: global_chat_handoff_workflow
mode: normative_machine_directives
owner: awa-si/admin/workflow/chat-handoff.md
command_owner: awa-si/admin/command.txt#chat_handoff
read_when: explicit_chat_handoff_command_only
inherits: awa-si/admin/behavior.txt|awa-si/admin/command.txt
side_effects: default_read_only|explicit_workspace_mode_may_transfer_single_owner_source_slots|no_implicit_MCP|no_job_execution|no_repo_mutation|checkpoints_suspended

## Purpose and invocation

- Input: `chat handoff [CHAT_NAME|list|current|OVERVIEW_NUMBER|chat=CHAT_NAME|ws=REPOSITORY|workspace=REPOSITORY] [workspace|ws]`; `chat_handoff` is an equivalent alias. A `chat=` selector chooses an exact source-chat title; `ws=` and `workspace=` select an existing repository-backed Workspace. Accept `ws` as a short alias of the explicit `workspace` suffix. With no source (or `list`) **and no explicit repository selector**, attempt a **Project Chat Overview**; `ws=REPOSITORY` instead selects direct Workspace continuity. `current` selects the invoking chat; an explicit title or grounded overview number selects a source. A named-chat request is a **targeted lookup**, not a requirement to enumerate every project chat first.
- Select exactly one route: **Route 1 — Context only** by default; **Route 2 — Context + Workspace including slots** only when `workspace` or `ws` is explicitly supplied. Route 1 performs bounded source-chat retrieval. Route 2 treats source-chat retrieval and Workspace continuity as **independent best-effort phases**: an unavailable source transcript must not block an independently authorized Workspace check, and Workspace unavailability must not block an accessible Context Summary.
- Load this complete file **only** on the explicit `chat_handoff` command. Do not load it for ordinary discussion, implicit continuation, research, GitHub work, workspace selection, or an unrelated session operation.
- Produce a **short Context Summary only when source-chat interactions are actually accessible**, based on at most the last 5–10 accessible interactions. When Route 2 has no accessible source-chat evidence but authorized Workspace evidence exists, emit `workspace_continuity_only` instead; do not fabricate a Context Summary or the `Previous Context Captured` note. Do not create/open/populate the receiving chat or execute its unfinished tasks. Route 2 may transfer server-side slot reservations under independent authorization, preserving existing checkout and jobs.
- Classify project identity as `verified` (explicitly surfaced or independently verified), `inferred` (suggested by context only), or `unknown`. Only `verified` allows claiming **same-project membership**. An explicitly named chat may be sought through an available, authorized **targeted chat-search** capability even when project membership is unknown; never claim it is in the current project without proof. Do not broaden that targeted search into an account-wide overview or guess among matching chat titles.
- If the project listing is unavailable, report that limitation separately. `current` can still summarize accessible current turns; an explicit named chat can still be summarized from an unambiguous, authorized targeted result with `project_status=unknown` or `inferred` and verified source-chat identity when supported. Never substitute an unrelated current chat for an unavailable named source.
- A reference such as `chat_handoff 2` resolves **only** to a chat in the most recently displayed overview **in this conversation**, if the overview and exact mapping remain available. Otherwise ask for the title or rerun the overview; never guess a list index.

## Explicit source selectors: `chat=` and `ws=` / `workspace=`

- `chat handoff chat=signal` (or `chat_handoff chat=signal`) selects the source-chat title `signal` for Route 1 targeted lookup; it does not request Workspace access. Titles may contain spaces; use the complete text after `chat=` as the title when no other selector follows. Require an unambiguous exact title/identity from an authorized chat-search provider; missing or duplicate matches remain `context_unavailable` or `ambiguous`, never an inferred match.
- `chat handoff ws=trader` and `chat handoff workspace=trader` both select Route 2 by repository basename, using the existing-Workspace registry resolution below. `trader` is **not** a ChatGPT chat title or an inferred project identity. Qualified `owner/repo` forms retain exact-match rules.
- Combined selectors `chat handoff chat=signal ws=trader` and `chat handoff chat=signal workspace=trader` select the named source-chat context and independently selected repository-backed Workspace. Evaluate `chat=` for title lookup and `ws=`/`workspace=` for provider-controlled Workspace continuity; a matching name never proves the selected chat owns that Workspace. Missing chat access does not bypass Workspace admission, and failed Workspace admission does not fabricate chat history.
- Selector parsing: recognize `chat=`, `ws=`, `workspace=` only as explicit tokens at the command boundary; reject empty, repeated or conflicting selectors instead of silently choosing one. In documentation `[signal]` and `[trader]` denote placeholder values, not literal brackets required in commands. Preserve legacy positional chat titles, numeric overview selections and bare `ws`/`workspace` suffixes; do not reinterpret a bare `chat handoff ws` as `ws=...`.
- A single `chat=` without a Workspace selector remains Route 1; any explicit `ws=`/`workspace=` invokes Route 2, even if `chat=` is also present. The exact existing Workspace ID and independent provider evidence are still mandatory before transfer. Do not select among multiple candidate slot owners using the named chat title.

## Repository-first shorthand: `ws=<REPOSITORY>`

- `chat handoff ws=awa`, `chat_handoff ws=awa` and `chat handoff workspace=awa` explicitly select Route 2 by **repository**, not by source-chat title. `ws=awa-si/awa` is the canonical qualified form. This syntax never implies a project-chat overview or fabricates source-chat identity.
- Resolve the repository from an exact, case-sensitive full `owner/repo` match when qualified. For an unqualified basename (for example `awa`), use live `workspace_exec(operation="registry",payload={"action":"list",...})` with pagination to find **existing** repository bindings whose final path component exactly equals the supplied name. Select only when a single canonical repository and Workspace match; multiple repositories or Workspaces are ambiguous and require an explicit `owner/repo` or Workspace ID. A session, chat title, ChatGPT Project name or assumed owner must not supply a guessed namespace.
- This is existing-Workspace discovery only: never create, import or bind a different Workspace as a fallback. Resolve and verify the exact candidate through current provider read-only session/Workspace operations. First use `session.resolve` for each selected repository and verify current-chat bindings. If all requested slots already belong to this chat, report `already_bound` without candidate enumeration or handoff. Otherwise use `session.handoff_candidates` only when transfer is actually required; do not infer a previous transfer solely from historical reports. A registry result is a locator, not authorization.
- In this shorthand, recent-chat context is available **only** if a source chat is separately identified and readable. Without that identity, report `context_unavailable` and proceed with authorized Workspace continuity **without waiting for a chat-listing provider**; local repository snapshots are supplementary and may be unavailable. Do not equate the Workspace's slot owner with a ChatGPT chat title.
- Keep native transfer receipts, no-job-execution boundary and one-Workspace-per-transfer limit mandatory; perform detailed local checkout snapshots only after the continuity decision when separately admitted and available. If no repository match is found, report `not_found`, not an empty project-chat overview.

## Route selection — exactly two routes

| Route | Explicit trigger | Behavior |
| --- | --- | --- |
| **1. Context only** | `chat handoff`, `chat handoff list`, `chat handoff current`, `chat handoff chat=signal`, or selected chat without `workspace`/`ws` | Overview when no chat selected; otherwise read-only Context Summary, then stop |
| **2. Context + Workspace including slots** | Selected chat or `current` with `workspace`/`ws` suffix, or explicit `ws=REPOSITORY` / `workspace=REPOSITORY` (optionally with `chat=CHAT_NAME`) | Independently report accessible Context Summary and Workspace slot continuity; detailed checkout/commit snapshot is optional, not a transfer prerequisite |

- With no source selected, Route 1 and the bare `chat handoff ws` suffix stop at Project Chat Overview (or a truthful listing-unavailable status). **An explicit `ws=REPOSITORY` / `workspace=REPOSITORY` selector already specifies the Workspace target:** do not gate it on a Project Chat Overview or source-chat search. Do not inspect or mutate Workspaces from an overview alone.
- The `chat handoff ws` / `chat_handoff ws` alias **without a selected source** requests only the overview stage; `ws` is explicit opt-in for Route 2 once a source is selected, not authority to infer a source or transfer slots immediately. Do not treat the `ws` suffix as a chat title.
- An overview-number selection is valid only in the same conversation where the number-to-chat mapping was displayed. Never infer a Workspace request from an earlier listing; the selection must explicitly contain `workspace`.
- The explicit `workspace`/`ws` suffix requests Workspace continuity; provider admission and the existing MCP gateway/provider authorization boundary remain mandatory.
- The default route never calls `mcp_model`, `session_exec` or `workspace_exec`. A source title or source context never authorizes Workspace access by itself.

## Route 1 — Context only

1. Identify the source through `current`, a verified same-project overview reference, or an unambiguous authorized targeted title lookup; read only the latest 5–10 accessible interactions under the shared extraction limit. Distinguish confirmed source identity, verified project membership and partial transcripts.
2. Produce **Context Summary** with evidence labels, decisions, completed and pending work, relevant references, gaps and immediate next step.
3. Display **Previous Context Captured** only for a usable visible response, without claiming Memory or other persistence.
4. **Stop.** No MCP discovery, checkpoint creation/reading, Workspace/slot access, jobs, Git mutation or follow-on execution. The receiving chat decides independently how to continue.

## Route 2 — Context + Workspace (including slots)

1. Resolve the explicitly selected source-chat window when independently accessible; otherwise mark `context_unavailable` and continue the separately authorized Workspace phase without a chat-listing dependency.
   If the selected source chat is inaccessible, report `context_unavailable`;
   the independently authorized Workspace phase may still proceed **only**
   with an exact, currently verified Workspace ID and live provider evidence.
   Do not invent transcript content or treat historical context as an MCP
   access credential.
2. Resolve an exact existing Workspace ID from grounded recent context,
   explicit user-supplied identity or current provider evidence. Verify it
   through the live Workspace provider before transfer; a historical ID is
   a locator, not permission or proof of current ownership. Do not invent
   a mapping from ChatGPT title to the AWA correlation digest. The
   destination is the invoking MCP conversation.
3. **Check destination first.** Call `session.resolve` for the exact selected repository(s). When the requested bindings are verified in the current chat, report `already_bound` and **do not** call `session.handoff` or `session.handoff_candidates`. When a transfer remains necessary, inspect `session.handoff_candidates` and the live transfer schema, establish the exact source and slot scope, and require explicit transfer approval before calling `session.handoff` once. The single-owner MCP can resolve a unique foreign source only within its provider checks.
   If multiple sources are present, use an exact independently grounded
   `source_conversation_id` selector; never guess from title or recency.
   If the old chat is inaccessible or has reached the ChatGPT context limit,
   use `workspace_exec(operation="session.handoff_candidates",
   payload={"workspace_id":"EXISTING"})` to obtain read-only slot-owner groups.
   Report each candidate's `source_slot`, `source_ref`, slots and repositories
   without claiming it corresponds to a ChatGPT title. If exactly one
   authoritative source group exists, the explicitly requested `workspace`
   or `ws` handoff may use that unique group, subject to live provider
   admission. If multiple source groups remain, request selection of
   one group and transfer only with `session.handoff` using `approved=true`,
   the selected `source_slot` and matching `source_ref`. The pair prevents
   switching to a different source owner if a slot is reassigned. Source title
   verification is not supplied by a slot candidate; preserve that uncertainty.
**Unreserved imported slot (same Route 2, not a legacy transfer):** If the
requested Workspace has an imported repository but
`session.handoff_candidates` has no source groups, distinguish a current-chat
reservation (`current_slots` nonempty) from an unreserved slot (registry has
no `session_slots` reservations). Do not invent a source conversation or
call `session.handoff` with fabricated selectors. Only when exactly one
imported repository is bound to the sole primary slot, explicit `workspace`
suffix requests continuity, and the provider independently admits the
operation, use the separately registered
`workspace_exec(operation="session.adopt_unreserved", payload={
"workspace_id": "EXISTING", "repository": "owner/repo",
"expected_head": "FULL_VERIFIED_HEAD", "approved": true})`.
Read the current live operation schema and Git HEAD first. This opt-in,
atomic **reservation**, unlike a handoff, transfers no source-chat slots;
preserve the existing worktree, dirty changes, jobs, and environment. Verify
`session.resolve` from the current chat and live Workspace repository
context before reporting `adopted` or `already_bound`. Existing foreign
reservations, multiple slots, active jobs, mismatched repository/HEAD,
uncertain authorization or missing provider capability must fail closed.
Never claim source-chat identity or recovered transcript from an unreserved
repository. Technical owner:
`awa-si/awa:mcp/workspace/workflow/session.md`.

4. Only when transfer or adoption is actually needed and explicitly approved, the backend uses existing MCP gateway authentication and provider admission; no additional handoff-specific environment switch is required. `session.handoff` transfers **all reservations of the selected source owner within this one Workspace by default**, or **only the explicitly requested `transfer_slot`** when provided and admitted. `session.adopt_unreserved` claims only the eligible unreserved primary slot and is not a source-owner transfer. The backend verifies live Git bindings and performs its selected reservation change atomically. Existing destination slots, unselected source slots, worktrees, dirty state, jobs and environment are preserved.
5. Verify all **selected** destination slot reservations and the native Workspace receipt. For `transfer_slot=N` verify that single slot and preservation of other source slots when readable; for an all-slots transfer verify each slot in the returned source snapshot. `session.resolve` and admitted lightweight slot/context reads are the critical checks; detailed Git history is not. Report `transferred|adopted|already_bound|ambiguous|blocked|not_found`
   without claiming success from an unavailable or unverified provider.
   A different source-chat owner or shared MCP ingress must fail closed.
6. The transfer covers **one Workspace per call**; it is not an atomic
   cross-Workspace transfer. Do not start jobs, re-import repositories, clean
   worktrees, restart services or replay unfinished tasks.

### Fast completion and non-blocking handoff states

- **Context already available:** Emit the bounded Context Summary without waiting for Workspace scanning or repository history. If Workspace checks are also requested, report their status separately even when blocked or unavailable.
- **Workspace already transferred:** Only a fresh `session.resolve` for each requested repository and admitted current-chat slot identity can establish `already_bound`. End the Workspace mutation path there. A historical transfer receipt without current destination confirmation is `verification_pending`, not authority to transfer again.
- **Prior transfer to another chat:** If current-chat binding is absent, do not overwrite or retake reservations based on the statement "already handed over". Report `current_chat_not_bound` with the exact source-group observation and required authorization, without replay.
- **No source transcript:** For an explicit `ws=REPOSITORY` request, provide `workspace_continuity_only` from admitted provider evidence when possible. A missing project listing or source chat does not block this result, and it must not be presented as a fabricated Context Summary.
- **No Workspace access:** A usable source-chat Context Summary still completes independently. Report the Workspace phase as `unavailable` or `blocked` with one safe `next_action`.
- **Avoid redundant work:** No repeated candidate discovery after `already_bound`; no automatic cross-chat retransfer, forced job cleanup, Git fetch, full repository map, or three-commit history for the minimal handoff. Reconcile uncertain transfer effects read-only before any possible retry.
- **Response invariant:** Provide `chat_context_status`, `workspace_continuity_status`, actual evidence/coverage, and one live state-derived `workspace_next_action` when Workspace continuity is requested; keep any source-chat `historical_next_action` separate. Neither phase downgrades a verified result from the other.

### Regression decision cases — GPT behavior contract

| Input and observed evidence | Required behavior | Forbidden behavior |
| --- | --- | --- |
| `chat handoff`, no selected source | Attempt available project-scoped overview; report listing unavailable if unsupported | Invent chats or silently transfer slots |
| `chat handoff ws=owner/repo`, exact Workspace located, destination owns selected slots | Verify `session.resolve` and return `already_bound`; report `context_unavailable` separately if no source transcript | List all project chats, scan candidates or retransfer |
| `chat handoff ws=owner/repo`, destination not bound, one foreign group | Report current source/scope and transfer authorization; call handoff only if explicitly approved and provider-admitted | Assume older handoff report proves current ownership or auto-steal |
| `chat handoff ws=owner/repo`, predecessor already transferred to a *different* chat | Report `current_chat_not_bound`, identify current source without mutation | Repeat a previous transfer without fresh approval |
| `chat handoff chat=EXACT_TITLE ws=owner/repo`, chat provider unavailable | Report `context_unavailable`; independently complete admitted Workspace assessment | Stall on project listing before Workspace assessment |
| Context retrieved, Workspace provider denied | Publish usable Context Summary and Workspace `blocked` / `unavailable` separately | Withhold chat summary because transfer failed |
| Transfer accepted, optional Git history unreadable | Verify requested destination slots; report verified transfer and `repository_snapshot_unavailable` | Downgrade transfer or repeat it for missing Git history |
| Transfer response lost or conflicting | Read-only destination verification, status `verification_pending` until evidence sufficient | Blind second handoff or forced archive |

### Route 2 lifecycle gates, blocked transfer, and next action

The Workspace phase follows the current
[`workflow/mcp.md` handoff lifecycle](mcp.md) and the canonical
[Workspace session lifecycle](https://github.com/awa-si/awa/blob/main/mcp/workspace/workflow/session.md#end-to-end-workspace-chatsession-handoff-lifecycle).
This is a routing reference, not a second implementation or transfer
authority. Do **not** enter this phase for Route 1 context-only handoff.

- **Preflight:** Resolve the current chat's reservation first. Verify exact
  Workspace/repository identity, source group, scope (all source-owned slots
  unless explicitly selecting one), approval, and live provider admission.
  `already_bound` ends without another mutation. Multiple source groups
  need explicit source selection. A genuinely unreserved imported primary
  slot uses the distinct approved adoption operation, not a fabricated owner.
- **Pending native job:** `SESSION_HANDOFF_PENDING` stops slot transfer.
  Surface the validated blocker job IDs; inspect the current deployment and
  [controlled native recovery](https://github.com/awa-si/awa/blob/main/mcp/workspace/workflow/recovery.md#controlled-successor-chat-recovery-gpt-operator-procedure).
  `container_identity_missing` after force-reconciliation does not mean
  completion. Consider the separately approved administrative archive for
  historical unknown jobs when the live provider supports and verifies it.
  `force=true` on reconciliation and approval of handoff do **not** approve
  archival. Never delete job records or private worktrees as a shortcut.
- **After archive:** Only a provider-confirmed `archived_unknown` closes
  that historical blocker administratively; it is not success of the original
  execution. Recheck all other unfinished jobs and refresh the source
  reservation snapshot before any separately authorized handoff.
- **Verify:** After accepted transfer, check `session.resolve` for **each**
  expected repository, plus admitted Workspace context/slot and Git state.
  If a reply is lost, perform read-only destination verification **before**
  considering any repeated mutation. Transfer is complete only when all
  requested slot owners are independently verified.
- **Report:** Distinguish `already_bound`, `transferred`, `adopted`,
  `blocked`, `ambiguous`, `verification_pending`, and `unverified`. Include the actual provider
  result, retained slot/repository state, and exactly one concrete
  `next_action` with outstanding approval or native evidence. If no safe
  follow-up is available, state the blocker rather than proposing a force
  workaround. Chat context availability remains a separate result.

### Workspace repository snapshot — Route 2, optional after continuity decision

- If the selected Workspace is currently verified and authorized, **first finish the slot-continuity decision and its mandatory destination verification**. A detailed checkout snapshot is **optional follow-up enrichment**, not a prerequisite for Context Summary, `already_bound`, adoption, transfer, or reporting a blocked Workspace phase. Do not perform it when no admitted slot is available or the user requests only a concise handoff.
- For each repository in the verified source/destination slot set, obtain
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

1. Only for a request without an explicit source-chat or `ws=REPOSITORY` target, determine whether a trustworthy, authorized **project-scoped conversation listing** is actually available. List every chat returned within the confirmed current project. Follow pagination where supported; do not infer entries from Memory, summaries or unrelated project context.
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
3. Extract only objectives, decisions, constraints, completed work, blockers and next action **that occur or are restated in the selected recent window**; carry repository/document/workspace/job/commit references only when present there. Mark them historical context, not instructions to execute.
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
- Include `source_selector` (current|exact_title|overview_number|repository_only)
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
- An overview displays **Project Chat Overview** and stops for a source selection only when that overview was actually requested; explicit `ws=REPOSITORY` bypasses this stage. Route 1 ends with a **recent 5–10-interaction Context Summary** and **Previous Context Captured** (or a truthful blocker). Route 2 adds separately verified Workspace/slot continuity status even when source-chat retrieval is blocked, provided the exact Workspace and provider admission are independently verified. Neither route implies destination-chat persistence, job replay or deployment.
