**Log Analyzer**

1. Flight Review (PX4) - https://review.px4.io/
2. MAVGCL - https://github.com/ecmnet/MAVGCL
3. pyulog - https://github.com/PX4/pyulog 
load all/each data to csv files

**Parameter checker**

1. Sensors Test, GPIO Test, High Resolution Timer (HRT) Tests, PPM Receiver Input Test, Servo Test, Tone Test, LED Test, and Float Test over nsh (Unable to use in PX4)
https://pixhawk.org/firmware/apps/tests

**Problem & Solution**

1. [Warning] Low Avoinics Voltage
http://discuss.px4.io/t/avionics-power-low/4218
low avoinics voltage output problem causes all kinds of problems in flight performance. This message cause from the 5V supply to the Pixhawk is dropping below a certain threshold.

2. How-to guide: Pixhawk with 6S batteries (> 4S)
https://pixhawk.org/users/tutorials/pixhawk_6s_mod

**Details to read log**

* gyroscope n magnetometer is fused together for orientation which stabilizes the quad... If it is stable then roll n pitch value should be good then yaw is definitly good.

* Firmware version - https://github.com/PX4/Firmware/releases
