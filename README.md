# Nova for Claude Code

Build, edit, compile, and deploy CommCare apps from Claude Code.

## Install

    /plugin marketplace add voidcraft-labs/nova-marketplace
    /plugin install nova@nova-marketplace

## Authenticate

**Browser sign-in (default).** Run `/mcp`, select Nova, and follow the browser
sign-in at commcare.app. Tokens are stored in Claude Code's credential store;
revoke via `/mcp` → nova → Clear authentication.

**API key.** For unattended runs, set `NOVA_API_KEY` in your environment to a
key from [commcare.app/settings](https://commcare.app/settings), then add a
personal server configuration once:

```bash
claude mcp add-json --scope user nova '{"type":"http","url":"https://mcp.commcare.app/mcp","headers":{"Authorization":"Bearer ${NOVA_API_KEY}"}}'
```

The single quotes keep the key out of the saved configuration. Claude Code
reads it from the environment at startup. Keep it set for each unattended run.
Claude Code uses this personal connection in place of the plugin's connection
to the same endpoint; the plugin's skills and autonomous agent support both.
To return to browser sign-in, run `claude mcp remove --scope user nova` and
restart Claude Code. Unsetting the key alone leaves the API-key connection
configured and does not enable browser sign-in.

This uses Claude Code's [server precedence](https://code.claude.com/docs/en/mcp#scope-hierarchy-and-precedence)
and [environment expansion](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcpjson).
Plugin-provided header helpers cannot read credential environment variables.

**CommCare HQ permissions.** The upload command uses HQ Read to check the
destination and HQ Write to publish. It also needs HQ Import when it refreshes
tables or places managed in CommCare HQ. The bring-in command uses HQ Read to
check the connection and HQ Import to read and bring in the app. Bringing in
later changes needs HQ Import. Handing a lookup table between Nova and
CommCare HQ needs both HQ Import and HQ Write.

**Preview search and map permissions.** Reading the destinations available to a saved app,
their search settings and Web Apps record map availability uses `nova.preview.search.read`. Changing a
destination’s settings uses that permission and `nova.preview.search.write`.
The change applies to apps in the Project that use the same destination.

A connection or API key that held both HQ Read and HQ Write when HQ Import
was introduced was given it too. A browser connection picks it up on its
next renewal. To grant it to another connection, approve HQ Import when
prompted or sign in again through `/mcp`. For an API key, select HQ Import
(`nova.hq.import`) under the key's scopes in Nova's Settings.

**Working as a team?** Don't share one account. Create a shared Nova Project and
invite your teammates — everyone signs in as themselves, and every member sees
the Project's apps, case data, and media. Agents manage this over MCP too:
`list_projects`, `create_project`, `invite_member`, `list_members`,
`update_member_role`, and `move_app`.

Full details: [docs.commcare.app/mcp/api-keys](https://docs.commcare.app/mcp/api-keys)
and [docs.commcare.app/mcp/tools](https://docs.commcare.app/mcp/tools).

## Skills

- `/nova:build <spec>` — interactive build in the current conversation
- `/nova:autobuild <spec>` — autonomous build; subagent commits to defaults
- `/nova:edit <app_id> "<instruction>"` — edit an existing app
- `/nova:list` — list your apps
- `/nova:show <app_id>` — app overview
- `/nova:upload_to_hq <app_id or name> [project space]` — deploy to CommCare HQ (names a space to upload straight there, otherwise confirms the target first; checks whether that project space can run the app before sending anything)
- `/nova:bring_in [project space] [app name]`: bring an app you already have in CommCare HQ in to Nova (reads it first and creates nothing until you've seen what comes in)

## Authoring guidance

Build and edit skills fetch current guidance from Nova. The prompt stays small
because app state and feature references are read separately. Agents write
wording and expressions as text; Nova resolves references and preserves stable
identities when content is renamed.

`get_app` provides an overview. Agents can inspect individual modules, forms,
fields, languages, organization settings and automations as needed. The
[tool reference](https://docs.commcare.app/mcp/tools) describes current
capabilities and input conventions.

Agents build and edit in durable private work. `begin_work` opens it;
`list_work` and `get_work` find and inspect retained work. Focused operations
create modules, forms and questions separately. `save_work` publishes a complete,
valid checkpoint; a refused save leaves private work available for correction.
`discard_work` abandons pending changes while keeping the work ID and earlier
saved checkpoints. A concurrent saved change requires an explicit restart from
current state, never an automatic merge.

A work ID remains stable across checkpoints. Each write has its own request ID,
reused only for an exact retry. Save and discard bind the opaque revision of the
candidate being acted on. Shared reads select the candidate with `work_id` or
the saved app with `app_id`; `get_app` always reads saved state.

Agents can discover documents already in the selected Project with
`list_media_assets` and read them with `read_source`, without another attachment
or upload. Search covers the library before pagination. Reads return bounded
pages of Nova's prepared requirements extract with one revision per read sequence.
Later reads can use newer prepared extracts. These reads do not promise lossless
original-file access. MCP reports documents needing preparation without
starting model calls. Prepare or retry those documents in Nova's Library.

Version 2.1.3's authoring-input recovery guidance requires the paired Nova
server release. Keep this plugin release unmerged until that server is live and
verified.

The isolated app-test tools exercise saved checkpoints, with steps available in
Builder. A test can retain up to four named worker sessions sharing disposable
records while keeping separate open forms, identities and languages. Page
navigation and task routes have distinct actions. Starting and continuing a journey accepts either saved app or work
identity and requires a request ID; reading retained observations does not. Tests never write their fictional records or place assignments into
the user's live data. They do not establish native-device, offline-sync or
external-service behavior. A submission receipt records case effects and replay
identity; it does not archive a standalone report's answers. Preview uses real
Project case data.

Form and case-operation feedback includes record targets and condition/value
dependencies. Native conditions can retain an open form's initialized record
view after another local form changes the record; they do not compare-and-set
current records at submission. Preview transaction reads have separate
provenance. A read/write overlap inventory describes dependencies, not concurrency
protection.

Form tools also report the resolved navigation after a submission. Previous
resumes the preceding task or record selection; ordinary Back follows visited
screens. Test the next task after a save instead of inferring it from Back.

Version 2.1's retained-session, page-action, operation-feedback and navigation guidance
requires the paired Nova server release. Publish this plugin after that server
is live and verified.

Version 2.2's publishing guidance (confirmations about the project space, the
CommCare version stop, changes made in CommCare HQ, and app notices) requires
the paired Nova server release. Publish this plugin after that server is live
and verified.

Version 2.2.1's guidance on lookup tables a project space keeps after the app
stops reading them requires the paired Nova server release, in which form
logic, form links and Connect read tables too. Publish this plugin after that
server is live and verified.

Version 2.3's publishing guidance (the Web Apps setting an upload writes from
where the app runs, the confirmation that Sync Cases On Form Entry is turned
off, and what a user can do where a project space lacks what the app needs)
requires the paired Nova server release. Publish this plugin after that server
is live and verified.

Version 2.4's publishing guidance (the CommCare Supply confirmation, the case
changes an upload offers to move, and an upload recording where CommCare HQ
keeps case changes) requires the paired Nova server release. Publish this
plugin after that server is live and verified.

Version 2.5's guidance (bringing an app in from CommCare HQ with
`/nova:bring_in` and the HQ Import permission it needs, bringing in changes
made there, stopping publishing to a project space by the HQ app's id, lookup
tables and places CommCare HQ manages, the organization levels a worker
stands at, and application profiles) requires the paired Nova server release.
Publish this plugin after that server is live and verified.

Version 2.6's guidance covers joined Search, Search result Details, shared form
routes, detail tab wording, companion lookup counts, and named Android
installations. It requires the paired Nova server release. Publish this plugin
after that server is live and verified.

Version 2.9 covers saved case calculations, case lists, Search, and the
worker details a lookup can share with an Android companion app. The upload
command passes the notice from the compatibility check after the user
reviews the change and agrees. Publish this version once the paired Nova
server changes are live and verified.

A saved app is distinct from a tested workflow or a deployment to CommCare HQ.
Publishing checks the selected target with `check_project_space_compatibility`;
automations return setup guidance for the remaining work in HQ. Project data,
real organization records, media service writes and deployment are separate
immediate effects. Discarding app work cannot undo them; these actions follow
the scope authorized by the user's request.

## Updating to version 2

Version 2 requires the workspace-first Nova server from
[CommCare Nova PR #693](https://github.com/voidcraft-labs/commcare-nova/pull/693).
Release this plugin only after that server is deployed and verified. Earlier
plugin versions must be updated for the new authoring contract; there is no
legacy immediate-save or nested-creation mode.

Update the plugin, then restart Claude Code:

    /plugin update nova

Use current Claude Code with MCP server-pattern support for subagent tools.
The autonomous agent discovers Nova's live tool surface through the two
supported server namespaces. Its permissions contain no copied tool inventory.

## Development checks

    python3 scripts/validate-plugin.py

This checks plugin packaging, entrypoint links, Nova-only autonomous tool access
and the production MCP endpoint. It does not duplicate Nova's tool schemas or
require an artificial version increment. Runtime authoring and schema behavior
are verified in Nova. Test a paired change against the local Nova server using
Nova's dev launcher with `--nova-plugin` pointing to this plugin worktree; the
generated `.dev-plugin` overlay is not authored source.

Work IDs must be copied from Nova responses. Correctable journey setup errors
identify the input to repair. A rejected submission retains completed preceding
actions and returns the stopping step; a changed request needs a new request ID.
After editing and saving an app calculation, start a fresh test so it exercises
the new saved checkpoint.

When Nova reports that a journey call ran out of time and none of its actions
were saved, the existing test stays at its previous step. Read its retained
observations, then retry with fewer actions and a new request ID. A network
timeout or lost response alone does not establish rollback; retry the exact
request with its original request ID to recover its result.

Version 2.4.1's journey deadline guidance requires the paired Nova server release.
Publish this plugin after that server is live and verified.
