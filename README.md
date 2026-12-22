# Smart AI GitHub Actions

The built GitHub Actions of Smart IDE's Smart AI extension. This branch is generated from the Smart IDE source by `scripts/publish-actions.mjs`; don't edit it. Each commit's message names the source commit it was built from.

- `arvind1420/Smart-IDE/cloud-agent@actions-test`: runs the Smart AI agent on a task (a manual run, a labelled issue or a `/smart-ai` comment) with your own model key, then pushes the change to a new branch and opens a pull request.
- `arvind1420/Smart-IDE/review-bot@actions-test`: reviews a pull request with your own model key and leaves a comment on each problem's line. A second opinion, never an approval.

In Smart IDE, **Smart AI: Set Up Cloud Agents** and **Smart AI: Set Up the Pull Request Review Bot** write the workflows that use them. See each `action.yml` for the inputs.

Smart IDE Early Beta License: personal, non-commercial use only, until 30 June 2027. See LICENSE.txt.
