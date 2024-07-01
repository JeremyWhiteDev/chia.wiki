# Dev Contribution Guidelines

After forking the repository and following the [Local Development](https://github.com/JeremyWhiteDev/chia/wiki/Local-Development) wiki, there are some things contributors should know about.

## Contributing Code

### Creating a Branch and Committing

Create a new branch on your fork for whatever feature or fix that you are working on. Include an issue # if it exists in the name of the branch:

```
git checkout -b feature-12345
```

If there is no related issue, create one. Issues are typically better places for lengthy discussions than PRs, as conversations around a single feature may span multiple PRs. See [Creating Issues](#creating-issues) below.

Commits: Commits will be squashed when merged

Syncing with Upstream: Before starting work, and regularly during development, fetch updates from the upstream repository and merge your changes with the upstream's `main` branch.

```
git fetch upstream
git merge upsteam/main
```

Pushing Changes: Push your branch to your fork on GitHub when ready for review:

```
git push origin feature-12345
```


### Pull Requests (PRs)

When creating the PR, the Base Branch should be `main` of the upstream repository. 
The name should include the Issue Number and one sentence describing the feature or the bug that is being fixed:

`Feature-1234 - Add Profile Image to User Profile`

A PR should be a complete feature or fix. There may be further iterations on the feature to build on it, but incomplete/unusable features will not be merged.

For instance, following the example of adding the Profile Image feature, there would need to be a method to upload said image, and it is expected that image would be displayed somewhere in the UI. The feature would be flagged as "incomplete" if only the uploading was implemented but said image was not displayed anywhere in the app.

### Code Review

Be open to feedback and be prepared to make changes in response to code review comments.
Respond to comments and discussions in a timely manner. 

### Merging to Main

Once a maintainer has deemed the PR acceptable, they will handle squashing the commits and merging the PR.
If the PR is deemed unmergable, a maintainer reserves the right to close the PR.

## Creating Issues

Use the issue tracker to report bugs, request features, or ask questions.

Include detailed information and steps to reproduce bugs. 

Bugs should follow the format:
> Steps to reproduce:
> - Step One
> - Step Two ...
>
> Expected Result:
> App does this.
>
> Actual Result:
> App does that.


Use clear, descriptive titles and labels to categorize issues.
Bugs should have the `Bug` label, `Enhancement` should be used for feature requests.
Comment on issues to discuss potential solutions or ask for clarification before starting work.


Thank You!
Thank you for your interest in contributing to our project. Your involvement helps us maintain and improve this project for everyone. If you have any questions, feel free to reach out to us through GitHub issues.

