# Lucen for Claude

Map processes, and track time and project budgets, just by asking Claude. Ask for a flowchart, a process map or a decision tree and Claude draws it on the slide open in your PowerPoint, as native PowerPoint shapes you can keep editing, each change one undo step. Tell Claude what you worked on and it logs the time in Lucen Track.

## What you can ask

- **Draw a process:** "Draw our expense approval process: the employee submits, the manager approves or rejects, finance pays", "Create a process map of our onboarding with lanes for HR, IT and the manager", "Make a decision tree for which laptop a new hire gets".
- **Map a document:** "Turn this procedure into a flowchart with a lane for each role", "Make a process map from these meeting notes".
- **Check and change:** "Check the flowchart on slide 3 for dead ends", "Add a Legal review step before the last step", "Undo the last change".
- **Track time:** "Log two hours on Website redesign today for the design review", "Start a timer on PROJ-123", "Move yesterday's entry to the Billing project".
- **See where time went:** "How much time did I track this week, by project?", "Give me a project report for last sprint".

## Before you start

1. Install this plugin, open its **Connectors** tab, connect **Lucen** and sign in with your Lucen account. In Claude Code: `/plugin install lucen-software --marketplace OfficeTimeline/lucen-claude-plugin`.
2. For flowcharts: install Lucen Flowchart for PowerPoint on Windows, sign in with the same Lucen account, and keep the slide you want to work on open.
3. For time tracking: nothing more to install. If Claude says your Lucen account isn't linked to Lucen Track yet, sign in to Lucen Track once with your Lucen account.

## What's inside

- **The Lucen connector.** One sign-in for both products. It links Claude to Lucen Flowchart, the Lucen add-in running in your PowerPoint, and to your Lucen Track account.
- **Skills for flowcharts**, which Claude loads when they fit your request:
  - `lucen-flowchart-from-description` draws a flowchart, process map or decision tree you describe, with short steps, labelled decisions, and a start and end when the process branches;
  - `lucen-flowchart-from-document` maps the process in a procedure, policy, email thread or notes, with roles as lanes;
  - `lucen-flowchart-check-and-fix` finds dead ends, loops with no way out and unlabelled decisions, and fixes them when you agree;
  - `lucen-flowchart-fit-the-slide` keeps a diagram readable at slide size and offers to split a long process;
  - `lucen-flowchart-edit-safely` reads the diagram first and changes only what you asked;
  - `lucen-plan-limits` says plainly what a refused request didn't draw, and offers what fits.
- **Skills for Lucen Track**:
  - `lucen-track-log-time` logs time after the fact, against a project, a task or a ticket;
  - `lucen-track-timer` starts, stops and checks a running timer;
  - `lucen-track-fix-entry` corrects an entry you already logged, without making a duplicate;
  - `lucen-track-time-report` gives totals, a project's breakdown or a day's entries, without changing anything.

## What data it sends

- **Flowcharts:** when Claude calls a Lucen tool, the diagram you asked about travels between Claude and your PowerPoint through Lucen's connector: its steps, connections, lanes and labels, plus the presentation's name and the slide's number. That is what lets Claude read and change it.
- **Lucen Track:** through the same connector, Claude reads and writes the projects, tasks, tags and time entries your Lucen Track account can see.
- The skills are fixed instructions and hold no user data. The plugin runs no code on your computer.

Privacy: [Lucen](https://www.lucensoftware.com/legal/timeline/privacy-policy) and [Lucen Track](https://www.lucensoftware.com/legal/track/privacy-policy).
