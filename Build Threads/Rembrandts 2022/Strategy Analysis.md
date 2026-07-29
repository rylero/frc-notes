3DM design strategy relied on strategic analysis
They used simulators like XRC to analyze the differences in robot strategies

Super interesting section on cycle prediction and score analysis: https://www.chiefdelphi.com/t/frc-4481-team-rembrandts-2022-build-thread/398855/48

### Their Post:
**It’s game analysis time!**  
This week we have been playing the simulation game for quite some time with some team members and drivers. Playing this game gave us a good feeling about the overall game experience, but also strategies that might work and not work. Here is a detailed summary of our observations:

General observations:

- Almost every ball lays against the wall.
- Some balls will roll against the pillars of the hanger (and might be hard to pick up).
- Balls scored in the upper hub are not worth waiting for to pick up. They bounce too much and it takes too long.
- Balls from the terminal are not worth waiting for to pick up. They bounce too much.
- From the driver 's perspective it is very hard to see and pick up balls on the opposite side of the field.

2 V 1 match:

- After a while all your alliance-colored balls lay on the opponent’s side. When your shooting with 2 robots and there is a 50/50 chance of going back to your side of the field there are quickly no balls left.
- Defense: while playing offence and gathering balls you can also play a little defence by ramming into your opponent just before they want to shoot. It is very simple and fast.

3 V 0 match:

- It is very busy on your side. The hub and the hangar take a lot of space.
- You struggle with getting balls since 3 robots are using them.
- When trying to hang, 1 robot should already go hang BEFORE end-game. It is once again very busy if 3 robots are trying to hang. You easily push someone causing him to realign for hanging.

Autonomous:

- 4 balls auto is possible, but it must be executed perfectly else you won’t make it in time. I managed to perform it 1 time.
- More balls in auto is impossible i think, unless your robot has a turret. The simulation doesn’t have a robot with a turret so we were not able to test it.

Calculations:

I tested the reliability of the balls actually going in the hubs and not bouncing out. I did this assuming no driverskill issues. I tested it from two positions because they would have different launching angles: The fender and the tarmac line (I wanted to shoot from the launchpad but the simulation robot is not able to do it, so I had to choose a closer position).

Results:  
Shooting 20x (so 40 balls) in HIGH HUB from fender:  
33 scored (82.5% accuracy)

Shooting 20x (so 40 balls) in LOW HUB from fender:  
39 scored (97.5% accuracy)

Shooting 20x (so 40 balls) in HIGH HUB from tarmac line:  
32 scored (80% accuracy)

Shooting 20x (so 40 balls) in LOW HUB from tarmac line:  
39 scored (97.5% accuracy)

During the test I saw the ball that bounced out was ALWAYS the second ball that was shot. The first ball knocks the second ball out.

I also notice that aiming slightly off centre changes the whole outcome. The first ball won’t interact with the second ball and they go much more gently inside. I quickly tested it and it seems that it does help for shooting from the tarmac, but not for the fender position. Probably because the fender position is shooting almost vertical and bounces the second ball out anyways.

_Disclaimer:_  
Keep in mind that this is a simulation. Not everything is 100% realistic (for example: the balls bounce way too much on the ground (more than 10x before you can pick them up), gravity might be off).

### A Summary
Find previous years games that closely match the scoring system of the game you are currently analyzing and that have data
Graph the OPR percentage over time
Find the theoretical perfect game (opinion based)
Calculate Perfect Game Score / Top 10% OPR scores
- Finds week by week percentage targets
Calculate % score times perfect game to get target score needed
Prioritize based on target score

### Cycle Analysis
https://www.chiefdelphi.com/t/frc-4481-team-rembrandts-2022-build-thread/398855/54