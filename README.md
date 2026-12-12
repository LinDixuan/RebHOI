<h1 align="center">Reconstructing Bimanual Hand-Object Interaction from Monocular Video</h1>

<p align="center">
  <a href="https://lindixuan.github.io/RebHOI.github.io/"><strong>RebHOI Project Page</strong></a>
</p>

![Bimanual reconstructions of a BBQ sauce bottle and a coffee pot in their surrounding 3D scenes, with input video frames below.](assets/hot3d-teaser.png)

## Abstract

Reconstructing hand-object interactions together with their surrounding scene from monocular RGB videos is challenging when both hands participate, the camera moves, and objects are repeatedly grasped and released. We present a broadly applicable pipeline that recovers scene geometry, hand motion, and object shape and motion in a common coordinate frame. It supports bimanual manipulation and multiple interaction episodes within a single video without manual temporal segmentation or reinitialization. The pipeline combines pretrained visual priors with temporal tracking and contact-aware refinement, using per-hand contact states and camera estimates to maintain consistent hand-object interactions and alignment with the reconstructed scene. Within this pipeline, we strengthen 3D object pose tracking with 2D tracking priors: tracked image points are associated with the reconstructed object surface to guide pose estimation and geometric refinement, improving stability under rapid object motion. Experiments on selected HOT3D and HO3D clips show improved object pose accuracy and image alignment over the evaluated pose-tracking baselines.

## Pipeline

![The reconstruction pipeline estimates scene geometry, tracks hand and object motion, and refines the reconstruction using depth and contact constraints.](assets/main-pipeline.png)
