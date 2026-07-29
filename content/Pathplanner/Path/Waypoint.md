A record class that holds the previous control point, anchor point, and next control point of the [[Bézier Curves|Bézier Curve]] Spline.

#### Auto Control Points:
- Used for path-finding to determine control points for the given anchor point and previous and post anchor points
- Previous anchor is the distance to the previous anchor times a control distance factor
- This is in the opposite direction of the heading of the robot at that waypoint
- The same is true for the next control point only is is in the direction of the heading of the robot at that waypoint