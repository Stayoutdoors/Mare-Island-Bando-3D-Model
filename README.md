# Mare Island Bando 3D Model

A drone survey of an abandoned building ("bando") on the north end of Mare Island in Vallejo, California. The photos were processed into an orthophoto and a 3D model with [WebODM](https://github.com/OpenDroneMap/WebODM), running on a self-hosted home server.

> Status: the orthophoto is done (pass 3a). The 3D model (pass 3b) is processing. A web viewer for the finished model lives in [`docs/`](docs/) and will be published with GitHub Pages.

## Site

- **Location:** north end of Mare Island, Vallejo, CA, near the former Mare Island Naval Hospital grounds and the edge of the marsh
- **Subject:** a vacant flat-roofed concrete building with a rooftop stair tower and skylights, probably from the 1930s or 40s
- **Building name/number:** _TBD_

## Purpose

_TBD: why this site, and what the model is for (documentation, practice, portfolio)._

## Flight

| Item | Value |
|---|---|
| Date | March 9, 2026 |
| Aircraft / camera | DJI (camera model FC9313) |
| Images used | 467 JPGs (about 5.1 GB), 4096 × 3072 |
| Capture window | about 1:38 to 2:11 PM |
| Flight pattern | A straight-down grid plus manual angled and level shots around the building |
| Height above takeoff | 21 m and 34 m (straight-down), 5–15 m (angled) |

## Processing

Hardware: Late 2012 Mac mini (2.5 GHz i5, 4 threads, 16 GB RAM) running Ubuntu Server 26.04 LTS, with WebODM in Docker.

### Pass 1: Fast Orthophoto (didn't work)

| Setting | Value |
|---|---|
| Preset | Fast Orthophoto |
| Resize images | 2048 px |
| feature-quality | high (preset default) |
| auto-boundary | on (preset default) |
| Processing time | about 12 minutes |
| Peak RAM | under 5 GB of 16 GB |
| Reconstructed images | **13 of 467 (2.8%)** |
| Area covered | about 5,700 m² |

![Task options](screenshots/01-task-options.png)
![Processing](screenshots/02-processing.png)
![CPU and memory during pass 1](screenshots/02b-cockpit-cpu-memory.png)

The task finished without errors, but only 13 photos made it into the reconstruction, so the orthophoto is one small patch of roof with smeared edges:

![Incomplete orthophoto from pass 1](screenshots/04a-fast-ortho-incomplete.png)

**Why it failed:**
- Fast Orthophoto assumes mostly straight-down photos over flat ground. This set is mostly low, angled shots around a tall building.
- The images were resized to 2048 px, and `feature-quality: high` halves them again before looking for features, so features were searched at about 1024 px. Only 2,147 features were detected in total, which is far too few to tie the photos together.

### Pass 2: Default (3D model, DSM/DTM, point cloud)

| Setting | Value |
|---|---|
| Preset | Default |
| Resize images | 2048 px |
| feature-quality | **ultra** (features searched at the full 2048 px) |
| min-num-features | **16000** (default is 10000) |
| auto-boundary | off |
| Processing time | _TBD_ |
| Peak RAM | _TBD_ |
| Reconstructed images | _TBD_ |

![Pass 2 options](screenshots/06a-sfm-options.png)
![Pass 2 processing](screenshots/06c-3d-processing.png)
![CPU and memory during pass 2](screenshots/06b-cockpit-3d-run.png)

The 3D run matched far more of the photos (243,713 points vs 495), but its orthophoto was still a smeared wedge showing one graffiti wall. The angled photos were still drowning out the straight-down ones.

### Sorting the photos

The camera tilt and height in each photo's EXIF data (pulled with `exiftool`) showed that the 467 photos are really three kinds of shot:

| Group | Photos | Height | Camera tilt | Good for |
|---|---|---|---|---|
| Straight down | 113 (78-photo grid at 21 m, plus 35 at 34 m) | 21–34 m | -90° | Orthophoto |
| Angled | ~240 | 5–15 m | -15° to -70° | 3D walls |
| Near-horizontal | ~110 | 5–10 m | above -15° | Neither: mostly sky, marsh and walls seen edge-on |

The straight-down photos and the angled photos were split into separate folders and processed separately. The near-horizontal shots were left out.

### Pass 3a: Fast Orthophoto, straight-down photos only

| Setting / result | Value |
|---|---|
| Photos | 113 straight-down |
| Preset | Fast Orthophoto |
| Resize images | 2048 px |
| feature-quality | ultra |
| Processing time | 17 min 17 s |
| Reconstructed images | **112 of 113 (99.1%)** |
| Detected features (median per photo) | 7,278 |
| Sparse points | 87,548 |
| Ground sampling distance | 1.47 cm/pixel |
| Area covered | about 8,300 m² |
| Average reprojection error | 0.79 px |
| Relative accuracy | 5.6 cm horizontal, 9.6 cm vertical |

The whole building and its grounds came through cleanly:

![Orthophoto, full site](screenshots/04-ortho-full.png)

At full zoom you can see the roof gravel, the open skylight hatches and the vent pipes:

![Orthophoto, roof detail](screenshots/05-ortho-detail.png)

### Pass 3b: 3D model, straight-down and angled photos

| Setting | Value |
|---|---|
| Photos | 357 (straight-down plus angled, near-horizontal left out) |
| Preset | Default |
| Resize images | 2048 px |
| feature-quality | ultra |
| min-num-features | 16000 |
| auto-boundary | off |
| Processing time | _TBD_ |
| Reconstructed images | _TBD_ |

## Results at a glance

| Pass | Photos in | Photos used | Result |
|---|---|---|---|
| 1. Fast Orthophoto, all photos | 467 | 13 (2.8%) | One small patch of roof |
| 2. Default 3D, all photos | 467 | _TBD_ | Smeared orthophoto |
| 3a. Fast Orthophoto, straight-down only | 113 | 112 (99.1%) | Clean orthophoto of the whole site |
| 3b. Default 3D, no near-horizontal shots | 357 | _TBD_ | _TBD_ |

## Server note: Mac mini fan control on Linux

During pass 1 the CPU sat at 84–86 °C while the exhaust fan stayed at its 1,800 RPM idle speed, because Ubuntu doesn't drive a Mac's fan on its own. Installing [`mbpfan`](https://github.com/linux-on-mac/mbpfan) fixed it: during pass 2 the fan ran at about 3,450 RPM and the cores stayed around 66–72 °C.

![Fan and temperatures after installing mbpfan](screenshots/06d-sensors-fan-fixed.png)

## Lessons learned

- Check the **Reconstructed Images** line in the Quality Report, not just whether the task finished. A "successful" task can be built from almost none of the photos.
- Don't feed every photo into one run. Sort them by camera tilt first: straight-down photos for the orthophoto, angled photos for the 3D model, and leave out near-horizontal shots.
- If you resize images, raise `feature-quality` so they aren't shrunk a second time.
- On a Mac running Linux, set up fan control before long processing runs.

## Data and privacy

Raw drone imagery is not included in this repo. Screenshots are checked before they are added, and anything showing people or personal belongings is cropped or blurred.
