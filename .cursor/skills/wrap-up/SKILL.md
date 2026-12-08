---
name: wrap-up
description: >-
  Save the session into HANDOFF.md, AGENTS.md, and the cv-agent rule, commit
  in logical groups, and push. Do not rebuild the Word files. Use when Ben
  types /wrap-up or asks to wrap up the session.
disable-model-invocation: true
---

# /wrap-up — save session context, commit, push

Invoking /wrap-up is Ben's permission to commit and push. Do not ask for a
confirmation. Do stop and ask if a step below says to.

Stay on the branch that is already checked out. Do not create, switch,
rename, or delete branches. Do not open or merge a pull request. Do not
force-push, reset hard, or skip hooks.

This skill does not start resume or CV work, and it does not run the next
task in HANDOFF.md.

## Checklist

1. Survey changes.
2. Save context.
3. Decide which files are ready to commit.
4. Group into commits.
5. Push and report.

### 1. Survey changes

Run git status --short, git diff --stat, and git log --oneline
origin/<branch>..HEAD. Name the current branch.

### 2. Save context

Write what this session decided into the context files. Do not leave a
decision only in the chat.

- Durable lessons go in .claude/rules/cv-agent.md. If
  .cursor/rules/cv-agent.mdc is a symlink to that file, edit the .md only.
  Create a new rule only for a new topic. Update AGENTS.md only when a
  pointer changed.
- Do not duplicate a fact across the rule, AGENTS.md, and HANDOFF.md.
- Do not store resume bullets, review excerpts, metrics, or pay in the
  skill, the rule, or HANDOFF.md.
- Keep these triggers in the rule and in AGENTS.md: handoff, read handoff,
  and run handoff are the same request.

HANDOFF.md is a current-state document, not a history log.

1. Prune completed items. Keep a completed item only when the next task
   depends on it, in one to three lines.
2. Keep open decisions and the paths of the current resume pair and CV pair.
3. Write this bootstrap section at the top, replacing any older one.

## READ HANDOFF — bootstrap for the next agent (delete this section after reading)

You were prompted with "handoff", "read handoff", or "run handoff". Do this, in order:
1. Read this whole file, then .claude/rules/cv-agent.md and .cursor/skills/cv-agent/SKILL.md.
2. Delete this "READ HANDOFF" section from HANDOFF.md. Leave the rest intact.
3. Confirm the branch, the last commit, and the next task below. Ask before editing.

- Branch: <branch> (pushed; last commit <hash> <subject>)
- Next task: <one or two sentences>
- Waiting on Ben or the savvy-agent for: <what, or "nothing">
- Session notes: <anything the sections below do not say, or omit>

### 3. Decide which files are ready to commit

When he says the Markdown must be committed and the Word file is behind,
rebuild the Word file from the Markdown the way the cv-agent skill does,
then commit the pair. Delete the Word file only if he says to delete it.
Do not run pandoc for any other reason.

A document pair is a Markdown file and the .docx with the same basename.
Commit a pair only when both files match and the Word file was rebuilt from
the current Markdown. A bare /cv-agent does not write files. A ~$ lock file
is not evidence that Word is open. Do not commit one. If a lock file is
tracked, remove it from the repository. Do not commit a .docx that has not
been rebuilt from the current Markdown.

The first /wrap-up in this repository commits the agent files only:
.cursor/skills/, the symlinks in .claude/skills/, .claude/rules/cv-agent.md,
.cursor/rules/cv-agent.mdc when it is not a symlink, AGENTS.md, CLAUDE.md,
HANDOFF.md, and exchanges/. It does not commit resume/ or curriculum_vitae/.
A later /wrap-up commits a pair after /cv-agent resume or /cv-agent cv has written both files.

Context files are not document pairs. They may be committed on any run.
Commit the `.cursor/rules/cv-agent.mdc` symlink with `.claude/rules/cv-agent.md`.

Do not commit .DS_Store or a ~$ lock file. Do not commit a file that names
Project Gaia, compensation, a performance rating, another person's review,
or customer-call content. Tell Ben which file was left out.

### 4. Group into commits

One commit per group. Stage explicit paths. Never git add -A.

- Agent context: skills, rules, AGENTS.md, CLAUDE.md, HANDOFF.md.
- exchanges/, when it changed, in its own commit.
- The resume pair, when section 3 allows it, in its own commit.
- The CV pair, when section 3 allows it, in its own commit.

Commit messages: an imperative subject of at most 72 characters, a blank
line, then a body saying why.

### 5. Push and report

git push. Use git push -u origin HEAD when the branch has no upstream.
Report the commit hashes and subjects, the push result, and anything Ben
still has to do.

The last line of the reply, on its own, is exactly:

handoff
