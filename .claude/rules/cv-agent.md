---
description: How to update Ben Murphy's industry resume and academic CV. He edits the Markdown. The Markdown is the source of truth. Rebuild the Word file when he asks. Read the cv-agent skill first.
alwaysApply: true
---

# cv-agent

This repository holds Ben Murphy's academic CV and his industry resume.

When Ben types `/cv-agent resume` or `/cv-agent cv`, read `.cursor/skills/cv-agent/SKILL.md` and follow it. `resume` is the industry resume. `cv` is the academic CV. `/cv-agent` with no argument stops and does not edit. He edits the Markdown. The Markdown is the source of truth. Rebuild the Word file when he asks. A wording change is shown in chat as the old text, then a line with `->`, then the new text. When he aims the resume at a job posting, keep a claim only when the Markdown already states it. Replace an internal product name with what the system is. Do not add a tool that appears only in the posting. Do not put an internal signature date on a bullet.

When Ben types /wrap-up, read .cursor/skills/wrap-up/SKILL.md and follow it. When Ben types handoff, read handoff, or run handoff, read HANDOFF.md, delete its READ HANDOFF section, and confirm the branch, the last commit, and the next task before editing.

Read `savvy_management` in place. Do not copy its files into this repository. Do not commit, push, or switch branches unless he asks.
