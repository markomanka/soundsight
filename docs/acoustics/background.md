# The physics behind the engine

A short account, for readers who are not acousticians, of the wave physics that
SoundSight relies on, and of where a textbook account stops and the engine's own
literature takes over. Each claim points to a section of P1, Howard Georgi's
undergraduate text *The Physics of Waves*, or to the identifiers of
[docs/research/literature.md](../research/literature.md). Page numbers refer to the
version of P1 dated 2007-06-10; the printed edition of 1993 may differ.

P1 is cited, not reproduced: its text and figures remain under the publisher's
copyright. Plain-text conversions of it scramble the equations, so a formula taken from
it should be checked against the page.

## 1. Sound is a small pressure wave

Air pushed by a piston, or by a tongue click, is compressed and pushes back; the excess
pressure is proportional to the compression, and the wave travels at a speed set by the
air's pressure and density (P1, section 7.3, p. 160). The code uses 343 m/s, the value
for air at about 20 degrees Celsius (`acoustics/reference/analytic.py`).

## 2. Linearity: why an echo can be computed once and reused

The waves we deal with are small, so they obey linear equations: two waves add without
disturbing each other, and doubling the source doubles the wave (P1, section 1.2, p. 5).
The scene does not change while a click travels, so the physics is the same whenever the
click is made: time translation invariance (P1, section 1.3, p. 9).

Together these mean that a scene is fully described by its *impulse response*, the echo
of an infinitely short click. The echo of any real click is the click convolved with
that response (convolution: P1, section 13.5, p. 393). This is what the renderer does
(`exercise/render.py`), and why an echo can be computed once per object and reused for
every click, as the echo cache of EXP-0006 does.

## 3. Short clicks are broadband

A signal and its spectrum are two descriptions of the same thing, linked by the Fourier
transform. Their spreads limit each other: the product of a signal's duration and its
bandwidth cannot fall below a fixed bound (P1, section 10.3, p. 232). A click lasting a
few milliseconds (B1) therefore spreads over a wide band of frequencies. That matters
because a small object echoes different frequencies differently (section 6 below): a
broadband click carries information about size that a pure tone would not.

## 4. Why a hard object reflects nearly everything

At a boundary between two media, how much of a wave is reflected depends on the mismatch
of their impedances; with equal impedances there is no reflection at all (P1, sections
8.2 and 9.1, pp. 175 and 202-204, derived for strings). The same algebra applies to sound
at normal incidence, with the acoustic impedance of each medium. Wood, glass and concrete
have impedances thousands of times that of air, so they reflect nearly all the sound
that reaches them. This is why the engine models objects as rigid; absorbing surfaces are
a later increment ([engine](engine.md)).

## 5. Distance: one over r

Sound from a small source spreads over spheres, so its amplitude falls as 1/r and its
intensity as 1/r squared (P1, section 11.8, p. 314). The engine's point source radiates in
the same way ([validation](validation.md)).

The following two consequences are ours, not P1's. A small object is reached by a wave
already weakened by 1/d and sends back a wave that weakens again by 1/d, so its echo
falls by about 12 dB each time the distance doubles. A large flat wall acts as a mirror:
the echo seems to come from an image of the mouth at distance 2d, and falls by only 6 dB
per doubling. Objects in between follow neither rule, which is the next section.

## 6. Near field and far field: where the training targets sit

Whether an object looks small or large to a wave depends on its size, the wavelength and
the distance. P1 states the dividing line: an observer is in the far field of an opening
of size L, where only its position and overall shape matter, when the distance greatly
exceeds k L squared, with k = 2 pi / wavelength; closer than that, in the near field, the
details count (P1, section 13.3, pp. 378 and 382, "up to factors of pi"; near-field
diffraction, section 13.4.2, p. 384).

At 3 kHz, k is about 55 per metre. For the size-discrimination discs of A3 this gives:

- 5.1 cm disc: k L squared about 0.14 m, so at 33 to 99 cm it is close to the far field;
- 25.4 cm disc: k L squared about 3.5 m, so at the same distances it is deep in the near
  field.

The canonical task therefore spans the transition, which is why neither the mirror rule
nor the small-object rule of section 5 is enough, and why [decision 2](../decisions/0002-acoustic-engine.md)
frames the same fact through the first Fresnel zone.

Within the near field, contributions from successive rings of a surface (Fresnel zones)
alternately add and cancel. P1 shows the constructive use of this in zone plates, which
block alternate zones to focus a wave (P1, section 13.9, pp. 413-416). For echoes it
means a disc covering about one zone can return more than a wall: EXP-0003 measured the
25.4 cm disc at 33 cm as 6.6 dB louder than a wall with the wave solver, and the
[quality gates](../quality/quality-gates.md) record why "an object never echoes more than
a wall" is false.

## 7. Where the textbook stops

P1 treats diffraction by openings in an infinite screen, the classical optics setting,
and says so (P1, section 13.2.2, p. 374). That account gives the scales above but not
the echo amplitude of a finite rigid object one to ten wavelengths across, which is what
our targets are. For that the engine uses:

- edge diffraction in the Biot-Tolstoy-Medwin formulation, exact for a rigid wedge (H1),
  validated for room acoustics and audible outside shadow zones (H2);
- diffraction of all orders from plates and polyhedra (H3), increment 2 of the engine;
- a wave solver as independent referee ([validation](validation.md)).

P1 does not cover decibels, absorption, room reverberation (see D3 and D5) or hearing
(the A, B, C and F sections of the register). It is the background against which the
engine's choices can be read, not evidence that the engine is right; that evidence is
the validation suite and the experiments in [docs/experiments](../experiments/README.md).
