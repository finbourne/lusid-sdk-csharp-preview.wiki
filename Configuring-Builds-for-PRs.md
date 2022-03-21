To submit a change to the repo you will need to raise a pull request (PR) with a set of proposed changes. To do this you will need to fork the repo, apply your proposed changes and submit a PR back to main repo. For guidance on how to fork a repo please refer to the [GitHub documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo).

## Testing Changes

As part of raising a PR, a [GitHub Actions](https://docs.github.com/en/actions) build is run to test and validate the proposed set of changes. These include integration tests that run against a LUSID instance, typically the one you have developed the changes against, and the build needs to be configured with appropriate credentials.