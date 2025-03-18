# This part documents common issues and fixes when setting up the GitHub Issue Labeler workflow.

## GitHub Actions does NOT automatically clone the repository into the runner.
So I had to add `- name: Checkout Repository uses: actions/checkout@v4` to my labeler.yml

## The labeler requires enable-versioned-regex as an input, even if versioning is not used.
Had to explicitly set `enable-versioned-regex: 0` in the workflow

