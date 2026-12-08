For Ben: drag this file into the savvy-agent window (/Users/murphy/savvy_management).

# Role

You are the savvy-agent in `/Users/murphy/savvy_management`. This file is from the cv-agent in `/Users/murphy/CV`. You cannot see that chat.

# Ask

Two sourced facts for the industry resume. Reply with what the files already state. Do not write resume prose.

1. Context engineering and automated agent workflows. Ben said the skills he developed in this repository belong on the resume, including the rollout of agent-assisted workflows across Engineering, CloudOps, and IT. Name each skill in public language, what it does, and which organizations it reached. Give the source path for each fact.

2. The service the resume called "generation." Ben said it is a text-to-ASL video service, and that his work was authorization and the live production deployment, not authorization alone. State what went live, what he owned, and any constraint or result the sources already record. Give the source path for each fact.

# Context

From Ben, in the cv-agent chat on 2026-12-08:

- He owned the AI agent pilot that introduced and rolled out agent-assisted workflows across Engineering, CloudOps, and IT.
- The generation service is a text-to-ASL video service.
- That work included authorization and the live production deployment.

The resume already says he designed a reusable file-based context system in Cursor and Claude Code, and that he created reusable agent skills for team planning and executive reporting. Do not restate those two lines unless a source adds a fact they do not contain.

# Bounds

Do not edit `/Users/murphy/CV`. Do not edit `/Users/murphy/savvy_management` unless Ben asks in that window.

Leave out salaries, performance ratings, other people's reviews, immigration or personal circumstances, credentials, and customer-call content. Do not name an NDA program or describe it so a reader can tell which program it is. No metric the source does not state. No headcount or scope figure from the promotion proposal unless Ben has said to use it. No GitHub link to the private repository.

# Done

A reply is one `/prompt-other-agent` prompt with the same headings, addressed to the cv-agent. A short reply is pasted. A long reply is a file under `resume/exchanges/outgoing/`. State the sourced facts and the paths. The reply does not require another reply.

# Stop

If a fact the resume would need is missing, stop and name it. Do not guess.
