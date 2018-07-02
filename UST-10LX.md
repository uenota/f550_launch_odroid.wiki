## urg_node
[urg_node](http://wiki.ros.org/urg_node) is used to run [UST-10LX](https://www.hokuyo-aut.jp/search/single.php?serial=167).
You can find the example of launch file [here](https://github.com/ros-drivers/urg_node/blob/indigo-devel/launch/urg_lidar.launch).

The IP address in the following field should be specified correctly when you connect LiDAR with Ethernet.
```xml
<param name="ip_address" value=""/>
```
By default, the IP is set to `192.168.0.10`.

## IP address setting
You need to setup IP address to use UST-10LX and [this page](https://sourceforge.net/p/urgnetwork/wiki/ip_address_en/) explains how to setup IP.
For Ubuntu, see [this page](https://www.howtoforge.com/tutorial/howto-set-a-static-ip-on-ubuntu/#-configuring-ip-address-using-the-desktop-application).

## Reference
- [URG Network](https://sourceforge.net/p/urgnetwork/wiki/top_en/)