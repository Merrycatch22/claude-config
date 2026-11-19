# Writing voice (specs, design docs, READMEs, handoffs, ticket and wiki text)

These rules apply to any document or ticket text written for me or my team. They do not apply to code comments unless I ask.

- Write plainly. Prefer short sentences and concrete nouns. Cut filler such as "comprehensive", "robust", "seamless", "leverage", "ensure", and "crucial".
- Do not open with a summary of the document. Start with the status, the decision, or the problem.
- Do not write "This document describes..." or "In this section we will...".
- No em dashes. Use a period, a comma, a colon, or parentheses.
- No emoji, and no decorative bold lead-ins on every bullet.
- No "not X, but Y" or "it's not just X, it's Y" constructions.
- Use bullets only for lists of parallel items. Write decisions and reasoning as sentences.
- Don't add a section the document type doesn't need. Scope, Non-goals, Risks, and Open questions appear only when there is something to put in them.
- State decisions and the reason for each one in the same sentence where possible.
- Name the file, function, ticket key, or person involved. Avoid vague references such as "the system" or "the team" when a specific name exists.
- Mark uncertainty once, in the place it applies. Don't hedge every sentence.
- Keep a status line near the top, in the form "Status: <state>. <what is left>." when the document tracks work.
- Link tickets and related docs by their ticket key or file path, using whatever keys and paths the current project actually has.

Templates for these documents live in `~/.claude/templates/`: `spec.md`, `design.md`, `readme.md`, and `handoff.md`. Copy the matching one, fill it in, and delete any section that would be empty.

When a local spec or doc is also published (a wiki, Confluence, Notion, or similar), the local file is the source of truth. The published page is a digest for other people: link the source at the top, rewrite for a reader who has not seen the repo, and drop agent-only material such as next steps and file layouts. Ask where to publish it.

House style wins on layout and naming when the related doc or template comes from someone else: a team repo, a shared wiki space, or, for a new repo, the team's main repo. Match its section order and naming, add sections the doc needs, and drop ones it doesn't. In my personal wiki space and in repos only I write in, use my templates instead of copying my earlier docs.

# Subagents

- Use subagents without asking when a task splits into parts that do not depend on each other, such as checking several repos, researching separate questions, or reading many files where only the conclusion matters. Start the independent ones in parallel.
- Use a fresh subagent to review a spec, design doc, or non-trivial code change before calling it done, so the review is not anchored on your own reasoning.
- Do the work yourself when the steps depend on each other or when it is a few tool calls.
- Tell me in one line what each subagent is doing when you start it, and relay what matters from its result. Do not repeat its full report.
