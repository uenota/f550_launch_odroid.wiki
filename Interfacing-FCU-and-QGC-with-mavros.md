## mavros
We use [mavros](http://wiki.ros.org/mavros) to communicate with FCU and GCS.

## Launch File
### Connection Type
Use `mavros_odroid.launch` when you connect Odroid and FCU with USB.
Or, when you have a radio and connect GCS and FCU via the radio, use `mavros_gcs.launch` on GCS machine.

![diagram](https://user-images.githubusercontent.com/23036637/42190281-2d43d71c-7e97-11e8-885c-17a8da6e3892.png)

### Configure Connection
You need to change the following parameters to configure connection.
```xml
<arg name="fcu_url" default="/dev/ttyACM0:57600" />
<arg name="gcs_url" default="udp://:8850@192.168.1.22:5510" />
```
Available schemas for `fcu_url` and `gcs_url` can be found [here](http://wiki.ros.org/mavros#Connection_URL).

#### fcu_url
`fcu_url` specifies URL for FCU.
In case of a radio and USB connection, Serial is used.
Normally, the path is `/dev/ttyACM0` or `/dev/ttyUSB0` and baudrate for SiK radio and USB connection is 57600 and 115200, respectively.
If the node cannot connect to the radio device, the error with a message like the following will be thrown.
```
FCU: DeviceError:serial:open: No such file or directory
```
When the above error is thrown, the path of your radio device may be different from `/dev/ttyACM0` or `/dev/ttyUSB0`.
In case of that, you can check the path by running the command with plugging and unplugging radio's USB cable.
```bash
ls /dev/tty*
```

#### gcs_url
`gcs_url` specifies information for connecting FCU between GCS.
The structure is the following.
```
udp://[bind_host][:port]@[remote_host][:port][/?ids=sysid,compid]
```
Actual setting of `gcs_url` for USB connection is
```
udp://:8850@192.168.1.22:5510
```
When the host is localhost(`127.0.0.1`), the address can be omitted.

__TODO__

## Setup QGC
After configuring your launch file, you need to setup QGC.

Firstly, you have to disable `Pixhawk` and `SiK Radio` options in QGC settings so that QGC doesn't connect to FCU automatically.
If QGC automatically connects to FCU, you may see the following error message when you launch mavros.
```
FCU: DeviceError:serial:open: Device or resource busy
```

![qgc](https://user-images.githubusercontent.com/23036637/42192477-259a8ed6-7ea4-11e8-85f1-0f5bd66d41c8.png)

Then, go "Comm Links" page of QGC setting and add a connection.

__TODO__

## Reference
- [ROS with Gazebo Simulation](https://dev.px4.io/en/simulation/ros_interface.html)
- [Connect Mission Planner to AutoPilot](http://ardupilot.org/copter/docs/common-connect-mission-planner-autopilot.html)
- http://wiki.ros.org/mavros#Connection_URL
- https://github.com/mavlink/mavros/issues/878