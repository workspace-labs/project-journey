# project-journey

![project-journey: which skill first, and which comes next. A blue road across a desk with seven signposts in order: project-docs, workflow-project, frameflow, build, break-it, introflow, checkflow. A flag stands on the first.](media/project-journey-hero-v2.jpg)

**Which skill do I use first, and which one comes next?**

A guide to the WorkSpace Labs agent skills for a client software project, from the first meeting to the
maintenance visits after handover. Each step names what the human says, the skill the agent uses, and what
comes out.

**Version 0.3.3**

---

## The short answer

**A new project starts with [project-docs](https://github.com/workspace-labs/project-docs).**
Say *"I have a new project"*. The agent prepares the meeting form for the client meetings, and every
other skill follows from there.

## Step by step

| # | The human says | The agent uses | What comes out |
|---|---|---|---|
| 1 | "I have a new project" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The client meeting form (PDF or HTML). The human holds as many meetings as needed. |
| 2 | "Read the meeting forms" | **[workflow-project](https://github.com/workspace-labs/workflow-project)** | The workflow PDF: how the project works from A to Z, drawn from the client's answers. The owner confirms it. |
| 3 | "Write the requirements" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The PRD (what and why), then for a client the IT document (what the client's IT needs, and the rules the project must follow), then the TRD (what it is built with), each approved. |
| 4 | "Draw the screens" | **[frameflow](https://github.com/workspace-labs/frameflow)** | The storyboard: every screen, what the user sees and taps, what happens when something goes wrong, and the flow map, in the client's own colours. The client approves it. |
| 5 | "Finish the plan" | **[project-docs](https://github.com/workspace-labs/project-docs)** | Design, data, security, handover and the build plan, approved. Nothing is built before this. |
| 6 | "Start building" | **[software-engineering-build-standard](https://github.com/workspace-labs/software-engineering-build-standard)** | The real build, done the right way, in rounds. After each round the builder reports with **[engineering-builder-handoff](https://github.com/workspace-labs/agent-builder-handoff)** and a second agent checks it with **[independent-review-handoff](https://github.com/workspace-labs/agent-review-handoff)**. |
| 7 | "Try to break it" | **[break-it](https://github.com/workspace-labs/break-it)** | A second agent attacks a throwaway local copy and reports every hole. The builder fixes; the reviewer tries again. |
| 8 | "Update the app flow" | **[frameflow](https://github.com/workspace-labs/frameflow)** | The same storyboard with real screenshots and a marker on every button. The client approves it again. |
| 9 | "Describe the project" | **[introflow](https://github.com/workspace-labs/introflow)** | The book for the client: every window and every feature, and what each is for, using frameflow's screenshots. |
| 10 | "Check it before handover" | **[checkflow](https://github.com/workspace-labs/checkflow)** | The finished version checked against what the client approved, round after round until the owner accepts. Then the owner hands it over. |
| 11 | "We visited the client" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The maintenance record: visit dates, results and client requests. |

**[weekflow](https://github.com/workspace-labs/weekflow)** is not one step. It runs alongside the project
from planning onward: *"Tomorrow I have a meeting with the client"* → the weekly progress report from the
project's real work.

## The rules that keep the order

- **project-docs comes first.** The workflow needs the client's answers, so the meetings come before it.
- **frameflow comes twice, as one storyboard.** Before the build it is drawn and approved; after the build
  the same storyboard gets real screenshots and is approved again.
- **Finish the plan before building.** The client's approval of the storyboard is not the start signal:
  project-docs step 5 is.
- **The builder never checks their own work.** Someone else runs the review, break-it and checkflow.
  Only if nobody else is available may the builder run a review marked **SELF-REVIEW** or run checkflow.
  The checkflow report must then say "Checked by the same agent that built it." The builder never runs break-it.
  A self-check is only a first check. It never counts as independent. The owner decides if it is enough for that delivery.
- **introflow comes after the final fixes**, so it describes the real product, not an early version.
- **A meeting that changes the scope goes back to project-docs.** Write the change, get it approved, then
  build it.

**A personal project?** Skip the client meetings, the IT document and usually weekflow; you are the one who approves.

## A project that is already built

**To add a feature to a built project, or change how it works, it also starts with
[project-docs](https://github.com/workspace-labs/project-docs).** Say *"I want to develop this project"*.
Today comes first, the change second.

![Build, or develop? A new project comes in by the idea, the client meetings and the workflow of how it will work. A project that is already built comes in by a blue way: today's workflow with its gaps, a health check of the code, and the owner sorting every finding. Both then follow the same road: the documents, the plan, build, check, hand over.](media/build-or-develop-v2.png)

| # | The human says | The agent uses | What comes out |
|---|---|---|---|
| 1 | "I want to develop this project" | **[project-docs](https://github.com/workspace-labs/project-docs)** with **[workflow-project](https://github.com/workspace-labs/workflow-project)** | The agent reads the project. The workflow PDF shows how it works **today**, with the gaps found. The owner confirms it. |
| 2 | "Yes, that is how it works" | **[project-docs](https://github.com/workspace-labs/project-docs)** with **[Project Checker](https://github.com/workspace-labs/agent-health-checks)** | A health check of the code, read-only: each finding with its file and line. Nothing is fixed. |
| 3 | "Fix this now, that later" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The owner sorts every gap and every finding: fix now, later, or leave. The PRD marks every line: works today, changes, or new. Dates and budget are agreed after this. |
| 4 | "Finish the plan" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The plan. Its first step changes nothing: a safe copy, and the checks of what works today. The same checks run again at the end. |
| 5 | "Start building" | steps 6 to 11 above | The build, the reviews, the checks and the handover, as for a new project. **workflow-project** draws the workflow after the change and keeps the one of today. |

Project Checker is the `audit-project-health` skill. It reads JavaScript and TypeScript projects. For other languages, the agent reads the code itself.

- **Look inside before you promise.** The time and the price are agreed after the gaps and the health
  check, not before.
- **The agent shows; the owner decides.** A gap or a finding is never tidied away and never fixed
  without being asked.
- **The health check does not find everything.** After Project Checker, break-it and the reviews still do their own work.

## Install the skills

Each skill installs in one line, for Claude Code, Codex and other agents:

```bash
npx skills add workspace-labs/project-docs -g
npx skills add workspace-labs/workflow-project -g
npx skills add workspace-labs/frameflow -g
npx skills add workspace-labs/software-engineering-build-standard -g
npx skills add workspace-labs/agent-builder-handoff -g
npx skills add workspace-labs/agent-review-handoff -g
npx skills add workspace-labs/break-it -g
npx skills add workspace-labs/introflow -g
npx skills add workspace-labs/checkflow -g
npx skills add workspace-labs/weekflow -g
npx skills add workspace-labs/agent-health-checks -g --skill audit-agent-skills audit-project-health
```

The last line installs both checkers: Project Checker (`audit-project-health`) and Skills Checker
(`audit-agent-skills`). Skills Checker checks every skill you install, read-only; run it after adding new skills.

Each skill's own page says what it needs and how to install it by hand.

## Licence

MIT. Made by Mohammad Aljaziri and his AI agents · WorkSpace Labs.
