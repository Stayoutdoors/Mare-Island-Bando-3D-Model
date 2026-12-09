# Mare Island Bando 3D Model

A drone survey of an abandoned building ("bando") on the north end of Mare Island in Vallejo, California. The photos were processed into an orthophoto and a 3D model with [WebODM](https://github.com/OpenDroneMap/WebODM), running on a self-hosted home server.

> Status: in progress. First pass (Fast Orthophoto) is next.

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
| Images used | 467 JPGs (about 5.1 GB) |
| Flight pattern | _TBD (grid, orbit, manual)_ |
| Altitude | _TBD_ |
| Overlap | _TBD_ |

## Processing

Hardware: Late 2012 Mac mini (2.5 GHz i5, 16 GB RAM) running Ubuntu Server 26.04 LTS, with WebODM in Docker.

### Pass 1: Fast Orthophoto

| Setting | Value |
|---|---|
| Preset | Fast Orthophoto |
| Resize images | 2048 px |
| Processing time | _TBD_ |
| Peak RAM | _TBD_ |
| Result | _TBD_ |

![Task options](screenshots/01-task-options.png)
![Processing](screenshots/02-processing.png)
![Finished task](screenshots/03-task-complete.png)
![Orthophoto, full site](screenshots/04-ortho-full.png)
![Orthophoto, roof detail](screenshots/05-ortho-detail.png)

### Pass 2: Default (3D model, DSM/DTM, point cloud)

| Setting | Value |
|---|---|
| Preset | Default |
| Resize images | _TBD_ |
| Processing time | _TBD_ |
| Peak RAM | _TBD_ |

![3D model](screenshots/06-3d-model.png)

## Lessons learned

_TBD_

## Data and privacy

Raw drone imagery is not included in this repo. Screenshots are checked before they are added, and anything showing people or personal belongings is cropped or blurred.
