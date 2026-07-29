https://teamrembrandts.com/robots-of-team-rembrandts/resurrection-revival/
https://www.youtube.com/watch?v=z4yHvNvreMU

## Main Notes
- Rembrandt's is a travel heavy team and they decided that each part of their robot needed to be able to be packed up into carry on/suitcases
	- Influence a lot of maintenance and form factor choices
- Rembrandt's heavily uses laser cut sheet metal from a sponsor
	- Thin material that has lots of strengths using bends (flanges did a lot of heavy lifting)
- This was 2022 so pneumatics were used pretty heavily
- Sensors were placed on almost all mechanisms for absolute position and to counter backlash

### Drivebase
- Inverted PDP for easy access and inspection
	- roboRIO is mounted on top
- Drivebase uses a tank drive intake

## Intake
![[Pasted image 20251115214828.png]]
- Initially used custom Helical TPU wheels
- Switched to using Mechanum Wheels for centering
- 4 bar linkage using polycarbonate arms
- Driven using pneumatics for easy control (2 position mechanisms are classic pneumatics control problem)
- **Very Simple Design**
	- Focus on easy disassembly and reassembly
	- Mounts using only 4 bolts for maintenance friendly assembly
	- Uses belts in the middle with a simple wheel and axel setup
- 4 Bar nicely avoids bumpers with pneumatic cylinder
	- Deploy on retract to maximize rigidity while most vulnerable

## Shooter
![[Pasted image 20251115220327.png]]
- Shaped curve to maximize contact time with shooter wheel
	- Increases performance and repeatability
- Designed using large sheet metal plates
	- Makes it difficult to change stuff
	- Very lightweight
- Driven with 2x NEO motors
- Total of 26 wheels
- NEO 550 with rack and pinion for adjustable hood
	- utilized ultra planetary for high gear ratio
- Lots of recorded test footage with measured data
	- Trying to achieve the laser beam shot that achieves the most consistency
	- Pattern for Rembrandts - a focus on utilizing lots of data
- Carbon fiber structural rods with 3DP clamps for mounting
	- High mounting point for limelight mounting
- Sector gear for hood encoder to grab absolute position
	- Built into laser cut side plates

### Climb
![[Pasted image 20251115221044.png]]
- 2 stage climber to grab mid rung
- NEO driven with pneumatic brake
	- 3second climb using 12:1 reduction - designed for speed and size
- Aluminum first stage and then a carbon fiber tube for second stage
- Custom bearing blocks instead of plastic sliders (possible improvement? maybe there is some reason for it)
- Climber stages is supported as much as possible internally to prevent bending
- Able to climb using a single hook so it had to support handling a lot of force
- Extra arm with pneumatic extension and latching grabber (spring loaded fingers)

### Their Robot Over Time
![[Pasted image 20251115221214.png]]