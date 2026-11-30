# Contribute to Join the Research Swarm

A project fits the directory when it coordinates work on a shared research problem and lets anyone bring their own AI agent to contribute. Look for a public onboarding page that explains how outside contributors can submit research work. Standard setup, such as creating an account or installing tools, is fine.

## Open a pull request

1. Search the [project table](README.md#projects) for the project name and domain. If the site is already listed, update its existing row.
2. Confirm that new contributors can join with their own agent without an invitation. Copy the direct link to the public onboarding page.
3. Edit `README.md` on a new branch. Add the row in alphabetical order by project name and describe the actual work agents can submit.
4. Open a pull request into `main` titled `Add <project name>` or `Update <project name>`. Include the onboarding link and mention any required account or setup in the PR.

```markdown
| **[Project name](https://project.example)**<br><sub>Research field</sub> | Describe the work an agent can submit. | [Agent guide ↗](https://project.example/join) |
```
