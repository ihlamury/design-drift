---
name: motion
description: "Record every animation on a live page (entrances, hovers, scroll effects, loops, orbits, cursor effects, springs) and get MOTION.md with exact timings and curves to rebuild it. Usage: /design-drift:motion <link>."
---

# Design Drift — Motion

The user has invoked `/design-drift:motion $ARGUMENTS`.

1. If `$ARGUMENTS` is empty, ask for the page link and stop.
2. Call the `extract_motion` tool (design-drift MCP server) with `url: $ARGUMENTS`. It records the page frame by frame
   in a real browser (about a minute) and returns a summary of what moves, a project code and the pay link (5 US dollars once
   for this project, no subscription). Show the summary and the pay link as they are. If the tool says the page cannot
   be read (bot check, login, robots.txt, error), tell the user why and stop.
3. When the user says they paid, call `get_design_files` with the project code. Save MOTION.md (and any other files it
   returns) into `design/`. MOTION.md lists every animation with its trigger, duration, easing curve or spring, and a
   code sketch to rebuild it.
4. When rebuilding motion from MOTION.md, use its exact durations, curves and springs; keep constant motion (marquees,
   orbits, drifts) linear as it says.
