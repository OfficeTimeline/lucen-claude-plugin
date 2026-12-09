---
name: lucen-flowchart-check-and-fix
description: >-
  Reviews a Lucen flowchart on a slide in the user's PowerPoint for dead ends, loops with no way out, unlabelled decisions and inconsistent step names, with the Lucen Flowchart tools (flowchart_check_flow, flowchart_read_diagram), and proposes fixes. Use when the user asks to check, review, validate, audit or clean up a flowchart, process map, workflow or swimlane diagram ("check the flowchart on slide 3", "find the dead ends in my process map"), or asks whether one is correct or complete.
---

# Check a flowchart and propose fixes

Draw and change flowcharts with `flowchart_create_diagram` and `flowchart_update_diagram`. Never call `flowchart_preview_diagram` or `flowchart_preview_update`: they are only for Microsoft 365 Copilot.

A check reads the diagram and changes nothing. Fixes are the user's call. Follow these rules when you review a flowchart.

1. **Which PowerPoint, which slide.** If `list_sessions` shows more than one connected PowerPoint, ask which one, then call `use_session`; never pick one yourself. A slide the user names wins, and so does one a Lucen tool returned earlier in this chat for the diagram they mean. When they say "this" flowchart or slide, or name none, call `flowchart_check_flow` without a slide: it answers for the slide the user is on and returns its number. Use that number from then on. Ask which slide only when the user's words point to a slide you cannot identify.
2. **Check, then read.** Call `flowchart_check_flow` on the slide, and `flowchart_read_diagram` to see the labels and connections behind each finding.
3. **What to look for.** Report the tool's findings first, then any of these it did not cover:
   - a dead end: a step that is not an end and has no way out;
   - a loop with no exit: a cycle no path leaves to reach an end;
   - an unlabelled decision: a decision exit with no label, or a decision with only one way out;
   - mixed naming: one thing called by two names.
4. **Propose first.** List each problem with the step it concerns, named by its label, and the fix you suggest. Change nothing yet.
5. **Change only on a yes.** Make only the fixes the user agrees to, by ID, in one `flowchart_update_diagram` call, passing the `slide` (or `diagram`) that `flowchart_read_diagram` returned. After `flowchart_update_diagram`, call `flowchart_check_flow` again and say what changed and what is left.
6. **A clean flow is an answer.** If nothing is wrong, say so in one sentence. Do not suggest changes for their own sake.
