## Git Workflow
Here is a summary of our Git Workflow, which is a slight modification of the workflow described [here](http://nvie.com/posts/a-successful-git-branching-model/)

## Commit Messages
- Most, if not all commit messages should have a subject and a body - see these[ 5 tips of a good commit message](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message).
- Make reference to the **_Github issue number_** and **_Pivotal Tracker Story ID_** in the body of the commit message.

On the shell type
```shell
$git commit
```
and press enter. 

This opens the default editor configured to edit git commit messages (default editor is _vi_). An example of a commit message for a complete story is shown below

```
Add README.md

[Finishes #123456]

this will allow people to know what our page is about
```
OR, if the story is not complete, but you want to refer to the `story ID`:

```
Add README.md

Refers to [#123456]

this will allow people to know what our page is about
```

To change the default editor for editing git commits to e.g **nano**, type the following on the shell
```shell
$git config --global core.editor nano
```
and press enter

## Naming of the Branches
We will mainly have the following branches:

- `master` branch
- `develop` branch
- _Feature branches_, which will adopt the naming convention `feature/<feature-name>`
- _Hot Fix branches_, which will adopt the naming convention `hotfix-<issue-number>`

## Creating a feature branch
You create a feature branch:
```
$ git checkout -b feature/myfeature develop
```

Push the feature branch to remote once completed for the branch to be created on the remote (origin) i.e. the [limber repo](https://github.com/andela/limber/)
```
$ git push origin feature/myfeature
```

Go to the [limber repo](https://github.com/andela/limber/branches) and initiate a pull request  (with the `develop` branch as the base and compare it to the `feature/myfeature` branch) then describe the tasks in the feature you've been working on (summary of all the commits).

Once the `feature/myfeature` branch has been merged, you can now delete it:
(a) On Remote:
```
$ git push origin --delete feature/myfeature
```
(b) And, on Local:
```
git branch --delete feature/myfeature
```
or

```
git branch -D feature/myfeature
```