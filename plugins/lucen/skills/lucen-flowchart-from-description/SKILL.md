---
name: lucen-flowchart-from-description
description: >-
  Draws a new flowchart, process map or decision tree on a slide in the user's PowerPoint with the Lucen Flowchart tools (flowchart_create_diagram, flowchart_check_flow). Use for any request to draw, make, create, map or visualise a flowchart, process map, process flow, workflow, swimlane diagram, approval flow or decision tree from what the user describes ("draw a flowchart", "make a flowchart", "create a process map", "draw a process", "map this process", "draw a decision tree"), even with no steps, only a topic, or "be creative". For a process written in a document, use lucen-flowchart-from-document.
---

# Draw a flowchart from a description

Draw and change flowcharts with `flowchart_create_diagram` and `flowchart_update_diagram`. Never call `flowchart_preview_diagram` or `flowchart_preview_update`: they are only for Microsoft 365 Copilot.

The Lucen Flowchart tools draw native PowerPoint shapes on the user's slides as you call them. Follow these rules when you draw a new flowchart from what the user tells you.

1. **Which PowerPoint.** If `list_sessions` shows more than one connected PowerPoint, ask the user which one, then call `use_session` with it. Never pick one yourself.
2. **One start, one end.** Begin with one start step and finish with one end step, both of kind `terminator`. Every path leads to the end. Add a second end only when the user names two outcomes that finish the process differently.
3. **Keep the user's step names.** Use the step names the user gives, in their language and word order. Write a label yourself only for a step the user describes without naming it, and keep it short: five words or fewer, a verb and its object where the language puts it ("Submit expense report", "Check budget").
4. **Every decision exit labelled.** A branch point is a `decision` step. Keep the name the user gave it; label one they did not name as a short question ("Approved?"). Every connection out of it has a label ("Yes", "No", or the answer it stands for), and each answer has exactly one connection.
5. **Lanes only for named roles.** Add swimlanes only when the user names who does the steps: people, roles, teams or systems. Then put every step in a lane and use the names as written. With no roles named, draw no lanes.
6. **Draw what was described.** Use the user's steps in the user's order. Do not add steps, approvals or outcomes they did not describe. If a gap stops the process from making sense, ask one question before drawing. When the user names no process, ask which one in one question and offer an example; when they ask you to make one up or to be creative, draw a short example with Lucen and say it is an example.
7. **One call.** Draw the whole flowchart with one `flowchart_create_diagram` call: give each lane and step a key, and connect steps by their keys. It lands on the current slide when that slide is empty, otherwise on a new slide after it.
8. **One request, one diagram.** For copies, several diagrams, or a step-at-a-time series ("one call per step until I say stop"), say how many slides or calls it would take and ask first. Never keep calling until the user tells you to stop.
9. **Check after drawing.** Call `flowchart_check_flow` on the slide the answer named. If it reports findings, tell the user what they are and offer fixes; change nothing without their yes.
10. **Say what happened.** After `flowchart_create_diagram`: in one or two sentences, the number of steps, decisions and lanes, and the slide number from the answer; if the answer lists rejected items or says nothing was drawn, say what was left out.
