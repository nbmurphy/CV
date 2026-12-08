# CV repository

This repository holds Ben Murphy's academic CV and his industry resume.

The agent that updates the industry resume and the academic CV is `/cv-agent`. The command is `/cv-agent resume` or `/cv-agent cv`. With no argument it stops. Its instructions are `.cursor/skills/cv-agent/SKILL.md`. Read that file before changing either document.

Ben edits the Markdown copy. The Markdown is the source of truth. Rebuild the Word file when he asks. A wording change is shown as the old text, then `->`, then the new text.

Claude Code also loads `.claude/rules/cv-agent.md` every session. The procedure stays in the skill, so edit the skill when the procedure changes.
