# p4_1_adv: TODO

## Measure on the aircraft
Ready to fly, with its flight battery fitted.
- [ ] Total weight
- [ ] CG distance from the nose tip, front to back
- [ ] Front motor shafts' distance from the nose tip, front to back

## From CAD (if a P4.1 model exists)
- [ ] Mass, CG and inertia tensor about the CG
- [ ] Battery, motors, ESCs, servos and electronics included as blocks with their weighed masses
- [ ] Checked against the measured weight and CG

## From flight tests
- [ ] Hover log: 1–2 min at 3–5 m, calm wind, a few stick inputs, battery voltage logged

## From AVL (Prince)
- [ ] Profile drag (CD0) for the whole aircraft. The AVL sheet has none (inviscid, CDvis = 0), so `model.sdf` uses a 0.04 placeholder and the sim overspeeds to ~38 m/s in transition.
  - Source: XFOIL/XFLR5 airfoil drag plus fuselage, booms and stopped props, or CFD / a handbook estimate.
  - It must be referenced to S = 0.314 m²; scale it if not.
  - Fallback: tune CD0 until the sim's airspeed at the end of the transition matches a real log.
- [ ] Stall data
- [ ] Ideally: a run with separate left and right controls for each surface

## Nice to have
- [ ] Motor and prop thrust data (thrust stand or T-Motor datasheet)

## Done
- [x] Rotor numbering, spin directions and 5° motor tilts from `p4_1.params` (PX4_Parameters 5032d52)

## Then update the model
- [ ] Mass, CG and inertia in `model.sdf` (`<inertial>` of `base_link`)
- [ ] Aero reference point (`<cp>`)
- [ ] Real hover gains and servo trims in airframe `6007_gz_p4_1_adv`
- [ ] Tune the motor values until the sim hover matches the log
