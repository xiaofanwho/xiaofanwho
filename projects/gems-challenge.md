# DOE GEMS Prize Challenge: Geologic Fault Mapping

**Status:** currently **2nd place**, pending finalization of the results by the organizers.

**Public leaderboard:** [DrivenData: GEMS Prize Challenge leaderboard](https://www.drivendata.org/competitions/306/competition-doe-gems/leaderboard/) • **Competition:** [DrivenData: GEMS Prize Challenge](https://www.drivendata.org/competitions/306/competition-doe-gems/)

The code repository is private while the submissions are under review, and will be opened once the results are final.

The Geologic Enhanced Mapping System (GEMS) Prize Challenge is run by the U.S. Department of Energy's Office of Geothermal, with support from the National Lab of the Rockies, and hosted on DrivenData. Competitors build models that map geologic faults from remote-sensing and geophysical survey data across the GeoDAWN region (northwestern Nevada and northeastern California), producing fault maps that help find unknown geothermal resources and critical mineral deposits.

## What I built

- A U-Net segmentation model that turns stacked survey rasters (airborne magnetics, lidar terrain and Sentinel-2 optical bands) into a fault map of the whole survey area
- A local evaluation setup that reproduces the competition's distance-weighted Tversky index (DTI), with spatial validation splits, so model changes could be judged before using the one leaderboard upload allowed per day
- An end-to-end pipeline, from raw tiles to training, model blending, post-processing and a submission-ready fault map, with every run logged and comparable
- An AI-agent-assisted workflow (Claude Code) for running experiments, logging results and tracking the leaderboard

## How it is scored

Submissions are scored twice: first against a private, expert-labeled test set of newly mapped faults, then again against an expanded set built from expert review of all the submitted fault maps. The public leaderboard shows the first score; the final ranking comes after the expert review, which is why the result is still pending.

## Why it matters

Many faults that control where hot water and minerals rise toward the surface are still unmapped. Mapping them by hand from field work is slow, so a model that finds likely faults across a whole region from survey data can point geologists to the most promising areas for geothermal energy and critical minerals far faster.
