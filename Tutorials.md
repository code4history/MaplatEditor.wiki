# Tutorials

Step-by-step guides for using MaplatEditor.

> **Note (2026-07)**: This page is based on the legacy Wiki content (0.1.x era,
> circa 2018). The current version (0.7.0) has a significantly different
> development setup (Vite + Electron, pnpm-based). For the latest quick start
> and download links, see the [README](../blob/master/README.md).

## Table of Contents

- [1. Create a new map](#1-create-a-new-map)
- [2. Upload the map image](#2-upload-the-map-image)
- [3. Set ground control points (GCPs)](#3-set-ground-control-points-gcps)
- [4. Edit and delete markers](#4-edit-and-delete-markers)
- [5. Save](#5-save)
- [Development setup (legacy)](#development-setup-legacy)
- [See Also](#see-also)

---

## 1. Create a new map

When MaplatEditor starts, the map list is shown. Click the **New** button to
create a new map.

![Create new](images/howtouse1createnew.png)

Fill in the metadata form. Three fields are required:

- **Map ID** — becomes the filename. Half-width alphanumeric only. Use the
  **Uniqueness check** button to verify no duplicate exists.
- **Map name** — the human-readable title.
- **Map image copyright** — the attribution string shown in the viewer.

![Mandatory metadata](images/howtouse3mandatorymeta.png)

Once the required fields are filled, the **Save** button becomes available.
After saving, the map appears in the list on the next launch.

![Save button](images/howtouse4savebutton.png)

## 2. Upload the map image

Click the **Map upload** button on the edit screen.

![Upload button](images/howtouse5uploadbutton.png)

Select a JPEG image in the file dialog (only `.jpg` is supported in the
legacy UI; check the README for the current supported formats).

![Upload select](images/howtouse6uploadselect.png)

After upload completes (may take a while for large images), the **GCP setting**
tab becomes available.

![Upload finish](images/howtouse7uploadfinish.png)

## 3. Set ground control points (GCPs)

The GCP setting tab shows the historical map on the left and an accurate
modern map on the right.

![Mapping start](images/howtouse8mappingstart.png)

Use the magnifier button on the right map to search by place name and
narrow the region.

![Place search](images/howtouse9placesearch.png)

Use the top-right button on the right map to switch the base layer
(OpenStreetMap / GSI / historical aerial photos / 今昔マップ on Web etc.).
Older aerial photos and historical maps are useful when modern roads and
rivers no longer match the historical image.

![Base map select](images/howtouse10basemapselect.png)

**Right-click** on either map at the desired location and choose
**Add marker**. Place markers alternately on the left and right maps — each
pair becomes a single GCP.

![Add marker](images/howtouse11addmarker.png)

## 4. Edit and delete markers

- **Move** — left-click and drag a marker to reposition it.
- **Delete** — right-click a marker and choose **Delete marker**. Both halves
  of the GCP pair are removed at once.
- **Show pair** — right-click and choose **Show corresponding marker** to
  locate the other half of the GCP pair. Useful when the map is crowded.

![Show pairs](images/howtouse13showpairs.png)

## 5. Save

Press **Save** at any point to persist the GCPs and metadata.

![Added markers](images/howtouse12addedmarkers.png)

## Development setup (legacy)

> The instructions below are the legacy Electron + ImageMagick + submodule
> sparse-checkout flow from 0.1.x. The current development setup uses
> Vite + pnpm and is documented in the
> [README § Development](../blob/master/README.md#development).

The legacy setup required:

- Node.js + Electron
- ImageMagick (for the `convert` command used by the tile generator)
- Repository clone with submodule sparse-checkout (to slim the bundled
  Maplat source)

These steps are no longer required for end users — download the desktop
installer from the [README](../blob/master/README.md) instead.

---

**[日本語版はこちら / Read this page in Japanese](Tutorials.ja)**

## See Also

- [Home](Home)
- [Concepts](Concepts) — Maplat data formats and MaplatEditor's role
- [FAQ](FAQ)
- [README](../blob/master/README.md) — download and development setup
