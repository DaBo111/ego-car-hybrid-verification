# Ego Car: a Verified Car-Following Controller (KeYmaera X)

A hybrid systems verification project. I designed a controller for an **ego car following a lead car**, modelled the system as a hybrid automaton, and proved in **KeYmaera X** (differential dynamic logic) that it is safe:
- the ego car never hits the lead car
- its speed always stays between 0 and v_max

In KeYmaera X terms, the postcondition is `0 <= ve & ve <= vmax & xl - xe > 0`.

This was my course project for **CSC_52070_EP** (hybrid systems verification) at École Polytechnique (2026).

📄 [Report ("Project: A funny car")](Hybrid_verification_Project.pdf) · 🖥️ [Slides](Presentation.pdf) · 🗺️ [Automaton diagram](ego-car-automaton.png)

![Hybrid automaton of the final model](ego-car-automaton.png)

## Model

- **Distances:** a safety margin d_safe > 0 defines two distances.
  - The braking distance: d_brake = v_max² / (2·b_comf) + τ·v_max + d_safe
  - The following distance: d_follow = d_brake + τ·v_max
- **Lead car:** picks any acceleration in [−b_max, a_max], and its speed stays in [0, v_max], so it never reverses. Nothing else is assumed about it. The distances are computed as if it were an obstacle that suddenly stops, which only makes the controller safer.
- **Ego car:** 8 modes, grouped by what the car is doing: holding its speed, braking, or accelerating.
  - The "reacting" modes run a timer of less than τ, which models the reaction time before a new acceleration takes effect.
  - The car always brakes at the comfortable rate b_comf.
  - It accelerates at a rate computed so that it stays under v_max.
- **Initial state:** cruising at v_max, more than d_follow behind the lead car, with 2·v_max ≥ b_comf·τ.

## Proof

`41_03062026.kyx` was exported from KeYmaera X 5.1.2. It contains the model, the safety theorem and its proof tactic. The proof uses a loop invariant with one case per mode. For each mode's continuous dynamics, it applies differential cuts and then differential weakening, and closes the remaining goals with quantifier elimination.

To check it, open the file in KeYmaera X and run the attached tactic. If KeYmaera X reports a syntax error when loading, open the model for editing and save it again.

**Known simplification:** as the report notes, the computed acceleration is not capped at a_max. Capping it with min((v_max − v_e)/τ, a_max) would only make the car accelerate less, so the proof should carry over.

## Files

- `41_03062026.kyx`: model, theorem and proof
- `Hybrid_verification_Project.pdf`: report
- `Presentation.pdf`: slides
- `egoCarSafety_fin.drawio`: the automaton, editable with [draw.io](https://www.drawio.com/)
- `ego-car-automaton.png`: the same automaton as an image
