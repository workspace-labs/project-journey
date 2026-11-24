# project-journey

**Which skill do I use first, and which one comes next?**

A guide to the WorkSpace Labs agent skills for a client software project, from the first meeting to the
maintenance visits after handover. Each step names what the human says, the skill the agent uses, and what
comes out.

**Version 0.1.0**

---

## The short answer

**A new project starts with [project-docs](https://github.com/workspace-labs/project-docs).**
Say *"I have a new project"*. The agent prepares the meeting form for the client meetings, and every
other skill follows from there.

## The map

```mermaid
flowchart TD
  A["1 · project-docs<br/>meeting form, client meetings"] --> B["2 · workflow-project<br/>how the project works"]
  B --> C["3 · project-docs<br/>requirements approved: PRD, TRD"]
  C --> D["4 · frameflow<br/>the storyboard in the client's colours<br/>client approves"]
  D --> E["5 · project-docs<br/>finish the plan"]
  E --> F["6 · software-engineering-build-standard<br/>build in rounds, with the two handoffs"]
  F --> G["7 · break-it<br/>attack a throwaway copy"]
  G --> H["8 · frameflow<br/>same storyboard, real screenshots"]
  H --> I["9 · introflow<br/>the book: every window, every feature"]
  I --> J["10 · checkflow<br/>check, then the owner hands over"]
  J --> K["11 · project-docs<br/>maintenance record"]
  W(["weekflow<br/>alongside, for every client meeting"]) -.-> F
```

## Step by step

| # | The human says | The agent uses | What comes out |
|---|---|---|---|
| 1 | "I have a new project" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The client meeting form (PDF or HTML). The human holds as many meetings as needed. |
| 2 | "Read the meeting forms" | **[workflow-project](https://github.com/workspace-labs/workflow-project)** | The workflow PDF: how the project works from A to Z, drawn from the client's answers. The owner confirms it. |
| 3 | "Write the requirements" | **[project-docs](https://github.com/workspace-labs/project-docs)** | The PRD (what and why), then the TRD (what it is built with), each approved. |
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
- **The builder never checks their own work.** The review handoff, break-it and checkflow are run by
  someone else.
- **introflow comes after the final fixes**, so it describes the real product, not an early version.
- **A meeting that changes the scope goes back to project-docs.** Write the change, get it approved, then
  build it.

**A personal project?** Skip the client meetings and usually weekflow; you are the one who approves.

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
```

Each skill's own page says what it needs and how to install it by hand.

## Licence

MIT. Made by Mohammad Aljaziri and his AI agents · WorkSpace Labs.
