# mike (for Zensical)

[![Build Status](https://github.com/squidfunk/mike/actions/workflows/build.yml/badge.svg)](https://github.com/squidfunk/mike/actions/workflows/build.yml)
[![GitHub Release](https://img.shields.io/github/v/release/squidfunk/mike)](https://github.com/squidfunk/mike/releases)

> [!NOTE]
>
> Don't know what Zensical is? Read the [announcement blog post](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/).

This fork makes [mike](https://github.com/jimporter/mike) compatible with
[Zensical](https://zensical.org), a modern static site generator built by the
Material for MkDocs team. Please note that this is part of our effort to
enable the MkDocs ecosystem to switch to Zensical as soon as possible, and
should be considered a temporary solution until Zensical provides
[native support for versioning](https://zensical.org/about/roadmap/#versioning)
in the coming months.

Zensical's upcoming native versioning will allow to deploy versioned
documentation anywhere, not only on GitHub Pages, and allow for more degrees
of freedom in how versions are deployed and served. All `mike` commands stay
the same. Limitations:

1. Installation must happen from GitHub – this fork won't be published on PyPI.
2. This fork is based on mike 2.2.0 - we provide bug fixes, but no new features.

## Installation

Download a wheel from a specific [GitHub release](https://github.com/squidfunk/mike/releases).
Wheels install without Git or a source build:

```sh
pip install "mike @ https://github.com/squidfunk/mike/releases/download/<tag>/<wheel-filename>"
```

Replace `<tag>` and `<wheel-filename>` with the release tag and its wheel asset.
Use a versioned release URL when pinning dependencies.

Each wheel release includes `SHA256SUMS` and a GitHub build provenance attestation.
To download and verify a release before installing it:

```sh
gh release download '<tag>' --repo squidfunk/mike --pattern '*.whl' --pattern SHA256SUMS
sha256sum --check SHA256SUMS
gh attestation verify ./mike-*.whl --repo squidfunk/mike \
  --signer-workflow squidfunk/mike/.github/workflows/release.yml \
  --source-ref 'refs/tags/<tag>'
pip install ./mike-*.whl
```

For `pip install --require-hashes`, use the wheel URL in your requirements file
with `--hash=sha256:<digest>` from `SHA256SUMS`. All transitive dependencies must
also be pinned and hashed. GitHub attestations are verified separately; pip does
not verify them during installation.

Older releases may only contain source archives. To install from source, pin a
tag or commit instead of the default branch:

```sh
pip install 'git+https://github.com/squidfunk/mike.git@2.2.0+zensical-0.1.0'
```

## Releasing

Set `version` in `mike/app_version.py`, then push a matching tag of the form
`2.2.0+zensical-<version>`. The release workflow builds and tests a universal
Python wheel, generates its SHA-256 checksum and build provenance attestation,
and uploads the assets to a GitHub release. New releases are created as drafts
and published after the assets have been uploaded. Existing assets are never
overwritten. Packages are not uploaded to PyPI.

## Usage

Please see mike's documentation for usage:
https://github.com/jimporter/mike?tab=readme-ov-file#mike

## Acknowledgements

[Jim Porter](https://github.com/jimporter/) has created and maintained mike for
years, and we are grateful for his work on this project, enabling users of
Material for MkDocs to deploy versioned documentation to GitHub Pages. This
fork is based on his work, and we will continue to maintain it until Zensical
provides native support for versioning.

## License

This project is licensed under the [BSD 3-clause license](LICENSE).
