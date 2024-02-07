On this page, you'll find some guidelines to follow while developing code.

**Important note: When creating a new Pull Request, mark it as draft! The CI won't run when a PR is in a draft state. When all the changes are implemented, open the PR and let the CI run to spot potential problems. If it runs successfully, it is ready for review!**

## Naming Conventions

While writing code, you'll need to name variables, so you must decide on the convention you'll follow. Snake Case, Camel Case... there are many to choose from but **always pick the one recommended by your programming language**. For example, use `snake_case` if you're writing Python, but `camelCase` if the app is in Javascript.
For folder naming, always use `snake_case`.

## Branch Naming

When creating a branch, think about what you're trying to tackle. Is it a fix? Are you writing a completely new feature? Decide on one of the following categories
 - Fix / Bug: Fix something on the app
 - Feature: Adding new functionalities to the app
 - Hotfix: Making a small, quick fix to the undesired live state of the app
 - Chore: Small feature that was left out initially
 - Refactor: For maitainability issues and repo's hygiene
 - Docs: Adding documentation

After that, specify the topic that is tied to your work and write the branch name in this format: `type/topic-in-kebab-case`
For example, if you were to be working on a feature, aiming to add more Grafana themes, your branch name would look something like: `feature/add-grafana-theme` 

## Tags and Commits

Commits (ideally) should follow the [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/#summary) specification. Tags should always follow the `x.x.x` convention, something like `1.0.2` would be an appropriate name for a tag.

This number is made of 3 digits. The first one should be incremented when a new version of the app is deployed at the end of the sprint. For example, it could go from `1.0.0` to `2.0.0` by the end of Sprint 2. The second number should be updated when new features are merged into the app, and the third could be subject to minor changes like hotfixes.

## Pull Request Template

All pull requests must have a description of what was developed, and in case of visual changes, the person responsible for such changes must add screenshots or images depicting the new UI. This procedure may be facilitated by using a **Pull Request Template** that can be found in the `.github` folder.

## Definition of Done

A user story is marked as **Done** when all the features created have tests that validate it. The features related to the user story work as expected, and the code has been reviewed to ensure its well-structured design follows the project's standards. The documentation, in case it exists, must be updated and the issue tied to the user story has been closed. In case the user story relates to frontend changes, then the design must be similar to the one indicated on the mockups.

## Definition of Ready for a User Story

A well-defined user story is marked as **Ready** when its priority has been assessed with the help of the client, its effort has been estimated by the team and acceptance tests have been created. Then, the developers can be assigned by the SCRUM master to tackle each story.

## Definition of Ready for a Sprint

A Sprint is considered ready when all user stories from the backlog have been prioritized and all team members have calculated their individual capacity for the sprint.