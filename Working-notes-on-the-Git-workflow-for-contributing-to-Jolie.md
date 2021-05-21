# Alternative 1: release branches

# Branch structure

- `master` is the branch for development. The maintainer pulls patches to this branch from `feature` and `fix` branches.
- Each major and minor release has its own `release` branch. For example, Jolie 1.10.x has the branch `release/1.10`. A release branch is made to enable the fixing of bugs in production releases. New release branches are always created from `master` by the maintainer.
- Feature development is done in `feature` branches. For example, a branch for developing a new `cool` feature would be called `feature/cool`.
- Fixes are developed in `fix` branches. For example, a branch for developing a new `very-necessary` fix would be called `fix/very-necessary`.

A note on release branches: to simplify development, release branches are created only when strictly necessary. That is when the maintainer starts merging into `master` patches that would contribute to a new major or minor release.

# Workflow for features and fixes

1. Always begin by ensuring that you are in line with master, by pulling, or by forking or cloning if you are starting from scratch.
2. Create and enter a new branch, called `feature/name-of-feature` if you are developing a feature or `fix/name-of-fix` if you are developing a bugfix.
3. Work on your branch.
4. If your feature takes a long time to develop, make sure to pull from master and rebase every now and then. This will help you in avoiding a nasty alignment down the road.
5. Once you're done developing, open a pull request to `master`.

# Workflow for modifying release branches

If you want to get a feature or a fix in a release branch, it is your responsibility to make sure that the feature or fix will be supported in `master` as well. We want to avoid having features or fixes in an old version that are not supported in newer versions. A way to achieve this is to get a pull request accepted for `master` first, and then to backport the feature or fix to the release.

In general, if there is a fix (or feature like a new API) for version X, we want all versions that follow (version Y > X) to have the fix included as well whenever it makes sense.

# General rules

1. When you make a pull request, the maintainer examines it as soon as reasonably possible. If it is satisfactory, it is merged. If modifications are needed, the pull request will be closed with comments and you might be asked to reopen it once you complete the necessary modifications.
2. It is your responsibility that the pull request is minimal, by appropriate rebasing if necessary. If the pull request is too long to be reviewed, it might be closed and you might be asked to make it more manageable to review.
3. Well made pull requests will be given priority.

# Alternative 1: stable and master branches

# Branch structure

- `master` is the branch for development. The maintainer pulls patches to this branch from `feature` and `fix` branches.
- `stable` is the branch for the production-ready most-recent version. Stable enables the fixing of bugs in the latest production release series. When `master` becomes stable enough, `stable` merges `master`.
- Feature development is done in `feature` branches. For example, a branch for developing a new `cool` feature would be called `feature/cool`.
- Fixes are developed in `fix` branches. For example, a branch for developing a new `very-necessary` fix would be called `fix/very-necessary`.

# Workflow for features and fixes

1. Always begin by ensuring that you are in line with master, by pulling, or by forking or cloning if you are starting from scratch.
2. Create and enter a new branch, called `feature/name-of-feature` if you are developing a feature or `fix/name-of-fix` if you are developing a bugfix.
3. Work on your branch.
4. If your feature takes a long time to develop, make sure to pull from master and rebase every now and then. This will help you in avoiding a nasty alignment down the road.
5. Once you're done developing, open a pull request to `master`.

# Workflow for modifying stable

If you want to get a feature or a fix in `stable`, it is your responsibility to make sure that the feature or fix will be supported in `master` as well. We want to avoid having features or fixes in an old version that are not supported in newer versions. A way to achieve this is to get a pull request accepted for `master` first, and then to backport the feature or fix to `stable`.

In general, if there is a fix (or feature like a new API) for version X, we want all versions that follow (version Y > X) to have the fix included as well whenever it makes sense.

# General rules

1. When you make a pull request, the maintainer examines it as soon as reasonably possible. If it is satisfactory, it is merged. If modifications are needed, the pull request will be closed with comments and you might be asked to reopen it once you complete the necessary modifications.
2. It is your responsibility that the pull request is minimal, by appropriate rebasing if necessary. If the pull request is too long to be reviewed, it might be closed and you might be asked to make it more manageable to review.
3. Well made pull requests will be given priority.



# Comparison

Alternative 1 means that integrating fixes and features takes longer, but we can always fix any of the past release series.

Alternative 2 is simpler (easier to understand for contributors) and leads to quicker integration of fixes and features. However, we can only update the last stable release series.

Alternative 2 might lead to a healthier `stable` and `master`.

Alternative 1 might disincentivise writing good tests for continuous integration of `stable`. Alternative 2 incentivises writing tests.