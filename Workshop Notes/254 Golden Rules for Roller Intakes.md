Remember these Golden Rules for roller intakes:

1. Surface speed of roller at least 2 * robot max speed

- If driving towards an object at max speed, you still need to be able to have net positive intaking speed
- The 2* or more is needed because with a single top roller, the object will be rolling, so middle of object has speed V getting pushed, 0 at carpet (assuming in worst case no slip condition) and 2*V at top of object
- Surface speed = motor free speed RPM * 80% (efficiency) * gear ratio * roller circumference (length units) * conversion factors for units

1. Maximize grippiness (contract friction) through all methods to maximize energy transfer, and thus intake speed and reliability

- Friction = Coefficient of Friction * Normal Force between objects
- Find the most grippy pair of materials, such as rubbers or fancy grippy tapes, to increase coefficient of friction
- Have enough normal force to lift object against gravity and pull in quickly
- Normal force needs to be generated between roller-object-ground, roller-object-bumper, or roller-object-something
- If object is rigid (examples: 2019 hatches, 2018 cubes, 2017 whiffle balls) you need compliance/compression either in the mechanism (pivoting point allow floating wheel/roller and springs/pneumatic-pressure generates squeeze force) or in the wheels/rollers (flex wheels, thick rubber surfaces).
- If object is compliant (examples: most balls, 2023 cubes/cones) then you can have a rigid roller and instead compress the object
- Don't have too much normal force because it increases resistance/drag which can slow system down and make it drawing more power, this is why maximizing grippiness through material selection is optimal

3. Maximize intake area to simplify driver/autonomous skill required

- Ideally intake is as wide as entire robot, which usually means its better to pull object over bumper and then center/serialize inside robot
- Also means intake has to deploy outside bumper perimeter which leads to point 4

4. Build robust intakes

- Use 1/4" polycarbonate plates for good mix of stiffness and toughness (bend then spring back without cracking)
- Big plates with plenty of material around holes. Ideally small holes, that's why the dead axle roller design is so good, you only have a bolt hole in the plate
- Have spares and design-for and practice quickly repairing

5. Use sensors

- Hall effect sensors to zero motor driven deploy
- Beam-break sensor (ex. retroreflective laser) to know that object is in robot and automatically trigger intake to stow, elevator to move, etc.
- Color sensor to detect multicolored game objects (ex. 2022 balls)