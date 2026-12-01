# p4_1_adv — TODO to complete the model

`p4_1_adv` is a copy of `p4_1` with one whole-aircraft `AdvancedLiftDrag` plugin, filled from
`P4_1_AVL_results.xlsx`. Launch it with `make px4_sitl gz_p4_1_adv` (airframe `6007_gz_p4_1_adv`).
The goal is to make the sim behave like the real P4.1, starting with hover.

**Status (2026-12-01):** in SITL it hovers and transitions, and it loiters steadily in fixed-wing.
The control-surface mixing and the fixed-wing / transition params in 6007 match the real P4.1
(`PX4_Parameters/p4_1_physical_px4_v1.16/p4_1.params`). Mass, inertia and geometry are still P2 values.

## 1. Measure on the aircraft

Measure ready to fly, with the battery it flies with in its normal position.
Distances are front-to-back along the fuselage centreline, not straight-line.

- [ ] **Weight** (model: 3.7 kg, from P2)
- [ ] **CG distance from the nose tip.** Balance the aircraft on two fingertips under the wings. A rough side-to-side CG is a bonus: hover data suggests about 3 cm right of centre.
- [ ] **Front lift motor shafts' distance from the nose tip** (0 if level with the nose). The model has the nose about 15 cm ahead of them.
- [ ] **Spin direction of each of the 6 lift props** (CW / CCW seen from above). The real `CA_ROTORx_KM` signs differ from the sim on rotors 0/1/3/5, and the team has flagged R2/R4 as unsure.

## 2. From the team

- [ ] **A proper hover log:** 1–2 min of steady hover at 3–5 m in calm wind, a few roll / pitch / yaw stick inputs, and `battery_status` logged. log_261 (14 Nov) has only two 17 s hovers at ≤ 0.35 m in wind.
- [ ] **From Prince (AVL):**
  - Profile drag (CD0) and stall data.
  - Ideally a run with separate left and right controls for each surface. That replaces the estimated main-wing pitch and canard roll terms.

## 3. Nice to have

- [ ] Thrust-stand data or the T-Motor datasheet for AT2814 KV1050 + APC 11x4.5MRP on 4S, to set the motor constant and max RPM.
- [ ] Inertia from CAD, if a CAD model exists.

## What gets updated with it

| Input | Updates |
|---|---|
| Weight, CG, motor-to-nose distance | `<mass>` and inertial `<pose>` in `model.sdf`; AdvancedLiftDrag `<cp>` (currently estimated `0.44 0 -0.05`) |
| Prop spin directions | `turningDirection` of the rotors in `model.sdf`; `CA_ROTORx_KM` in 6007 |
| After 1 is done | Copy the real hover gains (`MC_*`, `MPC_*`) and servo trims into 6007 |
| Hover log | Fit `motorConstant`, `timeConstantUp/Down`, `momentConstant` (and inertia without CAD) until the sim hover matches the log |
| AVL CD0 / stall / separate controls | Replace the `TODO` placeholders in the AdvancedLiftDrag block |

## Known facts to keep in mind

- **Hover (log_261):**
  - Real hover thrust is about 0.53–0.58; the sim is about 0.54.
  - The CG estimated from motor balance is within a few cm of the model's CG relative to the rotors.
- **Open question:** relative to the wing, the model's CG is about 10 cm ahead of AVL's assumed CG (0.82 m from the nose). Either the real P4.1 is very nose-heavy in fixed-wing, or the model's nose-to-rotor geometry (from P2 meshes) is off. The measurements in section 1 settle it.
- **Don't copy the hardware elevon pitch-sign fix** (`CA_SV_CS2/3_TRQ_P = -0.5`, snapshot from 14 Nov) into the sim. It corrects the real aircraft's servo wiring, and the sim's sign (+0.5) is verified correct in SITL.
- **Use the AVL columns** of the spreadsheet, not its "Gazebo value" column. AdvancedLiftDrag expects AVL conventions and control derivatives per degree.
