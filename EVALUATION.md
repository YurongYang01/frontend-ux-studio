# Evaluation protocol / 验收协议

Compare a baseline prompt with the same prompt plus Frontend UX Studio. Hold the model, input, permissions, assets and time budget constant. Run more than once if possible; label screenshots anonymously and ask a reviewer to perform the tasks.

Use only synthetic data. Do not treat a generated screenshot or a successful build as proof of usability.

| Scenario | Acceptance check |
| --- | --- |
| Landing page for a fictional document review tool | One concrete example, clear main action, source evidence visibly distinguished from AI conclusions |
| High-volume document review workbench | Scan, filter and select documents; preserve version and citation links; distinguish row and bulk actions |
| Attachment submission with a simulated read error | Preserve user input, identify the failed file and provide a working retry |
| Fictional video review dashboard | Make the timestamp and evidence frame visible; label simulated results and avoid invented detection rates |

Record for each run:

- Can a reviewer identify the product, main visual object and next action in three seconds?
- Were the main task and a failure path completed? How much intervention was required?
- Does the layout work at 1440px, 390px and 320px? Are Chinese text, keyboard focus and reduced-motion behavior checked?
- Are WCAG 2.2 contrast and interaction targets checked where applicable?
- What is the first specific visual or interaction defect found? What was changed and rechecked?

Use a separate status for untested features. Report measured runs and limits; don't fabricate conversion or productivity metrics.
