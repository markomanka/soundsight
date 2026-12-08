# 3. Interactive training at waypoints, from banks of precomputed or recorded responses

Date: 2026-12-08. Status: **proposed**, for review by Henrik (Aarhus University), who
proposed the paradigm, before it is accepted.

Literature: A3, A4, B1, C3, E4, F1 (see [docs/research/literature.md](../research/literature.md)).
Experiments: EXP-0004, EXP-0005, EXP-0006 (evidence on accuracy and cost), EXP-0007
(draft: how fine the orientation grid must be).

## Context

Stage S3 of the roadmap needs interactive listening: the trainee turns their head and the
echoes change accordingly. The 2016 demonstrator aimed at free navigation of a 3D world,
like a game, with echoes computed in real time.

Three things argue against that. First, accuracy: first-order diffraction, cheap enough
for real time, fails a spectral accuracy of -25 dB in 33 of 36 trials of the
size-discrimination task, while diffraction of all orders passes everywhere but costs
seconds to minutes per response (EXP-0004, EXP-0005). Second, what worked was
precomputing once and rendering cheaply: a per-disc cache renders any trial, with any
click, in about 50 ms (EXP-0006). Third, Henrik's experience with the 2016 trainer: no
real-time approximation was accurate enough, and a fairly accurate model of the head is
needed, which the engine does not yet have.

## Decision

Interactive training happens at **waypoints**: fixed positions in a scene, each a
challenge like those of the training study (A3), such as locating a door opening or
telling which directions are blocked within a few metres. At a waypoint the trainee's
head turns freely in yaw, pitch and roll; between waypoints there is no continuous
movement.

For each waypoint a **bank** holds binaural responses, from a click at the mouth to the
two ears, at a grid of head orientations. Banks are computed by the engine or recorded
with a head-and-torso simulator in a real room; the player does not know which. In real
time the player only interpolates between neighbouring orientations and convolves a
triggered click, synthetic or the trainee's own. Echo delays are inside the responses, so
latency in the chain delays click and echo together and changes no cue (as S3 already
required). Head tracking comes from whatever the co-designers use: a VR headset,
head-tracking glasses or headphones.

Virtual navigation of this kind, pre-rendered over headphones, is sensitive to expertise
and to training (A4); head movement measurably improves echo-acoustic orientation (C3),
which is why rotation stays free at each waypoint.

## The point that sets this apart from ordinary auralization

In ordinary binaural rendering the source is fixed in the room and only the listener's
head turns. In echolocation the emitter, the mouth with its forward beam (B1), turns with
the head. A rotation changes both what the click illuminates and how the ears receive
the echo, so a bank is indexed by head orientation as a whole, and echo delays shift
from one orientation to the next. Crossfading neighbouring responses then risks doubled
or smeared echoes; whether a grid of practical size avoids that, and which interpolation
does, is measured, not assumed (EXP-0007).

## Alternatives considered

- **Free navigation with real-time echoes.** Rejected for training, for the reasons in
  Context. It may return for exploration once accuracy and cost allow.
- **Separating room and head.** Store the scene's response by emission and reception
  direction, then apply the mouth's directivity and the ears' transfer functions in real
  time. Head rotation becomes cheap and personal HRTFs (F1, exchanged as SOFA, E4)
  become possible. Deferred: harder to compute and much harder to measure; it can be
  adopted later without changing the player's interface.
- **Per-arrival binauralization from the engine.** The engine already represents an echo
  as arrivals with known geometry; giving each a direction and an HRTF would let delays
  and directions be interpolated instead of waveforms. A candidate for EXP-0007's
  successors, for simulated banks only.

## Consequences

- EXP-0007 decides the grid spacing and interpolation, first on simulated banks, then on
  measured ones from a pilot recording day at Aarhus University's audio lab.
- The same recordings give the first comparison of the engine with measured echoes.
- The engine needs a head: mouth and ears as separate points first, then head shadow.
- The roadmap's S3 is rewritten in these terms; EXP-0001 (the stack for the real-time
  player) is revisited when a first target device is chosen.
