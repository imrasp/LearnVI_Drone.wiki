## C++
* [C++ Reference with Online Editor and Run](http://en.cppreference.com/w/cpp/chrono)

## Tmux
* Tmux cheat sheet - https://gist.github.com/MohamedAlaa/2961058

## ROS
* [ROS Cheat Sheet](http://www.tedusar.eu/files/summerschool2013/ROScheatsheet.pdf)

## Commands
* `du <file.csv> -sh` - check file size
* `cat <file.csv> | wc -l` check number of line in csv file  (wc = word count, -l change to line count)
* `tar -xvzf community_images.tar.gz -C /destination/path/` 
> * `f`: this must be the last flag of the command, and the tar file must be immediately after. It tells tar the name and path of the compressed file.
> * `z`: tells tar to decompress the archive using gzip
> * `x`: tar can collect files or extract them. x does the latter.
> * `v`: makes tar talk a lot. Verbose output shows you all the files being extracted.
* `rosbag info bagname.bag` - check bag info
```
path:        aprilgrid_calib2mins.bag
version:     2.0
duration:    1:58s (118s)
start:       Dec 20 2017 13:20:06.88 (1513776006.88)
end:         Dec 20 2017 13:22:04.99 (1513776124.99)
size:        168.3 MB
messages:    574
compression: none [192/192 chunks]
types:       sensor_msgs/Image [060021388200f6f0f447d0fcd9c64743]
topics:      /cam0/image_raw   574 msgs    : sensor_msgs/Image
```
## Drone
* [DroneCore](https://docs.dronecore.io/en/) - DroneCore is a MAVLink Library for the PX4 flight stack, with APIs for C++, Python, Android, and iOS 

## [April Robotics Toolkit](https://april.eecs.umich.edu/software/java.html)

## [Kalibr Calibration Tools](https://github.com/ethz-asl/kalibr/wiki/installation)
```
source ~/kalibr_workspace/devel/setup.bash
```
run camera-imu calibration using april grid
```
kalibr_calibrate_imu_camera --target april_6x6.yaml --cam camchain.yaml --imu imu_adis16448.yaml --bag kalibr.bag --bag-from-to 5 45 --dont-show-report
```
run camera-imu calibration using checkerboard
```
kalibr_calibrate_imu_camera --target checkerboard_7x6.yaml --cam camchain.yaml --imu imu_adis16448.yaml --bag kalibr.bag --bag-from-to 5 55 --dont-show-report
```
## Fix time syncronization on linux
```
sudo service ntp stop
sudo ntpdate -s time.nist.gov
sudo service ntp start
```
sync time from ground station
```
sudo ntpdate 10.42.0.26
```