# Remote Brain (template)

Your context should belong to you.

Remote Brain is a shared, curated memory that several AI assistants (ChatGPT, Claude, Gemini or
anything else that can read GitHub) all use. It lives in a private GitHub repository that you own.
The models read it before answering, and update it under rules you set. When you switch assistants,
you don't start over.

This is a blank copy of the system described at
[neat.industries/remote-brain](https://neat.industries/remote-brain/). None of the original owner's
data is here, only the structure, the rules and the maintenance scripts.

## How it works

| Folder | What lives here | Status |
|---|---|---|
| `memory/` | Who you are, how you want AIs to work, people, standing topics | Approved |
| `active/` | What's in motion: projects, decisions, open questions | Approved |
| `work/` | Work knowledge: definitions, rules, routines | Approved |
| `proposals/` | Changes that need your judgment | Not approved |
| `research/` | Analysis and evidence. Never treated as fact | Not approved |
| `archive/` | Finished or superseded items | History only |
| `instructions/` | The text you paste into each assistant's settings | Yours |

Three rules hold everything together (`PROTOCOL.md`):

1. **Only your words make a fact.** A model's inference, or text from a document or tool, isn't fact until you say so.
2. **Credentials and other people's confidential data stay out.** A check blocks obvious ones (keys, card numbers).
3. **Governance is yours.** Models can maintain your memory; they can't change the rules.

Every change is a Git commit with a structured message, so you can see who changed what and why,
and undo any single change by asking ("undo the report-day change"). A daily log and a weekly digest
are generated automatically.

## Setup (about 20 minutes)

1. **Create your copy.** Click **Use this template** → **Create a new repository**. Name it
   `remote-brain` and make it **Private**.
2. **Let the maintenance scripts commit.** In your new repo: **Settings → Actions → General →
   Workflow permissions → Read and write permissions**. The scripts only rebuild generated files
   (`INDEX.md`, the export and the reports).
3. **Put your name in the instructions.** In `instructions/`, replace `YOUR-GITHUB-NAME` with your
   GitHub username.
4. **Fill in the two core files.** Edit `memory/profile.md` and `memory/preferences.md` in your own
   words. Short is fine. Or skip this and have an assistant interview you once it's connected.
5. **Connect your assistants.**
   - **ChatGPT:** connect GitHub to ChatGPT and give it access to this repo, then paste the block from
     `instructions/chatgpt.md` into your custom instructions.
   - **Claude:** connect GitHub in Claude, then paste the block from `instructions/claude.md` into your
     personal preferences.
   - **Anything else:** paste `instructions/universal.md`. It starts read-only. If it can't reach
     GitHub, give it `exports/remote-brain-export.md` instead.
6. **Test it.** In a fresh chat, ask: "What does my Remote Brain say about my preferences?" Then tell
   it something durable ("I've switched to working Mondays to Thursdays") and check that a commit
   appears with an `RB-` message.
7. **Optional:** if you or a model commit from a local clone, run
   `git config core.hooksPath scripts/hooks` to block secrets before they're committed.

Connector names and settings menus change often, so check each assistant's current help pages if a
step above doesn't match what you see.

## Day to day

- **Talk normally.** Assistants read Remote Brain when your question depends on your context, and
  record decisions, corrections and settled conclusions on their own.
- **"Flag that"** makes a model save something now.
- **"Pause autonomy"** sends every change through `proposals/` until you say "resume autonomy."
- **"Undo <change>"** reverses one change and nothing else.
- **Mondays**, `reports/weekly-digest.md` lists pending proposals, files due for review, and how often
  you've had to correct each model.

## What to adjust

- `WRITING.md` → "Tiers of delegated authority": what models may change on their own, flag, or must ask about.
- `WRITING.md` → "One home per fact": record where each changing fact lives once you have some.
- `scripts/check_sensitive.py`: add patterns for anything else that must never be committed.
- `.github/workflows/maintain.yml`: the schedule is in UTC.

## License

MIT. See `LICENSE`. Built at [neat.industries](https://neat.industries/).
