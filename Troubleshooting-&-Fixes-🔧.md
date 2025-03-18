## GitHub Actions did not automatically download the repo, so it couldn’t find .github/labeler.yml.
So I had to add
`    - name: Checkout Repository
      uses: actions/checkout@v4`
to my labeler.yml

## The labeler requires enable-versioned-regex as an input, even if versioning is not used.
Had to explicitly set `enable-versioned-regex: 0` in the workflow

***
