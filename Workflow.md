# GitFlow

For everthorn.net, we use the GitFlow workflow. What is it?

It's simple once you understand it. We'll explain to you what each branch does.

## The Master branch

This branch is for production ready code, this is the code holding up the ACTUAL [everthorn website](https://everthorn.net/) you see. No major changes should be done to this branch.

## Develop branch

This is a branch kept up to date with every other _<ins>unstable</ins>_ branch. This branch is branched out from for [releases](#release-branches) and [features](#feature-branches) (AKA: unstable branches).

## Feature Branches

Feature branches are branches made for specific features such as the [discord-auth](https://github.com/ProtocolPav/everthorn.net/tree/discord-auth) branch. They usually branch out from [develop](#develop-branch) and work on a specific feature! If such feature depends on another, branch from it.

### Complete features

When a feature is deemed to be complete, PR into develop and follow the flowchart:

- Is there a release branch already?
  - Yes - rebase it once your PR is merged into develop.
  - No - branch it out from develop once your PR is merged.

## Release Branches

This kind of branch is used for features deemed to be ready for production. Small bug fixes and finishing touches is what we aim to do here.

## Hotfix Branches

This is the kind of branches we'd love to avoid. Hotfix branches are branched out directly from master to fix bugs quickly, bugs that have passed under everyone's radar. Of course, we're gonna need them eventually, bugs happen. But with this we'll need to rebase develop branches and the supporting branches.

## A simple diagram of how it actually works

![image](https://github.com/ProtocolPav/everthorn.net/assets/82392894/e8511fb4-df14-43b0-b9c7-5c186f8d7b3f)

From this page: https://www.edrawmax.com/article/gitflow-diagram.html

## Credits
For credits and more info about the workflow:

https://www.edrawmax.com/article/gitflow-diagram.html

https://www.youtube.com/watch?v=1SXpE08hvGs