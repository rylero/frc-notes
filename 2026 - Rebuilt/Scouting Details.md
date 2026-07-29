### App Scouting Details (Per Alliance Per Match):
- Auto:
	- Start point
	- Path
	- Climb Level
- Teleop:
	- Match Efficiency (Pairwise)
	- Intake Efficiency (Pairwise)
	- Preferred Shooting Style - fixed, moving, single location
	- Level of Defense Faced (5 scale)
	- Flow State (5 scale)
	- Climb Level

### Basic Analysis:

Basic Stats:
- Auto Climb and Teleop Climb Avg Points
- Susceptibility to Defense - correlation between defense faced and flow state

Statbotics style EPA:
- Expected Points Added
- Expected Defense Points Added
- Expected Foul Points

Pairwise:
- Single Value Decomposition of Pairwise data
- S values - scores that allow you to rank teams in the pairwise categories
- Stability - how good the data is
- Variability - calculate whether teams are consistent in that SVD category, or if they vary a lot

Picklists:
- Heuristic Based Picklists
- Create an equation for a robots "score", this is what robots are ranked by
- Cross off robots as they are picked

### Advanced Analysis

Note NLP analysis:
- Natural Language Inference Models allow you to compare notes with a target goal
- Incorporate with heuristics for picklist generation 

Eigen Alliances:
- This is an advanced technique for picklists
- Combine data into a matrix X. The columns are different data types, rows are robots
- Run SVD on this matrix X. $X = U \Sigma V^T$
	- $V^T$ contains the eigen robots
	- Each eigenvector represents an archetype for a robot:
		- High score, low defense
		- High defense, low score
		- High Auto, Low Teleop
		- etc..
- Cosine Similarity between the eigenvectors for each robot calculates how similar two robots are. By combining we can calculate the "optimal alliance" where each robot makes up for a teammates strength
- Computing optimal alliance:
	- Maximum Volume by three eigen vectors (note that volume in non +x/+y/+z is negative, this prevents bad robots scoring highly)