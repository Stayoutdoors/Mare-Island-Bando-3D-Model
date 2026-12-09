# Mare Island Bando 3D Model

A drone survey of an abandoned building ("bando") on the north end of Mare Island in Vallejo, California. The photos were processed into an orthophoto and a 3D model with [WebODM](https://github.com/OpenDroneMap/WebODM), running on a self-hosted home server.

> Status: the full 3D run (pass 2) is processing. A web viewer for the finished model lives in [`docs/`](docs/) and will be published with GitHub Pages.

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
| Flight pattern | Mostly low, angled (oblique) shots around the building |
| Altitude | _TBD_ |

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

## Server note: Mac mini fan control on Linux

During pass 1 the CPU sat at 84–86 °C while the exhaust fan stayed at its 1,800 RPM idle speed, because Ubuntu doesn't drive a Mac's fan on its own. Installing [`mbpfan`](https://github.com/linux-on-mac/mbpfan) fixed it: during pass 2 the fan ran at about 3,450 RPM and the cores stayed around 66–72 °C.

![Fan and temperatures after installing mbpfan](screenshots/06d-sensors-fan-fixed.png)

## Lessons learned

- Check the **Reconstructed Images** line in the Quality Report, not just whether the task finished. A "successful" task can be built from almost none of the photos.
- For angled, low-altitude photos of a building, skip Fast Orthophoto and use the full pipeline.
- If you resize images, raise `feature-quality` so they aren't shrunk a second time.
- On a Mac running Linux, set up fan control before long processing runs.

## Data and privacy

Raw drone imagery is not included in this repo. Screenshots are checked before they are added, and anything showing people or personal belongings is cropped or blurred.
