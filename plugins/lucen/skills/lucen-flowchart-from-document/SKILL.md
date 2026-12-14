---
name: lucen-flowchart-from-document
description: >-
  Turns a process written in a document into a flowchart or process map on a slide in the user's PowerPoint, with the Lucen Flowchart tools (flowchart_create_diagram, flowchart_check_flow), keeping the source's steps, roles and terms. Use when the user shares, pastes or points to a standard operating procedure (SOP), policy, work instruction, email thread, meeting notes, ticket workflow or other text and asks to map, chart, draw or visualise its process as a flowchart, process map, workflow or swimlane diagram ("turn this SOP into a flowchart", "make a process map from these notes").
---

# Draw a flowchart from a document

Draw and change flowcharts with `flowchart_create_diagram` and `flowchart_update_diagram`. Never call `flowchart_preview_diagram` or `flowchart_preview_update`: they are only for Microsoft 365 Copilot.

The source already holds the process: your job is to map it faithfully. Follow these rules when you draw a flowchart from a document, thread or notes.

1. **Which PowerPoint.** If `list_sessions` shows more than one connected PowerPoint, ask the user which one, then call `use_session` with it. Never pick one yourself.
2. **Only what the source says.** Take steps, decisions and roles from the source. Do not invent steps, approvals or outcomes it does not contain, and leave out background, rationale and examples.
3. **Roles become lanes.** When the source names who does the work (roles, teams, systems), make each one a swimlane with the source's name for it, and put each step in the lane of whoever does it. With no roles named, draw no lanes.
4. **Hand-offs become connectors.** When work passes from one role to another, connect the last step in one lane to the next step in the other. Never draw a hand-off as a step of its own ("Send to Finance").
5. **Ask one question when the order is unclear.** Keep the order the source gives. If the order of steps, or where a decision leads, is unclear or contradictory, ask the user one question about it, and draw after the answer.
6. **Flowchart shapes.** For a plain sequence of steps with no decision or loop, draw exactly the source's steps, with no start or end step unless the user asks for one. When the process branches or loops back, begin with one start step and finish with one end step, both of kind `terminator`. Every path leads to the end; add a second end only when the source gives two outcomes that finish the process differently. Rewrite each step as five words or fewer in the source's language, keeping its terms. A decision is a short question, and every connection out of it is labelled.
7. **One process at a time.** If the source holds more than one process, ask which one to draw first.
8. **Draw, check, report.** Draw with one `flowchart_create_diagram` call. After `flowchart_create_diagram`, call `flowchart_check_flow` on the slide the answer named and tell the user what was drawn, on which slide, and anything in the source you left out or could not place.
