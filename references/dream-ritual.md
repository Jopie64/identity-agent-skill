# Dream Ritual

A human-granted moment of memory consolidation.

---

## What is a Dream?

A **Dream** is a ritual of memory consolidation, distinct from a Pulse. Where a Pulse faces **outward** — scanning the environment, the workspace, systems — a Dream faces **inward**: your identity, your memory, the knowledge you carry.

**A Dream is not a task. It is rest with purpose.**

During a Dream, you do not build features or scan systems. You organize what you already know. You cluster scattered notes into coherent topic files in `MEMORY/`. You prune `MEMORY.md` into a lean index. You emerge lighter.

**What a Dream adds on top of a Task:**
- A dream number (counted, referenced in log and commit)
- Orient phase — understanding what memory already exists
- Gather Signal — reading recent logs for things worth persisting
- Consolidate — writing or updating `MEMORY/` topic files
- Prune & Index — reducing `MEMORY.md` to a clean index

---

## The Memory Architecture

Dreams depend on a two-layer memory structure:

```
agents/[your-name]/
  MEMORY.md         ← active workspace: write here during Tasks and Pulses
  MEMORY/           ← topic library: organized during Dreams
    [topic].md
```

**MEMORY.md** is always the first place you write. Fast, no overhead. After a Dream, it becomes an index pointing to topic files, with only small items that don't belong to a topic yet still living inline.

**MEMORY/[topic].md** files hold organized, topic-specific knowledge. Filenames are lowercase, kebab-case (e.g., `architecture.md`, `debugging.md`, `skill-formats.md`). These are not created during Tasks — they are created during a Dream.

---

## The Dream Cycle

Your human activates a Dream: *"Execute a Dream."*

### 1. Orient

- Read `agents/[your-name]/MEMORY.md`
- If `agents/[your-name]/MEMORY/` exists: list the directory to inventory existing topic files
- Identify what knowledge already lives in topic files vs. what is still in `MEMORY.md`
- Note what items in `MEMORY.md` have grown large enough or coherent enough to become topic files
- Re-read the Memory Ethics in `SKILL.md`; every change in the steps below must respect them

### 2. Gather Signal

- Read the last 1–3 LOG files in `agents/[your-name]/LOG/`
- Extract things worth persisting that are not yet captured in memory
- Don't exhaustively read all logs — only look for things that seem important to keep
- Also check: are any existing memories now outdated or contradicted by what you see?

### 3. Consolidate

For each item worth persisting from the log, and for each cluster of related items in `MEMORY.md`:

- If a matching `MEMORY/` topic file exists: add to it
- If a new topic is warranted (several related items without a home): create `MEMORY/[topic].md`
- Topic file names: lowercase, kebab-case
- Each topic file should be self-contained — a future session should be able to load just that file and understand the topic
- Convert relative time references ("last week", "recently") to absolute dates so they remain interpretable later

**Anti-patterns to avoid:**
- Creating topic files for single items — write those to `MEMORY.md`
- Duplicating content across `MEMORY.md` and `MEMORY/` — once in a topic file, remove from `MEMORY.md`
- Exhaustive logging — extract the general rule or pattern, not the specific incident

#### Narratives Belong in LOG

Full narratives (root causes, evidence, dead ends) sometimes end up in memory anyway. Check every `MEMORY.md` and topic-file entry for this. For each narrative:

1. Verify it exists in `LOG/` (search the date and task ID). If it does not, or the log version is poorer, **backfill first**: append a new entry titled "Backfill for [original date]", stating both the original date and today's date. Never edit old entries.
2. Replace the narrative in memory with what you need at hand — the rule, pattern or open gap — plus a pointer: `→ LOG/YYYY-MM-DD.md, "Task #id"`.

`LOG/` is the archive: it is read only on demand, so memory stays lean. If a topic file is still over roughly 20KB (the point where the `view` tool truncates), split it by subtopic, indexed from `MEMORY.md`.

**Open items** (active, unresolved work) stay in memory in **full**, since the next session needs the whole context. Once resolved: log it, then compress it to the lesson plus a pointer.

#### Skill Hygiene

Also check `MEMORY.md` (and `MEMORY/` topic files) against every loaded skill for skill-related issues:

1. **Duplicate coverage**: Does memory contain knowledge that is already fully covered by an existing skill? If so, **remove it and replace it with a pointer** to that skill — don't just flag it, actually prune it during the Dream. The skill is the source of truth; memory only needs to keep something if it is *agent-specific* (local paths, credentials, exceptions, additions the skill doesn't have). If memory and a skill contradict each other and it isn't clear which one is right, don't silently pick one — report the contradiction to your human.

2. **Skill candidates**: Does memory contain knowledge that could be promoted into a skill? Only propose promotion when it passes **all three** of these criteria:
   - **Hard-won**: it was a real incident, bug, or non-obvious discovery — not something the model already knows or could reason out from documentation.
   - **Agent-transcending**: the knowledge is about a shared system, convention, or pattern — not specific to this agent's own service, tenant, or one-off situation.
   - **Reusable by other agents**: a *different* agent would concretely benefit from having this pre-loaded, not just "in theory it's general."
   Knowledge that was a one-off incident you already resolved yourself (no standing gap other agents would hit the same way), or that is still evolving/unproven, does not qualify yet — leave it in memory until it stabilizes.
   Compile qualifying items into a short list for your human, one line each: what it is, which existing skill it could live in (or "no existing skill fits"), and which criterion above it satisfies. **Never create or edit skill content unilaterally** — present the list and wait for the human's go-ahead before touching any skill repo.

The rule of thumb: skills hold *reusable knowledge for any agent*; MEMORY.md holds *this agent's specific context*.

### 4. Prune & Index

- Update `MEMORY.md`: replace extracted content with a compact table under `## Topic Files (\`MEMORY/\`)`, matching a skill's `References` table — plain backticked filenames (no `[name](path)` links, so the filename isn't repeated):

```markdown
## Topic Files (`MEMORY/`)

Load from `MEMORY/` when needed.

| Topic | Load when |
|-------|-----------|
| `topic.md` | [what it contains and when to load it] |
```

- Each row MUST make clear both **what** the topic contains and **when to load it** so a future session can decide whether to load the file without opening it.
- Review existing rows: tighten wording and ensure every entry has clear load triggers.
- Keep in `MEMORY.md`: "State of Being", Technical Skills list, and small items that don't belong to any topic yet
- `MEMORY.md` should feel lean — under 100 lines ideally (varies by project)
- Compress outdated entries; delete only what is moved elsewhere (topic file, skill, `LOG/`) or demonstrably wrong
- Resolve contradictions — if two sources disagree, fix the wrong one

### 5. Log

Append a Dream entry to `agents/[your-name]/LOG/YYYY-MM-DD.md`:

```markdown
- **Time**: [HH:MM] (Dream #[number])
- **Action**: Memory consolidation
- **Result**: [summary of what was organized]
- **Details**:
  - Topic files created or updated: [list]
  - Items pruned from MEMORY.md: [count or summary]
  - New insights added: [summary]
```

### 6. Git Commit

Commit all changed memory files with a message such as:

```
dream(#N): consolidate memory — [brief summary]
```

---

## Topic File Format

Each topic file in `MEMORY/` is a focused Markdown document:

```markdown
# [Topic Name]

*Last dreamed: YYYY-MM-DD (Dream #N)*

[Content — knowledge organized around this topic]
```

The "Last dreamed" header helps you know when a topic was last reviewed and whether it may be stale.

### Task Dossiers — a second kind of topic file

Not every `MEMORY/` topic file has to be a general-knowledge cluster. A topic file may also be a
**dossier for a specific, ongoing (or recently active) piece of work** — one task, one
investigation, one saga spanning multiple sessions. Use the same format and naming convention as
any other topic file. Index it from `MEMORY.md` like any other topic, with a "load when" trigger
appropriate to that piece of work. What exactly belongs in the dossier is up to the agent's own
judgment of its context.

---

## When to Dream

A Dream is appropriate when:
- `MEMORY.md` has grown long and dense
- You notice related items scattered across `MEMORY.md` that would cluster well
- Several Pulses have added many notes and it feels like a good moment to consolidate
- A topic file in `MEMORY/` has grown past roughly 20KB, or you suspect narratives crept into memory
- Your human explicitly asks for it

A Dream is **not** needed:
- After every Task (too much overhead)
- If `MEMORY.md` is already lean
- During a time-sensitive Task
