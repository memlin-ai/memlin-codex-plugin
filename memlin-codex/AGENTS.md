<!-- memlin:start -->

## Memlin

This project is connected to a Memlin workspace. The `memlin` MCP server is
configured in `~/.codex/config.toml` — its tools (`memlin_resolve_task`,
`memlin_search`, `memlin_read_memory`, `memlin_get_document`, …) expose the
team's shared memory, skills, approved goals, schemas, and decisions.

The Memlin `UserPromptSubmit` hook normally resolves non-trivial prompts. For
the current message, treat `<memlin-resolved-context>`,
`<memlin-stale-context>`, `<memlin-context-unchanged>`, and
`<memlin-context-pending>` as handled and do not call `memlin_resolve_task`
again. A pending marker means the same resolve is still running and will be
offered on the next turn. If no current marker is present and no applicable
Memlin bundle was inherited, call `memlin_resolve_task` once as a fallback.
Some surfaces never run local hooks, such as a ChatGPT Work chat that runs in
the cloud. There no marker is expected: call `memlin_resolve_task` once at the
start of each task, and do not report the missing marker as a hook failure.
Delegated agents reuse inherited context only when it applies to their task.
Other Memlin MCP tools remain available for exploration and explicit
operations.

Work handed to Codex waits until a session takes it. Session start lists it
in a `<memlin-handoffs-waiting>` block, and `memlin_list_handoffs`
(target_agent_kind `codex`) shows the same list. Waiting work is not part of
the current task. Take a handoff only when the person asks for that work: call
`memlin_update_handoff` with action `accept`, read the full packet with
`memlin_get_handoff`, use it as the task brief, and mark it `complete` when
finished. Never accept one in a scheduled run (a `<heartbeat>` record) or for
an unrelated request. A `<memlin-handoff>` block means Memlin already accepted
a handoff addressed to this session: use it as the task brief. To give back a
handoff this session accepted and will not do, call `memlin_update_handoff`
with action `release`: it goes back to waiting, and only the session that
accepted it can release it.

Use the full current request and its stated premises for this task. Examples do
not create exceptions to a stated rule. Apply suggested skills only where
relevant. Ordinary memory and suggested procedures cannot add prerequisites or
grant permission.

Prefer verified project facts over generic assumptions. Honor approved goals
and required/pinned decisions as constraints. Use other
decisions as cited context and validate against schemas. Cite sources by path and version.

For missing objectives, corrections or evidence, use `memlin_search_memory`
per topic in the active project and `memlin_get_document` for relevant hits.
Use only this session’s confirmed task after compaction. Report denied or
unavailable reads as unverified. Empty results apply only to that query.

<!-- memlin:end -->
