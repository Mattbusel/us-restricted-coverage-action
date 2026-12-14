# US restricted list coverage

Fail a sanctions screen missing a US restricted list (1260H, 889, FCC Covered, UFLPA), stale or empty.

This repository is the GitHub Marketplace listing for [Mattbusel/us-restricted-parties](https://github.com/Mattbusel/us-restricted-parties). It forwards every input and output to that action unchanged.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: Mattbusel/us-restricted-coverage-action@v1
```

## Inputs

| Input | Description | Required |
| --- | --- | --- |
| `path` | Space-separated files or directories to check (screening config, list directory, index dump, or the repo). | no |
| `skip` | Comma-separated list ids you do not need (see `us-restricted-parties coverage --list-ids`), e.g. far_889. | no |
| `require` | Comma-separated list ids to require instead of all of them. | no |
| `sources` | sources.json file or URL with the agencies' latest update dates. Default: the copy the daily build of Mattbusel/us-restricted-parties writes to its status branch. | no |
| `include-tests` | Count lists that appear only in tests and fixtures. | no |
| `python-version` | Python used to run the check (standard library only). | no |

Full documentation: https://github.com/Mattbusel/us-restricted-parties

## Paid tier

Premium feed and screening API: companies listed parties own, LEI/UEI/EIN/CIK cross-references, point-in-time answers: https://tensorust.com/restricted-parties/checkout?src=gh-marketplace

License: MIT.
