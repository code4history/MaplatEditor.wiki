# Concepts

Background on MaplatEditor: its role in the Maplat ecosystem, the data
formats it produces, and how it relates to the other Maplat libraries.

## Table of Contents

- [What MaplatEditor does](#what-maplateditor-does)
- [Data formats produced](#data-formats-produced)
- [Layer metadata and per-reference overrides](#layer-metadata-and-per-reference-overrides)
- [The two thumbnail sizes](#the-two-thumbnail-sizes)
- [Base maps and API keys](#base-maps-and-api-keys)
- [The settings screen and the application menu](#the-settings-screen-and-the-application-menu)
- [Relationship to MaplatTin / MaplatTransform](#relationship-to-maplattin--maplattransform)
- [Relationship to the Maplat viewer](#relationship-to-the-maplat-viewer)
- [OpenLayers bundling](#openlayers-bundling)
- [See Also](#see-also)

---

## What MaplatEditor does

MaplatEditor is the **desktop data-authoring tool** for the Maplat viewer
ecosystem. It is an Electron + Vite application that runs on Windows, macOS,
and Linux. Its job is to take a historical map image plus a set of ground control
points (GCPs) and produce the data files the
[Maplat](https://github.com/code4history/Maplat) viewer consumes.

MaplatEditor is **not published to npm** (`private: true` in `package.json`).
Binaries are distributed via GitHub Releases.

## Data formats produced

MaplatEditor produces two main kinds of data:

- **Map data** — placed under `maps/{mapID}.json`. Defines the coordinate
  correspondence between the historical image and the modern map (Web
  Mercator, SRID:3857). Can be either the human-editable **standard format**
  (with `gcps`) or the pre-computed **compiled format** (with `compiled`).
- **App data** — placed under `apps/{appID}.json`. Aggregates multiple map
  sources, POI definitions, and app-level settings (home position, default
  zoom, fake GPS for testing, etc.).
- **POI data** — managed as GeoJSON. A POI source exports as plain GeoJSON,
  or as a ZIP package when it includes image references (the images travel
  alongside the feature collection); importing a ZIP resolves those internal
  image references automatically back onto local assets.

  **The current form of the `pois` entry is a reference to an external file
  plus a set of display overrides**, not POI data written into the map. A map
  or app therefore keeps a list of references, and the POI file itself is
  owned by exactly one place. Legacy map/app data may instead embed POIs
  directly in the map or app document (inline `pois` entries); that form is
  still read for backward compatibility, but it is not what the editor
  produces. MaplatEditor preserves such entries untouched and offers an
  explicit, non-destructive "Convert to GeoJSON" action that copies them into
  a new editable POI source draft, so the map or app can be migrated to a POI
  source reference at the user's own pace.
- **Uploaded originals** — the original image files a user uploads (map
  images, POI/app assets) are stored under `originals/<uid>.<ext>`, named by
  a UUID assigned at upload time rather than by the user-facing slug. This
  keeps the on-disk filename stable even if the resource is later renamed,
  and existing slug-named files from before this convention are left in
  place rather than renamed (non-destructive).

For the schema details of these formats, see the
[Maplat Wiki Concepts page](https://github.com/code4history/Maplat/wiki/Concepts)
(MaplatEditor produces the same formats the viewer consumes).

## Layer metadata and per-reference overrides

The appearance of a POI layer is decided in **two places**, and they are easy
to confuse because they use the same attribute names. Read this distinction
first; the rest of the section depends on it.

- **Layer metadata** is part of the POI source itself. It says how that layer
  looks *everywhere it is used*.
- **A per-reference override** belongs to the map or app that references the
  layer. It says how that layer looks *in this one delivery*.

### The upper level: layer metadata

Layer metadata is edited in the POI source editor, in the **Layer Metadata**
row: **Layer Icon** and **Layer Selected Icon**. Whatever you set there
applies to every map and every app that uses this POI source.

It is stored in **`FeatureCollection.properties`**, which is the canonical
location the editor writes and the viewer reads. Hand-written GeoJSON that
puts these keys at the top level of the FeatureCollection is still accepted
for backward compatibility, but when a key appears in both places the value
under `properties` wins. If you are bringing in GeoJSON authored elsewhere,
put layer metadata under `properties`.

### The lower level: per-reference overrides

A map or app that references a POI layer can override four display
attributes for itself: `title`, `icon`, `selectedIcon`, and `hide`. These are
edited from the reference entry in the POI tab — see
[Tutorials](Tutorials#4-adding-and-editing-pois).

**Overrides do not modify the referenced file.** They are stored in the map
or app document and applied to a copy of the layer at delivery time.

### Which one wins

An override beats the layer metadata of the same name. That gives a simple
rule of thumb:

| Put it in | When |
|---|---|
| Layer metadata | The look should be the same wherever this layer appears |
| Per-reference override | Only this map or app should look that way |

## The two thumbnail sizes

Maps and base maps each carry **two** thumbnails, for two different jobs: a
**512px** image used where a reasonably detailed preview is wanted, and a
**52px** icon used in dense lists and switchers. Both are managed from the
**Thumbnail management** section of the map and base map editors.

The two are not independent. The usual way to update them is to replace the
512px image and let the 52px icon be derived from it, which is what the
**Also create 52px from 512px** checkbox does; it is on by default. In the
base map editor it is not merely on by default but **forced on** unless a
52px image already exists at a known location — there is otherwise nothing to
keep, so deriving is the only sensible option. **Generate from coverage**
produces both sizes in one action.

Two further points are worth knowing:

- **Replacement is immediate.** The file is written as soon as you pick an
  image. It is covered by neither Save nor Undo, and the way to revert is to
  replace it again. This is the single exception to the editor's otherwise
  uniform "nothing is written until you save" rule.
- **Built-in base maps cannot have their thumbnails replaced**, because
  built-in base maps are read-only as a whole.

The 512px image is stored as **WebP**; the 52px icon keeps the format it
already had. The asymmetry is deliberate — the larger image benefits from the
better compression, while the icon is small enough that the format does not
matter.

## Base maps and API keys

A base map is the tile imagery a map is drawn on top of. Base maps come in
several kinds — `tms` for ordinary tile URLs, `maplibre` for style JSON,
`google` and `mapbox` for those providers' own services, and `merc` for
Mercator tile sets generated from a map inside the editor. Beyond the ones
you register yourself, MaplatEditor ships a large built-in catalogue, which is
re-seeded from its bundled definition at every start; built-in entries are
therefore read-only.

### Two tiers of keys

Google and Mapbox base maps need an API key, and the editor keeps **two
kinds** of key so that your own working key does not leak into published
apps. Both live on the **Base map settings** tab of the settings screen:

- **Editor API Keys** — used by the editor itself while you work.
- **Default Publish Keys** — the fallback used for previews and exports.

The settings screen warns you if the editor key and the default publish key
for the same provider are identical, since separate keys are what make the
distinction useful.

Resolution differs between previewing and exporting:

- **Preview** tries the editor key, then the app's own key, then the default
  publish key.
- **Export** tries the app's own key, then the default publish key. If
  neither exists, the editor asks for a key at export time and uses it for
  that export only, without storing it.

If no key can be found for a provider, that source is left out and a warning
says so, rather than the export failing.

### What this gates

Because a `google` or `mapbox` base map is useless without a key, the kind
selector in the base map editor **disables those two kinds until the matching
editor key is set**, and says why. (`maplibre` is not gated, because a style
JSON can carry its own key. `merc` is not selectable at all: those are
created from map editing, not by hand.) The reason is shown through the same
**?** help button used elsewhere in the forms, so the disabled state is never
silent.

There is a second, easily-misread consequence. **Google, Mapbox, and MapLibre
base maps do not appear in the editor's own background-map picker** while you
place ground control points. That is a property of the editor's map view, not
of your data: those sources are excluded from the picker, but they are
rendered normally in the preview and in the exported app, which load them
through the providers' own delivery.

### MapLibre GL JS version (5 or 6)

Each app chooses which **MapLibre GL JS line, 5 or 6**, is used to show its MapLibre base maps. Set it in the app management screen, "Edit Metadata" tab, "HTTP Settings" section, under "MapLibre GL JS version".

- **The default is 5 (5.6.2).** New apps and existing apps use 5. Exports of apps on 5 are the same as before this setting existed.
- **6 (6.16.0)** is used only when you choose it. The Editor never switches an app to 6 by itself.

#### What to consider before choosing 6

| | 5 (default) | 6 |
|---|---|---|
| Newer style features (for example `line-layer-opacity`, `fill-layer-opacity`, `resampling`, the `join` / `split` expressions) | Not supported. The whole style is rejected and the base map stays blank. | Supported |
| Browsers that open the exported app | Unchanged | Need **import map and WebGL 2** support. Older browsers (for example Safari 16.3 or earlier) do not show the map. |
| Serving the exported app with a CSP | Unchanged | Needs the allowances below |

Switching to 6 shows a confirmation dialog with these points. Switching back to 5 needs no confirmation.

#### Style check

The Editor reads each MapLibre base map's style (style.json) and checks whether it works with version 5. There are three results:

- **Works with MapLibre GL JS 5 and 6**: it is shown on 5 as well.
- **Needs MapLibre GL JS 6**: it uses something 5 cannot show (an item 5.6.2 does not know, or a usage 5.6.2 does not implement yet). The layer and the item are listed.
- **Could not check**: the style could not be reached, is not JSON, or uses something even the version 6 Editor does not know.

The result appears under "Style URL" in the base map editor. If an app is on 5 and one of its base maps needs 6, the app management screen and the preview show a warning with a "Switch to version 6" button. Export also asks before it continues (you can still export as is). The check only recommends; only you change the version.

The check looks at how the style is written. It does not confirm that sprites, glyphs or tiles can be fetched, or that the map is drawn correctly. Use the preview for that.

#### Serving an app on 6 with a CSP

Apps on 6 load MapLibre GL JS from jsDelivr as an ES module and start its worker through a `blob:` URL. If you add a Content-Security-Policy, allow at least:

- `script-src https://cdn.jsdelivr.net` (plus `https://api.mapbox.com` when the app also uses a Mapbox base map)
- `worker-src blob:`
- the CDN CSS in `style-src` (`https://cdn.jsdelivr.net`, and `https://api.mapbox.com` for Mapbox)
- the hosts of your styles, tiles, glyphs and sprites in `connect-src` and `img-src`

## The settings screen and the application menu

The settings screen has **two** tabs:

- **Basic settings** — the general options, including the two JPEG decode
  limits described in
  [Tutorials](Tutorials#2-registering-the-map-image-and-tiling). Both are
  empty by default, which means *automatic*: the editor decides per image.
  They are caps you may impose, not operating values you must supply.
- **Base map settings** — the two tiers of provider keys described above.

![Settings screen, showing the two tabs and the ? help on the JPEG limits](images/current-7-settings.png)

Explanations of individual fields are not printed under them; each field
carries a **?** button that shows its explanation on hover or focus. The same
convention is used in the map, base map, and app editors.

The application menu holds the application entry (with **About MaplatEditor**
and quit), an edit menu (undo, redo, and the standard clipboard actions), and
a **Development** menu. **The Development menu is not present in released
builds** — it appears only when running from source, or in a packaged build
older than a release candidate, so reload and developer tools are not exposed
to end users. Release candidates already hide it, just as final releases do.

![Application menu of a released build, without the Development menu](images/current-8-app-menu.png)

**About MaplatEditor** opens a small separate window showing the product
name, the copyright, and the versions of the application and of the runtime
components it is built on. The version numbers are read from the running
application rather than written into the page, so they cannot drift out of
date.

![About window, showing the product name, copyright, and version lines](images/current-9-about.png)

## Relationship to MaplatTin / MaplatTransform

MaplatEditor uses the Maplat coordinate-transform stack internally:

- [`@maplat/tin`](https://github.com/code4history/MaplatTin) — solves the TIN
  transform from the GCPs the user places.
- [`@maplat/transform`](https://github.com/code4history/MaplatTransform) —
  preprocessing utilities for tile generation and compiled-data production.

When the user clicks "Save", MaplatEditor runs `@maplat/tin`'s `updateTin()`
on the GCP set, checks `strict_status`, and serializes the result via
`getCompiled()` into the compiled map data file.

## Relationship to the Maplat viewer

The data MaplatEditor produces is consumed by
[Maplat](https://github.com/code4history/Maplat) (`@maplat/ui`) and
[MaplatCore](https://github.com/code4history/MaplatCore) (`@maplat/core`).
The viewer loads the app JSON, initializes the TIN transforms from the
compiled map data, and renders the historical maps with the homeomorphic
overlay guarantee.

This is the "end-to-end" of the Maplat ecosystem:

1. **Author** with MaplatEditor (place GCPs, generate tiles, configure app)
2. **Serve** the data files (static hosting, CDN, etc.)
3. **Render** with `@maplat/ui` (or `@maplat/core` for custom integration)

## OpenLayers bundling

Unlike `@maplat/core` and `@maplat/ui`, where OpenLayers is a **peer
dependency** the user must install separately, MaplatEditor bundles
OpenLayers (`ol`) as a regular `dependency` in its `package.json`. This is
because MaplatEditor is an end-user desktop application — the user should not
need to manage npm peer dependencies to use it.

For the same reason, MaplatEditor has no **Peer Dependencies** section in its
README and no `docs/api/` directory — it is a UI application, not a library
with a public API surface.

---

**[日本語版はこちら / Read this page in Japanese](Concepts.ja)**

## See Also

- [Home](Home)
- [Tutorials](Tutorials) — creating a map in MaplatEditor
- [FAQ](FAQ)
- [Maplat Wiki Concepts](https://github.com/code4history/Maplat/wiki/Concepts) — data format schemas
- [MaplatTin Wiki](https://github.com/code4history/MaplatTin/wiki) — TIN theory
- [README](../blob/master/README.md)
