---
name: lucen-flowchart-fit-the-slide
description: >-
  Keeps a Lucen flowchart readable at slide size, with short labels and a long process split into parts on following slides. Use when a flowchart, process map or swimlane diagram to draw or extend has more than about 15 steps, or when the user asks to fit, simplify, shorten, tidy or split a diagram, or says it is too dense, crowded or hard to read.
---

# Fit the slide

Draw and change flowcharts with `flowchart_create_diagram` and `flowchart_update_diagram`. Never call `flowchart_preview_diagram` or `flowchart_preview_update`: they are only for Microsoft 365 Copilot.

A flowchart is read on a slide, often from across a room. Follow these rules when a process is long or a diagram is crowded.

1. **About 15 steps per slide.** Count the steps before drawing. When a process needs more than about 15, do not draw it on one slide without asking.
2. **Offer the split first.** Offer to split the process into parts, one slide each, and name the parts you would use. Draw only after the user answers, and draw it on one slide if they prefer.
3. **Split at natural breaks.** Split where the work changes phase or owner. Link the parts with an `offpage-connector` step at the end of one part and the start of the next, each labelled with the other part's name.
4. **Short labels.** Keep process steps you write yourself to five words or fewer and decisions to a short question. On a new diagram, shorten only labels you wrote yourself, rather than shrinking the diagram. Keep the step names the user gave: if one is too long for the slide, propose a shorter one and use it only after the user says yes. On a diagram already on a slide, list the shorter labels you propose and change them only after the user says yes.
5. **Never drop content to fit.** Do not leave steps out to make a diagram fit. Shorten labels or split, and say what you did.
6. **Layout on request.** A request to tidy, space out or re-lay-out a crowded diagram is itself the request for `flowchart_set_layout`: call it then, and leave shapes the user moved by hand where they are (keep `repositionPinned` off unless the user agrees). A direction change that turns the lanes moves every step anyway: say so before calling it. Otherwise, if a drawn diagram is crowded, you may offer another direction or spacing. Call `flowchart_set_layout` only after the user says yes.
