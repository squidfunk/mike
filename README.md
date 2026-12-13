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

1. This fork is published on PyPI as `zensical-mike`, as it can't use the
   `mike` name. The command and the Python module are still called `mike`, so
   don't install it alongside the original `mike` package.
2. This fork is based on mike 2.2.0 - we provide bug fixes, but no new features.

## Installation

```
pip install zensical-mike
```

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
