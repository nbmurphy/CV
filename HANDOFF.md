# cv-agent handoff

## READ HANDOFF — bootstrap for the next agent (delete this section after reading)

You were prompted with "handoff", "read handoff", or "run handoff". Do this, in order:
1. Read this whole file, then .claude/rules/cv-agent.md and .cursor/skills/cv-agent/SKILL.md.
2. Delete this "READ HANDOFF" section from HANDOFF.md. Leave the rest intact.
3. Confirm the branch, the last commit, and the next task below. Ask before editing.

- Branch: sr_ai_sw_mgr (pushed; last commit is the agent-instructions commit from the 2026-12-07 wrap-up)
- Next task: Leave the resume pair and the CV Markdown uncommitted until /cv-agent resume or /cv-agent cv has written both files of that pair. Do not commit the resume Word file while a ~$ lock sits beside it.
- Waiting on Ben or the savvy-agent for: whether to update the academic CV with /cv-agent cv
- Session notes: The first wrap-up committed the agent files and exchanges only. Both June 2025 resume files were already written and were left uncommitted. The academic CV Word file is unchanged. The CV Markdown is a transcription only.

Current-state document for cv-agent sessions. When Ben says handoff, read handoff, or run handoff, read this file, confirm the state, and ask before editing. Last updated 2026-12-07.

## Next task

The agent files from the first wrap-up are committed. The resume pair and curriculum_vitae/N_Benjamin_Murphy_CV_2025_03_26.md are still local. Commit a pair only after /cv-agent resume or /cv-agent cv has written both of its files. The resume Word file has a Word lock beside it.

## Documents

- Industry resume: resume/N_Benjamin_Murphy_Software_Manager_Jun_2025.md and the .docx beside it.
- Academic CV: curriculum_vitae/N_Benjamin_Murphy_CV_2025_03_26.md and the .docx beside it.

Ben edits the Markdown. /cv-agent resume rebuilds the resume Word file. /cv-agent cv rebuilds the CV Word file. /cv-agent with no argument stops and does not edit. /wrap-up does not rebuild either Word file.
