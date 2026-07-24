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

MaplatEditor provides installers for:

- Windows (x64)
- macOS (Apple Silicon / arm64)
- macOS (Intel / x64)

Linux builds are available via `pnpm dist:linux` for developers, but are not
distributed as official releases on GitHub. See the
[build scripts](../blob/master/package.json) for the full list of build
targets.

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
