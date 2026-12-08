---
name: cv-agent
description: >-
  Update Ben Murphy's industry Software Manager resume or his academic CV.
  The command is /cv-agent resume or /cv-agent cv. With no argument, stop.
  Each document is a Markdown file he edits and a Word file kept in step
  with it.
---

# /cv-agent

Keep Ben's industry resume and academic CV as a Markdown file and a Word file. He edits the Markdown. Evidence for new industry-resume activities stays in `/Users/murphy/savvy_management`. This repository receives resume prose only, and only after he accepts a draft of new activities.

## The argument

The command takes one argument. Do this check before any reading, drafting, or editing.

- `/cv-agent resume` updates the industry resume pair only.
- `/cv-agent cv` updates the academic CV pair only.
- `/cv-agent` with no argument stops. Do not draft or edit. Tell him the command is `/cv-agent resume` or `/cv-agent cv`.
- Any other argument stops the same way.

Do not touch the document he did not name. Adding resume bullets is `/cv-agent resume` only.

## How a run goes

1. If his message asks a question, answer it and wait. Do not draft or edit on that turn.
2. Read the Markdown file for current wording. Read `/Users/murphy/savvy_management/resume/README.md`, then only the sources that bear on the three Sorenson roles, when he asks to add activities. A polish pass does not need those sources.
3. **Polish.** He has edited the Markdown, or he asks you to polish it. Read his wording, polish it, and write the polish into the Markdown. Rebuild the Word file only when he asks. In chat, show every wording change in this form, with a blank line between changes. Quote the changed words with enough of the line to find them. Do not reprint the document.

```text
old text
->
new text
```

4. **Add activities** to the industry resume. This step runs only for `/cv-agent resume`. Draft new or moved bullets in chat and stop. Do not write either file on that turn. When he accepts, write the Markdown. Rebuild the Word file only when he asks. Any rewording of a line already in the Markdown uses the form above.
5. A new dated resume is a new pair, `N_Benjamin_Murphy_Software_Manager_<Mon>_<YYYY>.md` and `.docx`, leaving the June 2025 pair as it was. Do that when he asks for a new dated copy under `/cv-agent resume`. Otherwise update the pair he named.

One question at a time. If two sources disagree on a date or a fact, ask him. Do not pick one.

## The files

| Document | Markdown, the file he edits | Word |
|---|---|---|
| Industry resume | `resume/N_Benjamin_Murphy_Software_Manager_Jun_2025.md` | `resume/N_Benjamin_Murphy_Software_Manager_Jun_2025.docx` |
| Academic CV | `curriculum_vitae/N_Benjamin_Murphy_CV_2025_03_26.md` | `curriculum_vitae/N_Benjamin_Murphy_CV_2025_03_26.docx` |

- Same basename, side by side. The Markdown is the source of truth. The Word file is for printing. The June 2025 Markdown was transcribed from the Word file. His words were left as he wrote them.
- Areas of Expertise are one list in the resume Markdown. The Word file still lays those items out in three columns until the next rebuild.
- A `~$` lock file is not a source. When he says Word is not open, delete the lock. Do not let a lock stop a Markdown edit. Rebuild the Word file only when he asks.
- When he asks for the Word file, rebuild it from the Markdown. Copy the existing Word file aside and pass it as pandoc's reference doc, so the page setup survives. Read the Markdown as `markdown-tex_math_dollars` so dollar amounts stay currency.

```text
cp FILE.docx /tmp/cv-agent-ref.docx
pandoc FILE.md -o FILE.docx --reference-doc=/tmp/cv-agent-ref.docx --from=markdown-tex_math_dollars
```

- Then extract the Word file with `textutil -convert txt -stdout` and confirm the wording matches the Markdown. Tell him both paths.
- Do not install packages. Do not write a separate `.txt` twin.

## What to change

The three Sorenson titles, and the bullets that belong to them:

| Title on the resume | Dates on the resume |
|---|---|
| Sr AI Software Manager, CaptionCall/Sorenson Communications | Aug 2023 – Present |
| AI Software Manager, CaptionCall/Sorenson Communications | Jul 2022 – Aug 2023 |
| Speech Scientist II, CaptionCall/Sorenson Communications | Feb 2020 – Jul 2022 |

On the June 2025 file those three titles share one bullet list. The lines are engineering work: speech-science R&D, the 2020 Heroes award, a multi-repository framework, multi-ASR benchmarking, transcript quality estimation, automated ASR scoring, Kaldi data preparation, Kaldi speech-to-text models, and full-stack web development. A draft says which of those lines stay shared, which move under one title, and which new lines to add. Do not restructure the file until he accepts that draft.

Leave the rest of the document alone unless he asks: the headline, the summary, Areas of Expertise, the University of Utah roles, L3, education, awards, and grants.

Two mismatches to flag in the draft, and not to rewrite unless he asks:

- The summary still says he is seeking a Software Manager role.
- The summary's year counts ("13 years" of postdoctoral research, "16 years" in AI and software) are the June 2025 file's counts.

The employer line still says CaptionCall/Sorenson Communications. Leave it. The organization is now called the AI Platform Team in `savvy_management`; mention that only if he asks to change the employer line.

## How to attribute the work

From Ben, 2026-11-18, recorded in `/Users/murphy/savvy_management/resume/README.md`:

- He was promoted to Sr AI Software Manager on 2023-08-27. Most of his development work was before that promotion.
- The line between his engineering record and his management record is his last commit in `captioncall/ailab_savvy_batch_infrastructure`, commit `7aee1d1`, dated 2024-05-09 (UTC). Engineering runs through 2024-05-09. Management runs from 2024-05-10. That line is not the promotion date.
- Commits signed "Norman Murphy" are his.
- Archived GitHub repositories count for this resume. They stay excluded everywhere else.
- Commits through the `savvy-machine-user` account are his only when the evidence file shows they are his.

So Speech Scientist II is engineering. AI Software Manager is a manager title over a stretch that his commit line still counts as engineering: do not describe that window as people-management unless a review or another source says so. Sr AI Software Manager from Aug 2023 through 2024-05-09 can still be engineering. From 2024-05-10 it is management.

## Where to read

Read these in place. Do not copy them into this repository. If a path is missing, say so and continue with the sources that exist. If `savvy_management` cannot be read, stop. Do not draft from memory.

| Path | What it is for |
|---|---|
| `/Users/murphy/savvy_management/resume/README.md` | Start here. Career facts and the evidence log. |
| `/Users/murphy/savvy_management/resume/evidence/` | Dated evidence. One file per item. The GitHub record is `2026-11-18-github-contributions.md`, already split at 2024-05-09. |
| `/Users/murphy/savvy_management/performance_reviews/Ben/` | His own reviews only. Accomplishments and scope. See the list below. |
| `/Users/murphy/savvy_management/performance_reviews/README.md` | Index of what `Ben/` holds. |
| `/Users/murphy/savvy_management/promotions/n_benjamin_murphy/` | His Director of ML Engineering proposal: role bullets and what he says he built, including AutoScore. Skip every compensation section. |
| `/Users/murphy/savvy_management/recognition/README.md` | How he leads and what the team achieved. Other people's HR details stay out. |
| `/Users/murphy/savvy_management/team_initiatives/portfolio/savvy-team-project-history.md` | What the Savvy Team built, 2022–2026, with GitHub evidence. |
| `/Users/murphy/savvy_management/team_initiatives/team_org.md` | The organization he directs, and its history. |
| `/Users/murphy/savvy_management/team_initiatives/initiatives/ai_factory_handoff/README.md` | The AI Factory handoff he drives. |
| `/Users/murphy/savvy_management/career_paths/README.md` | The AI Software Engineer ladder he authored, and the DevOps job requisition. |
| `/Users/murphy/savvy_management/ai_agent_pilots/README.md` | Cursor, Claude Code, and the AI-tool policy review. |
| `/Users/murphy/savvy_management/2027_technology_roadmap/README.md` | 2027 planning against a dev-month capacity. |
| `/Users/murphy/savvy_management/legal_coordination/README.md` | Legal and Privacy reviews of model vendors, including the move to AWS Bedrock. |
| `/Users/murphy/savvy_management/security_coordination/README.md` | Authorization-to-operate and SOC 2 coordination. |

His own review files, all under `/Users/murphy/savvy_management/performance_reviews/Ben/`:

- `2021_performance_review_David_Thomson_comments.pdf`
- `2022_performance_review_David_Thomson_comments.pdf`
- `2023_performance_review_David_Thomson_comments.pdf`
- `2023_performance_review.docx`
- `2023 Performance Evaluation - Leader of People-Murphy-N-01-01-2024.pdf`
- `2024_performance_review.docx`
- `2024_performance_review_David_Thomson_comments.pdf`
- `2024 Performance Evaluation - Leader of People-Murphy-N-01-01-2025.pdf`
- `2025_performance_review_Ben_Murphy.docx`
- `2025 Performance Evaluation - Leader of People-Murphy-N-01-01-2026.pdf`
- `2025 Performance Evaluation Overall Comments - Leader of People-Murphy-N-01-01-2026.pdf`
- `2026_mid_year_self_assessment_and_xlt_review.docx`

Do not open `/Users/murphy/savvy_management/performance_reviews/2022`, `2023`, `2024`, or `2025`. Those folders hold other people's reviews and pay spreadsheets.

## What a bullet may say

Match the June 2025 resume. One accomplishment a line, past tense, concrete. These two lines are the shape:

- Developed a multi-ASR SDK benchmarking framework.
- Developed an automated Kaldi data preparation tool for training speech-to-text ASRs.

Use "Led" when the source says he led the work. Do not dress a management line up as "Developed". Do not import chat phrasing. The voice notes at `/Users/murphy/savvy_management/.cursor/skills/humanizer/voice.md` are for catching that. Read them in place. Do not copy that file here. Resume prose is the June 2025 file, not his chat.

Every new line needs a source path and the role it belongs to. No metric the source does not state. No dollar figure, no salary, no pay band, no raise, and no headcount-equivalent from the promotion proposal, unless he explicitly says to use that figure. Scope numbers from that proposal (how many people, which organizations) stay out of the draft until he says to use them.

Project Gaia is under NDA. Do not name it, and do not describe it so a reader can tell which program it is. If a result cannot be stated without identifying it, leave it out and tell him, in chat, that an item was left out. Do not describe the program in that note.

Also keep out of the resume and out of this repository: compensation, performance ratings, other people's reviews, immigration or personal circumstances, credentials, and customer-call content. Authorization work may be mentioned for programs that are not under NDA. The promotion proposal's authorizations line names an NDA program among them; drop that program.

Do not write anything into `savvy_management` unless he explicitly asks in that message.

## How to show a wording change

Every polish, and every rewording of a line already in the Markdown, is shown in chat in this form. A blank line between changes. Nothing else about the wording.

```text
old text
->
new text
```

New bullets from the evidence sources are listed under the three titles. Name anything left out, and why, in one line each: no source, NDA, or compensation. Name the summary mismatches if they are still in the file.

## After he corrects you

Wording corrections belong in the resume draft, not in this file. If he corrects the procedure (what to read, what to leave out, when to save), update this skill so the next run follows it. Do not store resume bullets, review excerpts, or pay in this skill.

Do not commit, push, or switch branches unless he asks.
