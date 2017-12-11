https://dev.px4.io/en/ros/mavros_offboard.html
Offboard commands have to be send faster than 2 Hz.
>The px4 flight stack has a timeout of 500ms between two Offboard commands. If this timeout is exceeded, the commander will fall back to the last mode the vehicle was in before entering Offboard mode. This is why the publishing rate must be faster than 2 Hz to also account for possible latencies. This is also the same reason why it is recommended to enter Offboard mode from Position mode, this way if the vehicle drops out of Offboard mode it will stop in its tracks and hover.

https://github.com/mavlink/mavlink/pull/670/commits/c8878f695a3143887963f30c0c3df17434331370 
https://github.com/mavlink/mavlink/pull/670/commits/de51d74d231b4be6c4c39a326c4ab046c4097237
hidden bitmask for offboard mode