# How to make a pull request (PR)

You should check that:

* The PR is minimal, as described below.
* If the PR fixes a bug that was not caught by the test suite, it should include a test such that we can detect this bug in the future (see [[tests]]).
* If the PR introduces a feature, it should include tests for the new feature (see [[tests]]).
* If the PR introduces changes that require updating the Jolie documentation, it comes with a link to a corresponding PR to the Jolie documentation repository.

A pull request should be minimal. Ideally, it should either fix one bug or add a new feature. This is what we should strive for, but of course there are exceptions. For example, sometimes a minimal code modification fixes a bug _and_ introduces a feature.

In any case, the general rule of thumb is that big pull requests are a bad idea \(big in the sense that there are a lot of changes, or that there is a lot of new code\). The smaller the pull request, the better, and the more likely that it will be processed in a reasonable time. Make a big pull request with no good reason, and forever may it linger in the limbo of forgotten pull requests.
