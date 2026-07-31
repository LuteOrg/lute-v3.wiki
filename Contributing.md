Hi there!

Contributions are great, but we also need to manage them as they can sometimes cause a lot of churn, and it's demoralizing for devs to do work and have it go nowhere.

# Before you start coding

If you're not sure what to work on, check the [GitHub issues](https://github.com/LuteOrg/lute-v3/issues).  There are also some [closed PRs tagged with "future-work"](https://github.com/LuteOrg/lute-v3/pulls?q=+is%3Aclosed+is%3Apr+label%3Afuture-work+) that may contain good starting points for work.

If you want to contribute anything not covered by an existing issue, please reach out to me (jz) on [Lute Discord](https://discord.gg/CzFUQP5m8u) or via [GitHub issues](https://github.com/LuteOrg/lute-v3/issues).  We need to be sure that your changes fit
within the Lute architecture, or maybe change things in Lute beforehand.  I also may have ideas about directions to go with changes but haven't yet had time to document them.

# Branching

All branches should be off of the `develop` branch.  In summary:

```
# Add the main repo as a remote, if you haven't got that already:
git remote add upstream git@github.com:LuteOrg/lute-v3.git

# Pull down the latest code into your repository:
git fetch upstream

# Make your branch:
git checkout upstream/develop -b <your_branch_name>

# Then do your work.
```

# Code quality checks

Check your code in your development environment:

```
inv black   # checks formatting; commit any changes
inv lint    # checks style; all must pass
inv full    # run tests
```

These are also checked in GitHub CI, and many PRs need revisions due to to failed checks, so check locally first.

# PR notes

## Do One Thing

A patch or pull request should be the minimum necessary to address one issue.

PRs that contains extraneous commits will be rejected.

Don't make a pull request for a bunch of unrelated changes, as they are
difficult to review and will be rejected - split them up into separate
requests instead.

## Adding tests

If your change is non-trivial and not covered by the existing unit
tests, you'll need to add unit tests at the same time.

The tests are written with pytest, there are many examples in the code.

Some tests use pytest-bdd and features, which I found to be very
expressive.  If we need to create new step definitions to cover your
cases, that's pretty quick.

## PR destination

Pull requests should go to the `develop` branch.  The `develop` branch is later packaged for release.

## Slow PR merges hopefully never happen ...

I apologize in advance if your PR doesn't get merged in right away.
In software, there are few things are frustrating/disheartening as
putting in time and effort, and having it go nowhere.  If I don't
merge it quickly, I'll try to follow up with a comment, but ping me if
I don't.