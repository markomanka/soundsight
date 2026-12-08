# EXP-0007: how fine must a waypoint's orientation grid be?

Status: **draft for review, 2026-12-08. Not yet pre-registered.** Comments from Henrik
(Aarhus University) are taken in before the protocol is frozen; nothing here has been
computed. Decision record 0003 describes the paradigm this serves.

## Question

At a waypoint the head turns freely, but a bank holds responses only at fixed
orientations. How coarse can the orientation grid be, and how must neighbouring
responses be interpolated, before the interpolated echo departs from the true one by
more than the accuracy SoundSight already requires of exercise audio?

## Why

In echolocation the mouth and both ears turn with the head, so each echo's delay
changes with orientation. Crossfading two responses whose echoes arrive at different
times gives two weaker echoes rather than one in between. A 5 degree yaw moves an ear
about 8 mm; at 4 kHz a wavelength is about 86 mm. Whether that matters, and at what
step, is the question.

## Candidates (interpolation methods)

| ID | Method |
| --- | --- |
| I1 | Linear crossfade of the two neighbouring impulse responses, sample by sample |
| I2 | Time-aligned crossfade: shift each neighbour so its strongest arrival lands where geometry predicts it at the target orientation, crossfade, then keep the predicted delay |

## Workload

**Simulated banks first.** The engine with a head reduced to three points that turn
together about the head's centre: mouth 9 cm forward, ears 7.5 cm to either side. No
head shadow and an omnidirectional mouth in this step (B1 reports a beam roughly
constant within a 60 degree cone, close to the yaw range here). First-order diffraction,
which places every arrival at its correct delay; delays, not higher-order spectra, are
what interpolation can get wrong.

Targets, matching the pilot recording day: a 1 x 1 m panel at 1.0 m; discs of 25.4 cm
and 9.0 cm at 66 cm; all facing the head at 0 degrees. Yaw from -60 to +60 degrees.

**Measured banks second**, from the pilot day, with the same metric and thresholds;
the measured grid's finest step bounds what can be tested there.

## Reference and metric

Reference: the response computed directly at each test orientation. Test orientations:
the midpoints between grid points, where interpolation is worst, for grid steps of 1, 2,
5, 10 and 15 degrees. Metric: the click-weighted spectral error of EXP-0005's M1,
evaluated per ear with the synthetic and the 2016 recorded click; a step passes if the
worst midpoint over the yaw range, both ears, both clicks and all targets is at most
**-25 dB**, the threshold every exercise renderer already meets.

## Decision rule

The coarsest step that passes, for each method. If both pass at the same step, I1 is
preferred for simplicity; if neither passes at 1 degree, the bank needs the second
architecture of decision record 0003, recorded as the next problem.

## Predictions

To be recorded when the protocol is frozen, before any computation.

## Open points for review

- Is -25 dB the right criterion for interpolation, or should audibility thresholds for
  echo changes under head motion be used instead?
- Should pitch be in the first simulated workload, or yaw only, as in the pilot?
- Head geometry: are 9 cm and 7.5 cm reasonable, or should the lab's head simulator be
  measured and used?
