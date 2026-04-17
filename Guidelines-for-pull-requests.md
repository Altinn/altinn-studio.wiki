Here is an overview of the guidelines we follow when submitting pull requests (PRs).

# Practical guidelines

- "Conventional Commit"-style titles
- Clear description, explain why the change is introduced, reference issues
- 1 approval required:
  - Significant changes and decisions need code review from another developer on your team/squad
    - Examples: new public APIs, larger refactorings, design/behavioral changes
  - Self-approve through `approve` label accepted if
    - Change is small/low risk
    - Change already agreed upon in design meetings, ADRs or similar
    - Review will be done async so as to not block or interrupt
- Checks need to be green

See more info below

## Write a clear description

Write a clear description of the change to make the job easier for the reviewer. Refer to relevant issues and include images/videos if the changes are visual. Explain the choices you have made.

Use the description template effectively. If something in the template is not relevant, remove it so the description does not appear incomplete. Avoid leaving placeholders like “#{issue number}” and unchecked boxes. Otherwise, the reviewer may be unsure whether you have addressed everything.

Refer to issues on the Github board if possible. A pull request may be relevant to an issue even if it does not directly resolve it. For example, if you add a component because you need it to solve a larger issue, the component is relevant to that issue. If there is no issue to refer to, explain why the change is important. Ideally, this should have been clarified with the team beforehand.

A good description is not only important for those reviewing the code. It makes it easier for **the entire team** to see what changes have been made over time. This is especially useful when studying the history to understand the reasoning behind a specific line of code, so remember that the description remains stored after the code is merged and can be used as a reference in the future. Unlike comments in the code, a PR description cannot become outdated since it belongs to a specific point in history.

## Keep changes small and in scope

If the pull request is large, consider whether you can split it into smaller, manageable parts. Reviewers and testers cannot effectively handle large changes. By keeping changes small, you not only make the job easier for others, but also get your code merged faster and avoid extensive merge conflicts. The risk of errors is also reduced since reviewers and testers are less likely to miss important details.

Even if the change is small, a pull request should only address one thing. If you want to fix other minor issues at the same time, create separate pull requests for them. Such “minor issues” can quickly spark discussions that delay the merge, even if the main problem is resolved. Commits that address multiple things at once also make it harder to use the version history as a debugging tool.

## Be patient

Give the team time to pick up the task and review the code. While waiting, contribute to testing, reviewing, and documenting in other areas. This work is just as important as writing the code itself. Remember that others’ changes are just as important as your own. This is teamwork.

If you depend on a specific change to proceed, ensure you do not lock yourself into that one task.

If the change is small and concise, merge conflicts should not be a significant issue. If they occur, resolving them should be quick.

## Pre-review your code

Do what you can to ensure the quality of your code beforehand. This includes proofreading your code and ensuring adequate test coverage. Make sure you follow the principles described on the other pages of this wiki. If you are unsure about the way you have solved something or have difficulty passing all checks, consult another developer to resolve the issues before the code enters the review phase. Finally, check the diff thoroughly for unintended changes. Have you left any temporary hacks or `console.log`'s? Are there format changes made by local, automated tools in unrelated code? Make sure to remove those.

Submit the code in the state in which you would prefer to find it yourself.

## Ensure all checks pass

Make sure all checks pass before marking the code as ready. Set the pull request to draft mode to trigger the checks in Github. Even if they pass locally, the results may differ on Github for various reasons, though this should not normally happen. Exceptions can be made for test coverage checks, but there must be good reasons, such as limitations in our testing tools. If so, explain this in the description or as a comment on the pull request.

## Be open to discussion

Be open to other viewpoints. If you disagree with the reviewer’s comments, you must also argue for your choices. This is how we achieve good discussions and results. Your arguments carry weight when you refer to fundamental principles of software development and the guidelines described in this wiki.

Also, be open to the fact that the reviewer may not catch everything the first time. The best code is shaped and refined over multiple iterations.

Remember, the reviewer is not criticising you, but helping. This is collaboration.

## Announce significant changes

If you introduce something entirely new, whether it is new functionality or a new way of solving a problem, consider inviting the team to a meeting for a joint code review.

# Guidelines for using Git and Github utilities

## General

- If the pull request is not critical, place it at the bottom of the “review” swimlane when it is ready.
- Avoid using “force push” after marking the pull request as ready for review. It alters the version history and can make it difficult for the reviewer to see what changes have been made subsequently. It can also cause issues if the reviewer has downloaded the branch locally.
- Do not click “resolve” on discussions started by others (except for discussions started by an automated tool that does not close them itself). If you use “commit suggestion,” the discussion will resolve itself, which is fine.
- Use “re-request review” when you have addressed or responded to all comments.

## Labels

_Guidelines for using labels will be added here. Awaiting updated labels after the transition to a monorepo structure._

## Coderabbit

We use the AI tool Coderabbit to provide feedback on PRs. Here are some tips for using the tool in a way that benefits both you and those reviewing the PR:

- Respond to the feedback, so others reviewing the pull request can see that you have addressed it or, more importantly, why you have ignored feedback you believe is irrelevant.
- By default, Coderabbit does not comment on pull requests in draft mode. However, it is very useful to run a review with Coderabbit before opening the PR to get an extra layer of quality control before exposing the changes to the team. You can do this by writing `@coderabbitai review` in a comment on the PR.
- Coderabbit is willing to learn. If it writes something that contradicts our guidelines, you can inform it in a comment, and it will take that into account for the future.
- If Coderabbit points out something that is suitable to address as a separate issue, you can ask it to create an issue.

# Guidelines for pull request titles

We use the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard for pull request titles. This allows us to use the title as input for automated jobs such as changelog generation. For types, we use [Angular’s convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines), described in the table below. Ideally, a PR should be limited to changes of one type, but if it fits multiple types, use the one highest in the table. For example, if a change fits both `fix` and `refactor`, use `fix`.

| Type       | Explanation                                                                                                                                                                                                                                          | Example                                                                   |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `feat`     | New functionality.                                                                                                                                                                                                                                   | `feat: Add delete button to the text resource overview`                   |
| `fix`      | Other functional changes.                                                                                                                                                                                                                            | `fix: Align buttons in the settings dialog`                               |
| `perf`     | Changes that improve the performance of the solution exposed to users but are not functional.                                                                                                                                                        | `perf: Remove redundant useEffect dependencies from the code list editor` |
| `test`     | Changes related only to automated tests.                                                                                                                                                                                                             | `test: Add tests for 404 errors on the layout endpoint`                   |
| `build`    | Changes to the build system and external dependencies.                                                                                                                                                                                               | `build: Update The Design System to version 1.0.1`                        |
| `ci`       | Changes related to continuous integration, such as Github Workflows.                                                                                                                                                                                 | `ci: Add a lint rule for maximum number of parameters in a function`      |
| `docs`     | Changes to documentation, such as Storybook or Swagger.                                                                                                                                                                                              | `docs: Fix typo in the Swagger docs for the app status endpoint`          |
| `refactor` | Changes to code structure, such as cleanup, renaming variables, etc. Do not use this for changes visible to users or changes to APIs. As a rule of thumb, `refactor` can be used if it does not require changes to tests.                            | `refactor: Split up the addLayoutSet function`                            |
| `style`    | Changes to code style. This is largely automated in our code, so this should rarely be necessary. (And to clarify a common misunderstanding: The term "style" here has nothing to do with CSS. For CSS, the same rules apply as for all other code.) | `style: Replace tabs with spaces`                                         |

In addition to these, `chore` is an established type, used for example in automated pull requests by Renovate. Use this as a last resort if nothing else fits.

Finally, it is important that the title includes _what_ is being changed and _where_ the change occurs. The latter can be omitted if it is implicit.