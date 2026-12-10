# ai-workflow-review

Claude Code plugin with a self-check for the AI workflow review. It verifies Wingman usage (installed, run on the project, recommendations applied), setup, workflow phases, habits and efficiency from `~/.claude`, the project and git history, then writes an Excel file (Review, Evidence and Inventory sheets) to share with the reviewer.

## Install

```
/plugin marketplace add aayushs-simform/ai-workflow-review
/plugin install ai-workflow-review@ai-workflow-review
```

## Run

From the project to review:

```
/ai-workflow-review
```

The file `ai-workflow-review-<developer>-<date>.xlsx` is written to the project root. Send it to the reviewer.
