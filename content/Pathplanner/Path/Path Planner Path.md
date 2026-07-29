- Stores information about a path not a trajectory
- Paths are then treated as commands and merged with other non path following commands to create an auto

## Overview:

#### Paths hold the following things:
- List of [[Waypoint|Waypoints]]
- List of [[Rotation Target|Rotation Targets]]
- List of [[Point Towards Zone|Point Towards Zones]]
- List of [[Constraints Zone||Constraints Zones]]
- List of [[Event Marker||Event Markers]]
- An Ideal Starting State
- A goal end state
- Global Constraints to follow
#### On creation:
- Sets all the above
- Sorts [[Rotation Target|Rotation Targets]] and [[Event Marker||Event Markers]]
- Creates [[Path Point]] Objects (see section below for more detail)
- Pre-calculates values for the path:
	- Computes radius of curvature at every point
	- Sets the max velocity of that control point based on centripetal acceleration
	- Computes the distance along the path (this is needed as [[Bézier Curves]] are not constant velocity curves)
#### Path Creation:
- This function is called to create the [[Path Point]] Objects from the input [[Waypoint|Waypoints]] and other constraints
- Samples the [[Bézier Curves|Bézier Curve]] based on the path parameter (0 <= u <= n where n is the number of waypoints in the path)
- Increment the path parameter by a target increment (0.05 by default). then:
	- Sample the path at that parameter value
	- If the distance is less than 1 cm, continue to next parameter (this sample point is negligible)
	- IF the distance is too far or too close to the target spacing:
		- sample the path at a new parameter and check again
		- If they are still wrong them something is seriously wrong, cut the parameter change from the last step in half and hope for the best (Something to improve?)
	- Now that we know the correct parameter that respects our target spacing, we can add it to the path
	- Handle rotation targets along the path
- Now repeatedly try to add the end point until its close enough to the previous point
	- If the Radius of curvature is to small, insert 2-4 new control points
#### Waypoints from Poses (Used for [[Pathfinding]]):
- Uses the Auto Control Points function of the [[Waypoint]] object for finding control points of the [[Bézier Curves]]

### Notes:
- Radius of curvature is computed using the Menger curvature approximation and ignores the control points of the [[Bézier Curves]]. There must be a more accurate way? There is an analytical definition of the radius of curvature for [[Bézier Curves]]. This may be what 254 was talking about
- The path point generation seems weird to involve so many guess and check steps. Couldn't you use the derivative of the spline? Maybe something to do with the spines not necessarily being $C^1$ continuous
