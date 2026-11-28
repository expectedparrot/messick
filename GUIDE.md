# Messick workflow guide

State the construct each item should measure, the intended population and the decision the instrument will support. Gather the EDSL survey and the item-level intent. Decide which kinds of misunderstanding would trigger a revision.

For a workplace trust pretest, import the existing instrument and inspect the next action.

```bash
messick init --title "Workplace trust pretest"
messick instrument import --survey ../survey.ep
messick agent next
```

Trace pretest evidence back to the item version and its intended interpretation. Record the reason for each revision and what evidence is still needed from human respondents. Simulated pretesting can identify problems; it cannot establish validity in the intended population on its own.

[Package setup and reference](README.md)
