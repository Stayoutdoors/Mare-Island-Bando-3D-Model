# Mare Island Abandoned Building 3D Model

A drone survey of an abandoned building on the north end of Mare Island in Vallejo, California. The photos were processed into an orthophoto and a 3D model with [WebODM](https://github.com/OpenDroneMap/WebODM), running on a self-hosted home server.

> Status: done. Clean orthophoto (pass 3a) and textured 3D model (pass 3b).

[![Spinning textured 3D model. Click to open the interactive viewer.](screenshots/00-spin.gif)](https://stayoutdoors.github.io/Mare-Island-Bando-3D-Model/)

**[Open the interactive 3D model](https://stayoutdoors.github.io/Mare-Island-Bando-3D-Model/)** (drag to orbit, scroll to zoom).

![Textured 3D model, front](screenshots/13-textured-front.png)

## Site

- **Location:** north end of Mare Island, Vallejo, CA, near the former Mare Island Naval Hospital grounds and the edge of the marsh
- **Subject:** an abandoned flat-roofed concrete building with a rooftop stair tower and skylights, probably from the 1930s or 40s
- **Building name/number:** not yet identified

## Purpose

I'm interested in remote sensing, 3D modeling and drone flight, and this project brings all three together. It was the first mission for my DJI Mini 5 Pro, and a way to practice the full workflow in one place: planning and flying the survey, processing the photos with photogrammetry, building the point cloud and 3D model, and turning it into a map product.

## Flight

| Item | Value |
|---|---|
| Date | March 9, 2026 |
| Aircraft / camera | DJI Mini 5 Pro (camera model FC9313) |
| Images used | 467 JPGs (about 5.1 GB), 4096 × 3072 |
| Capture window | about 1:38 to 2:11 PM |
| Flight pattern | A straight-down grid plus manual angled and level shots around the building |
| Height above takeoff | 21 m and 34 m (straight-down), 5–15 m (angled) |

## Processing

Hardware: Late 2012 Mac mini (2.5 GHz i5, 4 threads, 16 GB RAM) running Ubuntu Server 26.04 LTS, with WebODM in Docker. The server build is documented in [geospatial-homelab](https://github.com/Stayoutdoors/geospatial-homelab).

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
| Processing time | 52 min |
| Points | 243,713 |
| Reconstructed images | not recorded (the project was deleted before the report was saved) |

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
| Processing time | 1 h 52 min |
| Reconstructed images | **339 of 357 (95.0%)** |
| Detected features (median per photo) | 8,248 |
| Sparse points | 192,980 |
| Dense points | 8,676,332 |
| Ground sampling distance | 0.95 cm/pixel |
| Area covered | about 8,460 m² |
| Average reprojection error | 0.65 px |
| Relative accuracy | 10.4 cm horizontal, 9.6 cm vertical |

The model captures both wings, the rooftop stair tower, the skylights, the small side buildings and the graffiti on every wall the drone could see.

Textured model:

![Textured model, front](screenshots/13-textured-front.png)
![Textured model, courtyard](screenshots/16-textured-courtyard.png)
![Textured model, aerial](screenshots/20-textured-aerial.png)
![Textured model, east side](screenshots/14-textured-east.png)
![Textured model, side buildings](screenshots/15-textured-annex.png)
![Textured model, long side](screenshots/17-textured-long-side.png)
![Textured model, overview](screenshots/18-textured-overview.png)
![Textured model, top down](screenshots/21-textured-top-down.png)

Dense point cloud (8.7 million points):

![Point cloud, overview](screenshots/06-3d-model.png)
![Point cloud, wings](screenshots/07-3d-wings.png)
![Point cloud, front](screenshots/08-3d-front.png)
![Point cloud, courtyard](screenshots/09-3d-courtyard.png)
![Point cloud, east wing](screenshots/10-3d-east-wing.png)
![Point cloud, long side](screenshots/11-3d-long-side.png)
![Point cloud, alley](screenshots/12-3d-alley.png)

Both finished tasks:

![Finished tasks](screenshots/19-tasks-complete.png)

**Weak spots:** speckled edges where photo coverage thinned out, rough texture on bushes and trees, and some patchiness in shadowed corners between the wings.

## Results at a glance

| Pass | Photos in | Photos used | Result |
|---|---|---|---|
| 1. Fast Orthophoto, all photos | 467 | 13 (2.8%) | One small patch of roof |
| 2. Default 3D, all photos | 467 | not recorded | 243,713 points, smeared orthophoto |
| 3a. Fast Orthophoto, straight-down only | 113 | 112 (99.1%) | Clean orthophoto of the whole site |
| 3b. Default 3D, no near-horizontal shots | 357 | 339 (95.0%) | Textured 3D model, 8.7 million-point cloud |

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
