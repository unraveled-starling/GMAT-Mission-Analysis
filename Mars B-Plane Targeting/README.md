# Interplanetary Trajectory Design and Mars B-Plane Targeting

**Software:** NASA General Mission Analysis Tool (GMAT)  
**Status:** Completed — December 2026

## Overview

Simulation of the MAVEN spacecraft's interplanetary trajectory from Earth to Mars, including trajectory correction, B-plane targeting and Mars orbit insertion.

## Methodology

- Propagated the spacecraft trajectory from Earth departure to Mars arrival.
- Implemented B-plane targeting using a differential corrector and a three-component trajectory correction manoeuvre.
- Targeted Mars periapsis conditions and implemented an impulsive Mars orbit insertion manoeuvre.
- Used sequential targeting to achieve the desired capture orbit.

## Results

The simulation converged to the following conditions:

- B·T ≈ 0 km
- B·R ≈ −7,000 km
- Mars capture radius ≈ 12,000 km
- Mars orbit insertion ΔV ≈ 1.6035 km/s

## Files

- GMAT mission script
- Trajectory visualisations
- Targeting and convergence outputs

## Reference

Based on NASA GMAT — Tutorial 8: Mars B-Plane Targeting.
