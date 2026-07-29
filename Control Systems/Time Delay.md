### Distorting Delay
If different frequencies have different amounts of delay then the shape of the data changes. This is called a distorting delay as it distorts the signal shape.
### Non Distorting Delay
These types of delays effect all frequencies equally. This means this types of delay doesn't alter the shape of the data.
Alternate names:
- Transport Delay
- Ideal delay
- Unit delay
- Latency

## Dealing with Latency
- Lower speed of the controller to counteract the lower sample frequency required by high latency
- Controller has to predict the future
- Controller has to use old information
![[Pasted image 20251117183353.png]]
The phase plot shifts down with increased delay. By lowering the gains you can counteract this but it will cause the controller to decrease in speed. The main thing you need to avoid is a phase margin in the negative, or an unstable system. 
Result: To much delay can cause oscillations an instability.

## Sources of Delay in a feedback system

### Unintentional Delays
All real dynamic systems introduce phase delay
- Filters for signals
- Integrators in controllers (the I in PID)
- Sensor delay
- Actuator delay
- Process delay

### Transport Delays
- Thermal path for temperature sensors
- Latency from CAN bus or other sensors
- Latency from network tables
- CPU speed for processing
This is reduced a lot by CTRE having control systems on the motor controller processor.
