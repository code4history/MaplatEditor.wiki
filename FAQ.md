# FAQ

Frequently asked questions about MaplatEditor.

## Table of Contents

- [Can I use MaplatEditor commercially?](#can-i-use-maplateditor-commercially)
- [Where can I get MaplatEditor binaries?](#where-can-i-get-maplateditor-binaries)
- [What operating systems are supported?](#what-operating-systems-are-supported)
- [Is MaplatEditor on npm?](#is-maplateditor-on-npm)
- [Why is there no API-Reference page in this Wiki?](#why-is-there-no-api-reference-page-in-this-wiki)
- [See Also](#see-also)

---

## Can I use MaplatEditor commercially?

Yes. MaplatEditor is licensed under **Apache License 2.0**, which permits
commercial use, modification, and redistribution. See the
[README](../blob/master/README.md) License section for details.

## Where can I get MaplatEditor binaries?

From the
[GitHub Releases page](https://github.com/code4history/MaplatEditor/releases).
The latest release is linked from the
[README](../blob/master/README.md) Quick Start section.

## What operating systems are supported?

MaplatEditor publishes installers for all three desktop platforms:

- **Windows** — x64 and arm64, plus an architecture-independent combined
  installer that runs on either
- **macOS** — Apple Silicon (arm64) and Intel (x64), as disk images
- **Linux** — x86_64 and arm64, as AppImages

All of these, Linux included, are attached to the GitHub release. An earlier
version of this page said Linux builds were developer-only and not
distributed as official releases; that was wrong. The release workflow
uploads the whole build output, so the Linux AppImages sit alongside the
Windows and macOS installers.

For the current download links, see the Download section of the
[README](../blob/master/README.md). This page deliberately omits version
numbers and file names, which change with every release.

## Is MaplatEditor on npm?

No. MaplatEditor's `package.json` has `"private": true`, so it is not
published to npm. It is a desktop application distributed as installer
binaries via GitHub Releases.

The libraries MaplatEditor uses internally
([`@maplat/core`](https://github.com/code4history/MaplatCore),
[`@maplat/tin`](https://github.com/code4history/MaplatTin),
[`@maplat/transform`](https://github.com/code4history/MaplatTransform)) are
published to npm separately.

## Why is there no API-Reference page in this Wiki?

MaplatEditor is a UI application, not a library with a public API surface.
Its "API" is the GUI itself — there is no programmatic interface to
document. The Wiki therefore omits the API-Reference page and links to the
[MaplatCore Wiki](https://github.com/code4history/MaplatCore/wiki) and
[MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) for the
APIs of the libraries MaplatEditor produces data for.

---

**[日本語版はこちら / Read this page in Japanese](FAQ.ja)**

## See Also

- [Home](Home)
- [Concepts](Concepts) — MaplatEditor's role and data formats
- [README](../blob/master/README.md)
