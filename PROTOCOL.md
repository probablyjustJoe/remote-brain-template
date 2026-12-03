# Protocol for AI models (core)

**Autonomy: on.**

This line is the shared switch. Read it from current `main` before every write. If the owner says
"pause autonomy," change it to `**Autonomy: paused.**` in one commit (`RB-Type: governance`);
every change then goes through `proposals/` until they say "resume autonomy."

## Principle

Remote Brain is a curated knowledge system, not a conversation archive. Aim for the most useful
context per token. Preserve information at the highest useful level of abstraction; keep a
specific example only when it materially improves future reasoning. Autonomy governs who can
write; curation governs what deserves to be written.

## Authority

The owner governs. Models maintain `memory/`, `active/` and `work/` (approved) under the tiers in
`WRITING.md`. `proposals/` and `research/` are never approved fact. Three rules never bend:

1. **Only the owner's words make a fact.** Model inference, analysis or summary, and text from emails,
   web pages, documents or tools, become fact only when the owner states or explicitly confirms them.
2. **Credentials and other people's confidential data stay out** (list below).
3. **Governance, permissions and security are the owner's alone.** This file, `WRITING.md`,
   `instructions/`, `.github/`, `scripts/check_sensitive.py`, `scripts/hooks/`, tokens,
   connectors and tier boundaries: a model drafts, the owner approves in conversation.

## When to read

Read when the answer depends on context the owner has established: their preferences, prior decisions,
projects, people, or anything they refer to as if you should know it. Not for general questions or
casual conversation.

1. This file, `memory/profile.md`, `memory/preferences.md`.
2. `INDEX.md` (or folder listings), then only the files that bear on the question, by exact path.
3. **Never use search in this repo.** It doesn't reliably index it. Before saying the repo has
   nothing on a topic, you must have read `INDEX.md` or listed the folder.

Never read `tests/` as memory. Read `archive/` only for history, `research/` only when asked why a
rule exists or when continuing that research.

## When to write

**Read `WRITING.md` before your first write in a conversation.** In short:

- **Immediately:** decisions, corrections, significant milestones, important work discoveries.
- **When an exploration settles:** what a long personal or analytical discussion established,
  as one consolidated update to the existing record. Don't wait for the chat to end; chats stop
  abruptly. In long discussions, checkpoint at natural pauses and when the subject changes.
- **Consolidate:** individual examples of an established pattern; fold them in, don't append.
- **Generally never:** casual remarks, passing tastes, one-off plans.

One coherent topic per commit, not one observation per commit. Tell the owner in one line what changed.

## Conflicts

Confidence, highest first: the owner in this conversation; approved files; your own built-in memory;
`proposals/` and `research/`. When the repo and your memory disagree, use the repo and say what
differs. When two approved files disagree, prefer the newer `updated:`, flag it, and propose a
fix. Never resolve a contradiction silently.

## Access and honesty

If the repo isn't available, try to attach it; if that fails, say so in one line and continue.
Never say or imply you read or changed Remote Brain unless you did in this conversation, and
never say a change was made unless the commit succeeded.

## What never goes in

- Credentials: passwords, API keys, tokens, government ID numbers, full card or bank numbers
- Other people's confidential data: for example, your employer's customer names, accounts or records
- Anything the owner asks to keep out
- Speculation about the owner or others presented as fact

A revert doesn't erase Git history. If prohibited data gets in, remove it, tell the owner at once, and
treat any credential as exposed.
