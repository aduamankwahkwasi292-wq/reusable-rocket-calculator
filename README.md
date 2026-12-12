# Reusable rocket sizing calculator

An interactive calculator and 3D model for a fully reusable two-stage rocket, designed by Kwasi Kwakye Adu-Amankwah (Mrwhocancreate).

**Open it: https://aduamankwahkwasi292-wq.github.io/reusable-rocket-calculator/**

![The orbiter riding on the booster's back, landing gear extended](preview.png)

Both stages are half-round steel hulls with nearly flat bellies. The smaller one, the orbiter, rides on the booster's back. Each stage falls belly-first, stays level, brakes on engines set into its sides, and lands on wheels.

Change the engines, weights, shape or landing gear and the page works out:

- payload to orbit
- balance during the fall and landing
- heating on the way back
- hull strength
- landing burn, wheel loads and how far it can lean

Everything is in `index.html`. It needs an internet connection to load the 3D library (three.js) and fonts. The results are first-order estimates, not a detailed design.
