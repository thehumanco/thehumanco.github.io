---
title: RoboWrist-1k
date: December 2026
order: 6
author: GSI Team
description: Egocentric robot data from the head and both wrists: 1,000 hours of real work on one synchronized timeline
unrelease: false
---

<video class="launch" controls autoplay muted loop playsinline preload="auto" poster="/blogs/robowrist-1k/teaser.jpg">
  <source src="/blogs/robowrist-1k/teaser.mp4" type="video/mp4">
</video>

<p class="paper-link"><a href="/blogs/robowrist-1k/robowrist_1k_synchronized_egocentric_and_wrist_capture_for_robot_learning.pdf">Read the technical report (PDF)</a><span class="sep"> · </span><a href="https://robowrist1k.com">Access the dataset</a></p>

Robot policies rarely see the world from a head. Many of them grasp and use tools by watching a camera on the wrist, because precise grasping and tool use depend on the local geometry around the end effector. A head camera shows which parts are on the workbench and how an operation fits into the task, but at the point of contact, fine-grained manipulation is often hidden behind the hands themselves. Egocentric human data that adds a view from each wrist comes much closer to what a robot policy actually sees.

Today we are releasing **RoboWrist-1k**: 1,000 hours of occupational work across 93,143 episodes, recorded with [RoboCap](/blogs/the-robocap-for-robot-learning) and RoboWrist, a pair of wireless wrist cameras synchronized to it. Every episode pairs six head views with two wrist views on one timeline, and carries the metric head and hand poses, two tiers of language, and three-level taxonomy of [RoboCap-10k](/blogs/robocap-10k), so the two datasets can be combined and compared.

## The RoboWrist

RoboWrist is a visual-inertial unit strapped to each forearm near the wrist, with its camera directed toward the hand. Each unit records wide-angle fisheye video, a 6-axis IMU, and a 3-axis magnetometer. The units are untethered, so both hands stay free to handle existing tools, unencumbered by any wiring.

<figure class="figures">
  <img src="/blogs/robowrist-1k/02_rig.jpg" alt="A person wearing the RoboCap and two RoboWrists, and a close view of both wrist housings">
  <figcaption>The worn rig. Left: the RoboCap and wrist straps worn together. Right: a close view of both wrist housings.</figcaption>
  <div class="figure-table">
    <table>
      <thead>
        <tr><th>Sensor (per wrist)</th><th>Specification</th></tr>
      </thead>
      <tbody>
        <tr><td>Camera</td><td>1920×1080 at 30 Hz, H.265 at ≈4 Mbps</td></tr>
        <tr><td>Optics</td><td>Fisheye, f = 590 px, 150° × 97°</td></tr>
        <tr><td>IMU</td><td>6-axis, 200 Hz</td></tr>
        <tr><td>Magnetometer</td><td>3-axis, about 100 Hz</td></tr>
        <tr><td>Clock</td><td>Wireless sync to the RoboCap, Kalman-filtered</td></tr>
      </tbody>
    </table>
  </div>
  <figcaption>The RoboWrist sensor suite. One unit is worn on each wrist.</figcaption>
</figure>

The head view keeps the whole workspace and both arms in frame. The wrist views follow each hand into the work, rotating with the wearer's grip and seeing contact the head camera cannot.

<figure class="figures">
  <img src="/blogs/robowrist-1k/03_views.jpg" alt="Matched head and wrist stills from three workplaces">
  <figcaption>Matched head and wrist views. Each row shows the left-front head camera, the left wrist, and the right wrist at one moment: motorcycle carburetor work, transferring fried food to a red container, and binding dried palm thatch outdoors.</figcaption>
</figure>

## Synchronized egocentric and wrist capture

The six head cameras share one exposure trigger, so their frames are simultaneous by construction. The wrist units cannot share a wire, so each synchronizes to the RoboCap over Wi-Fi and continuously corrects for clock drift throughout a recording. Wrist video and inertial samples use the RoboCap's time base, so they line up with head frames, pose samples, and caption intervals by timestamp alone. On the bench, across five runs with one RoboCap and one RoboWrist, the estimated clock offset stayed within 0.54 ms of its drift trend at the median, and 0.76 ms in the worst run.

We checked that alignment against the motion itself. Across 300 wrist streams from distinct sessions across the fleet, the median lag between wrist gyroscope motion and hand motion tracked from the head cameras was 18 ms, with 5th and 95th percentiles of −7 and +43 ms. That measures agreement between the motion signals, so it also includes the palm moving relative to the forearm and effects of hand tracking, not only clock error.

People also put things on the wrong way round. Operators occasionally wear the wrist cameras on the opposite arms, so we compare the 3D angular velocity measured by each wrist gyroscope with that of each hand tracked from the head cameras, and a single statistic over both wrists decides between the labelled and the swapped assignment. Its distribution is strongly bimodal, so the decision is unambiguous for nearly all recordings; reversed recordings have their streams swapped, and the few the test cannot decide are excluded.

## Online calibration using proximal VIO

Every RoboWrist is factory calibrated against an AprilGrid target for its lens, camera–IMU transform, and IMU intrinsics. As with the RoboCap, that is where calibration starts. In the field, every unit is calibrated online from its own recordings. On the windows with the most rotation, the gyroscope predicts how the camera turned between frames, and tracked features must agree with that rotation under the epipolar constraint; this solves each unit's lens and camera–IMU rotation, while its focal length comes from a video-only bundle adjustment over the unit's recordings. A second fit estimates the camera–IMU time offset of every recording, checked for agreement across windows and against held-out residuals; where the windows do not agree, the recording takes its unit's typical offset.

Every unit has its own intrinsics and every released recording a calibrated offset. The head cameras keep RoboCap's online calibration: every released segment passes the six-camera gate, with per-device median held-out Sampson errors of 0.68 px on the front pair, 0.53 px on the eye pair, and 0.93 px on the lateral cameras, in line with RoboCap-10k.

## A diverse taxonomy of fine-grained manipulation

Every episode is real work, recorded in small businesses, workshops, and homes in Malaysia, Indonesia, and the Philippines: sewing, preparing food, servicing engines, cutting hair. RoboWrist-1k spans 4,801 sessions and 11,316 recordings on 54 devices. An episode is a contiguous run of at least 10 s within an interval of up to 300 s of one activity, with a median of 24 s, and each is kept only if every frame has all eight camera frames, a valid head pose, and both hands, both wrist cameras are worn and live, both wrist units are calibrated and assigned a side, and it passes the calibration, trajectory, and caption checks.

Rather than invent a new taxonomy, each episode is assigned to the nearest of the 2,000 RoboCap-10k tasks by caption embedding, with its type and family following from the hierarchy. Captions match their assigned task closely, with a median similarity of 0.835, so no new tasks are needed. The release covers 18 families, 183 task types, and 1,225 tasks, led by manual crafting and machine sewing.

<figure class="figures">
  <img src="/blogs/robowrist-1k/04_taxonomy.jpg" alt="Share of hours per task family, and the cumulative share of hours over 1,225 tasks">
  <figcaption>RoboWrist-1k taxonomy. Left: share of hours per task family, with its number of task types and tasks. Right: the 1,225 tasks ranked by hours, as a cumulative share of footage; the dotted line marks the last task with at least one hour.</figcaption>
  <img src="/blogs/robowrist-1k/05_lengths.jpg" alt="Distribution of episode lengths" style="width: 50%; margin-inline: auto">
  <figcaption>Episode lengths in 10 s bins.</figcaption>
</figure>

RoboWrist-1k carries the RoboCap-10k labels unchanged in format. Head trajectories come from Grounded API's multi-camera visual-inertial SLAM in a metric, gravity-aligned frame, refined offline with a keyframe bundle adjustment over the recording. A feed-forward multi-view tracker predicts one MANO pose per hand from the calibrated front and eye cameras, with 21 keypoints per hand placed in the world frame by the head pose. For RoboWrist-1k, hand poses are re-estimated on every frame with our latest tracker and smoothed with a zero-phase One Euro filter.

<figure class="figures">
  <img src="/blogs/robowrist-1k/06_hands.jpg" alt="Estimated hand meshes rendered over head-camera frames">
  <figcaption>Hand pose estimates rendered over the left-front head view (blue: left hand, magenta: right hand).</figcaption>
</figure>

Captions follow the same two tiers: one sparse caption per episode, and dense units that split it into consecutive intervals. They are generated from keyframes of the head view, and a second model pass audits and corrects each caption against the same frames.

<figure class="figures">
  <div class="figure-table">
    <table>
      <thead>
        <tr><th>Tier</th><th>Span</th><th>Caption</th></tr>
      </thead>
      <tbody>
        <tr><td>Sparse</td><td>0–60 s</td><td style="white-space: normal">Arranges fabric pieces, aligns them, and stitches round patterned pieces together on a sewing machine.</td></tr>
        <tr><td>Dense</td><td>0–9 s</td><td style="white-space: normal">Reaches for fabric pieces and prepares them on the sewing table.</td></tr>
        <tr><td>Dense</td><td>9–19 s</td><td style="white-space: normal">Folds and aligns fabric pieces together by hand.</td></tr>
        <tr><td>Dense</td><td>19–29 s</td><td style="white-space: normal">Guides the pieces under the sewing machine foot to sew.</td></tr>
        <tr><td>Dense</td><td>29–41 s</td><td style="white-space: normal">Aligns fabric strips and feeds the circular assembly through the machine.</td></tr>
        <tr><td>Dense</td><td>41–60 s</td><td style="white-space: normal">Keeps sewing pieces around the edge of the circular fabric mat.</td></tr>
      </tbody>
    </table>
  </div>
  <figcaption>The two caption tiers on one released episode, from machine sewing and stitching.</figcaption>
</figure>

## Ready to train

The release uses the LeRobot v3 format at 30 Hz on the head-camera timeline. Because every frame is complete, each one carries all eight 1920×1080 video features, the head pose, and for each hand 21 keypoints, MANO joint rotations, translation, and shape. Each wrist frame is placed in the nearest head-camera slot, nominally within 17 ms. A continuous-stream recording in Rerun's format is available on request. Every participant gave informed consent to being recorded and to the release of the recordings, including their faces. Like RoboCap-10k, RoboWrist-1k is released under the Creative Commons Attribution 4.0 International license (CC BY 4.0).

Wrist camera trajectories are not part of this release. Monocular visual-inertial estimation on a wrist, where the hand and the held object fill much of the view, is left to future work; anchoring the wrist camera to the hand tracked from the head cameras is one direction we are exploring. Until then, RoboWrist-1k offers what no head-only dataset can: direct, paired observations for studying how the head and wrist views complement one another, and for learning to predict one from the other.
