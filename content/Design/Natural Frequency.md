Originally introduced to me by: https://www.chiefdelphi.com/t/frc-971-spartan-robotics-2023-reveal-video/430174/36

> We don’t have an exact measurement for backlash, but we we had a target natural frequency that includes the stiffness and hysteresis of the system. We targeted and – we believe – hit a 1st mode (up and down) natural frequency of ~5hz worst case this year. For reference, we measured the 2018 robot as having a 1st mode natural frequency of 3.5hz. We also had a 2nd mode (left and right) natural frequency target of 10hz that we think we slightly missed on due to the arm orientation we simulated not quite being worst case.

The goal is that by increasing the natural frequency, it enables easier control of a system by allowing it to settle sooner. When high accelerations are applied to an arm, it will oscillate around the final position, which can cause problems when precise positioning is requred.
